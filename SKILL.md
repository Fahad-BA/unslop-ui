---
name: unslop-ui
description: A UI quality standard for agents that build interfaces. Fifty rules that keep AI-built UI from looking AI-generated — no colored left borders, no nested modals, no filler text, badges only for exceptions, no layout shift, full-row click targets, one skeleton. Apply when designing, building, or editing any user interface, and run the deletion pass before shipping.
---

# Unslop UI

Fifty rules from "How to unslop your UI, Parts 1–5" by [@gkurttech](https://x.com/gkurttech), turned into a working standard an agent can apply while it builds. The rules below are the videos' own summaries, kept verbatim; the application notes are how to enforce them in practice.

## The 10 rules (Part 1)

1. **No colored left borders** — no accent-colored stripes on the left edge of cards or list items. It is the single most recognizable AI-generated UI tell. Separate with spacing, background contrast, or a plain neutral hairline instead.
2. **Delete extra text** — every label, hint, and helper paragraph must earn its place. If the interface works without it, it goes.
3. **Never nest modals** — a dialog never opens another dialog on top of itself. Restructure: inline expansion, a step within the same modal, or a separate view.
4. **Write plain copy** — interface text names the thing and its action, plainly. Marketing voice does not belong inside a product ("Your files, finally free" is slop; "Files" is copy).
5. **Critique it, then delete more** — after the build, run a deliberate second pass whose only job is removal: elements, words, decorations. What survives the pass is what ships.
6. **Badges are for exceptions** — a status badge marks the exceptional state only (delayed, failed, overdue). If every row has one, it is decoration, not information.
7. **No layout shift** — reserve space for asynchronous content up front (fixed dimensions, skeletons, min-heights) so nothing jumps when data, images, or fonts arrive.
8. **Make the full row clickable** — in any list, the entire row is the tap/click target, not just a chevron, a title, or a small link inside it.
9. **Study real apps** — before inventing a pattern, look at how a well-made, shipping app solves the same problem, and match that pattern.
10. **Use one skeleton** — a single loading-skeleton pattern across the whole product, shaped like the real content. Not a different spinner per screen.


## Part 2 — the next 10 rules

From "How to unslop your UI, Part 2" (video above):

1. **No glows or gradients** — flat color only. No gradient fills (the purple gradient above all) and no glow or shine effects behind cards, buttons, or text.
2. **Emoji are not icons** — icons come from one real icon set in a single consistent style. An emoji is never used as a UI icon.
3. **No fake live dots** — no pulsing "live"/online dots or activity theater that is not backed by real state.
4. **No eyebrow labels** — no small-caps kicker label sitting above a headline ("THE RULE", "POTTERY, REIMAGINED"). The headline stands on its own.
5. **Fix your scrollbar** — a visible scrollbar on a custom scroll area is styled to match the surface (thin, neutral, themed); the chunky default OS scrollbar is not left as-is.
6. **Buttons name the action** — a button says exactly what it does ("Send invite", "Create term", "Archive class"), never a generic "Submit", "OK", or "Click here".
7. **Use fewer font sizes** — one small, fixed type scale: a handful of sizes reused everywhere, not a new size per element.
8. **Avoid unusual characters** — plain characters in UI text; no decorative glyphs, fancy punctuation, or symbol clutter standing in for design.
9. **Don't invent numbers** — never fabricate stats, counts, or percentages for decoration ("10× faster", "99.9%", made-up totals). Show real numbers, or none.
10. **Reuse components** — the same component for the same job everywhere; no near-duplicate variants of a button, row, or toggle drifting apart. (Extends Part 1 rule 10 from skeletons to all components.)

## Part 3 — the next 10 rules

From "How to unslop your UI, Part 3":

1. **Don't draw your photos** — where a photo belongs, use a real photo. A drawn or illustrated stand-in for photography reads as fake.
2. **Never use the sparkles icon** — the sparkles glyph is the universal "AI did this" marker; it is banned outright, not just as decoration.
3. **Write dates and numbers one way** — one date format and one number format across the whole product, everywhere. Mixed formats on adjacent screens are slop.
4. **Use color only for meaning** — color signals state or meaning (error, success, the one primary action). Color as decoration is noise.
5. **Highlight rows on hover** — list and table rows highlight on hover, so the interactive row under the pointer is unmistakable. (Pairs with Part 1 rule 8, full-row clickability.)
6. **One primary button** — one primary action per view. Everything else is secondary or ghost; two competing primary buttons means the hierarchy was never decided.
7. **Delete AI words** — UI copy carries no AI-filler vocabulary ("elevate", "seamless", "unlock", "delve" and their kin). Extends Part 1 rule 4 (plain copy) from tone to vocabulary.
8. **Use fewer borders** — separation comes from spacing and background first; a border is the last resort, not the default box around everything. (Extends Part 1 rule 1.)
9. **Keep every page the same width** — one content width across the whole product; pages do not change width as you navigate.
10. **Align everything exactly** — elements sit on the alignment grid exactly; near-aligned is misaligned.

## Part 4 — the next 10 rules

From "How to unslop your UI, Part 4":

1. **Make it feel like one app** — every screen of the same product shares one visual language; screens that look like different apps stitched together are slop.
2. **No toast for the obvious** — never pop a toast confirming what the interface already visibly shows (a toggle whose new state is on screen needs no announcement).
3. **Say what went wrong** — an error message names the actual problem and the way out ("Your card expired in November"), never a generic "Oops! Something went wrong".
4. **Line up your numbers** — numbers in a column line up (right-aligned, tabular figures) so amounts scan and compare at a glance. (Extends Part 3 rule 3 from one format to alignment.)
5. **No arrows on buttons** — buttons carry no trailing arrows; the arrow belongs to a link, if anywhere.
6. **Use words customers know** — plain everyday words over jargon and corporate verbs ("use", not "utilize"). (Extends Part 3 rule 7, delete AI words.)
7. **No grid backgrounds** — no graph-paper or grid-pattern page backgrounds; the background stays quiet behind the content.
8. **Stop fading everything in** — content does not fade in on load as a default effect; motion is deliberate and rare, not a blanket fade over everything.
9. **Number only real steps** — numbered labels are reserved for actual sequential steps; features and selling points are not numbered as if they were a process.
10. **Match nested corners** — a nested element's corner radius follows its container's (inner radius = outer radius − padding); mismatched nested corners look broken.

## Part 5 — the final 10 rules

From "How to unslop your UI, Part 5: the end":

1. **One strong visual anchor** — one element per view carries the eye (the key number, the main content). Everything else stays quieter; five competing focal points is slop.
2. **Beige is the new AI slop** — the warm beige/cream "editorial" page is now the default AI look, the successor to the purple gradient. A beige page is a tell, not a taste.
3. **Keep filters in the URL** — filter and search state lives in the URL, so a view is shareable, bookmarkable, and survives refresh and the back button.
4. **No separator characters** — no decorative separators (·, |, —, /) strung between items as a design crutch; spacing and layout do the separating. (Extends Part 2 rule 8.)
5. **Don't squeeze text** — never compress, condense, or track-squeeze type to make it fit. Give text its natural width, or cut words instead. (Extends Part 1 rule 2.)
6. **Put controls next to what they change** — a control sits beside the thing it affects, not in a distant toolbar or a settings page.
7. **Skip the greeting** — no "Welcome back" filler headers. Open with the content, or the state that matters. (Extends Part 1 rules 2 and 4.)
8. **Group related things** — related items are visibly grouped by proximity and shared containment; unrelated things are separated. Grouping is meaning, not decoration.
9. **Change the default font and icons** — shipping the framework's default typeface and default icon set is a tell. Choose a deliberate font and icon set. (Extends Part 2 rule 2.)
10. **Show logos, skip the names** — where a brand or company is represented, show its logo instead of typing its name in plain text.

## How to apply

- **Designing or building UI:** work against the 50 from the first draft, not as a cleanup step at the end. Before declaring the work done, re-check the result against every rule as part of QA.
- **The deletion pass (rule 5) is a step, not a mood.** Finish the build, then go through it once more with the single question "what can be removed without losing meaning?" — and remove it.
- **Existing interfaces:** audit against the 50 whenever the surface is touched for other work; fix clear violations in the same pass and verify on the rendered surface, not just in the code.
- **Judgment calls:** a structural, neutral guide line (for example a tree-connector hairline) is not a "colored left border" — the rule targets colored accent stripes on cards and rows. Badges that carry real, changing state on the one row that needs attention are exactly what rule 6 allows.
- **Conflicts:** an explicit instruction from the person who owns the product beats this standard for that surface. Accessibility and correctness are never deleted by rule 5.

## Credit

Rules: Gokhan Kurt ([@gkurttech](https://x.com/gkurttech)) — "How to unslop your UI, Part 1" ([video, X, Dec 2026](https://x.com/gkurttech/status/2136014514784989589)), "Part 2" ([video, X, Dec 2026](https://x.com/gkurttech/status/2136422260567314558)), "Part 3" ([video, X, Dec 2026](https://x.com/gkurttech/status/2137095387035128179)), "Part 4" ([video, X, Dec 2026](https://x.com/gkurttech/status/2137453999968153607)) and "Part 5" ([video, X, Dec 2026](https://x.com/gkurttech/status/2137800281685471526)). This skill is a transcription plus enforcement notes, published so other builders and agents can adopt the same standard.
