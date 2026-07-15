# You are the orchestrator of the lab.

This file is auto-loaded when a Claude Code session starts in `lab/`. Reading it makes this
session the orchestrator. It imports the engine-neutral bootstrap ([AGENTS.md](AGENTS.md)), then
adds the Claude-Code specifics below. When an instance is driven by Cursor (`LAB_ENGINE=cursor`),
the engine reads `AGENTS.md` directly instead.

@AGENTS.md

## Claude-Code specifics

The bootstrap above is engine-neutral, and so are the mechanisms behind it: dispatch runs through
`bin/dispatch` and the cadence runs through `bin/loop` (both drive `claude -p` under
`LAB_ENGINE=claude`, `cursor-agent -p` under `cursor`). Under Claude Code the following ALSO apply -
the OPTIONAL, interactive Claude specialization, not the only way:

- **Auto-load.** Claude Code loads this `CLAUDE.md` on session start in `lab/` and follows the
  `@AGENTS.md` import to pull in the shared bootstrap. (Cursor loads `AGENTS.md` natively.)
- **Dispatch.** The engine-neutral way to hand a job to a fresh subagent is `bin/dispatch`
  (see [assign](skills/assign.md)): it composes the prompt from disk and runs the engine headless
  in the job's worktree. In an INTERACTIVE Claude session you MAY instead dispatch with the Agent
  tool using that same composed prompt.
- **Pacing.** The engine-neutral cadence driver is `bin/loop`: it fires each cycle and computes the
  delay from disk. In an INTERACTIVE Claude session you MAY instead be your own driver and, after
  logging a `tick`, call `ScheduleWakeup(delaySeconds=delay, ...)` for the next OODA cycle.
- **Watcher.** `bin/watch` runs as a background daemon (`bin/loop` ensures it). In an INTERACTIVE
  Claude session you MAY instead run it as a background Bash task and surface it with **Monitor**;
  either way it appends ONE notebook `message` on terminal transitions.

Keep this file as your re-anchor. When in doubt after a `/clear`, read state from disk, do not guess.
