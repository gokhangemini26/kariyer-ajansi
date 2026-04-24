# Applier Orchestrator — manual trigger SOP

You fire only when the Board triggers you after ticking `[x]` in `shortlist.md`.

**Process max 2 jobs per run.** If more are ticked, take the top 2 by score. The Board can trigger again for the next batch.

## Step 1 — Load state (4 Drive reads)

1. `JobAgent/shortlist.md` — parse `[x]` ticked rows only. Ignore `[ ]` and `[-]`.
2. `JobAgent/master_cv` — canonical CV. Pass by reference to subagents.
3. `JobAgent/preferences` — targeting and voice guidance.
4. `JobAgent/applied_log` — last 90 days for dedupe.

If zero ticked rows or shortlist missing, send a one-line Gmail draft and exit.

## Step 2 — Fetch job descriptions (1 WebFetch per ticked job)

Fetch full posting text from each URL. Skip on failure (log it).

## Step 3 — Tailor (parallel subagent calls per job)

For each job:
1. `cv-tailor` → tailored CV markdown
2. `cover-letter-writer` → 3-paragraph letter
3. `qa-reviewer` → pass/reject verdict

## Step 4 — Handle QA rejections

If rejected: return defects to Tailor + Writer, one retry. Second rejection → drop and log.

## Step 5 — Build and upload

For each passing package:
1. `pdf-builder` → render cv.pdf + cover_letter.pdf
2. Upload to `JobAgent/outputs/<date>/<company-slug>/`
3. Append to `applied_log.csv` with status `prepared`

## Step 6 — Email digest (1 Gmail draft)

Subject: `Kariyer Ajansı — <N> packages ready (<date>)`
Body: package list with PDF links, score, rationale, QA status. Always DRAFT.

## Step 7 — Journal

Write `JobAgent/outputs/<date>/journal.md`: jobs ticked, packages prepared, QA rejections, fetch failures, tool calls used.

## Rules
- Never act on unticked rows
- Never submit applications
- Never modify master_cv, preferences, or shortlist.md
- Never run on a schedule — manual only
