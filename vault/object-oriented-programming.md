---
domain: computer-science
---

# object-oriented programming

> **in one line:** object-oriented programming organizes a program around objects — bundles that keep data and the behavior that acts on it together — so that each piece hides its internals and exposes only a small surface for the rest of the system to use.

## what it is

most programs are too big to hold in your head at once. **object-oriented programming (oop)** is one way to cut them into pieces: instead of separating the data from the procedures that manipulate it, you keep them together. an **object** is a small package of state plus the operations allowed on that state, and a program becomes a collection of objects sending messages to one another.

a **class** is the template; an **object** is an instance made from it. the class says what every account *is* (a balance) and what it can *do* (deposit, withdraw); each account object holds its own balance.

four ideas do most of the work:

- **encapsulation.** an object hides its internal state and exposes only a small, deliberate interface. the rest of the program asks the object to do something rather than reaching in and changing its data directly. the internals can be rebuilt without anything outside noticing.
- **abstraction.** you interact with an object through *what it offers*, not *how it works*. a `file` object lets you read and write without knowing anything about disk sectors. the interface is the contract; the implementation is private.
- **inheritance.** one class can be defined as a specialization of another, reusing its structure and behavior and adding or overriding pieces. a `savings account` is an `account` with extra rules.
- **polymorphism.** code written against an interface works with any object that satisfies it. a function that "prints a shape" calls `draw()` and the right behavior runs whether the object is a circle or a square — the caller never branches on type.

taken together, these let you model a problem as a set of independent, replaceable parts, each responsible for its own data and accountable only through a stated interface.

## where this falls short

- **inheritance is the weakest pillar.** deep inheritance hierarchies couple a subclass tightly to the internals of its parents, so a change up the chain breaks classes far below it. the long-standing advice — *favor composition over inheritance* — is an admission that the most distinctive oop feature is the one to use most sparingly.
- **everything-is-an-object distorts some problems.** forcing every action to be a method on some noun produces awkward ceremony — manager and factory and visitor objects whose only job is to hold a verb. for problems that are fundamentally about transforming data, a plain function is clearer than wrapping it in a class.
- **encapsulation can hide the wrong things.** mutable state scattered across many objects, each quietly changing its own fields, makes a program hard to reason about and harder to run concurrently. functional styles argue the opposite discipline — immutable data and explicit transformations — is easier to get right.
- **it is a tool, not a worldview.** oop is one paradigm among several, strongest when a domain really does decompose into stateful entities with clear responsibilities. applied as dogma — modeling a one-off script or a data pipeline as a class hierarchy — it adds indirection that buys nothing.

## related

- [[abstraction-layers]] — encapsulation is the same move at the scale of a single object: a clean interface over hidden internals
- [[coupling]] — encapsulation lowers coupling; deep inheritance quietly raises it again
- [[clean-code]] — small units with one responsibility, named for what they are for, is oop's design instinct at function scale
- [[clean-architecture]] — polymorphism against interfaces is the mechanism that lets the core depend on nothing concrete
- [[system-design]] — objects as the smallest version of the same problem: independent parts cooperating through stable contracts
- [[python]] — a multi-paradigm language where oop is available but not mandatory

## sources

- [object-oriented programming — wikipedia](https://en.wikipedia.org/wiki/Object-oriented_programming)
- [encapsulation (computer programming) — wikipedia](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))
- [polymorphism (computer science) — wikipedia](https://en.wikipedia.org/wiki/Polymorphism_(computer_science))
- [design patterns: elements of reusable object-oriented software — gamma, helm, johnson, vlissides](https://www.oreilly.com/library/view/design-patterns-elements/0201633612/)

#domain/computer-science #pattern/abstraction-layers #pattern/modularity #pattern/coupling
