# Incident: Landing Pricing First-Glance Misread

- **Date**: 2026-12
- **Repository**: AdBrain Canada marketing site (static landing page)
- **Severity**: Medium (conversion risk on the main offer; caught in owner review before launch)
- **Status**: Fixed

## Symptom

The pricing card showed a giant "CA$500" with a small "Free trial" tag and "of AdBrain service, free." in medium type. The owner's first reaction: at first glance it looks as if CA$500 must be paid. The word "free" appeared several times in a row and still did not carry the message.

## Trigger sequence

1. Write the offer as "the trial is worth CA$500 and costs nothing".
2. Make the value the largest element of the card; put "free" in smaller tags.
3. Read the card for one second as a stranger, on a phone.

## Evidence

Owner review of the built page and phone screenshots. The same misread reappeared in the section heading ("Start with CA$500 free."), in step tags ("Free", "Free") and in the first FAQ ("What does the CA$500 free trial include?").

## Root cause

Visual hierarchy, not wording: the biggest element was a value that is not a price, and nothing on the card stated what the visitor pays. Repeating the reassuring adjective added noise instead of meaning, and a foreign-currency amount reads as large or small depending on the reader's own money.

## Fix

- Heading: "See it work before you pay."
- Biggest words: "Free trial worth CA$500."
- A "You pay" box with CA$500 struck through beside a very large "$0".
- Step tags "$0", "$0", "Your choice"; a note that CA$500 is the value of the work, not a charge.
- First FAQ is the fear itself: "Do I have to pay CA$500?" answered "No." first.
- The same change applied to every place the offer lives, including the hero film, which was re-rendered.

## Regression coverage

A words check on the built page searches for old prices and currencies and counts the key word per section ("free" now appears twice in pricing: heading and button). Browser checks at 11 sizes plus a manual one-second read of every price and headline on phone screenshots before delivery. Commands and scripts: [animated landing site kit](../templates/animated-landing-site/references/12-testing.md).

## Residual risk

The one-second read is a human judgment; no script can prove a stranger reads the card correctly. Real visitor behaviour after launch has not been measured yet.

## Portable lesson

The biggest thing in a pricing card is what the visitor pays or words that state the offer; put "worth" or a strike-through next to any number that is not a price. Recorded in [animated-landing-site](../skills/animated-landing-site.md).
