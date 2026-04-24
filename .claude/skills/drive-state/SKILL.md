---
name: drive-state
description: Read/write state files in Google Drive JobAgent folder via Drive MCP.
---

# drive-state — Applier operations

## Folder layout
```
JobAgent/
├── master_cv       (Google Doc, read-only)
├── preferences     (Google Doc, read-only)
├── applied_log     (Google Sheet, read + append)
├── shortlist.md    (read ticked [x] rows only)
└── outputs/YYYY-MM-DD/<company-slug>/
    ├── cv.pdf, cover_letter.pdf, job_post.md, qa_report.md
    └── journal.md
```

## Operations
- `read_shortlist()` → parse only `[x]` rows, return list of dicts
- `read_master_cv()` → export as Markdown, pass by reference to subagents
- `read_preferences()` → export as Markdown
- `read_applied_log()` → last 90 days, return list of dicts
- `upload_output_file(local, remote)` → shareable link
- `append_applied_log(row)` → status = "prepared" only
- `write_journal(date, content)` → append if exists

## Rules
- Never modify master_cv or preferences
- Never write status = "applied" (Board-only)
- Never delete previous outputs
- Never process `[ ]` or `[-]` rows
