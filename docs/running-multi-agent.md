# Running your first multi-agent job

[← Back to the guide](../README.md)

This applies to setups 2 and 3. Commands and settings are for Claude Code, checked in December 2026. The method works with any tool.

## 1. Solve it once

Do one to three examples with a single strong agent. This shows you the pattern, the awkward cases, and whether your checks catch mistakes. If the second example changes how you would do the first, you aren't ready to split the work.

## 2. Build the checks

Decide what proves a task is done, such as tests, type checks, or linting. Then **break the code on purpose and make sure the checks fail**. Agents aim for whatever you measure, so a weak check gives you work that passes and is still wrong.

Keep a few checks the workers never see, so you can tell whether they solved the problem or just satisfied the tests.

## 3. Write narrow task specs

Workers usually start with a blank context. They know the task message, any project instructions your tool loads, and whatever they read. [The task template](../templates/task.yaml) covers the essentials:

- the goal
- the files it may edit
- the files to read first
- the command that proves it is done
- what it must not do

Point workers to an example in the repository instead of describing the style in words.

## 4. Prevent conflicts

1. **Give each file one owner.** Two parallel tasks should never edit the same file.
2. **Settle shared interfaces first.** Commit types, schemas, and API contracts before work fans out.
3. **Isolate each worker** in its own [git worktree](https://code.claude.com/docs/en/worktrees), which is a separate working copy.
4. **Keep shared hotspots for the host**, such as lockfiles, route lists, and database migrations.
5. **Merge one branch at a time**, and run the full tests after each merge.

Worktrees stop agents overwriting each other, but they don't stop bad combinations. If one agent renames a function while another adds a call to the old name, git can merge both cleanly and the code is still broken. Steps 2 and 5 cover that.

Don't rely on the prompt to enforce file ownership. Check what actually changed:

```bash
git diff --name-only main...worker-branch
```

> **Claude Code:** by default, worktrees branch from your *remote's* default branch, so workers won't see work you haven't pushed there. Push the shared interfaces first, or set `worktree.baseRef` to `"head"` to branch from your current commit.

## 5. Start small

Run 5–8 tasks with two to four workers. Look at the results before you scale up. If four workers don't beat one agent on time or cost, forty won't either.

If later tasks depend on earlier lessons, work in stages. After each stage, have the host update a short `decisions.md` with what changed, what failed, and which rules now apply. Then plan the next stage.

## 6. Decide what happens when a worker struggles

The host acts as a manager more than a mediator. It owns the plan, so it answers questions, settles disagreements, and decides what happens to a failed task. Workers shouldn't negotiate design decisions with each other.

The host usually can't see a worker struggling. It finds out when the worker reports back, so tell workers to **stop and report when blocked**, and cap how long they can run.

| What went wrong | What the host does |
|---|---|
| The result fails a check | Sends back the exact error and allows **one** retry |
| It fails again | Gives the task to a stronger model, splits it up, or does it itself |
| The spec is unclear | Answers from the plan, or asks you if the plan doesn't say |
| The worker needs a file it doesn't own | Changes the task boundaries, or makes the edit itself |
| Two workers' results conflict | Decides which design stands, records it, and has the other redone |
| Several tasks fail the same way | Stops the run, fixes the spec or rule, and reruns those tasks |

Don't restart everything when one task fails. The host can also be wrong, especially if the mistake is in its own plan. If its fix doesn't work, the problem should go to a person, not around the loop again.

> **Claude Code:** subagents can't ask you questions directly, so questions have to go through the host. The host can [resume a subagent](https://code.claude.com/docs/en/sub-agents#resume-subagents) with an answer, and the worker keeps its context. In a [workflow](https://code.claude.com/docs/en/workflows), a script is in charge during the run, so the host can't step in. Build the retry rules into the script, and have it return blocked tasks for the host to handle afterward.

## 7. Decide where a person steps in

Human-in-the-loop doesn't mean approving every step. If you are asked about everything, you will start approving without reading. Put yourself where a mistake would be expensive or hard to undo.

| Checkpoint | What you decide |
|---|---|
| **Before work fans out** | Are the goal, design, and task boundaries right? |
| **After the first small batch** | Are the results good enough to run the rest? |
| **When the host escalates** | What should happen when the plan has no answer? |
| **Before merging or releasing** | Is this safe, and is it what you wanted? |

The first checkpoint usually matters most, because a mistake in the plan is copied into every task.

Some decisions should always come to a person:

- changing the goal, the scope, or how the product behaves
- anything involving security, payments, or private data
- actions that are hard to undo, such as deleting data or deploying to production
- weakening a test or check so that work can pass
- spending more than the agreed budget

Don't rely on the prompt alone for these. Use permissions, protected branches, and environments without production access.

Your role also changes with the setup:

| Setup | Where you are |
|---|---|
| 1. One strong agent | In the conversation, steering as you go |
| 2. Strong subagents | Approving the design, then reviewing each result closely |
| 3. Cheap subagents | Approving the pattern and the checks, then reviewing failures and a sample |

> **Claude Code:** you can't give a workflow new instructions while it runs. If you want to approve something between stages, run each stage as its own workflow.

## 8. Review the result

Tests miss poor design, duplicated code, and security problems. Have a strong agent with a clean context review the combined diff, then review it yourself. Plan for your own review time, because it is usually the real limit.

## Controlling cost

- **Set the worker model explicitly.** In Claude Code, a custom subagent uses the [same model as the conversation that started it](https://code.claude.com/docs/en/sub-agents) unless you say otherwise. An Opus session can easily start a group of Opus workers.
- **Keep cheap workers' prompts short.** Haiku 5.5 [costs five times as much](https://platform.claude.com/docs/en/about-claude/pricing) on any request with a prompt over 100,000 tokens.
- **Name the files to read**, so workers don't explore the whole repository.
- **Ask for short reports.** Everything a subagent returns goes into the host's context, which is re-read on every turn.
- **Don't delegate tiny tasks.** If a task takes 30K tokens to understand and 2K to do, the host should do it.

### Trim what agents read

Tool output, such as logs, test results, and API responses, can fill a context window faster than instructions do. The agent then re-reads it on every turn, and each extra agent adds its own copy.

- **Filter before the agent sees it.** Show a short summary and the errors, and save the full log to a file.
- **Keep the original within reach.** Give the path to the full output, so the agent can look up a detail that the summary left out.
- **Never shorten the instructions that matter.** Pass the task, hard limits, and definition of done word for word. Summarize background and tool output instead.
- **Keep the start of the prompt the same.** Providers charge less for a repeated beginning, known as a cached prefix. Put stable instructions first, and put dates, IDs, and task details last.
- **Avoid switching models mid-session.** In Claude Code, [each model has its own cache](https://code.claude.com/docs/en/prompt-caching), so a switch means re-reading the whole conversation at the uncached price.

[Headroom](https://github.com/headroomlabs-ai/headroom) is an open-source tool that automates some of this. It compresses tool output before it reaches the model and keeps the originals on your machine for the agent to retrieve. It was created by a Netflix engineer, but [isn't an official Netflix project](https://www.theregister.com/ai-ml/2026/05/31/netflix-wiz-creates-app-to-slash-ai-bills-then-open-sources-it/5248702).

Its own benchmark shows 21–57% fewer input tokens across four agent scenarios. Repetitive JSON and logs shrink the most, while [source code mostly passes through unchanged](https://github.com/headroomlabs-ai/headroom/blob/main/docs/content/docs/limitations.mdx). Try the free habits above first. If you add a compression tool, compare cost per accepted task with and without it, because a lost detail can cost more than the tokens saved.

Compression makes each agent cheaper. It doesn't make connected work any easier to split.

### Which Claude Code feature to use

| Feature | What it does | Good for |
|---|---|---|
| [Subagents](https://code.claude.com/docs/en/sub-agents) | The host starts workers and reads their results | A few delegated tasks |
| [Forks](https://code.claude.com/docs/en/sub-agents#fork-the-current-conversation) | A subagent that starts with the whole conversation, on the same model | A side task that needs everything you have discussed |
| [Workflows](https://code.claude.com/docs/en/workflows) | A script runs the queue and keeps results out of the host's context | Dozens or hundreds of similar tasks |
| [Agent teams](https://code.claude.com/docs/en/agent-teams) | Separate sessions that message each other (experimental) | Comparing theories, or reviewing from several angles |

Forks aren't always wasteful. They reuse the parent's prompt cache, so they cost less than a fresh subagent *when the task needs the same context*. They are a poor choice for small independent tasks.

## Measure whether it was worth it

Run a few comparable tasks with one strong agent, then compare:

| Measure | Why |
|---|---|
| Cost per **accepted** task | Includes planning, retries, and rescues |
| Total time, including your review | Agents finishing sooner doesn't mean you do |
| Tasks that needed a retry or rescue | Shows whether the specs and worker model are good enough |
| Problems found after merging | Shows what the checks missed |

Don't count agents, commits, or lines of code. They measure activity.

## Checklist

- [ ] I can say what extra agents give me here
- [ ] I have solved at least one example
- [ ] The checks fail when the code is wrong
- [ ] No two parallel tasks edit the same file
- [ ] Shared interfaces are committed where workers can see them
- [ ] The worker model is set explicitly
- [ ] Retries are limited, and blocked workers know to stop and report
- [ ] I know which decisions must come to me
- [ ] I have time to review what comes back
