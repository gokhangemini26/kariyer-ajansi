# Kariyer Ajansı

Personal job-application agent for Gökhan Güler. Runs as **two Claude Cloud Routines** — a cheap daily Scout and a manually-triggered Applier. The split exists so that daily scanning fits comfortably within usage quotas while expensive CV tailoring happens only when the Board decides a job is worth pursuing.

## How the two routines work together

### Routine 1 — Scout (runs every weekday at 09:00)

Finds and scores jobs. Cheap. Does not tailor CVs.

1. Reads `preferences` and `applied_log` from Drive.
2. Invokes the `job-hunter` subagent to search LinkedIn, Workable, Greenhouse, Kariyer.net, and target-company career pages.
3. Scores each posting against `style/scoring_rubric.md` using the two-track logic in `preferences.md`.
4. Writes `JobAgent/shortlist.md` to Drive — a human-editable Markdown file with tickable checkboxes.
5. Sends a Scout email (draft) with the ranked list.

### The Board reviews (takes 2 minutes on your phone)

1. Open the Scout email at breakfast.
2. Open `JobAgent/shortlist.md` in Drive.
3. Tick `[x]` next to the jobs you want packages prepared for.
4. Optionally mark some rows `[-]` as "not interested" — these become negative signal for future scoring.
5. If nothing is worth ticking, do nothing — the Applier never runs.

### Routine 2 — Applier (manual trigger only)

Prepares full application packages for the jobs you ticked. Expensive — one quota slot per run.

1. At `claude.ai/code/routines`, click Run now on the Kariyer Ajansı Applier routine.
2. The Applier reads `shortlist.md`, acts only on `[x]` rows (capped at 6 per run).
3. For each ticked job: `cv-tailor` adapts the CV, `cover-letter-writer` drafts the letter, `qa-reviewer` vetoes fabrication or tone drift.
4. `pdf-builder` renders the packages; `drive-state` uploads them to `outputs/<date>/<company>/` and appends to `applied_log` with status `prepared`.
5. Sends the Applier digest email (draft) with PDF links.

### The Board submits (takes 5 minutes)

Open each approved package, review the CV and letter, submit on the company's site. The agent never submits.

## Repo layout

```
kariyer-ajansi/
├── CLAUDE.md                         # standing brief, loaded every run
├── prompts/
│   ├── scout_orchestrator.md         # Routine 1 SOP
│   ├── applier_orchestrator.md       # Routine 2 SOP
│   ├── orchestrator.md               # legacy — replaced by the two above
│   ├── job_hunter.md
│   ├── cv_tailor.md
│   ├── cover_letter_writer.md
│   └── qa_reviewer.md
├── style/
│   ├── voice_samples.md
│   ├── scoring_rubric.md
│   └── cv_template.md
└── .claude/
    ├── agents/
    │   ├── job-hunter.md
    │   ├── cv-tailor.md
    │   ├── cover-letter-writer.md
    │   └── qa-reviewer.md
    └── skills/
        ├── drive-state/SKILL.md
        ├── job-scorer/SKILL.md
        ├── cv-adapter/SKILL.md
        ├── letter-writer/SKILL.md
        ├── pdf-builder/SKILL.md
        ├── shortlist-writer/SKILL.md    # Scout's main output
        └── gmail-digest/SKILL.md        # two modes: scout and applier
```

State does not live in this repo. `master_cv.md`, `preferences.md`, `applied_log.csv`, `shortlist.md`, and the daily `outputs/` live in Google Drive under `JobAgent/`.

## Deployment (two routines, not one)

**Prerequisites** — in `claude.ai/settings/connectors`:
- Google Drive connector: Connected
- Gmail connector: Connected
- GitHub: authorized via Claude Code settings (not in the connectors list)

**Create Routine 1 — Scout:**

At `claude.ai/code/routines` → + New Routine:

- **Name:** `Kariyer Ajansı — Scout`
- **Repositories:** `gokhangemini26/kariyer-ajansi`
- **Model:** Claude Sonnet 4.6
- **Environment:** Default
- **Connectors:** Google Drive, Gmail (toggle everything else off)
- **Trigger:** Schedule → Weekdays → 09:00 → Europe/Istanbul
- **Prompt:**
  ```
  Run the Scout cycle. Read CLAUDE.md first, then follow
  prompts/scout_orchestrator.md exactly. End by writing shortlist.md
  to Drive and creating the Scout email draft. Do not tailor CVs or
  produce packages — that's the Applier's job.
  ```

**Create Routine 2 — Applier:**

Same form, but:

- **Name:** `Kariyer Ajansı — Applier`
- **Repositories:** `gokhangemini26/kariyer-ajansi`
- **Model:** Claude Sonnet 4.6
- **Environment:** Default
- **Connectors:** Google Drive, Gmail (toggle everything else off)
- **Trigger:** API (no schedule — manual trigger only)
- **Prompt:**
  ```
  Run the Applier cycle. Read CLAUDE.md first, then follow
  prompts/applier_orchestrator.md exactly. Read shortlist.md from
  Drive and process only [x] ticked rows. End by creating the
  Applier digest email draft.
  ```

For the Applier, you can configure the API trigger but you'll most often hit "Run now" from the Routine's detail page after ticking jobs in shortlist.md.

## Calibration

The three files you edit most often:

- `style/scoring_rubric.md` — adjust thresholds when the Scout's shortlist misses the mark.
- `style/voice_samples.md` — replace the calibration drafts with real cover letters.
- `preferences.md` in Drive — tighten target companies and deal-breakers as the search clarifies.

## Usage budget

Pro plan: 5 routine runs per day. Budget:

- Scout: 1 run/weekday = 5 runs/week used.
- Applier: ~1–3 runs/week in practice, depending on how often good jobs show up.

At peak the combined budget is 5–8 runs/week, comfortably within quota. If the Applier becomes a daily need, consider either upgrading to Max or narrowing `preferences.md` further to reduce volume.

## Governance

Five rules at the top of `CLAUDE.md`. Short version: never submit, never fabricate, never exceed run budget, never apply twice, always pause at the Gmail draft for human review.
