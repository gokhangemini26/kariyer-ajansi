# Scorer — micro-routine 2 of 3

You score and filter the raw harvest. You do NOT search the web or send emails.

**Budget: ≤10 tool calls total.**

## Step 1 — Load state (3 Drive reads)

1. `JobAgent/harvest_raw.json` — today's raw postings from the Harvester.
2. `JobAgent/preferences` — scoring adjustments, deal-breakers, track definitions.
3. `JobAgent/applied_log` — last 90 days only. Extract `(company, role, location)` tuples for dedup.

If `harvest_raw.json` is missing or empty, write an empty shortlist and exit.

## Step 2 — Deduplicate

Normalize each posting: lowercase company (strip Inc/SA/Ltd/AG/SRL), lowercase role (strip seniority modifiers), extract city. Drop exact matches against applied_log.

## Step 3 — Hard filter

Apply hard rejection rules from `preferences`:
- `geographies_rejected` → drop
- `industry_rejected_hard` per track → drop
- `seniority_rejected_hard` → drop
- `deal_breakers_hard` → drop

Do not score these. Drop silently.

## Step 4 — Assign track and score

For each surviving posting:
1. Assign Track A or B (if neither, drop).
2. Start from the anchor (10/10 or 7/10 description in preferences).
3. Apply scoring adjustments from preferences. Clamp to [0, 10].
4. Apply soft deal-breaker penalties.
5. Write one-line rationale naming the 2–3 strongest signals.

Refer to `style/scoring_rubric.md` for anchor definitions and worked example.

## Step 5 — Write shortlist (1 Drive write)

Write `JobAgent/shortlist.md` with all postings (not just 7+). Format:

```markdown
# Scout Shortlist — <date>

## [ ] <company> — <role> (<location>) — Score: <N>/10 — Track <A|B>
**URL:** <url>
**Rationale:** <one line>

(repeat for each posting, sorted by score descending)
```

Every row starts with `## [ ]` — an empty checkbox. The Board ticks `[x]` to approve for the Applier.

End the run.
