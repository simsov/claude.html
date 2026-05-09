# claude.html

> **The CLAUDE.md you wish you'd written, plus a short guide for getting better HTML artifacts out of your coding agent.**

[![License: CC0](https://img.shields.io/badge/license-CC0-lightgrey)](LICENSE) [![Live site](https://img.shields.io/badge/live-simsov.github.io%2Fclaude.html-c1502e)](https://simsov.github.io/claude.html/)

### → **[Open the live guide](https://simsov.github.io/claude.html/)** ←

---

## Why HTML, not Markdown?

Markdown won the early-agent era because tokens were tight and the chat window was the only renderer. Both constraints are gone — and Markdown is the wrong shape for documents humans need to *read or interact with*.

- **Density.** Tables, CSS, SVG diagrams, charts, code, interactive elements — HTML renders anything an agent might want to show. Markdown is reduced to ASCII diagrams and unicode color tricks.
- **Readability.** Nobody reads a 100-line Markdown spec. People do read 100-line HTML pages with sections, tabs, and visuals.
- **Sharing.** One file, one URL. Browsers don't render `.md` natively, so a Markdown spec is an attachment; an HTML page is a link.
- **Two-way.** Sliders, draggable cards, live previews — and an Export button that turns whatever you did in the UI back into a prompt you paste into the next agent turn.
- **Joyful.** Building things you can see and click is more fun, so you do it more, so the loop tightens.

The full argument from Thariq Shihipar (Claude Code team, Anthropic): **[the original tweet](https://x.com/trq212/status/2052809885763747935)** · [examples gallery](https://thariqs.github.io/html-effectiveness/) · [Simon Willison's writeup](https://simonwillison.net/2026/May/8/unreasonable-effectiveness-of-html/).

## Plus: tell the agent what good looks like

Drop a tight 4-rule ruleset in your repo so every Claude Code / Codex / Cursor session starts with the same guardrails — *think before coding, simplify, surgical changes, define "done."* Verbatim from [Andrej Karpathy's CLAUDE.md](https://github.com/forrestchang/andrej-karpathy-skills/blob/main/CLAUDE.md).

That's the whole pitch. Get the drop-in ruleset and the use-case prompts from the [live guide](https://simsov.github.io/claude.html/).

## What's in here

```
claude.html/
├── index.html                The guide — drop-in template + use-case prompts
├── examples/
│   ├── pr-review.html        Annotated diff with severity-tagged inline notes
│   ├── explainer.html        Animated SVG + walkthrough (token-bucket rate limiter)
│   └── triage-board.html     Drag tickets, "Copy as Markdown", paste back into your agent
├── favicon.svg
└── LICENSE                   CC0 — public domain
```

Each example is a single self-contained HTML file. Open in a browser. Fork as a starting point.

## Use it in your repo

Three steps, five minutes:

1. Copy the [drop-in starter](https://simsov.github.io/claude.html/#starter-template) into the root of your repo as `CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex, Cursor, most others).
2. Edit the *Repo specifics* block at the bottom.
3. Next time you'd ask for a 200-line markdown spec, ask for an HTML artifact instead. [Steal the prompts.](https://simsov.github.io/claude.html/#use-cases)

## Why a Markdown README in an HTML-first repo?

Markdown is what GitHub renders on the repo page — that's its job, and it's good at it. The thesis isn't *Markdown is bad*. It's that Markdown is the wrong shape for documents humans need to **read or interact with**. Specs, PR reviews, status reports, design explorations, editing UIs — those want to be HTML.

This README is a doormat. The actual house is the [HTML guide](https://simsov.github.io/claude.html/).

## Contributing

PRs welcome — especially:
- New example artifacts that demonstrate a use case I missed
- Stack-specific `CLAUDE.md` starters (Next.js, FastAPI, Rust, mobile, etc.)
- Better prompts for any of the existing use cases

Open an issue first if it's a bigger change.

## License

[CC0 1.0 Universal](LICENSE) — public domain. Fork it, change it, ship it. No attribution required (but appreciated).

---

Made by Simon · [simonsovic.com](https://simonsovic.com) · GitHub [@simsov](https://github.com/simsov)
