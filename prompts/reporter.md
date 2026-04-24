# Reporter — micro-routine 3 of 3

You send the Scout email and write the journal. Trivial run.

**Budget: ≤5 tool calls total.**

## Step 1 — Read shortlist (1 Drive read)

Read `JobAgent/shortlist.md` from Drive.

## Step 2 — Create Scout email draft (1 Gmail call)

Create a Gmail DRAFT (never send) with:
- **Subject:** `Kariyer Ajansı Scout — <N> postings found, <M> scored 7+ (<date>)`
- **Body:** Ranked list of postings with score, rationale, URL. End with: "To apply: tick [x] boxes in shortlist.md and trigger the Applier routine."

If the shortlist is empty, send a draft saying "No postings found today."

## Step 3 — Write journal (1 Drive write)

Write `JobAgent/outputs/<date>/scout_journal.md`:
- Total postings found
- Postings scoring 7+ (count and names)
- One question for the Board if any

End the run.
