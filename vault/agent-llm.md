---
domain: computer-science
---

# agent (llm)

![the agent loop: a goal feeds an llm that reasons and emits an action, a tool acts on the environment, the resulting observation returns to the llm, and the cycle repeats until the goal is met](assets/agent-llm-loop.svg)
*the agent loop — an llm placed inside a feedback loop with tools*

> **in one line:** an llm agent is a language model placed inside a loop and handed tools — instead of answering once, it decides its own next action, takes it, looks at the result, and repeats until it judges the goal met.

## what it is

a plain [[large-language-model]] does one thing: read text, emit text, stop. an **agent** wraps that one-shot predictor in a loop and gives it a way to *act*. you hand the model a **goal**, a set of **tools** (functions it may call — web search, a code interpreter, an api, a file editor), and a rule for when to stop. the model then runs a cycle: look at the situation, reason about what to do, emit an **action**, receive back an **observation** of what happened, and feed that observation into the next pass. it keeps going until it decides the goal is reached.

the shift is from *producing an answer* to *choosing a sequence of moves*. the model is no longer the whole system — it is the **policy** at the center of one, the part that decides what to do next. everything else is scaffolding: the loop that calls it, the tools it can reach, and the contract describing what each tool expects and returns.

### the loop is a feedback loop

the agent cycle is a [[feedback-loop]] wearing new clothes. the goal is the **setpoint**; the tool's result is the **measurement**; the gap between where the task is and where it should be is the **error**; the model's next action is the **correction**. the difference from a thermostat is the controller: instead of a fixed rule, the corrector is a stochastic next-token predictor. that makes the loop far more general — it can pursue goals no one wrote a control law for — and far less guaranteed to converge, because nothing forces the predictor's corrections to actually shrink the error.

### why tools are the point

the tools are not an accessory; they are where an agent gets its leverage. on its own the model is a frozen, [[caching|cache]]-like snapshot of its training data — it cannot look anything up, run a calculation it can verify, or change the world. a tool punctures that closure. a search tool replaces stale weights with a live source; a code interpreter replaces a *guess* at arithmetic with an *executed* result; a file or api tool lets the model's decisions leave a mark outside the conversation. each tool is an [[abstraction-layers|abstraction layer]] — a messy backend hidden behind a simple callable the model invokes by name. an agent is, bluntly, only as capable as the tools it can reach and the clarity of their contracts.

### memory beyond the window

the model's [[large-language-model|context window]] is its only working memory, and it is finite. agents that run for many steps bolt on **external memory** — a scratchpad, a vector store, a running summary — and read the relevant slice back into the window each turn. the loop plus an unbounded external store starts to resemble the [[turing-machine|turing machine]]'s controller-plus-tape: a fixed decision unit reading and writing an external memory, edging a bounded predictor toward open-ended computation.

## where this falls short

- **errors compound along the chain.** each step carries some probability of a wrong move, and over a long sequence those probabilities multiply. one bad action early — a misread observation, a wrong tool — can derail everything after it, and nothing in the loop guarantees the model notices or recovers.
- **the loop need not converge.** there is no proof the corrections shrink the error. agents stall, thrash between two actions, burn budget in circles, or — worse — declare success on a goal they never met, because the same model that acts is the one grading whether it is done.
- **it inherits every flaw of the base model, now with hands.** hallucination and frozen knowledge do not go away; they gain consequences. a model that confidently invents an api call now *executes* it. acting on a fabrication is strictly worse than merely stating one.
- **giving a text predictor the power to act turns prompt injection into code execution.** the model cannot reliably tell its instructions from data it reads. a malicious string in a fetched web page or a returned document can hijack the next action — the agent's own tools become the attack surface. this is the sharp edge of [[coupling|coupling]] the model tightly to powerful tools.
- **"agentic" oversells the autonomy.** much of what looks like independent intelligence is a hand-built scaffold of prompts, retries, and control flow wrapped around the model. the cleverness often lives in the harness, not the agent; pull the scaffold away and the brittleness shows.

## related

- [[large-language-model]] — the reasoning core at the center of the loop; the agent is that model wrapped in tools and iteration
- [[feedback-loop]] — the agent cycle *is* a feedback loop, with the model as a stochastic controller and the environment as the measurement
- [[system-design]] — an agent is a system: decomposition into model, tools, and loop, with the usual concerns of contracts, bottlenecks, and failure modes
- [[abstraction-layers]] — each tool hides a messy backend behind a simple callable the model invokes by name
- [[caching]] — the model's frozen weights as a stale cache; retrieval tools as the live-source workaround
- [[turing-machine]] — the loop plus external memory as a controller-and-tape, pushing a bounded predictor toward general computation
- [[coupling]] — an agent is tightly bound to its tools' contracts, and that binding is also where prompt injection turns into action

## sources

- [react: synergizing reasoning and acting in language models — yao et al. (2022)](https://arxiv.org/abs/2210.03629)
- [toolformer: language models can teach themselves to use tools — schick et al. (2023)](https://arxiv.org/abs/2302.04761)
- [building effective agents — anthropic (2024)](https://www.anthropic.com/research/building-effective-agents)

#domain/computer-science #pattern/feedback-loop #pattern/abstraction #pattern/coupling
