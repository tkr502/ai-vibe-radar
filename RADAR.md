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
- **pre-deploy safety gate** — a tiny CLI/script that scans a vibe-coded repo for
  the most common AI-introduced flaws (hardcoded secrets, public Supabase/DB
  config, missing auth on routes, XSS/SSRF smells) and blocks deploy until clean.
  Directly targets the "5,600 apps, 2,000 critical vulns" signal (2026-06-04).
- **token-burn meter** — surfaces live token/cost spend per build session so vibe
  coders avoid surprise API bills and mid-build cutoffs (2026-06-04).
- **spec/context file scaffolder** — generates a starter executable-spec /
  AGENTS-rules file from an existing repo so agents stop losing decisions across
  sessions (spec-driven-development trend, 2026-06-04).
- **safe-checkpoint for non-coders** — friendly snapshot/undo wrapper so a
  confident agent rewrite can't nuke a working app (2026-06-04).

## State
- Created: 2026-05-31
- Last run: 2026-06-04
