# Server-Authoritative Guest Rooms

## Trigger

A multiplayer game or shared session needs hidden information (roles, hands, votes)
but players join by code or link without creating an account.

## Invariant

Only the server decides and stores secret state. A client receives a view filtered
for its own seat, and every action is validated against the phase that seat saw.

## Failure pattern

- The client assigns roles or tallies votes, so anyone with dev tools can cheat.
- Realtime messages carry full state, leaking hidden roles to every subscriber.
- A late click is interpreted against the *current* phase: a day vote sent after the
  phase closed was recorded as a night kill.
- A disconnected realtime socket freezes the game because no fallback exists.

## Recommended method

1. Keep rooms, seats and actions in tables with **no** client grants. Expose
   `SECURITY DEFINER` RPCs (`create`, `join`, `state`, `act`, `host`, `leave`) with a
   pinned `search_path`.
2. Issue each seat a random uuid token on join; store it locally and pass it to every
   RPC. The RPC derives the seat from the token, never from a client-supplied id.
3. `state` returns a per-viewer projection plus a monotonically increasing `version`
   and server `now` (compute a clock offset for countdowns).
4. `act` takes the action kind, phase and round the client saw; raise a typed
   `phase_closed` error on mismatch. Lock rows in a consistent order.
5. Use broadcast only as a "changed" ping; clients refetch `state` and ignore views
   with a lower `version`. Poll as a fallback (fast when realtime is down, slow when
   the tab is hidden).
6. Add abuse limits: per-caller create throttles, name sanitising (strip
   invisible/bidi characters), player caps, host kick/ban, and timed purge of idle rooms.

## Discriminating checks

- Run the SQL in an embedded Postgres (PGlite) as the anon role and assert direct
  table reads/writes fail.
- Simulate two seats and prove neither view contains the other's secret fields.
- Submit a stale-phase action and assert `phase_closed`, with no side effect.
- Drive a full game end-to-end in a real browser with N contexts and realtime blocked.

## Common traps

- Raising an exception after inserting a throttle row rolls the insert back; return a
  jsonb error when the write must persist.
- Role balance needs a cap derived from player count (e.g. `floor(players/3)`), or the
  game can be unwinnable on the first night.
- Tokens live per origin; moving the app to another domain drops every seat.
- PL/pgSQL `IF` stops at the first `then`, including one inside `CASE`; parenthesise it.

## Evidence

Tiny Arcade Mafia: [incident record](../incidents/arcade-mafia-and-analytics.md).
