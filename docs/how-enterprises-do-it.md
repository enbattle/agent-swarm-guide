# How enterprises run many agents

[← Back to the guide](../README.md)

There is no single "big tech method". Enterprises use several different designs, and some of the best-known examples are not swarms at all. These descriptions come from the enterprises' own posts, checked in December 2026. The results are self-reported, and most of these enterprises sell AI products.

| Enterprise | Design | Does a host agent manage the workers? |
|---|---|---|
| Anthropic, Research feature | Lead agent with parallel researchers | Yes |
| Anthropic, code migrations | Rulebook, then parallel workers and reviewers | Partly; scripts run the queue |
| Anthropic, C compiler | Equal agents sharing a repository | No |
| Cursor | Tree of planners with cheaper workers | Yes |
| OpenAI, Symphony | One agent per ticket | No; a scheduler does |
| Stripe, Minions | Many separate one-task agents | No; engineers and code do |
| Cognition, Devin | One writer, plus reviewers and managers | Sometimes |

## Anthropic: lead agent with parallel researchers

[Claude's Research feature](https://www.anthropic.com/engineering/multi-agent-research-system) uses a lead agent that plans, starts subagents to search in parallel, and combines what they find.

- Each subagent gets an objective, an output format, guidance on tools and sources, and clear boundaries. Short, vague instructions led to duplicated work.
- Effort is scaled to the question: one agent for a simple fact, two to four for a comparison, more than ten only for complex research.
- With Opus 4 leading Sonnet 4 subagents, it scored 90.2% higher than a single Opus 4 agent on Anthropic's internal research test.
- Multi-agent runs used about 15 times as many tokens as a chat. The post, from June 2025, also says most coding work has fewer parts that can truly run in parallel.

**Lesson:** broad, read-heavy work is a natural fit.

## Anthropic: large code migrations

[This write-up](https://claude.com/blog/ai-code-migration) covers two migrations, including moving Bun from Zig to Rust. That one produced about a million lines and cost around $165,000 at API prices.

1. Build a trustworthy judge first. Confirm that it passes the original code and fails deliberately broken code.
2. Write a rulebook and a dependency map.
3. Test the rules on a few files, improve the rules, and throw the files away.
4. Fan out, with scripts deciding what is left to do.
5. Have separate agents review the work adversarially.
6. When a mistake repeats, fix the *rule* and regenerate the affected files. Don't patch each file.

It recommends smaller models for high-volume implementation, and the largest models for reviewing and writing rules.

**Lesson:** spend the human time up front, on the rules and the judge.

## Anthropic: equal agents sharing a repository

In [this experiment](https://www.anthropic.com/engineering/building-c-compiler), 16 Opus agents built a C compiler over nearly 2,000 sessions, for just under $20,000. There was no orchestrator. Agents claimed tasks by writing lock files.

It worked well while there were many separate failing tests. Then the agents reached the Linux kernel, which behaved like one giant task. They all hit the same bug and overwrote each other's fixes. The solution was a better test setup that broke the problem into separate pieces.

**Lesson:** you can't use more agents than you have independent pieces. The checker must be nearly perfect, or the agents will solve the wrong problem.

## Cursor: a tree of planners and workers

Cursor has published [several](https://cursor.com/blog/scaling-agents) [rounds](https://cursor.com/blog/self-driving-codebases) of [experiments](https://cursor.com/blog/agent-swarm-model-economics) with hundreds of agents.

- **Equal agents failed.** Sharing one coordination file, 20 agents slowed to the speed of two or three. They also avoided hard tasks.
- **Separate roles worked better.** Planners split the goal and make the design decisions but never write code. Workers do one task each in their own copy of the repository, then send back a handoff note.
- **Strong planners, cheaper workers.** In one run, workers used most of the tokens, yet the planner accounted for about two-thirds of the cost.
- **Conflicts needed a neutral party.** Cursor first let workers resolve merge conflicts. It later reported that they were bad at it, and gave the job to a separate agent.
- **More activity was not more progress.** On one task, an older version made about 70 times as many commits as the new one, and much of that was thrash.

**Lesson:** one owner for every decision, and narrow tasks for everyone else.

## OpenAI: the ticket board as orchestrator

OpenAI found that most engineers could manage [three to five interactive sessions](https://openai.com/index/open-source-codex-orchestration-symphony/) before switching between them became painful. Its answer, Symphony, watches a ticket board and gives each open ticket its own agent and workspace.

- Tickets can depend on each other, and agents only start on tickets that are not blocked.
- Some teams reported a 500% increase in merged pull requests in the first three weeks. That measures output, not quality.
- Engineers still work directly with one agent on ambiguous problems and work that needs strong judgment.

Symphony builds on earlier work making the [repository readable to agents](https://openai.com/index/harness-engineering/): a short `AGENTS.md` that acts as a map, detailed docs in the repository, and architecture rules enforced by linters.

**Lesson:** human attention runs out before agents do.

## Stripe: many separate one-task agents

Stripe's [Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) are unattended agents that each take one task from request to pull request. Stripe reports [more than 1,300 merged per week](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2), all reviewed by people.

- Each run has its own isolated development machine, with no access to production.
- A "blueprint" mixes agent steps, such as implementing the task, with ordinary code steps, such as linting and pushing.
- An agent gets at most two CI rounds. After that, the work goes back to a person.

This is many separate setup 1 jobs, not one large swarm.

**Lesson:** use plain code for every step that doesn't need judgment, and limit retries.

## Cognition: one writer, many thinkers

Cognition, which makes Devin, wrote [Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents) in 2025. Its [2026 follow-up](https://cognition.com/blog/multi-agents-working) is more open, but says swarms of parallel writers still see little real adoption.

- What works best is several agents contributing ideas while **only one writes**.
- A reviewer with a clean context finds an average of two bugs per pull request, even in Devin's own code.
- Having a weaker model decide when to ask a stronger one for help is still unreliable, because it doesn't know when it is out of its depth.

**Lesson:** adding a reviewer is often a better first step than adding a second writer.

## What they have in common

1. **Hard decisions stay in one place.** A person, a planner, or a rulebook settles the design before work fans out.
2. **Tasks are narrow and explicit.** Workers get a goal, boundaries, and a definition of done.
3. **Plain code does the checking.** Tests, types, and linters decide whether work passes. Review agents add to them.
4. **Workers are isolated.** Each has its own copy of the code.
5. **Knowledge lives in files.** Decisions are written where the next agent will find them.
6. **Failures improve the system.** A repeated mistake leads to a better rule, test, or tool.

Where people step in varies more:

- **Stripe** has a person review every pull request, and hands over work that still fails after two CI rounds.
- **OpenAI's harness team** made human review of pull requests optional. People set priorities and acceptance criteria, and agents escalate when judgment is needed. It warns that this depends on heavy investment in that repository.
- **Anthropic's migration guide** puts most of the human time at the start, in the rulebook and the trial run.

Agent count isn't on the list above. It tells you how busy a system was, not whether the work was any good.
