# Subdomain Proxy SEO

## Trigger

A sub-app hosted at a path (for example `site.com/app/`) should rank and be shared on
its own subdomain, but the static host allows only one custom domain per repository.

## Invariant

Exactly one URL owns the content: the subdomain serves the pages itself, declares
itself canonical, and the old path redirects there without breaking live links.

## Failure pattern

- A plain 301 from the subdomain makes search engines index the *target*, so the
  subdomain never ranks.
- Both URLs serve the same page with different canonicals, splitting signals.
- Redirecting every request on the old path loops the proxy or breaks assets and
  invite links that carry state.

## Recommended method

1. Edge Worker on the subdomain fetches the origin path (`/` → `/app/`, other paths
   pass through) and returns the response with security headers.
2. Build the sub-app with canonical, OG and JSON-LD URLs pointing at the subdomain.
3. On the parent host, 301 only the HTML entry paths to the subdomain. Exempt
   requests from the proxy (marker header) and links whose query carries live state.
4. The Worker serves its own `robots.txt`, `sitemap.xml`, `llms.txt` and IndexNow
   key; remove the sub-app from the parent sitemap.
5. Deploy order: push the client, wait for the static host, then deploy the Worker.

## Discriminating checks

- `curl -sI` the subdomain root: 200, correct content type, canonical = subdomain.
- `curl -sI` the old path: 301 to the subdomain; with the exempt query or header: 200.
- Fetch the subdomain sitemap and robots; confirm the parent sitemap omits the sub-app.

## Common traps

- localStorage is per origin; users' saved state on the old origin is not carried over.
- Edge CLIs may need a TTY in automation (`script -q /dev/null <cmd>`).
- Same-zone subrequests may or may not traverse other Worker routes; verify, don't assume.

## Evidence

mafia.vanshul.com: [incident record](../incidents/arcade-mafia-and-analytics.md).
