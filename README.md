# 🛰️ AI Vibe Radar

**A daily radar of what *vibe coders* actually need.**

Every day at noon, an autonomous agent scans where AI-first builders hang out
(Reddit, Hacker News, Product Hunt, X, dev forums), distills the **real pain
points, the tools people are asking for, and the emerging patterns**, and ships
a dated report. Once a week it goes further and ships a small open-source tool
that solves one of those needs.

> The goal: be the place you check to understand where the AI coding market is
> heading — backed by sources, not vibes.

---

## How it works

```
┌──────────────┐   noon    ┌─────────────────┐   PR    ┌──────────────┐
│ Public web   │ ────────▶ │ Autonomous agent│ ──────▶ │ This repo     │
│ (cited)      │  scan     │ (no shell access)│ review  │ reports/ +    │
└──────────────┘           └─────────────────┘         │ tools/        │
└──────────────┘
```

- **Every day** → a new `reports/YYYY-MM-DD.md` with top needs + sources.
- **Every Monday** → a new micro-tool in `tools/` solving a recurring need.
- **Nothing lands on `main` without a human review** — the agent only opens PRs.
- **No secrets, ever** — the pipeline scans every change before it's pushed.

## Latest report

See [`reports/`](./reports/) — the newest dated file is today's radar.

## Index

<!-- INDEX-START -->
- [2026-06-04](reports/2026-06-04.md) — The unmet need is a safety net between "works on my screen" and "live on the internet."
- [2026-05-31](reports/2026-05-31.md) — Day 0: launch entry and method (no fabricated data).
<!-- INDEX-END -->

## Tools

<!-- TOOLS-START -->
*Weekly micro-tools land here.*
<!-- TOOLS-END -->

---

## Why trust it

- Every claim links to a **public source**. No fabricated trends.
- Methodology is open: see [`RADAR.md`](./RADAR.md).
- The agent runs on a fixed, auditable script — open an issue if a report looks off.

## License

[MIT](./LICENSE) — use the reports and tools freely.

---

*Maintained by [@tkr502](https://github.com/tkr502). Built with an autonomous
[Claude Code](https://claude.com/claude-code) agent.*
