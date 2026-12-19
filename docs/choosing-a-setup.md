# Choosing a setup

[← Back to the guide](../README.md)

Extra agents do not make a model smarter. They give you four things:

- **Speed**, when pieces can run at the same time
- **Clean context**, because each agent holds only its own piece
- **Lower cost**, when a cheaper model can handle a piece
- **A second opinion**, from an agent that did not write the code

If you don't need one of these, you don't need more agents.

## Setup 1: one strong agent

**This is the default.** You work with one capable model, usually in conversation.

Use it for:

- debugging a problem you don't understand yet
- designing a feature, schema, or API
- brainstorming and comparing options
- learning an unfamiliar codebase
- any change where one decision shapes the next
- small tasks, where explaining the work takes longer than doing it

**Why it works:** everything the agent learned, including the dead ends, is still there for the next step. A handoff to another agent would lose most of that.

**Where it struggles:** long sessions. Start a fresh session when you change topic. For a long project, have the agent write its decisions to a file that the next session can read.

### Example day: customers are charged twice

You suspect a race between a webhook and a retry job. You add logging and find you were wrong, which points you somewhere else. The final fix is ten lines. Each step depended on the one before it, so there was nothing to hand out.

### Example day: adding team accounts

The database schema shapes permissions, which shape the API, which shapes the UI. By noon you realize roles belong on memberships, not users. One agent adjusts and carries on. Six parallel agents would have built on the wrong schema.

## Setup 2: strong host, strong subagents

The host and its subagents use the same top model. Use it for a **small number of pieces that are separate from each other but hard on their own**.

Use it for:

- building two or three components against an interface you have already agreed
- testing competing explanations for a bug, one agent per theory
- reviewing a risky change with an agent that has not seen the author's reasoning
- researching a broad question from several directions

**Why it works:** each agent gets a clean context and enough ability to make good decisions inside its piece.

**Where it struggles:**

- *Cost.* Every agent loads its own context at the top price.
- *Hidden disagreements.* Two agents can make reasonable choices that do not fit together.
- *Your attention.* Three agents making design decisions give you three sets of decisions to review, and tests won't catch a poor design.

Start with two agents. Add a third only if you are still reviewing everything properly.

### Split by shared context, not by job title

A planner, a coder, a tester, and a reviewer sounds like a sensible team. Anthropic [advises against splitting this way](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them), because each handoff loses context. In one of its experiments, role-based agents spent more tokens coordinating than working.

Give one agent a feature *and* its tests. If two tasks need the same files and decisions, give both to one agent. Independent review is the exception: a reviewer benefits from not sharing the author's context.

### Example day: subscription billing

| Stage | Work | Who |
|---|---|---|
| 1 | Data model, billing states, payment provider interface | One strong agent, with you |
| 2a | Webhooks, retries, and cancellations | One strong agent, because they share state logic |
| 2b | Billing settings UI, built against the stage 1 interface | A second strong agent, in parallel |
| 3 | Update the plan with what stage 2 revealed | Host, with you |
| 4 | Email templates, admin pages, extra tests | Several cheap agents, if they are now repetitive |

That is two agents at once for the hard part, not thirty. Webhooks and cancellations look like separate tasks, but splitting them is how you end up charging a customer who cancelled.

## Setup 3: strong host, cheap subagents

The strong model solves the problem once, and cheaper models repeat the solution. Use it for work that is **wide, not deep**.

Use it for:

- migrating many files or endpoints to a new pattern
- adding tests across many modules
- repetitive refactors that are too irregular for a find-and-replace script
- scanning a large codebase for one kind of issue

**Why it works:** a cheap model does not need to be brilliant if the hard decisions are already made, the task is small, and a script catches mistakes.

**Where it struggles:** subtle bugs, security work, new architecture, and anything where you can't write down what "done" means. A cheap model that needs three retries and a rescue isn't cheap.

It pays off only when **writing the spec and checking the result costs less than doing the work**. If your spec is nearly as long as the code, let the strong model write the code. If an ordinary script can make the change reliably, use that and skip the agents.

### Example day: 80 endpoints to a new validation library

- **Morning:** the strong model converts three endpoints with you, writes down the pattern, and confirms that the tests catch mistakes.
- **Midday:** cheap workers convert the other 77, one file each, and every result is tested.
- **Afternoon:** the strong model handles the odd cases that failed. You review a sample and anything unusual.

### Example day: tests for 40 untested modules

The strong model writes two example test files and the rules. Each worker takes one module. A script then breaks the code on purpose to confirm the new tests fail, because it is easy to write a test that passes without proving anything.

### Middle-tier models count too

"Cheap" doesn't have to mean the smallest model. If the smallest one fails too often, try a mid-tier model before giving up on the setup. Judge by cost per accepted task, not price per token.

## Signs you picked the wrong setup

| What you see | What to do |
|---|---|
| Workers keep asking about, or guessing at, each other's work | Merge those tasks into one agent |
| You can't draw the dependencies between tasks | Go back to one agent and explore first |
| Results pile up faster than you can review them | Run fewer agents |
| More than about a third of cheap-worker tasks need rescuing (a rule of thumb, not a published figure) | Improve the spec, or use a stronger worker |
| You are inventing parallel work because you built a swarm | Close the swarm |
| One session has drifted or keeps repeating itself | Save the decisions to a file and start a fresh session |
