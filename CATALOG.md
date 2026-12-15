# Skills Catalog

Reusable skills, incident evidence, and release checklists. Register new entries here.

## Skills

| Skill | Use when | Source |
|---|---|---|
| [lazy-bundle-boundaries](skills/lazy-bundle-boundaries.md) | Heavy SDKs and renderers must stay outside initial imports and modulepreloads | Portfolio |
| [dependency-refresh-contracts](skills/dependency-refresh-contracts.md) | Dependency major upgrades change runtimes, lint presets, emulated DOM or bundle output | Portfolio |
| [design-intent-preservation](skills/design-intent-preservation.md) | Refactoring established UI, preserving signature features, or separating content collections | Vanshul Portfolio |
| [rendered-ui-evidence](skills/rendered-ui-evidence.md) | DOM visibility cannot prove viewport fit, media framing, canvas motion, or control usability | Vanshul Portfolio |
| [async-lifecycle-guards](skills/async-lifecycle-guards.md) | Timers, promises, animations, rAF loops, or delayed callbacks can outlive a view/run | Tiny Arcade |
| [runtime-storage-boundaries](skills/runtime-storage-boundaries.md) | JSON/localStorage/cache data enters typed code | Tiny Arcade |
| [cloud-sync-integrity](skills/cloud-sync-integrity.md) | Offline retries, account switching, restore, ranking, or optimistic sync are involved | Tiny Arcade |
| [database-invariants](skills/database-invariants.md) | Triggers, trusted accounting, concurrent limits, or migration compatibility define correctness | Tiny Arcade, AdBrain |
| [generated-source-parity](skills/generated-source-parity.md) | Source, bundles, registries, assets, or cache-busted files can drift | Tiny Arcade |
| [mobile-input-and-motion](skills/mobile-input-and-motion.md) | Pointer/swipe/keyboard input and animated feedback share a surface | Tiny Arcade |
| [accessible-interaction-contracts](skills/accessible-interaction-contracts.md) | Controls, focus rings, icon-only buttons, modals, or dynamic state are changed | Tiny Arcade |
| [verification-gates](skills/verification-gates.md) | Any cross-module or production-facing change needs a release plan | Tiny Arcade |
| [duplicated-registry-parity](skills/duplicated-registry-parity.md) | The same runtime registry exists in multiple files or languages | Tiny Arcade |
| [aggregate-metric-healing](skills/aggregate-metric-healing.md) | Local state has independent metrics but the server stores only an aggregate | Tiny Arcade |
| [cache-version-parity](skills/cache-version-parity.md) | Non-hashed assets, service workers, or query-string cache versions change | Tiny Arcade |
| [semantic-delimiter-safety](skills/semantic-delimiter-safety.md) | Free-text list values can contain the chosen delimiter | AdBrain |
| [provider-cooldown-rotation](skills/provider-cooldown-rotation.md) | Multiple API providers, models, or keys can serve one operation | AdBrain |
| [task-aware-llm-routing](skills/task-aware-llm-routing.md) | Different LLM tasks have different quality, latency, or cost requirements | AdBrain |
| [validated-multimodal-generation](skills/validated-multimodal-generation.md) | Model output controls an expensive image/audio/video artifact and must stay grounded | AdBrain |
| [external-api-error-contracts](skills/external-api-error-contracts.md) | Provider errors, labels, capabilities, or destinations cross into customer workflows | AdBrain |
| [alternate-ipv4-ssrf-defense](skills/alternate-ipv4-ssrf-defense.md) | A URL fetcher blocks private or reserved network ranges | ctx, MCP |
| [shared-security-parity](skills/shared-security-parity.md) | Sibling services implement the same security boundary independently | Reader, MCP, ctx |
| [no-build-ship-test-parity](skills/no-build-ship-test-parity.md) | A static product ships source files directly with no build step | Tools |
| [bounded-untrusted-parsing](skills/bounded-untrusted-parsing.md) | User input is parsed, formatted, matched, or scanned under resource constraints | AdBrain, Tools |
| [service-worker-test-isolation](skills/service-worker-test-isolation.md) | Browser tests share service workers, caches, or persistent contexts | Arcade |
| [shipped-dom-module-testing](skills/shipped-dom-module-testing.md) | UI behavior lives in a directly shipped HTML module and pure tests miss wiring | Tools, Arcade |
| [env-validation-schema](skills/env-validation-schema.md) | Environment variables, provider settings, URLs, limits, or deployment configuration enter runtime code | AdBrain |
| [supabase-rls-complete](skills/supabase-rls-complete.md) | A shared database or storage layer serves multiple users or tenants | AdBrain |
| [pure-logic-dom-split](skills/pure-logic-dom-split.md) | Browser behavior mixes business rules, rendering, input, timers, or persistence | Arcade, Tools |
| [service-worker-deploy-pattern](skills/service-worker-deploy-pattern.md) | A static site or PWA caches shells and assets across deployments | Tools, Arcade |
| [zero-dependency-ci-validators](skills/zero-dependency-ci-validators.md) | Repository integrity checks must run before dependency installation or in CI | vbrain, Skills |
| [codec-invertibility-tests](skills/codec-invertibility-tests.md) | Values are encoded, decoded, escaped, formatted, or serialized | Tools, AdBrain |
| [sitemap-aware-discovery](skills/sitemap-aware-discovery.md) | A crawler or context builder must discover pages beyond linked navigation | ctx |
| [crawlable-metadata-contracts](skills/crawlable-metadata-contracts.md) | Public pages need consistent, valid titles, canonical URLs, JSON-LD, robots, and sitemap entries | Portfolio family, vbrain |
| [dom-identifier-contracts](skills/dom-identifier-contracts.md) | Multiple widgets or form controls can collide through shared IDs or DOM property names | Solaride, portfolio |
| [multi-encoding-literal-rotation](skills/multi-encoding-literal-rotation.md) | A shared literal changes across display, links, attributes, URL encoding, and structured data | Solaride |
| [documented-fact-parity](skills/documented-fact-parity.md) | A README/copy/description/profile quotes a count or list that a code registry already defines | Tools, Arcade |
| [rasterized-social-preview](skills/rasterized-social-preview.md) | A page sets og:image/twitter:image, especially authored as SVG | vbrain |
| [security-response-headers](skills/security-response-headers.md) | Browser-facing HTML needs a tested and live-verified security-header baseline | AdBrain, vbrain |
| [reference-integrity-checks](skills/reference-integrity-checks.md) | Assets and internal links must resolve in the deployed output | AdBrain, vbrain |
| [hydration-determinism](skills/hydration-determinism.md) | SSR/SSG output depends on time, timezone, locale, randomness, or browser state | AdBrain |
| [budget-aware-provider-routing](skills/budget-aware-provider-routing.md) | Paid AI tasks need explicit cost tiers, quotas, and fail-closed budget routing | AdBrain |
| [idempotent-tenant-isolated-seeding](skills/idempotent-tenant-isolated-seeding.md) | Demo data is seeded into an auth- and RLS-protected multi-tenant database | AdBrain |
| [coverage-first-passage-ranking](skills/coverage-first-passage-ranking.md) | Multi-term passage search must reward distinct query-term coverage | ctx, MCP |
| [evidence-first-development-plans](skills/evidence-first-development-plans.md) | A change spans multiple modules or the owning behavior is not yet clear | Cross-repo workflow |
| [multi-worker-delivery](skills/multi-worker-delivery.md) | Independent agents share ownership, review evidence, commits or a release queue | Multi-worker web-app delivery |
| [agent-team-orchestration](skills/agent-team-orchestration.md) | Setting up or recovering a standing team of AI agent roles that coordinate through GitHub and ship to production | AdBrain |
| [payment-state-reconciliation](skills/payment-state-reconciliation.md) | Checkout consent, current funding, delayed attempts, callbacks, refunds and recovery interact | Verified local payment regressions |
| [runtime-resource-lifecycle](skills/runtime-resource-lifecycle.md) | Servers, browser sessions, timers, workers, tests, or subscriptions can outlive their owner | AdBrain, Arcade, VS Code |
| [regenerable-cache-disk-recovery](skills/regenerable-cache-disk-recovery.md) | Local disk pressure needs cleanup without risking personal data, source, secrets, databases, or active dev runtimes | macOS local machine |
| [execution-boundary-diagnostics](skills/execution-boundary-diagnostics.md) | Agent, sandbox, or CI commands fail at PATH, cache permissions, local ports, network, or credential helpers | Sanitized local tooling records |
| [environment-configuration-parity](skills/environment-configuration-parity.md) | Behavior depends on env vars, deployment settings, provider models, flags, or cron | AdBrain, Vercel |
| [native-runtime-deployment-parity](skills/native-runtime-deployment-parity.md) | Native modules or platform-specific optional dependencies run in serverless production | AdBrain, Vercel |
| [security-boundary-contracts](skills/security-boundary-contracts.md) | Auth, tenant scope, connection-time DNS, bounded downloads, or analytics cross a trust boundary | ctx, MCP, vbrain, AdBrain, Portfolio |
| [product-capability-distillation](skills/product-capability-distillation.md) | Reusable product capabilities need to be recorded without copying implementation or private data | Skills repository |
| [header-offset-scroll-guards](skills/header-offset-scroll-guards.md) | Fixed headers or hash navigation hide content beneath the navigation | Vanshul Portfolio |
| [visual-motion-constraints](skills/visual-motion-constraints.md) | Decorative motion or cursor effects overpower the interface or ignore reduced-motion preferences | Vanshul Portfolio |
| [build-artifact-parity](skills/build-artifact-parity.md) | Generated public artifacts like sitemaps, feeds, or OG files drift from the source of truth | Vanshul Portfolio |
| [product-registry-maintenance](skills/product-registry-maintenance.md) | A public product family has a portfolio, links hub, sitemap, and live domains to keep aligned | Portfolio family |
| [link-hub-registry-design](skills/link-hub-registry-design.md) | A links hub or directory must stay scannable and match the live project list | Vanshul Links |
| [public-indexing-hygiene](skills/public-indexing-hygiene.md) | Public routes, canonicals, sitemaps, robots rules, or private surfaces affect discoverability | Portfolio family, vbrain |
| [search-console-release-gates](skills/search-console-release-gates.md) | A public release changes crawlability or canonical URL ownership | Portfolio family |
| [post-deploy-production-guard](skills/post-deploy-production-guard.md) | Merges auto-deploy to production and CI must smoke, roll back, run a daily smoke or alert on drift | AdBrain, Vercel |
| [ci-merge-throughput](skills/ci-merge-throughput.md) | A required check blocks every PR, merges are frequent, or a suite must become a required check | AdBrain |
| [animated-landing-site](skills/animated-landing-site.md) | Building or polishing an animated single-page marketing site: hero film, pinned scroll story, video row, pricing, phone layout | AdBrain Canada site |
| [server-authoritative-guest-rooms](skills/server-authoritative-guest-rooms.md) | No-signup multiplayer rooms need hidden state, per-seat views and realtime sync | Tiny Arcade |
| [private-product-telemetry](skills/private-product-telemetry.md) | First-party anonymous usage analytics must be append-only, budgeted, owner-read and expiring | Tiny Arcade |
| [subdomain-proxy-seo](skills/subdomain-proxy-seo.md) | A path-hosted sub-app should rank and be shared on its own subdomain | Tiny Arcade |

## Checklists

- [new-feature](checklists/new-feature.md)
- [bug-fix](checklists/bug-fix.md)
- [release](checklists/release.md)
- [data-sync](checklists/data-sync.md)
- [repository-intake](checklists/repository-intake.md)
- [product-readiness](checklists/product-readiness.md)

## Templates

- [skill](templates/skill.md)
- [incident](templates/incident.md)
- [development-plan](templates/development-plan.md)
- [agent-team kit](templates/agent-team/README.md): rules, dispatch, board, restart prompts, waiter, merge gate, deploy train, labels, automations, metrics
- [animated-landing-site kit](templates/animated-landing-site/README.md): 14 reference files, working site source, hero film renderer, 11-size browser check

## Incidents

- [adbrain-brand-identity-parity](incidents/adbrain-brand-identity-parity.md)
- [portfolio-shelf-and-release](incidents/portfolio-shelf-and-release.md)
- [portfolio-redesign-and-dependency-refresh](incidents/portfolio-redesign-and-dependency-refresh.md)
- [arcade-sync-and-integrity](incidents/arcade-sync-and-integrity.md)
- [arcade-ui-and-lifecycle](incidents/arcade-ui-and-lifecycle.md)
- [arcade-generated-and-production](incidents/arcade-generated-and-production.md)
- [vbrain-capture-marked-filed](incidents/vbrain-capture-marked-filed.md)
- [vbrain-jsonld-injection](incidents/vbrain-jsonld-injection.md)
- [ui-edit-generated-index-drift](incidents/ui-edit-generated-index-drift.md)
- [adbrain-list-delimiter-corruption](incidents/adbrain-list-delimiter-corruption.md)
- [ssrf-alternate-ipv4-bypass](incidents/ssrf-alternate-ipv4-bypass.md)
- [documented-count-drift](incidents/documented-count-drift.md)
- [vbrain-svg-social-card](incidents/vbrain-svg-social-card.md)
- [adbrain-open-internal-endpoint](incidents/adbrain-open-internal-endpoint.md)
- [adbrain-managed-db-autopause](incidents/adbrain-managed-db-autopause.md)
- [public-indexing-hygiene](incidents/public-indexing-hygiene.md)
- [adbrain-provider-and-cron-configuration](incidents/adbrain-provider-and-cron-configuration.md)
- [adbrain-creative-generation-harness](incidents/adbrain-creative-generation-harness.md)
- [adbrain-production-native-runtime](incidents/adbrain-production-native-runtime.md)
- [orphaned-development-server-memory](incidents/orphaned-development-server-memory.md)
- [solaride-static-site-hardening](incidents/solaride-static-site-hardening.md)
- [vanshul-portfolio-navigation-and-motion](incidents/vanshul-portfolio-navigation-and-motion.md)
- [adbrain-startup-configuration](incidents/adbrain-startup-configuration.md)
- [rls-policy-coverage](incidents/rls-policy-coverage.md)
- [codec-data-corruption](incidents/codec-data-corruption.md)
- [reader-alternate-ipv4-ssrf](incidents/reader-alternate-ipv4-ssrf.md)
- [macos-beta-disk-recovery](incidents/macos-beta-disk-recovery.md)
- [adbrain-two-week-ci-stall](incidents/adbrain-two-week-ci-stall.md)
- [adbrain-create-reliability-2026-10](incidents/adbrain-create-reliability-2026-10.md)
- [adbrain-guard-superseded-false-alarms](incidents/adbrain-guard-superseded-false-alarms.md)
- [adbrain-core-gate-merge-near-miss](incidents/adbrain-core-gate-merge-near-miss.md)
- [adbrain-nested-session-handover](incidents/adbrain-nested-session-handover.md)
- [adbrain-roster-gate-toctou](incidents/adbrain-roster-gate-toctou.md)
- [landing-pricing-first-glance-misread](incidents/landing-pricing-first-glance-misread.md)
- [arcade-mafia-and-analytics](incidents/arcade-mafia-and-analytics.md)

## Products

- [PRODUCT_CATALOG](PRODUCT_CATALOG.md)

## Sources

- [SOURCES.md](SOURCES.md): repository intake map and planned learning areas.
