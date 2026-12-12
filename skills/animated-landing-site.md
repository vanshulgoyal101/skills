# Animated Landing Site

## Trigger

Use this skill when building a premium, animated, single-page marketing or product landing site (hero video or motion film, pinned scroll story, video ad row, pricing, FAQ), when asked for "a site like this reel or reference", or when asked to make an existing page smoother, more mobile friendly or more premium, even if nobody says "landing page".

## Invariant

Every headline and price is read correctly by a stranger in one second; the page never scrolls sideways at any width from 320px up; it works with scripts off and with reduced motion; and it shows no number, claim or quote the owner did not give.

## Failure pattern

- **First-glance misread.** The biggest element in a pricing card is a value ("CA$500") with "free" in small type, so visitors read it as a charge. Repeating "free" in every element does not fix it.
- **Sideways scroll and escaping floats.** Bare `1fr` grid tracks grow to fit one long word at 320px; absolutely placed chips and bubbles computed from one box leave the screen between 900 and 1024px; an absolutely placed bubble without `width:max-content` collapses to one word per line.
- **Broken pinned story.** `overflow:hidden` on an ancestor silently stops `position:sticky`; scroll length from `innerHeight` jitters on phones as the address bar slides.
- **Phone jank.** `backdrop-filter` and `filter:drop-shadow` over moving content, many video loops decoding at once, and hover states that stick after a tap.
- **Stale claims.** A price or offer lives in a dozen places (hero, badges, demo panel, story labels, FAQ, meta tags, the hero film); one edit leaves old words in corners and in the separately rendered film.
- **Rotating labels.** A badge inside a rotating SVG group turns with it ("9+" reads as "+6").

## Recommended method

1. Take palette, type and layout rhythm from the reference; never its words, brand or pictures. Fix one variable set (colours, type scale, radii, shadows, motion) before writing sections.
2. Ship the HTML in its finished state; hide-for-animation rules live under a `.js` class the script adds. Animate only `transform` and `opacity`, from one passive scroll listener batched in `requestAnimationFrame`, with `IntersectionObserver` for visibility.
3. Layout rules: `body{overflow-x:clip}` (not `hidden`), every track `minmax(0,1fr)`, floats guarded with `min()`/`max()` against the container edge, `img{height:auto}`, heights in `100svh` with a `100vh` fallback, pinned scroll length from the stage's own height.
4. Behaviour follows input type, layout follows width: hover effects only inside `@media (hover:hover)`, larger targets under `(pointer:coarse)`, no blur or filter under `(hover:none)`. Autoplay video is `muted playsinline`; at most two loops decode at once and pause off screen.
5. Pricing: the biggest thing is what the visitor pays or words that state the offer ("Free trial worth CA$500"), then a "You pay $0" box with the value struck through. Put "worth" or a strike-through next to any number that is not a price, and add an FAQ entry for the exact misunderstanding.
6. Honesty: no invented counts, results, ratings, prices or named testimonials; demos say they are demos; a styled link is not a form; when the headline promises more than the fine print, keep the truthful FAQ answer and tell the owner.
7. Keep a written list of every place a claim lives and update all of them, including the film, in the same round. Edit source with patch scripts that fail loudly when expected text is missing, and write each file only after all its replacements pass.

The full kit (14 reference files, the working site source, film renderer and the browser check script) is in [templates/animated-landing-site](../templates/animated-landing-site/README.md).

## Discriminating checks

- Browser check at 11 sizes: 320×568, 360×740, 390×844, 430×932, 700×900, 768×1024, 900×700, 1024×768, 1366×600, 1440×900, 1920×1080, at the top and at each section. Most defects show at 320, at 900 to 1024 and at 1366×600.
- Overflow scan that names the culprit: for every visible `body *` outside intentional bleed containers, report any rect with `right > clientWidth + 1.5` or `left < -1.5`; confirm with `scrollWidth > clientWidth`.
- Zero console or page errors on every page object.
- Phone emulation (touch, 390×844): menu opens and closes after a link, bottom action hides during the story and at the footer, story is on the expected step at a given scroll fraction, touch targets are at least 40px.
- Reduced-motion and scripts-off runs: hero film paused on its poster, story falls back to a plain list, content fully visible.
- Words check on the built page: search for old prices, currencies and names after every offer change; count the key word per section; numbers agree everywhere (daily × 7 equals the weekly figure).
- Sync-to-video checks need a local server with HTTP Range support; without it `currentTime` stays 0.
- Look at the screenshots, phone and desktop, every section. Numbers do not see overlap, awkward wraps or cropped faces.

## Common traps

- Calling it done from headless results alone: they prove layout and logic, not smoothness on a real phone or in Safari. Say so and ask the owner to try it on a phone.
- Fixing a misread price by adding more "free" instead of changing what is biggest.
- Using `overflow:hidden` to stop sideways scroll and breaking the sticky story.
- Choosing a video poster frame without a contact sheet (a black tile), or leaving example tiles as plain list items that do nothing on click.
- Assuming a background encode or render finished; verify every output file exists before use.
- Sending only a zip; publish a preview link at once and keep it in step with the zip.
- Putting real brand marks on drawn props, or real client names in public examples.

## Evidence

Distilled from building and iterating a production marketing site with a hero motion film, a rigged SVG character story and a video ad row, checked with a Playwright script at 11 sizes until it reported zero problems. Each trap above cost at least one review round; the pricing misread is recorded in [landing-pricing-first-glance-misread](../incidents/landing-pricing-first-glance-misread.md). Related: [visual-motion-constraints](visual-motion-constraints.md), [rendered-ui-evidence](rendered-ui-evidence.md), [documented-fact-parity](documented-fact-parity.md).
