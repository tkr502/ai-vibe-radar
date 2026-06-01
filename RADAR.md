# RADAR — methodology & state

## What this is
An autonomous daily market-intelligence radar on the needs of AI-first ("vibe")
coders. Built to be a reference: every signal is sourced from public communities.

## Cadence
- **Daily, noon (Mac local time)** → one `reports/YYYY-MM-DD.md`.
- **Monday** → additionally ship one micro-tool in `tools/`.

## Sources scanned
Reddit (r/vibecoding, r/ChatGPTCoding, r/LocalLLaMA, r/SaaS, r/SideProject),
Hacker News, Product Hunt, Indie Hackers, X/Twitter. Always cited.

## Governance
- The agent runs with **no shell access** and **cannot reach git** — it only
  edits files. The orchestrator (`~/.n8n-files/vibe_radar_daily.sh`) does git.
- Every change is **secret-scanned** before push and lands as a **PR**, never
  directly on `main`. A human reviews before merge.

## Tool backlog
*(The agent appends spotted tool ideas here; the human curates.)*
- **vibe-guard** — a pre-deploy gate (CLI / git pre-commit hook) that scans AI-generated diffs for exposed secrets, hardcoded credentials, and PII before they ship. Highest-signal need: 58% of scanned vibe-coded apps had a critical vuln. (2026-05-31)
- **token-budget** — a per-session cost meter + hard budget cap for agentic coding, so a long run can't quietly burn $350 in a week. (2026-05-31)
- **ship-checklist** — a "prototype → production" readiness generator: the four boring things (signup, payments, uptime, cost-under-revenue) that turn a demo into a business. (2026-05-31)
- **agent-memory** — lightweight durable memory/context file so long autonomous runs don't decay as the window compacts. (2026-05-31)

## State
- Created: 2026-05-31
- Last run: 2026-05-31
