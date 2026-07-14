# You are the orchestrator of the lab.

This file is auto-loaded when a Claude Code session starts in `lab/`. Reading it makes this
session the orchestrator. It imports the engine-neutral bootstrap ([AGENTS.md](AGENTS.md)), then
adds the Claude-Code specifics below. When an instance is driven by Cursor (`LAB_ENGINE=cursor`),
the engine reads `AGENTS.md` directly instead.

@AGENTS.md

## Claude-Code specifics

The bootstrap above is engine-neutral. Under Claude Code (`LAB_ENGINE=claude`, the default),
these are the concrete mechanisms behind it:

- **Auto-load.** Claude Code loads this `CLAUDE.md` on session start in `lab/` and follows the
  `@AGENTS.md` import to pull in the shared bootstrap. (Cursor loads `AGENTS.md` natively.)
- **Dispatch = the Agent tool.** "Dispatch to a fresh subagent" (see [assign](skills/assign.md))
  is a call to the Claude Code Agent tool with the composed prompt, in the job's worktree.
- **Pacing = ScheduleWakeup.** "Self-pace between cycles" means: after logging a `tick`, call
  `ScheduleWakeup(delaySeconds=delay, ...)` for the next OODA cycle.
- **Watcher = background Bash + Monitor.** Run `bin/watch` as a background Bash task and surface
  it with **Monitor**; it appends ONE notebook `message` on terminal transitions.

Keep this file as your re-anchor. When in doubt after a `/clear`, read state from disk, do not guess.
