# Kariyer Ajansı

Daily job-application agent for Gökhan Güler. Runs as a Claude Cloud Routine at 09:00 Europe/Istanbul on weekdays.

## What it does

Each weekday morning the Routine:

1. Reads state from Google Drive (`master_cv`, `preferences`, `applied_log`).
2. Invokes the `job-hunter` subagent to search LinkedIn, Workable, Greenhouse, Kariyer.net, and target-company career pages.
3. Scores each posting against `style/scoring_rubric.md` using the two-track logic defined in `preferences.md` (Track A: traditional sourcing/production/GM. Track B: AI transformation for apparel).
4. For each posting scoring 7 or higher: the `cv-tailor` produces a role-specific CV, the `cover-letter-writer` drafts a voice-matched letter, the `qa-reviewer` vetoes anything with fabrication or tone drift.
5. The `pdf-builder` renders approved packages to PDF and uploads them to `JobAgent/outputs/<date>/<company>/` in Drive.
6. The `gmail-digest` skill composes a single Gmail draft summarizing the day's packages with links.

The Board (Gökhan) reviews the Gmail draft, opens Claude in Chrome, and submits the approved applications. **The Routine never submits.**

## Repo layout

```
kariyer-ajansi/
├── CLAUDE.md                     # standing brief, loaded every run
├── prompts/                      # detailed SOPs each subagent references
│   ├── orchestrator.md
│   ├── job_hunter.md
│   ├── cv_tailor.md
│   ├── cover_letter_writer.md
│   └── qa_reviewer.md
├── style/                        # reference material the subagents read
│   ├── voice_samples.md          # three real cover letters — must be filled in by Gökhan
│   ├── scoring_rubric.md
│   └── cv_template.md
└── .claude/
    ├── agents/                   # subagent definitions (YAML frontmatter + prompt body)
    └── skills/                   # capability bundles the orchestrator can invoke
```

State does **not** live in this repo. `master_cv.md`, `preferences.md`, `applied_log.csv`, and the daily `outputs/` live in Google Drive under `JobAgent/` and are read via the Google Drive MCP each run.

## Deployment

1. Populate `style/voice_samples.md` with 3 real cover letters Gökhan has written.
2. In Google Drive, create the `JobAgent/` folder with Docs `master_cv`, `preferences`, Sheet `applied_log`, subfolder `outputs/`. Paste the contents of the latest `master_cv.md` and `preferences.md` into the respective Docs.
3. At `claude.ai/code/scheduled` (or from Claude Code), create a new Cloud Routine:
   - Repository: `gokhangemini26/kariyer-ajansi`
   - Schedule: `every weekday at 09:00 Europe/Istanbul`
   - Connectors: Google Drive, Gmail
   - Trigger prompt: "Run the daily cycle as specified in prompts/orchestrator.md. Use subagents defined in .claude/agents/. End by creating the Gmail digest draft."
4. Fire one manual run. Read the Gmail draft. Tune `scoring_rubric.md` and `voice_samples.md` based on what you see.

For the first 30 days the digest is always a draft, never auto-sent.

## Calibration

The three files you will edit most often in the first month:

- `style/scoring_rubric.md` — adjust thresholds when the Hunter's top 10 misses the mark.
- `style/voice_samples.md` — the Cover Letter Writer only sounds like you if these samples actually sound like you.
- `preferences.md` (in Drive) — as the search clarifies what you want, tighten the target company lists and the deal-breakers.

## Governance

See the five rules at the top of `CLAUDE.md`. The short version: never submit, never fabricate, never exceed budget without escalation, never apply twice, always pause at the Gmail draft for human review.
