# Direk Sethi

Software engineer in Bangkok. I have been shipping production code since before AI wrote any of it, and I now build with coding agents every day: AI products, the internal platforms around them, and the tools that keep a fleet of agents productive on real systems.

[direksethi.com](https://direksethi.com) · [LinkedIn](https://www.linkedin.com/in/varadirek-sethichaiyen) · [X](https://x.com/direksethi)

## What I work on

- **AI products in production.** Sales and coaching copilots, call quality scoring pipelines, retrieval over transcripts, and the evaluation harnesses that decide which pipeline ships.
- **Platform and infrastructure.** Single sign-on and an app portal across a dozen internal apps, an MCP gateway with per-call token exchange, a credential vault, Postgres on a budget, and the incident work that comes with all of it.
- **Agent operations.** Running many coding agents against live codebases: shared sign-ins, account boundaries, review loops, cost and build-minute control.
- **Things that leave the screen.** A local-first macOS recorder, an e-ink control panel on a 2012 Kindle, driverless thermal label printing, and parametric 3D prints written as Python.

## Open source

### AI engineering

| Project | What it does |
| --- | --- |
| [evalbench](https://github.com/direksethi/evalbench) | File-based benchmark harness for LLM pipelines: cached runs, pluggable scorers, an LLM judge, bootstrap confidence intervals, a holdout split. |
| [mcp-token-relay](https://github.com/direksethi/mcp-token-relay) | One OAuth sign-in to a remote MCP server, shared by Claude Code, Codex and other agent CLIs. |
| [skills](https://github.com/direksethi/skills) | Agent skills I use daily: SEO and GEO for search and AI assistants, interface copy, documentation, video finishing, session handoff, Slack reply drafting. |
| [engineering-field-notes](https://github.com/direksethi/engineering-field-notes) | Postmortems and notes from running AI-heavy products: Postgres pooling, Next.js, Vercel, auth, model spend, agent operations. |

### Apps and tools

| Project | What it does |
| --- | --- |
| [notch-recorder](https://github.com/direksethi/notch-recorder) | macOS menu bar screen recorder with live on-device transcription and a searchable local library. Swift. |
| [thai-tax-calculator](https://github.com/direksethi/thai-tax-calculator) | Thai personal income tax engine in TypeScript with a bilingual calculator and a company-versus-personal comparison. |
| [tiny-booking-page](https://github.com/direksethi/tiny-booking-page) | A self-hosted booking page in one small Next.js codebase: time zone aware slots and calendar invites, no database. |
| [brandable-domain-finder](https://github.com/direksethi/brandable-domain-finder) | Finds available two-word .com and .ai names by asking the registries directly. Pure Python. |
| [talking-head-video-tools](https://github.com/direksethi/talking-head-video-tools) | ffmpeg CLIs for finishing videos: pause tightening, retiming to narration, punch-in zooms, word-highlight captions. |
| [mac-input-lock](https://github.com/direksethi/mac-input-lock) | Menu bar app that blocks keyboard and trackpad input and dims the screen, for cleaning a Mac. |
| [surfacecheck](https://github.com/direksethi/surfacecheck) | Defensive web interface scanner. |

### Hardware

| Project | What it does |
| --- | --- |
| [kindle-eink-deck](https://github.com/direksethi/kindle-eink-deck) | Turns a jailbroken Kindle Paperwhite into a wireless e-ink control panel: Go agent on the device, UI rendered by headless Chromium. |
| [tspl-label-kit](https://github.com/direksethi/tspl-label-kit) | Print anything you can draw on a canvas to TSPL thermal label printers over USB, with no vendor driver. |
| [parametric-desk-prints](https://github.com/direksethi/parametric-desk-prints) | Printable desk hardware as parametric Python, plus a headless Creality Print plate writer. |

## How I work

- Verify against the running system before trusting a note, a doc or a model.
- Measure before optimising: most slow pages and most outages I have traced started with a correct symptom and the wrong suspect.
- Keep the security guarantee and make it cheaper, rather than caching it away.
- Write the operating rules down where every agent and every engineer reads them, and fix them when they turn out wrong.

## Stack

TypeScript, Next.js, React, Node.js, Python, Swift, Go · Postgres, Supabase, Cloudflare Workers, Vercel · Claude Code, Codex, MCP, the Vercel AI SDK · ffmpeg, build123d
