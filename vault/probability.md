---
domain: science
---

# probability

![the structure of probability: from sample space to events to a number obeying the axioms](assets/probability-structure.svg)
*every probability question has the same skeleton: a space of outcomes, an event picked out of it, and a number in [0,1] — source [`probability-structure.mmd`](assets/probability-structure.mmd)*

> **in one line:** probability is the mathematics of chance — a disciplined way of putting a number between 0 and 1 on how likely something is, before you know whether it happens.

## what it measures

probability assigns a number to an uncertain event: 0 means impossible, 1 means certain, and everything interesting lives in between. the genius of the idea is that uncertainty, which feels like the absence of knowledge, turns out to obey **laws** — you can calculate with it as reliably as with lengths or weights.

the modern setup, fixed by **kolmogorov in 1933**, has three moving parts:

- a **sample space** Ω — the set of every outcome that could possibly happen (the six faces of a die, every voter, every path a particle could take).
- an **event** — any subset of that space (the die shows an even number; the voter picks the incumbent).
- a **probability** P — a rule that hands each event a number, subject to three axioms: it is never negative, the whole space has probability 1, and the probability of mutually exclusive events adds up.

everything else — independence, conditional probability, expectation — is built on top of those three rules. probability is not a vague feeling made precise; it is a small, rigid algebra of the possible.

## two readings of the same number

the formula never tells you what P *means*, and there are two long-standing answers.

- **frequentist** — a probability is a long-run frequency. saying a coin lands heads with probability 0.5 means that across endless tosses the proportion of heads converges on a half. probability is a fact about the world's repeatable behavior.
- **bayesian** — a probability is a degree of belief. it can apply to a one-off, unrepeatable claim ("it will rain tomorrow," "this defendant is guilty") where no long run exists. probability is a fact about how confident a rational agent should be, given the evidence.

both readings use the identical axioms and the identical arithmetic. they diverge only on interpretation — and that divergence drives a genuine philosophical split about what a probability statement even asserts.

## the two engines: large numbers and bayes

two results do most of the work. the **law of large numbers** (jacob bernoulli, 1713) is what ties the frequentist picture together: average enough independent trials and the result is dragged toward the true underlying probability, the noise washing out. it is the reason a casino, which loses individual bets constantly, cannot lose over a year.

**bayes' theorem** is the other engine. it is the rule for *updating*: given a prior probability and a fresh piece of evidence, it computes the new, revised probability. it turns probability from a static description into a learning process — belief in, evidence in, sharper belief out. nearly every modern system that reasons under uncertainty, from spam filters to medical diagnosis, is bayes' theorem wearing a costume.

## chance becomes a science

it is worth remembering how late this all is. for most of history, the fall of dice was the domain of the gods, not of mathematicians. probability as a calculable thing begins in 1654, with a **correspondence between blaise pascal and pierre de fermat** over how to fairly divide the stakes of an interrupted gambling game (the *problem of points*). within a century laplace had built it into a general method, and within three it was the backbone of physics, genetics, and finance. an idea that started at the card table became the standard language for talking about an uncertain world.

## where this falls short

- **the model is an assumption, not a fact.** every probability rests on a chosen sample space and a chosen distribution. get the space wrong — forget an outcome, assume independence that isn't there — and the math is flawless and the answer is wrong, with no internal warning.
- **a single probability is unfalsifiable.** if a forecaster says 30% and it happens, they were not "wrong." probabilistic claims can only be checked across many predictions (*calibration*), never on a single case — which makes them easy to hide behind.
- **the interpretations genuinely conflict.** frequentist and bayesian methods can give different answers to the same question, and which is "right" is partly a matter of what you think a probability is. the math does not settle it.
- **humans reason about it badly.** base-rate neglect, the gambler's fallacy, confusing P(evidence|cause) with P(cause|evidence) — the intuitions people bring to chance are systematically off, which is exactly why the formal theory is needed and exactly why its results feel counterintuitive.
- **it presumes the future resembles the past.** assigning probabilities from observed frequencies smuggles in the assumption that tomorrow's conditions match yesterday's. when the underlying process shifts, the carefully measured odds quietly stop applying.

## related

- [[statistics]] — the inverse problem: probability runs model → data (given the odds, what will we see?), statistics runs data → model (given what we saw, what were the odds?)
- [[calculus]] — continuous probability *is* integration: the chance of landing in a range is the area under a density curve, so the whole continuous theory rests on the integral
- [[hume]] — the problem of induction sits underneath all of this: probability is the arithmetic we reach for precisely because past observation can never *guarantee* the future
- [[science]] — the discipline runs on probability, from statistical mechanics to the p-values that decide whether a result counts
- [[edo-period]] — a striking gap: while pascal and fermat were founding probability in 1654, sealed-off japan was building a sophisticated mathematics (*wasan*) that, for all its depth, never developed a theory of chance

## sources

- [interpretations of probability — stanford encyclopedia of philosophy](https://plato.stanford.edu/entries/probability-interpret/)
- [probability theory — britannica](https://www.britannica.com/science/probability-theory)
- [bayes' theorem — stanford encyclopedia of philosophy](https://plato.stanford.edu/entries/bayes-theorem/)

#domain/science #pattern/abstraction #pattern/feedback-loop
