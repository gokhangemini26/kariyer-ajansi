---
name: gmail-digest
description: Compose the Gmail draft summarizing run output. Two modes: "scout" produces a simple ranked list of today's postings with a note to tick boxes in shortlist.md. "applier" produces the package digest with links to CV and cover letter PDFs. Always creates a DRAFT for the first 30 days of operation. Called at the end of each orchestrator run.
---

# gmail-digest

Final output of every Routine run. Two modes, chosen by the caller.

## Mode: scout

Used by the Scout Routine. Called with the Hunter's full output (up to 10 postings, all scores).

### Input

- `postings`: the full JSON array from the job-hunter subagent.
- `today_iso`: today's date.
- `mode`: "scout"

### Subject line

```
Kariyer Ajansı Scout — <N> postings, <M> above threshold (<today_iso>)
```

### Body format

```markdown
# Scout results — <today_iso>

<M> of <N> postings cleared the 7+ threshold. Full list:

## 1. <Company> — <Role> — <score>/10

**Track:** <A or B> · **Location:** <city>
**Salary:** <if stated, else "not disclosed">
**Fit:** <rationale>
**Link:** <url>

---

## 2. ...
```

### Footer

```markdown
---

## To apply to any of these

1. Open `JobAgent/shortlist.md` in Drive.
2. Tick `[x]` next to the jobs you want packages prepared for.
3. At claude.ai/code/routines, click Run now on the Kariyer Ajansı Applier routine.
4. The Applier will produce CV and cover letter PDFs and send a second email within ~10 minutes.

Mark boring rows `[-]` to tell the Hunter to deprioritize similar postings in future.
```

## Mode: applier

Used by the Applier Routine. Called after packages are prepared.

### Input

- `packages`: list of dicts, each with company, role, location, score, track, rationale, cv_link, letter_link, job_post_url, qa_verdict.
- `journal_summary`: the paragraph also in journal.md.
- `today_iso`: today's date.
- `mode`: "applier"

### Subject line

```
Kariyer Ajansı — <N> packages ready for <today_iso>
```

### Body format

```markdown
# Today's packages

## 1. <Company> — <Role>

**Score:** <N>/10 · **Track:** <A or B> · **Location:** <city>
**Salary:** <if stated, else "not disclosed">
**Fit:** <rationale>
**QA:** <pass or notes>

- [CV PDF](<cv_link>)
- [Cover letter PDF](<letter_link>)
- [Original posting](<job_post_url>)

---

## 2. ...
```

Sort by score descending, ties broken by Track A before Track B.

### Applier footer

```markdown
---

## Journal

<journal_summary>

<One "Question for the Board" line ONLY if there is a real question, otherwise omit.>
```

## Hard rules (both modes)

1. **Always create a DRAFT, never send.** Absolute for the first 30 days. After day 30 the Board may enable auto-send in preferences.
2. **One email per run.** If today already has a draft of the same mode, replace it rather than stacking.
3. **Recipient is always the Board.** Pull email from preferences.md. Never CC, never BCC.
4. **Plain Markdown body.** Gmail renders Markdown; no HTML styling, no images.
5. **Never include salary or contact info in the subject line.**

## Empty-day handling

### Scout empty day
```
Subject: Kariyer Ajansı Scout — 0 postings today

# No postings found

Hunter returned 0 candidates today. Hard-rejected: <N>.

If this happens three days in a row, consider loosening preferences.md.
```

### Applier empty day (no ticked jobs)
```
Subject: Kariyer Ajansı Applier — nothing ticked

No rows ticked [x] in today's shortlist.md. Applier exited without work.

To prepare packages, tick boxes in shortlist.md and trigger Applier again.
```

Empty-day emails still fire. The Board needs to know the system ran.
