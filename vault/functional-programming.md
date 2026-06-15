---
domain: computer-science
---

# functional programming

![pure functions map inputs to outputs while impure functions reach into shared state and the outside world](assets/functional-programming-pure-vs-impure.svg)
*a pure function depends only on its inputs; an impure one reads and writes shared state and touches the world — source [`functional-programming-pure-vs-impure.mmd`](assets/functional-programming-pure-vs-impure.mmd)*

> **in one line:** functional programming describes computation as the evaluation of functions that map inputs to outputs — avoiding mutable state and side effects — so that programs become easier to reason about, compose, and test.

## what it is

most programming you encounter is **imperative**: a program is a sequence of commands that change state over time. "set this variable, loop while that counter is below ten, append to this list." the meaning of any line depends on everything that ran before it.

functional programming starts from the opposite stance. a program is built by **applying and composing functions** that turn inputs into outputs. the natural ancestor is [[lambda|lambda calculus]], where functions — and nothing else — are enough to compute anything. where the imperative tradition descends from the turing machine and its mutable tape, the functional tradition descends from substituting values into functions.

the paradigm rests on a few reinforcing ideas:

- **pure functions.** a pure function's output depends only on its inputs, and it changes nothing outside itself — no writing to global state, no printing, no network call. given the same inputs it always returns the same result. this is **referential transparency**: an expression can be replaced by its value without changing the program's meaning, exactly as in ordinary algebra.
- **immutability.** rather than modifying data in place, you produce new values. the old list still exists; you build a new list from it. nothing you are holding changes underneath you, so an entire class of bugs — something mutating shared data while you weren't looking — simply cannot occur.
- **first-class and higher-order functions.** functions are values: you pass them as arguments, return them from other functions, and store them. a **higher-order function** takes or returns functions. this is what lets `map`, `filter`, and `reduce` replace hand-written loops — the *what* (transform each element) is separated from the *how* (walk the structure).
- **composition over sequencing.** small functions are glued together so the output of one feeds the next. complexity is built up from combinable parts rather than from a growing list of stateful steps. this is also where [[currying]] and partial application earn their keep: they make functions easy to specialize and slot into a pipeline.

### why it matters

the payoff is **local reasoning**. to understand a pure function you need only its inputs and its body — never the history of the whole program. that property is what makes functional code easier to test (no setup of hidden state), easier to run in parallel (no shared data to race over), and easier to cache (same input, same output, so results can be memoized). these are the practical arguments john hughes laid out in *why functional programming matters*: the power is in modularity — small pieces and the glue that joins them.

### where the effects go

a program that touches nothing is useless: real software must read files, draw screens, and talk to networks — all side effects. functional programming does not forbid effects; it **pushes them to the edges.** the core stays pure and easy to reason about, while a thin outer shell performs the messy interaction with the world. languages take different routes here: haskell isolates effects behind types (the IO type marks "this touches the world"), while the lisp family and modern multi-paradigm languages simply encourage you to keep the pure and impure parts separated by discipline.

## where this falls short

- **purity makes effects awkward.** the whole point of most programs is to change something — a file, a screen, a database. a paradigm built on *not* changing things has to work to express the one thing the program exists to do, and the machinery for threading effects through pure code (monads, effect systems) is a real conceptual cost.
- **immutability has a performance price.** producing a new value instead of mutating in place means more allocation and more work for the garbage collector. persistent data structures and compiler optimizations soften this, but the abstraction is not free, and in a hot loop the difference can matter.
- **it is not always the clearest way to think.** some problems are inherently stateful — a simulation, a game loop, a stateful protocol — and forcing them into a stateless mold can be more contortion than clarity. the imperative version is sometimes just the honest description.
- **few real programs are purely functional.** outside teaching languages, almost all "functional" code is multi-paradigm: it borrows pure functions, immutability, and higher-order functions where they help, and reaches for mutation where that is simpler. the value is in the techniques, not in purity as dogma.
- **the abstractions have a learning curve.** map/filter/reduce, recursion in place of loops, and composition pipelines read beautifully once internalized and look like noise before then. point-free, heavily-composed code can collapse into the same unreadable cleverness that [[clean-code]] warns about.

## related

- [[lambda]] — the functional tradition descends from lambda calculus, where functions alone suffice to compute anything
- [[currying]] — turning multi-argument functions into chains, so they specialize and compose cleanly in a functional pipeline
- [[clean-code]] — pure functions and immutability as concrete ways to get small units and low coupling; point-free style as the cautionary case
- [[coupling]] — immutability and pure inputs remove the hidden coupling of shared mutable state
- [[react]] — components as pure functions of props, with state and effects pushed to the edges
- [[python]] — a multi-paradigm language that borrows `map`, `filter`, comprehensions, and first-class functions without being purely functional

## sources

- [functional programming — haskellwiki](https://wiki.haskell.org/Functional_programming)
- [why functional programming matters — john hughes (1990)](https://www.cs.kent.ac.uk/people/staff/dat/miranda/whyfp90.pdf)
- [functional programming — wikipedia](https://en.wikipedia.org/wiki/Functional_programming)

#domain/computer-science #pattern/abstraction #pattern/modularity #pattern/interface
