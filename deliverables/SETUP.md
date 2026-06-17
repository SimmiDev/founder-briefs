# Founder Brief Audit — Setup Instructions

This document explains how to import the workflow into your local n8n instance and run your first audit. Everything is pre-configured. There is nothing for you to fill in inside the workflow.

---

## What you have

Three files in `deliverables/`:

| File | Purpose |
|---|---|
| `founder-brief-audit.workflow.json` | The complete n8n workflow. Import this and you're done. |
| `report-template.html` | Standalone reference copy of the HTML report (also embedded inside the Build HTML node of the workflow, so the workflow runs without this file). Open it in a browser to preview the layout. |
| `SETUP.md` | This document. |

---

## 1. Before you import — one Docker volume check

The workflow's last node writes the HTML file to `/data/founder-briefs` *inside the n8n container*. For the file to land in `C:\Users\s\Documents\founder-briefs` on your Windows host, your n8n container needs a bind-mount that maps the two paths.

**If you are running n8n via `docker run`, your command must include:**

```
-v "C:\Users\s\Documents\founder-briefs:/data/founder-briefs"
```

**If you are running n8n via `docker-compose.yml`, the `volumes:` section under the n8n service must contain:**

```yaml
volumes:
  - "C:\\Users\\s\\Documents\\founder-briefs:/data/founder-briefs"
```

Verify the host folder exists first (`mkdir C:\Users\s\Documents\founder-briefs` in PowerShell if it doesn't). If the container can't see the bind-mount, the write step will fail — that is the only thing in the workflow that depends on your local Docker setup.

> **If your bind-mount uses a different container path** (e.g. you already have `/data` mapped to something else), open the **Write HTML File** node after import and change the `fileName` field from `/data/founder-briefs/...` to your mapped path. That is the *only* setting that may need to change.

---

## 2. Import the workflow

1. Open n8n in your browser (usually `http://localhost:5678`).
2. Click **Workflows** → **Import from File** (top-right menu).
3. Select `founder-brief-audit.workflow.json`.
4. n8n loads the workflow. You should see 20 nodes laid out in three columns.
5. Click **Save**.

That's the entire import. No credentials to attach. No environment variables to set inside n8n.

---

## 3. Confirm everything is already wired

Open each of the following nodes and verify — nothing should need editing.

| Node | What to confirm | Expected value |
|---|---|---|
| Any **Hermes · Layer X** node | URL field | `http://host.docker.internal:11434/api/generate` |
| Any **Hermes · Layer X** node | Body → `model` | `nous-hermes:latest` |
| Any **Scrape · X** node | Node type shown in the node header | `Scrapegraph AI` (custom node already installed in your n8n) |
| **Write HTML File** node | File name | `/data/founder-briefs/{{ $json.filename }}` |
| **Form Trigger** node | Form fields | Company Name · Company Website URL · Founder Name · Job Description URL (optional) |

The Ollama URL `host.docker.internal` is the correct address for an n8n container reaching out to Ollama running on the Windows host. `localhost` will NOT work from inside the container — leave it as-is.

If the **Scrape · X** nodes show a red "unknown node type" badge, your ScrapegraphAI custom node may register under a slightly different internal identifier than the file expects (`n8n-nodes-scrapegraphai.scrapegraphAi`). In that case:
1. Add one fresh ScrapegraphAI node to the canvas to read its actual type identifier in the node-info panel.
2. Either rename in the JSON (find/replace the type string) and re-import, OR replace each `Scrape · X` node manually, copying over the prompt and URL fields.

---

## 4. Run a first test

1. Make sure Ollama is running on the host and `nous-hermes:latest` is pulled:
   ```
   ollama list                # should show nous-hermes:latest
   ollama run nous-hermes "hi" # confirms the model loads
   ```
2. In the n8n canvas, click **Execute Workflow** in the **Form Trigger** node. n8n will open a form URL.
3. Open the form URL in your browser and submit a test company:
   - Company Name: `Stripe`
   - Company Website URL: `https://stripe.com`
   - Founder Name: `Patrick Collison`
   - JD URL: leave blank
4. Watch the workflow run. The first time will take 3–5 minutes total (scrapes + four Hermes calls in series at the end).
5. When **Write HTML File** turns green, open `C:\Users\s\Documents\founder-briefs` in Explorer. You should see a file named `founder-brief-stripe-YYYY-MM-DD.html`. Double-click to open in your browser.

---

## 5. What you'll see in the report

The HTML has six layers stacked vertically:

1. **Surface Read** — Hermes-extracted facts from homepage / pricing / careers / blog
2. **Founder Profile** — four manual-check links (LinkedIn, X, YC, podcasts) with instructions for what to look at
3. **Product Reality** — Hermes-extracted insights from G2 + Capterra
4. **Market & Competitive Position** — Hermes-extracted from Google News + Crunchbase, plus two manual link cards
5. **The Crack** — Hermes synthesis across L1+L3+L4 with confidence badge, plus two cross-check link cards (Glassdoor + Company LinkedIn)
6. **The Founder Brief — Draft** — four editable text areas + pre-filled brief box + 5-item checklist + Print/Save-as-PDF button

Every annotation textarea is fully editable in the browser. The Print button opens your browser's print dialog (set destination to "Save as PDF" for the final brief).

---

## 6. When things go wrong

The workflow is wired to **never stop completely**. Specific failure modes:

| What happened | What you'll see in the report |
|---|---|
| Pricing / careers page 404s | That single card says "Page not found" or "No careers page found" — everything else still renders |
| G2 / Capterra have no listing | Layer 3 displays a green note: "No reviews found — company may be pre-review stage" |
| Crunchbase blocks the scrape | The funding card shows "Could not retrieve — check manually"; the manual Crunchbase link card is still clickable |
| Ollama is not reachable | Affected layer cards show "Not found" — the workflow still produces an HTML file; restart Ollama and re-run |
| ScrapegraphAI hits a rate limit | Affected cards show "Not found"; the rest of the workflow runs normally |

If the whole workflow stops, check the failed node's execution log in n8n. The most common cause is the Docker volume-mount not being set correctly (Section 1) or `nous-hermes:latest` not being pulled into Ollama yet (Section 4 step 1).

---

## 7. Where to find each value in the workflow JSON

For future tweaks:

| Setting | Node | Field |
|---|---|---|
| Ollama base URL | each `Hermes · Layer X` node | `url` |
| Hermes model name | each `Hermes · Layer X` node | inside `jsonBody`, the `"model"` field |
| Hermes temperature | each `Hermes · Layer X` node | inside `jsonBody`, `"options": { "temperature": ... }` |
| Output folder | `Write HTML File` node | `fileName` |
| Form fields | `Form Trigger` node | `formFields.values` |
| HTML template | `Build HTML` node | the `template` string inside `jsCode` |
| Scrape prompts | each `Scrape · X` node | `prompt` |
| Manual-link URL patterns | `Build Slugs & Manual Links` node | the `link_*` keys in the returned object |

---

## 8. Notes on the deliverable boundary

Per Section 0 of the PRD, this engagement delivered the three files above. The workflow has not been executed against a real company from this side — that is your test, run locally. The success bar for *this* deliverable is:

- The JSON imports without errors ✔
- Ollama URL + model + ScrapegraphAI nodes + output path are hardcoded, not placeholders ✔
- The standalone HTML renders cleanly in a browser ✔
- Every workflow output field maps to a placeholder in the HTML, and vice versa ✔
- The 9 manual-check links build correctly from any company/founder name ✔
- The Print button produces a clean one-page print preview ✔

If anything in the import or first run doesn't behave as described above, the most likely fixes are in Section 1 (volume mount) or Section 3 (ScrapegraphAI node type identifier).
