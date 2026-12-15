# Incident Collection: Arcade Mafia, Subdomain and Analytics

- **Date**: 2026-12-14 to 2026-12-15
- **Repository**: vanshulgoyal101/arcade
- **Severity**: Medium (game-integrity and first-use latency; no data exposure)
- **Status**: Fixed and verified live

## Scope

Verified failures and decisions while building the remote Mafia party game, moving
it to its own subdomain, adding private product analytics, and making it snappier.

## Late vote recorded as a night action

- Trigger: vote just as the day timer expires; the room advances to night first.
- Root cause: `mafia_act` derived the action kind from the room's *current* phase.
- Fix: the client sends the phase and round it saw; the RPC raises `phase_closed` on
  mismatch. `advance` also checks phase and round. Rows are locked in a fixed order.
- Coverage: PGlite DB test for the late action plus a DOM test; full suite 914 tests.

## Unwinnable Mafia count

- Trigger: 5 players with 2 Mafia could lose on night one.
- Fix: cap at `floor(players/3)` (max 4); auto count 1/2/3 at <7/7+/10+; Mafia see
  their partners. The host selector disables counts above the cap.

## Subdomain that would not rank

- A Cloudflare 301 from mafia.vanshul.com made Google index the target instead.
- Fix: Worker reverse proxy with subdomain canonical, selective 301 of old HTML paths
  (exempt `?room=` invites and proxied requests), Worker-served robots/sitemap/llms/
  IndexNow, sub-app removed from the parent sitemap.

## Slow first tap

- Symptom: a brand-new visitor's first Create/Join waited for the 227KB Supabase SDK,
  lazily imported on the first API call.
- Fix: `warm()` in `requestIdleCallback` (200ms timeout fallback) at boot. Initial
  bundle unchanged (~21KB gzip); e2e with 5 players passed with CLS 0.

## Analytics

- Added `arcade_product_events` behind an anon-only intake RPC with a closed schema,
  budgets and 90-day retention; owner-only stats dashboard. Verified live, then the
  test rows were deleted.

## Residual risk

- Free-tier Supabase pauses after 7 idle days; a weekly game night may hit it.
- Realtime is a hint only; polling guarantees progress but adds latency on bad networks.

## Portable lesson

- [server-authoritative-guest-rooms](../skills/server-authoritative-guest-rooms.md)
- [subdomain-proxy-seo](../skills/subdomain-proxy-seo.md)
- [private-product-telemetry](../skills/private-product-telemetry.md)
- [lazy-bundle-boundaries](../skills/lazy-bundle-boundaries.md) (idle prewarm)
