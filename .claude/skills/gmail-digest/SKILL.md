---
name: gmail-digest
description: Create a Gmail DRAFT for Scout results. Never auto-send.
---

## Scout mode only (Applier is on a separate branch)

**Subject:** `Kariyer Ajansı Scout — <N> postings, <M> above threshold (<date>)`

**Body:** Ranked list of postings with score, track, location, salary, rationale, URL. Footer: "To apply: tick [x] in shortlist.md and trigger the Applier routine."

**Rules:**
- Always DRAFT, never send
- One email per run — replace if duplicate
- Plain Markdown body
- If 0 postings: subject says "0 postings today", body explains and suggests loosening preferences
