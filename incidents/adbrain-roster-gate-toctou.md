# Incident: two creators replaced the same role chat at once

- **Date**: 2026-12-06
- **Repository**: adbrain (private supervisor tooling, `~/.adbrain-supervisor/recovery/`)
- **Severity**: Medium — duplicate chats, wasted work, confusing hand-offs; no data loss
- **Status**: Fixed and deployed

## Symptom

Two different automations each created a replacement chat for the same team role (Dev 3 and
DevOps) and both believed they were the sole creator. Old and new chats for the same role ran
side by side for up to 30 minutes before the duplicate was noticed and stood down.

## Trigger sequence

The Mac slept 04:00-09:37 IST. On wake, the 20-minute "chat pulse" automation caught up and had
the CEO replace two roles it classified as dead. Thirteen minutes later, the scheduled daily team
refresh — also catching up from the missed window — ran and renewed every role again, including
the two the pulse had just replaced.

## Root cause

Chat-lifecycle mutual exclusion was a shared `mkdir`/`rename`-based lock directory
(`copilot-team-recovery.lock`). `mkdir`/`rename` onto an *already-existing but empty* directory
can succeed on some code paths, so a design that only checks "did the operation fail" rather than
positively confirming the target didn't already exist can let two processes both believe they
took the lock, especially around a sleep/wake or crash-recovery edge where a recovery path and a
regularly scheduled path overlap in the same few minutes. The lock also had no notion of which
specific role it protected, so two automations creating chats for *different* roles at the same
moment could each spuriously believe they conflicted, while a true same-role race wasn't
reliably excluded.

Three automation prompts (daily refresh, hourly check, chat pulse) also each carried their own
slightly different description of the chat-lifecycle rules, which had drifted apart over months
of independent edits — this is the deeper reason the sleep/wake edge case wasn't already
anticipated by all three.

## Fix

- Replaced the rename-based lock with a generation-file arbitration mutex
  (`roster-gate.mjs`): a new generation is created only by atomic hardlink, and only once the
  previous generation is positively proven finished (a done-marker, or the holder's pid
  confirmed dead by comparing its recorded start time — pids get reused, so liveness alone is not
  identity, and age alone is not proof either since a holder can be legitimately asleep).
- Every state-changing operation (acquire/renew/release/register/reserve/may-delete/plan) now
  runs inside that one mutex function, so the verify-then-act sequence is atomic instead of each
  command doing its own check-then-write.
- Each acquisition gets a one-time token that every subsequent call for that lease must pass, so
  a caller whose lease already expired cannot still act on stale authority.
- Added a permanent spawn-id-to-session binding so a replayed creation request is refused even
  after the roster has moved on.
- Consolidated the three drifted prompt copies of the chat-lifecycle rules into one canonical
  rule file; every automation prompt now defers to it instead of repeating its own copy.

## Verification

33 unit/integration tests, including 16-way concurrent creation races run 25+ times to catch
intermittent timing windows (a single clean sequential pass does not prove a TOCTOU window is
closed). An independent review agent with no stake in the rewrite attacked it across 3 rounds:
round 1 found 2 defects (two winners from the same lock, a mutation that didn't require the
lock), round 2 found 5 more purely from re-reading the fixed code (an age-based steal of a
live-but-paused holder, a non-atomic release, a non-atomic read-then-compute, a same-name
double-pass, a non-atomic multi-file write), round 3 found none.

## Lesson

See [multi-worker-delivery](../skills/multi-worker-delivery.md) item 99: route every mutation of
a shared resource through one arbitration primitive, prove a holder is actually gone (not just
old) before taking over, and budget more than one round of adversarial review for
concurrency-critical fixes.
