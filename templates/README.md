# Templates

Starting points for [setup 3](../docs/choosing-a-setup.md#setup-3-strong-host-cheap-subagents), a strong host with cheap workers. Read [Running your first multi-agent job](../docs/running-multi-agent.md) first.

| File | What to do with it |
|---|---|
| [worker.md](worker.md) | Copy to `.claude/agents/worker.md` in your project |
| [task.yaml](task.yaml) | The format for each task spec |
| [host-prompt.md](host-prompt.md) | Prompts for planning and running the job |

For setup 2, change `model: haiku` to `model: opus`, raise or remove `maxTurns`, and start with two workers.

The worker and prompts are written for Claude Code. The task format works with any tool.
