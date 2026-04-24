---
name: gmail-digest
description: Create Gmail DRAFT with prepared package links. Never auto-send.
---

## Applier mode only (Scout is on a separate branch)

**Subject:** `Kariyer Ajansı — <N> packages ready (<date>)`

**Body:** For each package: company, role, score, track, location, salary, rationale, QA status, links to CV PDF and cover letter PDF, original posting URL. Footer: journal summary.

**Rules:**
- Always DRAFT, never send
- One email per run — replace if duplicate
- Recipient from preferences.md, no CC/BCC
- Plain Markdown body
- If nothing ticked: `Subject: Kariyer Ajansı Applier — nothing ticked`, explain and exit
