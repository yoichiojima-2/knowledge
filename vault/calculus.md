---
domain: science
---

# calculus

![differentiation and integration as inverse operations linking a quantity to its rate of change](assets/calculus-fundamental-theorem.svg)
*the fundamental theorem in one picture: 微分 (differentiation) and 積分 (integration) undo each other — source [`calculus-fundamental-theorem.mmd`](assets/calculus-fundamental-theorem.mmd)*

> **in one line:** calculus is the mathematics of continuous change — it makes the instantaneous rate of a moving thing, and the total accumulated from a varying one, into quantities you can actually compute.

## the two halves

ordinary arithmetic handles fixed quantities. calculus handles things that *vary*, and it does so with two complementary operations that turn out to be mirror images.

- **微分 — differentiation** answers *how fast?* given a quantity that changes — position over time, temperature along a rod — the derivative gives its instantaneous rate of change: the slope of the curve at a single point. it zooms in until a curve looks straight and reports that slope.
- **積分 — integration** answers *how much in total?* given a varying rate — a speed that keeps shifting — the integral accumulates it into a total: the area under the curve. it adds up infinitely many infinitesimal slices.

the first breaks a whole into its momentary rate; the second rebuilds a whole out of its momentary rates. one takes things apart, the other puts them back together.

## the limit underneath

both operations rest on a single, slightly vertiginous idea: the **limit**. to find an instantaneous rate, you take the average rate over an interval and shrink the interval toward zero, watching what the ratio approaches. to find an area under a curve, you slice it into rectangles and let their width shrink toward zero, watching what the sum approaches.

"toward zero" is the delicate part. you never actually divide by zero or add infinitely many things; you ask what value the process *approaches* as it gets arbitrarily close. for two centuries this was done with hand-waving about "infinitesimals," and it worked spectacularly while resting on a logical fog. only in the 19th century did **cauchy and weierstrass** pin the limit down rigorously (the ε–δ definition), putting the whole edifice on solid ground after the fact.

## the fundamental theorem

the deep result — the one that makes it a single subject rather than two tricks — is the **fundamental theorem of calculus**: differentiation and integration are *inverse operations*. integrate a rate and then differentiate the result and you are back where you started. accumulating and rate-finding undo each other, exactly as multiplication and division do.

this is what the diagram above says, and it is what makes calculus *usable*. it means you can compute a hard area (an integral) by running differentiation backwards — by finding a function whose derivative is the thing you started with. the two halves collapse into one tool.

## why it mattered

calculus is the language physical law is written in. **newton** invented his version (he called the rates *fluxions*) to state the laws of motion and gravitation; you cannot express "force is mass times acceleration" without it, because acceleration is itself a derivative. **leibniz** invented his version independently, and gave us the notation we still use — the elongated-s integral sign ∫ and the dy/dx of derivatives — which was so much clearer than newton's that it shaped how the subject is taught to this day. their **bitter priority dispute** poisoned relations between english and continental mathematics for a century, with each camp accusing the other of plagiarism.

from there calculus became the substrate of nearly everything quantitative: orbital mechanics, electromagnetism, fluid flow, economics, and the optimization that trains every modern machine-learning model (gradient descent is just walking downhill along a derivative).

## where this falls short

- **continuity is an assumption.** calculus models the world as smooth and unbroken. reality is often lumpy — discrete, jumpy, granular — and forcing a continuous model onto a discrete process can quietly mislead.
- **the foundations came *after* the success.** the subject worked brilliantly for ~200 years on infinitesimals nobody could justify. that it took cauchy and weierstrass that long to make it rigorous is a warning about trusting a tool just because it gives good answers.
- **most integrals have no closed form.** the clean symbolic answers in a textbook are a curated minority. the vast majority of real-world integrals can only be approximated numerically, never solved exactly.
- **a derivative needs smoothness that the world may not have.** sharp corners, shocks, and discontinuities are exactly where derivatives fail to exist — and they are often the most physically interesting points (a crash, a phase change, a break).

## related

- [[edo-period]] — *wasan*, japan's home-grown mathematics, independently developed its own integral calculus: seki takakazu's *enri* ("circle principle") computed areas, arc lengths, and π by the same accumulate-infinitesimal-slices idea, in the very decades newton and leibniz worked — a sealed-off parallel invention
- [[probability]] — continuous probability is calculus applied to chance: a probability is the integral of a density, an expectation is an integral against it
- [[science]] — calculus is the grammar of physical law; mechanics, fields, and thermodynamics are all stated as differential equations
- [[statistics]] — the continuous distributions statistics leans on are defined by integrals, and maximum-likelihood estimation is a derivative set to zero

## sources

- [the fundamental theorem of calculus — britannica](https://www.britannica.com/science/calculus-mathematics)
- [continuity and infinitesimals — stanford encyclopedia of philosophy](https://plato.stanford.edu/entries/continuity/)
- [a history of the calculus — mactutor history of mathematics archive](https://mathshistory.st-andrews.ac.uk/HistTopics/The_rise_of_calculus/)

#domain/science #pattern/abstraction #pattern/duality
