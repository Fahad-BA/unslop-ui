---
name: unslop-ui
description: A UI quality standard for agents that build interfaces. Ten rules that keep AI-built UI from looking AI-generated — no colored left borders, no nested modals, no filler text, badges only for exceptions, no layout shift, full-row click targets, one skeleton. Apply when designing, building, or editing any user interface, and run the deletion pass before shipping.
---

# Unslop UI

Ten rules from "How to unslop your UI, Part 1" by [@gkurttech](https://x.com/gkurttech/status/2136014514784989589), turned into a working standard an agent can apply while it builds. The rules below are the video's own summary, kept verbatim; the application notes are how to enforce them in practice.

## The 10 rules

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

## How to apply

- **Designing or building UI:** work against the 10 from the first draft, not as a cleanup step at the end. Before declaring the work done, re-check the result against every rule as part of QA.
- **The deletion pass (rule 5) is a step, not a mood.** Finish the build, then go through it once more with the single question "what can be removed without losing meaning?" — and remove it.
- **Existing interfaces:** audit against the 10 whenever the surface is touched for other work; fix clear violations in the same pass and verify on the rendered surface, not just in the code.
- **Judgment calls:** a structural, neutral guide line (for example a tree-connector hairline) is not a "colored left border" — the rule targets colored accent stripes on cards and rows. Badges that carry real, changing state on the one row that needs attention are exactly what rule 6 allows.
- **Conflicts:** an explicit instruction from the person who owns the product beats this standard for that surface. Accessibility and correctness are never deleted by rule 5.

## Credit

Rules: Gokhan Kurt ([@gkurttech](https://x.com/gkurttech)) — "How to unslop your UI, Part 1" (video, X, Dec 2026). This skill is a transcription plus enforcement notes, published so other builders and agents can adopt the same standard.
