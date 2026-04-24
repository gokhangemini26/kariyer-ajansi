---
name: shortlist-writer
description: Write the daily shortlist.md file to Google Drive — a human-editable Markdown file the Board edits by ticking checkboxes to approve which jobs the Applier should process. Called by the Scout orchestrator after the job-hunter returns its scored list. Overwrites the file each day.
---

# shortlist-writer

The Scout's main output. Writes `JobAgent/shortlist.md` in Drive in a format the Board can open on any device and tick `[x]` next to the jobs they want the Applier to prepare packages for.

## Input

- `postings`: the full JSON array from the job-hunter subagent (up to 10 postings, all scores including below-threshold for context).
- `today_iso`: today's date.
- `postings_rejected_count`: number of postings the Hunter dropped on hard filters (for the header note).

## Output file location

`JobAgent/shortlist.md` in Drive. Overwrite the previous day's file — do not stack. The Applier reads only today's file.

## File format

The format is deliberately human-editable Markdown. Every job row starts with `## [ ]` — a GitHub-style checkbox that renders as a tickable box in Google Docs, Drive preview, and most Markdown renderers. The Board ticks boxes on their phone during breakfast.

```markdown
# Shortlist — <today_iso>

Scout found <N> postings, <M> cleared the 7+ threshold.
<postings_rejected_count> hard-rejected before scoring.

**How to use this file:** tick `[x]` next to each job you want the Applier to
prepare a CV + cover letter package for. Save the file. Then trigger the
Applier Routine. Leave `[ ]` to skip.

You can also mark a row with `[-]` to indicate "dismissed — don't surface again"
— the Hunter will use these as extra negative signal in future scoring.

---

## [ ] 1. <Company> — <Role>

**Score:** <N>/10 · **Track:** <A or B> · **Location:** <city>
**Salary:** <if stated, else "not disclosed">
**Fit:** <one-line rationale from Hunter>
**URL:** <url>

---

## [ ] 2. <Company> — <Role>
...
```

Repeat for every posting the Hunter returned, not just those scoring 7+. The Board may want to raise an exception and tick a 6/10 anyway — better to show all 10 than hide the context.

Sort by score descending, ties broken by Track A before Track B.

## Footer block

```markdown
---

## Next steps

1. Tick `[x]` next to jobs you want packages prepared for.
2. Save the file (Drive auto-saves if editing in Google Docs).
3. Trigger the Applier Routine at claude.ai/code/routines → Kariyer Ajansı Applier → Run now.
4. The Applier will produce PDF packages and email you a digest within ~10 minutes.

Quota note: Applier will cap at 6 packages per run to respect usage limits.
If you tick more than 6, the top 6 by score will be processed.
```

## Hard rules

1. **Overwrite daily.** The Scout writes fresh each morning; yesterday's shortlist is gone. This is correct — stale shortlists are worse than missing ones.
2. **All 10 postings get rows, not just 7+.** Context matters; the Board may want to override.
3. **Always include the URL.** The Board may want to open the posting from their phone before ticking.
4. **No editorial softening.** If the Hunter's rationale says "no salary disclosed," include that verbatim — the Board decides what to accept.
5. **Never add a row for a job not in the Hunter's output.** No speculating, no "you should also consider" additions.

## Empty-day handling

If the Hunter returned nothing:

```markdown
# Shortlist — <today_iso>

No postings matched today's filters. Hard-rejected: <N>.

Nothing to tick. If this happens three days in a row, consider loosening
`preferences.md` — the filters may be too tight.
```
