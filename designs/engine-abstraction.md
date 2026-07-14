# Engine abstraction - run the lab on Claude Code OR Cursor CLI

## Goal

One switch, `LAB_ENGINE` (`claude|cursor`), lets an instance be driven by Claude Code (`claude`) or
Cursor CLI (`cursor-agent`). The engine-agnostic core stays untouched: all existing `bin/*`, `apps/`,
`packages/`, and the docket/notebook/whiteboard formats. Claude Code keeps working at every stage.

## Hard constraint (revision - overrides original open-questions 1 and 2)

The lab runs each engine's NORMAL INTERACTIVE CLI, exactly as Claude Code runs today. NEVER a headless
one-shot (`claude -p`, `cursor-agent -p`). Background (DATA): merged design PR #1 chose the headless
path; impl PR #4 was BLOCKED for it. This revision re-specifies the dispatch and pacing seams around
in-session, interactive primitives. Stage 1 already enters the CLI interactively (`labctl` ->
`_dexec -it ... claude|cursor-agent`, no `-p`) and stands.

## Approach - three seams behind LAB_ENGINE, staged

Push the three Claude-Code couplings (install/enter, subagent dispatch, loop pacing) behind thin
adapters so no role or design doc names a specific harness. Each stage leaves the lab green under Claude Code.

Stage 1 - portability (MERGED, stands, no behavior change):
- `LAB_ENGINE` in `config.env.example` (default `claude`) and `lib/common.sh`; in `labctl` `CONFIG_KEYS`.
- `AGENTS.md` is the shared, engine-neutral bootstrap; `CLAUDE.md` = `@AGENTS.md` + Claude-only notes.
  Cursor reads `AGENTS.md` natively; Claude Code reads `CLAUDE.md` and imports `AGENTS.md`.
- `.cursor/cli.json` mirrors `.claude/settings.json` deny globs (`config.env*`/`*.env`/keys).
- Both CLIs baked into the shared image; `~/.claude` + `~/.cursor` login volumes; `CURSOR_API_KEY` passed
  through like `ANTHROPIC_API_KEY`.
- `labctl up` ENTERS `claude` or `cursor-agent` interactively per `LAB_ENGINE`; `bin/lab` checks the
  selected engine binary and prints `LAB_ENGINE`.

Stage 2 - dispatch seam (REWORK the merged headless `bin/dispatch`):
- Dispatch is an IN-SESSION call to the engine's native subagent primitive from the interactive session,
  NOT a headless shell-out. Claude: the **Agent tool** (today's model). Cursor: the native **Task tool**
  spawning a foreground subagent (`is_background:false`; blocks, returns the subagent's final message).
- `bin/dispatch <jobid> --role <role>` becomes a COMPOSER only: it reads the claimed job's stage +
  authorizations + verbatim body + role brief + COMMON from disk and PRINTS the standard dispatch prompt
  (ROLE BRIEF + COMMON + WORKING DIR + AUTHORIZATIONS + JOB + COMPLETION). It NEVER invokes an engine.
  The orchestrator hands that composed prompt to the in-session subagent tool. Delete the old
  `_run_engine` (`claude -p` / `cursor-agent -p --force`) path.
- One GENERIC Cursor worker def, `.cursor/agents/worker.md` (name/description/model/`readonly:false`); the
  lab's dynamic per-job content rides in the Task prompt (Cursor: "the parent includes what the subagent
  needs in the prompt"). The worker `cd`s to the WORKING DIR by absolute path, as today.
- Rewrite `skills/assign.md`, `designs/delegation.md`, `designs/00-overview.md` back to "hand the composed
  prompt to the in-session subagent tool (Agent tool | Task tool)", engine-neutral, no `-p`.

Stage 3 - loop/pacing seam (REPLACE the BLOCKED headless `bin/loop`):
- The SESSION computes the adaptive delay every cycle (active? `ACTIVE_MIN..MAX` : `IDLE_MIN..MAX`; never
  exactly 300) - engine-neutral, unchanged logic. Only how the NEXT cycle FIRES differs:
  - Claude: in-session **ScheduleWakeup(delaySeconds=delay)** self-fires the next cycle (today's model).
  - Cursor (no self-pacing): the session records `delay` for an EXTERNAL terminal pacer, then ends its
    turn. NEW `bin/pace`: a background daemon (pid in `.lab/`, `bin/serve` style) that hosts the
    interactive `cursor-agent` in a tmux session, sleeps the recorded `delay` (honoring a wake-now
    sentinel), then `tmux send-keys` ONE line ("run the next OODA cycle") into the LIVE session. The
    session runs its cycle in its NORMAL interactive TUI - never `-p`. `--once` sends a single nudge (tests).
- `bin/watch` stays a background daemon writing notebook `message`s; the session reads them at the top of
  the next cycle (Claude also surfaces them via Monitor). The watcher may drop `bin/pace`'s wake-now
  sentinel to shorten the next Cursor delay, mirroring Monitor shortening Claude's.
- Reword `roles/director.md` + `designs/ooda-loop.md` engine-neutrally: "one cadence fire = one cycle; the
  cadence is ScheduleWakeup (Claude, in-session) or the `bin/pace` nudge (Cursor, external terminal)."

## Open questions - decisions

1. Dispatch: native IN-SESSION subagents (Agent tool | Task tool), NOT a headless shell-out and NOT static
   per-job `.cursor/agents/` defs. One generic worker def; the per-job prompt is passed at spawn. Faithful
   to today's Claude model and to the human's interactive-only directive.
2. Pacing: in-session ScheduleWakeup for Claude; an external terminal pacer (`bin/pace`, tmux send-keys)
   that nudges the LIVE interactive Cursor session, NOT a headless loop. The session owns the delay
   computation for both engines; only delivery differs. Cursor has no self-pacer, so the cadence lives one
   layer out at the terminal while the session itself stays fully interactive.
3. Engine scope: one engine per instance via `LAB_ENGINE`, NOT mixed within an instance. (Unchanged.)

## Interfaces / contracts

- `bin/dispatch <jobid> --role <role>`: compose + PRINT the dispatch prompt from disk (no engine run).
- NEW `bin/pace [--once]`: Cursor-only cadence daemon; nudges the live interactive session via tmux.
  REMOVES the blocked `bin/loop`. For Claude, pacing is ScheduleWakeup (no external driver).
- Session Schedule-next: Claude calls `ScheduleWakeup`; Cursor records `delay` for `bin/pace` to honor.
- Dispatch prompt shape UNCHANGED. `LAB_ENGINE`, deny lists, docket/notebook/whiteboard formats,
  `bin/github`, `bin/wt`, `bin/serve`, `apps/`, authorization + fork-only rules all UNCHANGED.

## Files to change

Rework: `bin/dispatch` (compose-only), `skills/assign.md`, `designs/{delegation,ooda-loop,00-overview}.md`,
`roles/director.md`. NEW: `bin/pace`, `.cursor/agents/worker.md`. Stage-3 `labctl`/`bin/pace`: host the
Cursor interactive session in tmux so the pacer can inject (the human attaches to the same session).
REMOVE the planned `bin/loop`. Stage 1 files (`config.env.example`, `lib/common.sh`, `labctl` enter,
`bin/lab`, `Dockerfile`, `.cursor/cli.json`, `AGENTS.md`, `CLAUDE.md`) already landed and stand.

## Edge cases

- Cursor TUI injection: exact submit sequence (`Enter` vs `C-m`, bracketed paste) is pinned and validated
  at build time. Default transport: tmux send-keys; if it proves unreliable, target Cursor's documented
  input path instead.
- Session/pacer liveness: if the tmux session or `bin/pace` dies, `labctl` (or a quiet cycle) restarts it;
  the notebook holds all state, so a restarted session re-anchors and loses nothing.
- Worker exits without a `result`: the orchestrator abandons with a reason on the subagent's return (the
  in-session tool returns the final message; there is no headless exit code to read).
- Nested engine session (a cycle spawns a subagent): expected; the in-session subagent tool blocks until
  the worker returns, matching today's "call, wait for return."
- No stdin for workers (`lib/common.sh`): unchanged; a worker raises a whiteboard question, never blocks.

## Test plan

- `LAB_ENGINE=claude`: full pipeline (research, design PR, referee, merge) via the Agent tool +
  ScheduleWakeup (today's interactive path). No `-p` anywhere.
- `LAB_ENGINE=cursor`: `cursor-agent` interactive session hosted in tmux; one job dispatched via the Task
  tool writes a correct `result`, commits, opens a DRAFT PR on the fork; `bin/pace --once` nudges the live
  session and it runs one OODA cycle.
- `bin/dispatch --print` (both engines) emits the exact prompt WITHOUT spawning an engine; deny-parity test
  asserts a worker cannot read `config.env`; `bin/lab status` shows `LAB_ENGINE`; grep the tree and assert
  no `-p`/headless engine invocation remains.

## Out of scope

- Mixing engines inside one instance; per-engine images.
- Changing docket/notebook/whiteboard formats, `bin/github`, or the fork-only/authorization model.
- The headless-only property "job body never enters the orchestrator context": intentionally NOT pursued.
  In-session dispatch forwards the composed body as an opaque payload (the orchestrator copies, never
  parses it) - the lab's original delegation contract. A pointer-prompt variant (the subagent self-reads
  its body) is a possible future strengthening, not required here.
- Carrying work to the real upstream (a manual human step); deep live-streaming of subagent output.
