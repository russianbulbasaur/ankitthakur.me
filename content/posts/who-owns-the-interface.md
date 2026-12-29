+++
title = "Who Owns the Interface?"
date = 2026-12-28
draft = false
images = ["/images/who-owns-the-interface.webp"]
+++

<img src="/images/who-owns-the-interface.webp" alt="Cartoon: a manager points at a UserRepository interface on a blackboard and asks, &quot;Who owns this interface?&quot; The service team replies, &quot;We do, sir. We just have to import it from Postgres.&quot; An elephant peeks in through the door." class="post-image-left">

*These are my personal thoughts, shaped by the codebases I've worked on. They aren't hard rules, and your context may well lead you to a different answer.*

Last Sunday, I was going through the codebase of a service. Let's call it **"purplebox"**.

"purplebox" is a legacy monolith we built at [Clixi](https://clixi.in) during our early days. At its core, it's an HTTP server with a considerable number of bells and whistles.

Back then, we had settled on a fairly common architecture: handler → service → repository. Each layer had a clear responsibility, and we tried to keep them decoupled by introducing interfaces between them.

Looking back at some of that code, I noticed something interesting.

We had the repository define an interface and return it from its constructor:

```go
// package postgres

type User struct {
    ID   string
    Name string
}

type UserRepository interface {
    GetUser(ctx context.Context, id string) (User, error)
}

type userRepository struct {
    db *sql.DB
}

func NewUserRepository(db *sql.DB) UserRepository {
    return &userRepository{db: db}
}

// package service

type UserService struct {
    repo postgres.UserRepository
}
```

At first glance, nothing seems particularly wrong here. The implementation is unexported, the service depends on an interface, and the database implementation is hidden.

But there's a catch.

Look at the type of `repo`. It's `postgres.UserRepository`.

The service still imports the `postgres` package. The repository still defines the contract that the service must follow. We've introduced an interface, but the dependency hasn't really changed.

We have the indirection of an abstraction without much of the decoupling it was supposed to provide.

That got me thinking about a question I hadn't paid enough attention to when we originally designed this:

**Who should own the interface?**

I think there are two reasonable answers. The consumer can define the interface, or we can skip the interface altogether. The interesting part is knowing when each makes sense.

## Let the consumer define what it needs

Suppose the service needs to retrieve a user. It doesn't really care whether that user comes from PostgreSQL, MySQL or somewhere else. It only cares about being able to retrieve one.

In that case, why should the repository decide what the service depends on?

The service knows what it needs, so it should define the contract. The repository simply implements it.

```go
// package service

type User struct {
    ID   string
    Name string
}

type UserRepository interface {
    GetUser(ctx context.Context, id string) (User, error)
}

type UserService struct {
    repo UserRepository
}

func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}
}

// package postgres

type UserRepository struct {
    db *sql.DB
}

func NewUserRepository(db *sql.DB) *UserRepository {
    return &UserRepository{db: db}
}

func (r *UserRepository) GetUser(ctx context.Context, id string) (service.User, error) {
    // ...
}
```

Notice what changed. The dependency now points in the opposite direction. `postgres` imports `service`, not the other way around.

We also had to move `User` into the service package. Leaving it in `postgres` would mean the service still needed to import the database package just to understand the type it was working with.

This is a much better arrangement when the abstraction actually matters.

For instance, imagine we're supporting both PostgreSQL and MySQL. Having the service define one contract means both implementations have to satisfy the same requirements. Neither repository gets to invent its own version of what a user repository should look like.

The same applies when we're dealing with something we genuinely expect to replace. Payment providers are a good example. If there's a reasonable possibility of switching providers, I'd rather define the operations my application needs than let the current provider's API dictate the shape of my business logic.

Testing is another good reason. If the service contains business rules worth testing independently, a small interface gives us the ability to substitute the database with a fake.

And there's one detail I particularly like about this approach: the interface can be as small as the consumer needs it to be.

If the service only calls `GetUser`, the interface only needs `GetUser`. It doesn't matter if the actual repository has twenty other methods.

The interface belongs to the consumer, so it shouldn't carry methods the consumer doesn't use.

## Or perhaps we don't need an interface

There's another possibility, and one that I think Go developers sometimes overlook because we've become so accustomed to putting interfaces between layers.

What if there's only one implementation, and we have no particular reason to expect another?

Consider a service that sends push notifications through Firebase.

```go
// package firebase

type Notifier struct {
    client *messaging.Client
}

func NewNotifier(client *messaging.Client) *Notifier {
    return &Notifier{client: client}
}

func (n *Notifier) Notify(ctx context.Context, token, title, body string) error {
    _, err := n.client.Send(ctx, &messaging.Message{
        Token: token,
        Notification: &messaging.Notification{
            Title: title,
            Body:  body,
        },
    })
    return err
}

// package service

type OrderService struct {
    notifier *firebase.Notifier
}

func (s *OrderService) MarkShipped(ctx context.Context, deviceToken string) error {
    // ...
    return s.notifier.Notify(ctx, deviceToken, "Order shipped", "Your order is on its way.")
}
```

Some developers might immediately want to introduce a `Notifier` interface in the service package. After all, shouldn't the service depend on an abstraction rather than a concrete implementation?

Interestingly, I almost made exactly the same mistake last week. My first instinct was to introduce a `Notifier` interface in the service package. It was only after taking a step back and thinking about what that interface would actually achieve that I realised I was introducing an abstraction without a strong reason for it.

I'm not convinced that's always necessary.

The service isn't interacting with the Firebase SDK directly. It doesn't know about `messaging.Message`, notification payloads or any of the SDK's implementation details. We've already wrapped those details inside our own `firebase.Notifier`.

If Firebase changes its SDK, we update our wrapper. The service doesn't need to know.

Introducing another interface with exactly one implementation and one method doesn't necessarily make this design better. It might simply give us another type to maintain.

There are situations where I'd be perfectly comfortable with this direct dependency:

- We have one implementation and no concrete reason to expect another.
- The implementation already hides the complexity of the third-party SDK.
- The abstraction we'd introduce doesn't meaningfully simplify the consumer's code.
- We're still learning what the right abstraction should look like.

That last point is worth thinking about.

Suppose we introduce an interface called `Notifier` today, designed around Firebase's notification model. Tomorrow, we decide to support email and SMS as well. Suddenly, the interface starts looking a little awkward. Email doesn't have a device token, and SMS doesn't necessarily have a title and body in the same sense.

We might have abstracted too early, around an implementation rather than a requirement we actually understood.

Of course, the direct dependency has a trade-off. `OrderService` now depends on `firebase.Notifier`, which makes it harder to substitute a fake in unit tests.

But that isn't necessarily a problem until we actually need to test that behaviour independently.

And when that need arrives, we can introduce the interface right where it belongs:

```go
// package service

type Notifier interface {
    Notify(ctx context.Context, token, title, body string) error
}
```

The existing `*firebase.Notifier` already satisfies this interface. We don't have to change the Firebase package at all.

That's one of the things I appreciate about Go. Interfaces are satisfied implicitly. We can introduce an abstraction at the consumer's end without asking the implementation to explicitly declare that it implements anything.

Looking back at "purplebox", if PostgreSQL is the only database we use and the service mostly forwards calls to it, I'd be quite happy to let `UserService` hold a `*postgres.UserRepository` and remove the interface entirely.

Not every dependency needs an abstraction.

## But what if we switch databases?

This is usually where the argument for introducing repository interfaces upfront comes in.

What if we decide to move from PostgreSQL to MySQL? Wouldn't having an interface already in place make that easier?

Perhaps a little. But I don't think it's a particularly strong reason to introduce one today.

Switching databases is rarely just a matter of implementing the same methods against a different driver. There are differences in SQL dialects, data types, transaction behaviour, indexing and sometimes even the way we model the data.

The interface is probably going to be the easiest part of that migration.

And if we do eventually need one, Go makes that change relatively inexpensive. We can introduce the interface in the service package, move any shared types that need to move, and let the existing repository satisfy the new contract.

We don't need to predict every possible implementation before we have a reason to support one.

I'd rather deal with a real requirement when it arrives than maintain abstractions for hypothetical ones.

## When the interface belongs to neither

Of course, not every interface needs to belong to either the consumer or the implementation.

Go already has some excellent examples of interfaces that act as shared vocabulary across packages.

Take `io.Reader`.

Files, network connections, buffers and many other types satisfy it. Packages like `bufio` and `gzip` consume it. Neither side needs to own a separate version of the same contract.

It works because `io.Reader` is tiny, stable and describes something that genuinely means the same thing across different contexts.

There's also the case where a function returns an interface because the implementation is deliberately hidden behind a common contract.

For example, `net.Dial` returns a `net.Conn`. The concrete connection type depends on the network and implementation involved. Returning the interface is part of the function's purpose: callers get a common way to interact with different kinds of connections.

So I'm certainly not suggesting that interfaces should always live with the consumer. Context matters.

## Where I've landed

Going through "purplebox" made me reconsider something I had accepted almost as a convention: defining interfaces at every layer boundary.

I don't think there's anything inherently wrong with that architecture, but I do think we should be more deliberate about it.

These days, before introducing an interface, I try to ask myself one question:

**What specific change or test does this interface make easier?**

If I have a good answer, I'd generally let the consumer own the interface.

If I don't, I'd rather depend on the concrete implementation and revisit the decision when a real requirement comes along.

And if several unrelated packages need the same small, stable contract, a shared interface in a neutral package can make sense.

Looking back, the interface we had in `postgres` was probably the least useful arrangement. We were paying the cost of an abstraction without getting the dependency inversion we wanted.

We could have moved the interface to `service`, or we could have removed it altogether. Either would have been a more deliberate choice.

I suppose that's the bigger lesson for me: **an interface isn't valuable simply because it exists. It's valuable because of the dependency or complexity it helps us manage.**

They say mistakes make a man. Going by "purplebox", I must be at least three men by now.
