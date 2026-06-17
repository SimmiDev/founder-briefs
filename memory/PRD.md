# Founder Brief Audit — Build-Only Engagement

## Original Problem Statement
PRD v2.0 — Build-only engagement for Simmi. Deliver static artifacts (no running system, no live tests): an n8n workflow JSON + an HTML report template + setup instructions, all fully wired with hardcoded values (Ollama URL, model name, ScrapegraphAI nodes, Windows output path).

## Architecture
- **n8n workflow** (self-hosted, Dockerised). 20 nodes:
  - Form Trigger → Build Slugs & Manual Links (Code) → 8 parallel ScrapegraphAI scrapes →
    3 Merge sync points → 3 Hermes extracts (L1, L3, L4) → final Merge →
    Hermes synthesis (L5) → Build HTML (Code, embedded template) → Read/Write File node.
- **No external dependencies at runtime** — Hermes runs locally on Ollama (`host.docker.internal:11434`, `nous-hermes:latest`). ScrapegraphAI is Simmi's pre-installed custom node. Output is a local HTML file.
- **Branch B (Manual Link Builder)** runs entirely in the slug-building Code node and feeds 9 deep-link URLs into the HTML template.

## Deliverables (in /app/deliverables/)
1. `founder-brief-audit.workflow.json` — 20-node importable n8n workflow, all values hardcoded.
2. `report-template.html` — standalone reference template, 49 `{placeholder}` tokens.
3. `SETUP.md` — import + Docker volume-mount + first-run instructions.

## What's Been Implemented (Jan 2026)
- Form Trigger with all 4 PRD fields including optional JD URL.
- Slug + 9 manual-link constructor (LinkedIn x2, Twitter/X, Crunchbase, Glassdoor, YC, Google News, Google VS, Podcast Search), Glassdoor URL pattern with dynamic slug-length suffix.
- 4 ScrapegraphAI scrapes for Layer 1 (homepage/pricing/careers/blog), 2 for Layer 3 (G2/Capterra), 2 for Layer 4 (Google News/Crunchbase). Every scrape node has continueOnFail + alwaysOutputData + onError continueRegularOutput.
- 3 Hermes HTTP extraction calls (L1, L3, L4) + 1 Hermes synthesis call (L5), all pointing at `http://host.docker.internal:11434/api/generate` with `nous-hermes:latest` and `format: "json"`.
- Build HTML Code node with full embedded template (1:1 match with standalone template), defensive Hermes response parsing, token substitution, file naming `founder-brief-[slug]-[YYYY-MM-DD].html`.
- Read/Write File node writes to `/data/founder-briefs/{filename}` (container path mapped to `C:\Users\s\Documents\founder-briefs`).
- HTML template implements all design tokens (background #fafaf7, ink #0f0f0f, accent #1a4d2e, amber warning box) with DM Serif Display / Inter / JetBrains Mono via Google Fonts.
- Confidence badge color-codes High/Medium/Low.
- Print stylesheet hides textareas + labels for a clean one-page PDF.
- Verified: 49 placeholders, perfect parity between standalone + embedded templates, zero leftover tokens after sample substitution, print preview renders cleanly.

## Success Criteria Status
| # | Criterion | Status |
|---|---|---|
| 1 | Workflow JSON imports cleanly | ✔ valid JSON, 20 nodes typed correctly |
| 2 | Every Hermes node hardcoded with URL+model | ✔ |
| 3 | Every scrape uses ScrapegraphAI custom node | ✔ |
| 4 | File-write targets `/data/founder-briefs` with note about Windows bind-mount | ✔ |
| 5 | Standalone HTML renders with sample data | ✔ confirmed via screenshot |
| 6 | Every workflow field maps to a template placeholder | ✔ symmetric diff = ∅ |
| 7 | All 9 manual-check links build correctly | ✔ |
| 8 | Print button produces clean one-page print preview | ✔ confirmed via emulated print media |

## Next Action Items
- Simmi imports the JSON locally, verifies her Docker bind-mount, runs against one real company.
- If ScrapegraphAI custom node registers under a different internal type identifier in her instance, SETUP.md §3 explains the fix.

## Backlog (PRD Section 14)
- Audit history across companies
- Side-by-side company comparison
- Auto-posting / Slack notify when report ready
- Audit-tracking dashboard
- Mobile interface
