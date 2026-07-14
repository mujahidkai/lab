# Engine abstraction - run the lab on Claude Code OR Cursor CLI

## Goal

One switch, `LAB_ENGINE` (`claude|cursor`), lets an instance be driven by Claude Code (`claude`) or
Cursor CLI (`cursor-agent`). The engine-agnostic core stays untouched: all existing `bin/*`, `apps/`,
`packages/`, and the docket/notebook/whiteboard formats. Claude Code keeps working at every stage.

## Approach - three seams behind LAB_ENGINE, staged

Push the three Claude-Code couplings (install/enter, subagent dispatch, loop pacing) behind thin
adapters so no role or design doc names a specific harness. Ship in three stages; each leaves the lab
green under Claude Code.

Stage 1 - portability (no behavior change):
- Add `LAB_ENGINE` to `config.env.example` (default `claude`) and `lib/common.sh`
  (`: "${LAB_ENGINE:=claude}"`); add it to `labctl` `CONFIG_KEYS`.
- Make `AGENTS.md` the shared, engine-neutral orchestrator bootstrap (today's `CLAUDE.md` content);
  reduce `CLAUDE.md` to `@AGENTS.md` + Claude-only notes (auto-load, ScheduleWakeup/Monitor). Cursor
  reads `AGENTS.md` natively; Claude Code reads `CLAUDE.md` and imports `AGENTS.md`.
- Add `.cursor/cli.json` mirroring `.claude/settings.json`: same `config.env*`/`*.env`/key deny globs,
  split into `permissions.deny` Read + Shell arrays.
- Bake BOTH CLIs into the shared image (`Dockerfile`: keep `claude-code`, add
  `curl https://cursor.com/install -fsS | bash`); mount a `~/.cursor` login volume beside `~/.claude`;
  pass `CURSOR_API_KEY` through like `ANTHROPIC_API_KEY`.
- `labctl up` enters `claude` or `cursor-agent` per `LAB_ENGINE`; `bin/lab` dep-check + status test the
  selected engine binary and print `LAB_ENGINE`.

Stage 2 - dispatch seam:
- Add `bin/dispatch <jobid> --role <role>`: resolve the worktree (`$WORKTREES/<jobid>`), read the
  claimed job's stage + authorizations + body from disk, compose the EXACT existing prompt shape
  (ROLE BRIEF + COMMON + WORKING DIR + AUTHORIZATIONS + JOB + COMPLETION), run the selected engine
  headless in the worktree, non-interactively (`claude -p` with a bypass permission mode; `cursor-agent
  -p --force --output-format text`), and return on worker-process exit.
- Orchestrator Act becomes: claim, `wt prepare`, `bin/dispatch`, read result, complete + teardown.
  Dispatch composing the prompt from disk means the orchestrator NEVER reads the job body (strengthens
  delegation-first). Rewrite `skills/assign.md`, `designs/delegation.md`, `designs/00-overview.md` to
  call `bin/dispatch` engine-neutrally instead of naming the Agent tool.

Stage 3 - loop seam:
- Add `bin/loop`, the external cadence driver: ensure `bin/watch` runs as a background daemon (pid in
  `.lab/`, `bin/serve` style), then repeat: drive ONE headless orchestrator cycle (`claude -p` /
  `cursor-agent -p`), compute active/idle from cheap docket + whiteboard disk checks, sleep
  `clamp(ACTIVE_MIN..MAX | IDLE_MIN..MAX)` (never exactly 300), repeat. Each cycle is born fresh and
  re-anchors from the notebook (today's "survive `/clear`" contract). `--once` runs a single cycle.
- Reword `roles/director.md` + `designs/ooda-loop.md` so pacing and watcher surfacing are
  engine-neutral: "a driver fires each cycle; the watcher's notebook messages are observed next cycle."
  ScheduleWakeup + Monitor + interactive session become the named, optional Claude-Code driver.

## Open questions - decisions

1. Dispatch: headless `bin/dispatch` shell-out, NOT native per-engine Task-tool subagents. One
   delegation model; faithful to today's prompt-in-text + worktree design (workers already `cd` via
   absolute paths); hand-runnable and testable; removes the one hard Agent-tool dependency. Cursor's
   static `.cursor/agents/` defs do not fit the lab's dynamic per-job composed prompt.
2. Loop driver: UNIFY on `bin/loop` for both engines; retain ScheduleWakeup + interactive session as an
   OPTIONAL Claude-only driver. Cursor has no self-pacing, so an external driver is mandatory there; one
   loop model beats two; notebook-only-memory already fits a fresh-per-cycle orchestrator.
3. Engine scope: one engine per instance via `LAB_ENGINE`, NOT mixed within an instance. Instances
   already isolate state under `instances/<name>/`; the shared image carries both CLIs, so different
   instances may still pick different engines.

## Interfaces / contracts

- New: `bin/dispatch <jobid> --role <role>` (exit code = worker outcome); `bin/loop [--once]`.
- `LAB_ENGINE=claude|cursor` (config.env, `lib/common.sh` default, `labctl` CONFIG_KEYS).
- Dispatch prompt shape UNCHANGED; deny lists (`.claude/settings.json`, `.cursor/cli.json`) cover the
  same secret paths. Unchanged: docket/notebook/whiteboard formats, `bin/github`, `bin/wt`, `bin/serve`,
  `bin/docket`, `bin/notebook`, `bin/whiteboard`, `apps/`, `packages/`, authorization + fork-only rules.

## Files to change

`config.env.example`, `lib/common.sh`, `labctl`, `bin/lab`, `Dockerfile`, NEW `.cursor/cli.json`,
NEW `AGENTS.md`, `CLAUDE.md`, `skills/assign.md`, `roles/director.md`,
`designs/{delegation,ooda-loop,00-overview}.md`, NEW `bin/dispatch`, NEW `bin/loop`, `README.md`,
`ORIENT.md`. Each stage lands its slice.

## Edge cases

- Engine binary missing: `bin/lab status` flags it; `bin/dispatch`/`bin/loop` die with a clear message.
- Worker exits without a `result`: dispatch returns nonzero; the orchestrator abandons with a reason.
- No stdin ever (`lib/common.sh`): the engine runs non-interactive/auto-approve, so the deny lists are
  the only guardrail under auto-approve. Keep them mirrored and tight.
- Nested engine (a cycle runs `bin/dispatch`, spawning a second engine): expected; blocks until the
  worker exits, matching today's "call, wait for return."

## Test plan

- `LAB_ENGINE=claude`: full pipeline (research, design PR, referee, merge) works via `bin/dispatch` +
  `bin/loop`; the legacy interactive + ScheduleWakeup path still works.
- `LAB_ENGINE=cursor`: `cursor-agent` installed, login/`CURSOR_API_KEY` honored; one headless job writes
  a correct `result`, commits, and opens a DRAFT PR on the fork.
- `bin/dispatch` by hand (both engines) emits the exact prompt and a result; deny-parity test asserts a
  worker cannot read `config.env` under either engine; `bin/lab status` shows `LAB_ENGINE`.

## Out of scope

- Mixing engines inside one instance; per-engine images.
- Changing docket/notebook/whiteboard formats, `bin/github`, or the fork-only/authorization model.
- Carrying work to the real upstream (a manual human step); a deny-list generator (kept hand-mirrored,
  parity asserted by test); deep live-streaming of headless worker output.
