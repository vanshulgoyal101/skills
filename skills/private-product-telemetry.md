# Private Product Telemetry

## Trigger

You want detailed first-party usage data (funnels, feature adoption, device mix) from
anonymous visitors without a third-party analytics SDK.

## Invariant

Anonymous clients can only *append* well-formed, budgeted events; only the owner can
read aggregates; nothing identifies a person; old rows expire automatically.

## Failure pattern

- An open insert policy lets anyone write arbitrary JSON or flood the table.
- Free-form event names drift until the dashboard cannot group them.
- Stats RPCs readable by anon leak usage or become a scraping target.
- Test traffic from verification pollutes production metrics forever.

## Recommended method

1. One events table with no client grants; anon may only `EXECUTE` a single intake RPC.
2. Closed schema: allowlisted `game`/`event`, constrained `detail` and bounded integer
   `value`, coarse `device` bucket. Reject everything else silently.
3. Client-generated uuid primary key for idempotent retries; a per-tab session uuid
   (not persistent) for funnels; server timestamp only.
4. Budgets in a side table: global per-day and per-session-hour caps.
5. Owner-only stats RPC that checks `auth.uid()` against the owner before aggregating.
6. Retention: a `pg_cron` job deletes rows older than 90 days.
7. Client: batch, send on `visibilitychange`/`pagehide` with `keepalive`, never block UI.

## Discriminating checks

- As anon: direct `insert`/`select` fail; intake RPC accepts a valid event and drops
  an unknown one; the budget stops intake after the cap.
- As a non-owner authenticated user: stats RPC raises.
- Replay the same uuid twice and assert one row.
- After live verification, delete test rows and re-check counts.

## Common traps

- Forgetting the CSP `connect-src` for the RPC host.
- Logging names, free text or exact user agents "just for debugging".
- Treating an allowlist that excludes a new surface as a bug — or the reverse — without
  checking it was intentional.

## Evidence

Tiny Arcade product analytics: [incident record](../incidents/arcade-mafia-and-analytics.md).
