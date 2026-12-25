---
name: unslop-ui
description: A UI quality standard for agents that build interfaces. Twenty rules that keep AI-built UI from looking AI-generated — no colored left borders, no nested modals, no filler text, badges only for exceptions, no layout shift, full-row click targets, one skeleton. Apply when designing, building, or editing any user interface, and run the deletion pass before shipping.
---

# Unslop UI

Twenty rules from "How to unslop your UI, Parts 1 and 2" by [@gkurttech](https://x.com/gkurttech), turned into a working standard an agent can apply while it builds. The rules below are the videos' own summaries, kept verbatim; the application notes are how to enforce them in practice.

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

## How to apply

- **Designing or building UI:** work against the 20 from the first draft, not as a cleanup step at the end. Before declaring the work done, re-check the result against every rule as part of QA.
- **The deletion pass (rule 5) is a step, not a mood.** Finish the build, then go through it once more with the single question "what can be removed without losing meaning?" — and remove it.
- **Existing interfaces:** audit against the 20 whenever the surface is touched for other work; fix clear violations in the same pass and verify on the rendered surface, not just in the code.
- **Judgment calls:** a structural, neutral guide line (for example a tree-connector hairline) is not a "colored left border" — the rule targets colored accent stripes on cards and rows. Badges that carry real, changing state on the one row that needs attention are exactly what rule 6 allows.
- **Conflicts:** an explicit instruction from the person who owns the product beats this standard for that surface. Accessibility and correctness are never deleted by rule 5.

## Credit

Rules: Gokhan Kurt ([@gkurttech](https://x.com/gkurttech)) — "How to unslop your UI, Part 1" ([video, X, Dec 2026](https://x.com/gkurttech/status/2136014514784989589)) and "Part 2" ([video, X, Dec 2026](https://x.com/gkurttech/status/2136422260567314558)). This skill is a transcription plus enforcement notes, published so other builders and agents can adopt the same standard.
