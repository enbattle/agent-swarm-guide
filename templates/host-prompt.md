# Host prompt

Run this in a session using a strong model. Replace the parts in brackets.

## 1. Plan

```text
I want to [goal]. [Example file] shows the finished pattern.

Split the remaining work into tasks using the format in templates/task.yaml.
No two tasks may edit the same file. List anything that doesn't fit the
pattern separately, and keep shared files for yourself.

If this work is too connected to split, say so and recommend one agent.

List any decision that is mine to make, such as product behavior, security,
or anything hard to undo.

Show me the plan and stop.
```

## 2. Run

Send this after you have checked the plan.

```text
Use a workflow to run the worker agent on the first [5] tasks, [3] at a time.

For each result:
1. Check that only files under may_edit changed.
2. Run done_when yourself. Don't rely on the worker's report.
3. On failure, retry once with the exact error. If it fails again, give it
   to an Opus agent.
4. If a worker is blocked, don't retry it. Return its question with the
   results.

Merge one branch at a time and run the full test suite after each merge.
If three tasks fail for the same reason, end the run and tell me.

After the run, answer blocked workers from the approved plan. If the plan
doesn't answer the question, ask me. Never change the goal or weaken a check
to get a task through.

At the end, list the retries, the escalations, and anything I should review
by hand. Stop before starting the remaining tasks.
```
