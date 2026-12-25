<p align="center"><img src="banner.svg" alt="Unslop UI - twenty rules for interfaces that do not look AI-generated" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Type-Agent%20Skill-5A0FC8" alt="Agent skill">
  <img src="https://img.shields.io/badge/Rules-20-22262e" alt="20 rules">
  <a href="https://github.com/Fahad-BA/unslop-ui/stargazers"><img src="https://img.shields.io/github/stars/Fahad-BA/unslop-ui?style=flat" alt="GitHub stars"></a>
</p>

# Unslop UI

**Twenty rules that keep an interface from looking AI-generated — packaged as a skill your AI agent can actually follow.**

AI coding agents are fast, but their interfaces all come out looking the same: colored stripes on every card, a badge on every row, helper text explaining the obvious, modals stacked on modals. UI engineer [Gokhan Kurt](https://x.com/gkurttech) named the tells in his video series *How to unslop your UI* — this repo turns Parts 1 and 2 into a drop-in standard: give it to your agent once, and every interface it builds or edits is checked against the same twenty rules.

## The rules

| # | Rule | What it kills |
| --- | --- | --- |
| 1 | **No colored left borders** | The accent stripe on every card and list row |
| 2 | **Delete extra text** | Labels and hints that explain what is already obvious |
| 3 | **Never nest modals** | A dialog opening another dialog |
| 4 | **Write plain copy** | Marketing voice inside product UI |
| 5 | **Critique it, then delete more** | Shipping the first draft without a removal pass |
| 6 | **Badges are for exceptions** | A status pill on every row, most of them saying "normal" |
| 7 | **No layout shift** | Content jumping around as data and images load |
| 8 | **Make the full row clickable** | Tap targets shrunk to a tiny chevron |
| 9 | **Study real apps** | Invented patterns where a proven one exists |
| 10 | **Use one skeleton** | A different loading spinner on every screen |
| 11 | **No glows or gradients** | The purple gradient on every hero and button |
| 12 | **Emoji are not icons** | An emoji standing in for a real icon |
| 13 | **No fake live dots** | The pulsing green dot on a page where nothing is live |
| 14 | **No eyebrow labels** | The tiny caps label above every headline |
| 15 | **Fix your scrollbar** | The chunky default scrollbar on a styled panel |
| 16 | **Buttons name the action** | "Submit" that could mean anything |
| 17 | **Use fewer font sizes** | A new font size for every element |
| 18 | **Avoid unusual characters** | Decorative glyphs doing the design's job |
| 19 | **Don't invent numbers** | "99.9% uptime" nobody measured |
| 20 | **Reuse components** | Five slightly different button styles |

## Install

This is an agent skill (the `SKILL.md` format used by Muse and compatible agents):

1. Copy `SKILL.md` into your agent's skills folder — for example `~/workspace/custom-skills/unslop-ui/SKILL.md`, or your project's equivalent.
2. Point your standing instructions at it (one line in `AGENTS.md` or your agent's memory): *"All UI work follows the unslop-ui skill."*
3. Build as usual. The skill tells the agent to design against the rules from the first draft, run the deletion pass before shipping, and audit existing screens against the twenty rules whenever they are touched for other work.

No agent? The rules stand on their own — pin the table above next to whoever (or whatever) writes your CSS.

## What is inside

| File | What it is |
| --- | --- |
| `SKILL.md` | The skill itself: the 20 rules verbatim, plus enforcement notes — how to run the deletion pass, how to audit existing UI, and the judgment calls (a neutral tree hairline is not a colored border; a badge on the one row that needs attention is exactly what rule 6 wants) |
| `banner.svg` | The header above |
| `LICENSE` | MIT |

## Credit

The rules are from **"How to unslop your UI, Part 1"** and **"Part 2"** by Gokhan Kurt ([@gkurttech](https://x.com/gkurttech/status/2136014514784989589), [Part 2](https://x.com/gkurttech/status/2136422260567314558), videos on X). This repo only transcribes them and adds application notes — if the rules help you, the follow and the star belong to him.

## License

MIT — see [LICENSE](LICENSE).
