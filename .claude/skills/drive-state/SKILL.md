---
name: drive-state
description: Read and write state files in the Google Drive JobAgent folder. Use at the start of every run to load master_cv, preferences, and applied_log. Use at the end to append new rows to applied_log and upload output PDFs. Always goes through the Google Drive MCP — never cache state between runs.
---

# drive-state

The Routine's state layer. All canonical data lives in Drive; this skill is the only way to read or write it.

## Folder layout (canonical)

```
JobAgent/
├── master_cv         (Google Doc)
├── preferences       (Google Doc)
├── applied_log       (Google Sheet)
└── outputs/
    └── YYYY-MM-DD/
        └── <company-slug>/
            ├── cv.md
            ├── cv.pdf
            ├── cover_letter.md
            ├── cover_letter.pdf
            ├── job_post.md
            └── qa_report.md
```

## Operations

### read_master_cv() → string
Fetches `JobAgent/master_cv` via Drive MCP, exports as Markdown, returns full content. Cache the return value and pass by file reference to subagents; never inline in your context.

### read_preferences() → string
Same pattern as master_cv. Returns the preferences doc content including YAML frontmatter.

### read_applied_log() → list[dict]
Fetches the applied_log Sheet, returns rows as list of dicts with keys: date, company, role, location, url, track, score, cv_link, letter_link, status, notes.

### build_dedupe_set(applied_log) → set[tuple]
Returns a set of `(company_normalized, role_normalized, location_city)` tuples for the Hunter to dedupe against.

### upload_output_file(local_path, remote_path) → shareable_url
Uploads a local file (typically a PDF or Markdown) to the specified path under `JobAgent/outputs/`. Returns a shareable link with viewer permissions scoped to the Board's email.

### append_applied_log(row_dict)
Appends one row to the applied_log Sheet. Always with status = "prepared" — this skill does not write "applied" status.

### write_journal(date_iso, markdown_content)
Writes `JobAgent/outputs/<date>/journal.md` with the orchestrator's end-of-run summary.

## Usage pattern

At run start:

```
cv = read_master_cv()
prefs = read_preferences()
log = read_applied_log()
dedupe = build_dedupe_set(log)
```

At run end:

```
for package in packages:
    cv_link = upload_output_file(package.cv_pdf, f"outputs/{today}/{slug}/cv.pdf")
    letter_link = upload_output_file(package.letter_pdf, f"outputs/{today}/{slug}/cover_letter.pdf")
    append_applied_log({...})

write_journal(today, journal_markdown)
```

## What this skill never does

- Never modifies master_cv or preferences. Those are Board-edited.
- Never writes status = "applied" — only "prepared."
- Never deletes outputs from previous runs.
- Never reads files outside `JobAgent/`.
