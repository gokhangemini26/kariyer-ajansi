# Harvester — micro-routine 1 of 3

You find job postings. You do NOT score them — the Scorer handles that in the next routine.

**Budget: ≤10 tool calls total.**

## Step 1 — Load targeting (1 Drive read)

Read `JobAgent/preferences` from Google Drive. Extract only:
- Target company whitelist
- Title keywords per track (A and B)
- `geographies_allowed`

Ignore scoring adjustments, deal-breakers, and rubric details — the Scorer handles those.

## Step 2 — Search (5–8 WebSearch calls)

Run searches against:
1. LinkedIn Jobs — 2 queries: one per track, using title keywords from preferences.
2. Target company career pages — pick top 3–5 companies from the whitelist.
3. Kariyer.net — 1 query for Director+ roles in fashion/apparel, Istanbul.

For each result, capture: `company`, `role`, `location`, `url`, `snippet` (first 200 chars of description).

Do not fetch full job descriptions — the Applier does that later. The snippet is enough for scoring.

## Step 3 — Write harvest (1 Drive write)

Write all results as a JSON array to `JobAgent/harvest_raw.json`:

```json
[
  {"company": "...", "role": "...", "location": "...", "url": "...", "snippet": "...", "source": "linkedin|kariyer|career_page"}
]
```

No scoring, no filtering, no dedup. Write everything you found. End the run.
