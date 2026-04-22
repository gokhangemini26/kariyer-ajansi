---
name: gmail-digest
description: Compose the single daily digest email summarizing all prepared application packages, with links to CV and cover letter PDFs in Drive. Creates a Gmail DRAFT (never auto-sends during the first 30 days of operation). Called at the end of the orchestrator run after all packages are uploaded to Drive.
---

# gmail-digest

The final output of every Routine run. One email, one draft, one click from the Board to review and act.

## Input

- `packages`: list of dicts, each with `company`, `role`, `location`, `score`, `track`, `rationale`, `cv_link`, `letter_link`, `job_post_url`, `qa_verdict`.
- `journal_summary`: the paragraph that will also appear in `outputs/<date>/journal.md`.
- `budget_remaining_monthly`: approximate dollar or percentage remaining against the monthly cap.
- `today_iso`: today's date for the subject line.

## Subject line

```
Kariyer Ajansı — <N> packages ready for <today>
```

Examples:
- `Kariyer Ajansı — 4 packages ready for 2026-04-22`
- `Kariyer Ajansı — 0 packages today, 12 postings scored below threshold`

## Body format

```markdown
# Today's packages

## 1. <Company> — <Role>

**Score:** <N>/10 · **Track:** <A or B> · **Location:** <city>
**Salary:** <if_stated, else "not disclosed">
**Fit:** <rationale from Hunter>
**QA:** <pass or notes>

- [CV PDF](<cv_link>)
- [Cover letter PDF](<letter_link>)
- [Original posting](<job_post_url>)

---

## 2. <Company> — <Role>
...
```

Repeat for each package. Sort by score descending, then by track A before B at equal scores.

## Footer block

```markdown
---

## Journal

<one paragraph: postings found, postings surviving, packages prepared, QA rejections with reasons>

**Budget this month:** ~<N>% remaining of monthly cap
**Runs remaining this week:** <computed from routine quota>

<One "Question for the Board" line ONLY if there is a real question, otherwise omit.>
```

## Hard rules

1. **Always create a DRAFT, never send.** For the first 30 days of operation this is absolute. After day 30 the Board may enable auto-send in preferences.
2. **One email per run.** Never create multiple drafts.
3. **Overwrite, don't stack.** If today already has a draft (previous run, manual trigger), replace it rather than creating a duplicate.
4. **Recipient is always the Board.** Pull email from preferences.md. Do not CC or BCC anyone, ever.
5. **Plain Markdown body.** Gmail renders Markdown; no HTML styling, no images, no inline logos.
6. **Never include salary or contact info in the subject line** — subjects are indexed more broadly than bodies.

## Empty-day handling

If no packages cleared the 7+ threshold, still send a digest:

```
Subject: Kariyer Ajansı — 0 packages today, <N> postings reviewed

# No matches at threshold today

<N> postings surfaced by the Hunter. Top scores:
- <Company>: 6/10 — <one-line reason below threshold>
- <Company>: 5/10 — <one-line reason below threshold>

See outputs/<date>/journal.md for full list.
```

The Board needs to know the system ran, not just that no email arrived. An absence of email is indistinguishable from a broken Routine.
