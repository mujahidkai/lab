# OODA loop - the director's heartbeat

One driver fire = one cycle. The [director](../roles/director.md) runs these five steps, then the
cadence driver paces the next fire. A cycle that dispatches nothing is still a valid cycle, not a
reason to stop.

The **cadence driver** is engine-neutral. `bin/loop` drives each cycle from OUTSIDE the engine: it
runs one headless orchestrator cycle (`claude -p` / `cursor-agent -p`), computes the delay from
cheap disk checks, sleeps, and repeats - so a fresh cycle re-anchors from the notebook every fire.
Under Claude Code you MAY instead run an interactive session that is its own driver and self-paces
with `ScheduleWakeup` - the OPTIONAL Claude-Code specialization. Either way, one fire = one cycle of
the five steps below.

## The five steps

1. **Observe.** Read current state, cheaply.
   - `bin/notebook tail 20`
   - `bin/docket list open claimed blocked`
   - `bin/whiteboard list`
   - `bin/whiteboard drain` (applies inbox replies: unblocks jobs, resolves questions, logs a
     `message`).
2. **Orient.** Compute the `active` flag (below).
3. **Act.** At most ONE substance unit. Claim the highest-priority ready `open` job whose
   preconditions are met (`bin/docket claim <id>`), `bin/wt prepare <id>`, then
   [assign](../skills/assign.md) it via `bin/dispatch`. If nothing is ready, act zero times.
   - On a subagent return: read the short `result` only, then `bin/docket complete <id>` (or
     `abandon`), then `bin/wt teardown <id>`.
4. **Log.** `bin/notebook append --kind tick` summarizing what this cycle observed and did.
5. **Pace.** The cadence driver computes the delay (below) and fires the next cycle. With `bin/loop`
   this is EXTERNAL: the cycle just returns, and the driver sleeps the delay before the next fire.
   In an interactive Claude session you are your own driver: compute the delay and call
   `ScheduleWakeup(delaySeconds=delay, prompt="<<autonomous-loop-dynamic>>", reason="...")`.

## active vs idle

`active` is true if ANY of these hold:

- an in-flight assignment (a claimed job with a subagent out),
- propagating CI on an open PR,
- a human touch in the last cycle,
- a re-review pending (a `fix` job awaiting the referee),
- a non-empty `docket/open/`,
- an unread inbox reply,
- an open whiteboard question.

Otherwise `idle`.

## Pacing

```
delay = active ? clamp(ACTIVE_MIN=60,  ACTIVE_MAX=1800)
              : clamp(IDLE_MIN=1800, IDLE_MAX=3600)
```

- **NEVER use exactly 300 seconds.** (It is the reserved default; picking it means the loop was not
  thought through.) If a computation lands on 300, nudge it (`bin/loop` bumps 300 to 301).
- Config lives in `config.env` (ACTIVE_MIN/MAX, IDLE_MIN/MAX). `bin/loop` reads the same keys.

## Two hard rules

- **Never self-terminate.** A zero-dispatch cycle still fires the next cycle. The loop ends only
  when the driver is stopped (the human stops `bin/loop`, or ends the interactive session).
- **Never sit for a full cycle when work is live.** If `active`, use the short band so in-flight
  work is checked promptly.

## Quiet-cycle consolidation

When a cycle is fully idle (nothing to Observe, nothing to Act on), use it for hygiene, not
noise:

- `bin/wt reconcile` to prune any leaked worktrees.
- Confirm the watcher `bin/watch` is still running; restart if not. (`bin/loop` ensures it as a
  background daemon; an interactive Claude session runs it as a background Bash task surfaced via
  Monitor.)
- One consolidating `tick` is enough. Do not spam the notebook on quiet cycles.

The watcher (`bin/watch`) is a standing daemon, not part of any one cycle. It appends a single
`message` to the notebook on terminal or actionable transitions (inbox reply arrived, CI passed or
failed, new open job). The NEXT cycle's Observe step reads that message and reacts (drains the
inbox, claims the new job), which populates the docket and moves the driver into the short active
band. That is how the watcher shortens the next delay engine-neutrally: through the notebook, not
through the driver directly.
