# Agent Swarm Guide

When to use one AI agent, when to use several, and why.

**Start with one strong model.** Most work, including debugging, design, brainstorming, and walking through code, is a connected chain of thinking, and splitting it up makes it worse. Add agents when you can name what they will do for you: finish independent work sooner, keep bulky work out of the main context, do repetitive work on a cheaper model, or check work with fresh eyes.

This guide is mostly about coding, but the same reasoning applies to research and writing.

## The three setups

| | Setup | Use it when | Main risk |
|---|---|---|---|
| **1** | **One strong agent** | Each step depends on the last, or you are still working out what to build | Long sessions get expensive and lose focus |
| **2** | **Strong host + strong subagents** | The work splits into a few separate pieces, and each piece still needs real judgment | You pay top price several times, and have to review several sets of decisions |
| **3** | **Strong host + cheap subagents** | There are many similar pieces, the pattern is already solved, and a script can check each result | Weak specs or weak checks produce the same mistake many times |

A *host* (or orchestrator) is the agent that plans and delegates. *Subagents* (or workers) each do one piece in their own context window and report back.

Setup 2 is the easiest to misuse. "Complex" is a reason to use a strong model. It is not a reason to use several. If the pieces are tightly connected, keep them in one agent.

## How to choose

```mermaid
flowchart TD
    A[New task] --> B{Do you know what<br/>the pieces are?}
    B -- No --> S1[Setup 1:<br/>one strong agent]
    B -- Yes --> C{Can the pieces be done<br/>without learning from each other?}
    C -- No --> S1
    C -- Yes --> D{Can a script check<br/>each result?}
    D -- No --> E{Can you review<br/>every result yourself?}
    E -- No --> S1
    E -- Yes --> S2[Setup 2:<br/>strong host, strong subagents]
    D -- Yes --> F{Is each piece repetitive,<br/>with an example to copy?}
    F -- No --> S2
    F -- Yes --> S3[Setup 3:<br/>strong host, cheap subagents]
```

Ask this about each *group* of tasks, not the whole project. Most real projects begin in setup 1 and move to another setup once the hard decisions are made.

Read-only work is the main exception. Searching a codebase or reviewing a diff from several angles is fairly safe to split early, because nothing can conflict. You still need to check the findings.

## Who decides what

When you do use several agents, keep the roles clear:

- **Workers** do one task. When blocked, they stop and report instead of guessing.
- **The host** handles problems the plan can answer: retries, unclear specs, and conflicts between workers.
- **You** approve the plan, check the first results, make the decisions the plan doesn't cover, and review before anything ships.

See [what happens when a worker struggles](docs/running-multi-agent.md#6-decide-what-happens-when-a-worker-struggles) and [where a person steps in](docs/running-multi-agent.md#7-decide-where-a-person-steps-in).

## Before you add agents, try fresh sessions

An agent re-reads its context on every turn, so one long session gets steadily more expensive. Starting a new session for each unrelated task fixes much of that, with no orchestration at all.

Illustration: 20 separate tasks of 15 turns each. Each task adds 30K tokens, and each fresh session spends 20K tokens getting oriented.

| Approach | Tokens re-read | Input cost |
|---|---:|---:|
| One long Opus session | ~96M | ~$22 |
| A fresh Opus session per task | ~10.5M | ~$7 |
| A fresh Haiku session per task | ~10.5M | ~$0.25 |

Most of the token saving comes from fresh context, which you can get with setup 1. Cheap models then lower the price per token, if they can do the work.

<sub>Uses [Claude API list prices](https://platform.claude.com/docs/en/about-claude/pricing) for Opus 5.5 and Haiku 5.5, December 2026: cache reads at $0.20 and $0.01 per million tokens, 5-minute cache writes at $5 and $0.125. It leaves out output tokens, planning, review, retries, and context compaction, so real savings will be smaller. Subscription limits may not track these prices.</sub>

## What the evidence says

- **Splitting connected work hurts.** A [Google Research study](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) found multi-agent setups scored about 81% higher than one agent on a task that splits cleanly, and 39–70% lower on sequential planning.
- **Two agents can be worse than one.** In [CooperBench](https://arxiv.org/abs/2601.13295), pairs of coding agents building separate but potentially conflicting features succeeded about 30% less often than one agent building both.
- **Task length matters.** In [one study](https://arxiv.org/abs/2610.10263), turning on subagents cut Claude Code's success on short bug fixes from 83% to 59%, but raised it from 7% to 21% on very long tasks. The long-task gain was only four extra tasks solved.
- **More strong agents often buy little.** When [Vals AI](https://www.vals.ai/blogs/multi-agent-vibe-code-bench) built 50 web apps with single agents and with teams, teams cost 1.8–5.1 times as much. Only one of four comparisons showed a statistically significant improvement.
- **Cheap workers can hold up under a strong planner.** [Cursor](https://cursor.com/blog/agent-swarm-model-economics) rebuilt SQLite with different model mixes. A strong planner with cheaper workers cost $1,339, against $10,565 for a strong model in every role, and both eventually passed the full hidden test suite. That compares one swarm with another. It does not show that a swarm beats a single agent.

Models change quickly, and many of these results come from enterprises that sell agents or tokens. Test on your own work before you commit to a setup.

## Read next

1. [Choosing a setup](docs/choosing-a-setup.md): each setup in detail, with example workdays
2. [How enterprises run many agents](docs/how-enterprises-do-it.md): methods from Anthropic, Cursor, OpenAI, Stripe, and Cognition
3. [Running your first multi-agent job](docs/running-multi-agent.md): specs, checks, conflicts, struggling workers, human checkpoints, and cost
4. [Templates](templates/): a worker definition, a task spec, and a host prompt to copy

## License

[MIT](LICENSE)
