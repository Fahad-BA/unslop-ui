<p align="center"><img src="banner.svg" alt="Unslop UI - fifty rules for interfaces that do not look AI-generated" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/Type-Agent%20Skill-5A0FC8" alt="Agent skill">
  <img src="https://img.shields.io/badge/Rules-50-22262e" alt="50 rules">
  <a href="https://github.com/Fahad-BA/unslop-ui/stargazers"><img src="https://img.shields.io/github/stars/Fahad-BA/unslop-ui?style=flat" alt="GitHub stars"></a>
</p>

# Unslop UI

**Fifty rules that keep an interface from looking AI-generated — packaged as a skill your AI agent can actually follow.**

AI coding agents are fast, but their interfaces all come out looking the same: colored stripes on every card, a badge on every row, helper text explaining the obvious, modals stacked on modals. UI engineer [Gokhan Kurt](https://x.com/gkurttech) named the tells in his video series *How to unslop your UI* — this repo turns Parts 1 to 5 into a drop-in standard: give it to your agent once, and every interface it builds or edits is checked against the same fifty rules.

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
| 21 | **Don't draw your photos** | An illustrated stand-in where a real photo belongs |
| 22 | **Never use the sparkles icon** | The universal "AI made this" glyph |
| 23 | **Write dates and numbers one way** | Three date formats in one product |
| 24 | **Use color only for meaning** | Color sprayed around as decoration |
| 25 | **Highlight rows on hover** | Guessing which row is interactive |
| 26 | **One primary button** | Two big buttons fighting for the click |
| 27 | **Delete AI words** | "Elevate your seamless experience" |
| 28 | **Use fewer borders** | A box drawn around everything |
| 29 | **Keep every page the same width** | The layout breathing in and out as you navigate |
| 30 | **Align everything exactly** | Near-aligned elements that are off by a few pixels |
| 31 | **Make it feel like one app** | Screens that look stitched from different products |
| 32 | **No toast for the obvious** | A popup announcing what you can already see |
| 33 | **Say what went wrong** | "Oops! Something went wrong" |
| 34 | **Line up your numbers** | Ragged columns of amounts that will not scan |
| 35 | **No arrows on buttons** | The trailing arrow on every button |
| 36 | **Use words customers know** | "Utilize" where "use" would do |
| 37 | **No grid backgrounds** | Graph paper behind the content |
| 38 | **Stop fading everything in** | The blanket fade-in on every page load |
| 39 | **Number only real steps** | A feature list numbered like a process |
| 40 | **Match nested corners** | Inner corners that fight the card around them |
| 41 | **One strong visual anchor** | Five elements shouting for attention at once |
| 42 | **Beige is the new AI slop** | The warm cream "editorial" page on every AI site |
| 43 | **Keep filters in the URL** | Filter state that dies on refresh |
| 44 | **No separator characters** | Decorative separators strung between items |
| 45 | **Don't squeeze text** | Condensed, tracked-in type crammed to fit |
| 46 | **Put controls next to what they change** | The setting for a thing, three screens away from it |
| 47 | **Skip the greeting** | "Welcome back" filler above the content |
| 48 | **Group related things** | Related items scattered, strangers boxed together |
| 49 | **Change the default font and icons** | The framework's stock typeface and icon set |
| 50 | **Show logos, skip the names** | A brand's name typed out where its logo belongs |

## Install

This is an agent skill (the `SKILL.md` format used by Muse and compatible agents):

1. Copy `SKILL.md` into your agent's skills folder — for example `~/workspace/custom-skills/unslop-ui/SKILL.md`, or your project's equivalent.
2. Point your standing instructions at it (one line in `AGENTS.md` or your agent's memory): *"All UI work follows the unslop-ui skill."*
3. Build as usual. The skill tells the agent to design against the rules from the first draft, run the deletion pass before shipping, and audit existing screens against the fifty rules whenever they are touched for other work.

No agent? The rules stand on their own — pin the table above next to whoever (or whatever) writes your CSS.

## What is inside

| File | What it is |
| --- | --- |
| `SKILL.md` | The skill itself: the 50 rules verbatim, plus enforcement notes — how to run the deletion pass, how to audit existing UI, and the judgment calls (a neutral tree hairline is not a colored border; a badge on the one row that needs attention is exactly what rule 6 wants) |
| `banner.svg` | The header above |
| `LICENSE` | MIT |

## Credit

The rules are from **"How to unslop your UI, Parts 1–5"** by Gokhan Kurt ([@gkurttech](https://x.com/gkurttech)): [Part 1](https://x.com/gkurttech/status/2136014514784989589), [Part 2](https://x.com/gkurttech/status/2136422260567314558), [Part 3](https://x.com/gkurttech/status/2137095387035128179), [Part 4](https://x.com/gkurttech/status/2137453999968153607) and [Part 5](https://x.com/gkurttech/status/2137800281685471526) (videos on X). This repo only transcribes them and adds application notes — if the rules help you, the follow and the star belong to him.

## License

MIT — see [LICENSE](LICENSE).
