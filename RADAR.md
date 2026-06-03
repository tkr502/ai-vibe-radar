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
- **agent-run-ledger** — auto-capture goal, files touched, commands run, approvals, and
  rollback steps for an agent run; emit a single auditable markdown artifact. (2026-06-03)
- **agent-cost-meter** — tiny self-hosted LLM proxy that attributes spend per task/route
  and enforces a hard kill-limit on runaway retry loops. (2026-06-03)
- **vibe-preflight** — pre-deploy gate scanning for hard-coded secrets, missing auth/
  rate-limit, and unpinned dependencies in vibe-coded apps. (2026-06-03)
- **repo-memory-pack** — portable file that hands an agent project rules, tests, and
  prior decisions at session start so it stops rediscovering structure. (2026-06-03)

## State
- Created: 2026-05-31
- Last run: 2026-06-03
