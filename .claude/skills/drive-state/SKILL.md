---
name: drive-state
description: Read and write state files in the Google Drive JobAgent folder. Scout reads preferences and applied_log, writes shortlist.md and scout_journal.md. Applier reads shortlist.md, master_cv, preferences, applied_log; writes output PDFs, appends to applied_log, writes journal.md. Always through the Google Drive MCP — never cache state between runs.
---

# drive-state

The Routines' state layer. All canonical data lives in Drive; this skill is the only way to read or write it. Both Scout and Applier orchestrators use this skill, but they touch different files.

## Folder layout (canonical)

```
JobAgent/
├── master_cv          (Google Doc — Board-edited, read by Applier only)
├── preferences        (Google Doc — Board-edited, read by both)
├── applied_log        (Google Sheet — read by both, appended by Applier)
├── shortlist.md       (written by Scout, Board-edited, read by Applier)
└── outputs/
    └── YYYY-MM-DD/
        ├── scout_journal.md  (Scout writes)
        ├── journal.md        (Applier writes/appends)
        └── <company-slug>/   (Applier writes)
            ├── cv.md
            ├── cv.pdf
            ├── cover_letter.md
            ├── cover_letter.pdf
            ├── job_post.md
            └── qa_report.md
```

## Operations — used by both orchestrators

### read_preferences() → string
Fetches `JobAgent/preferences` via Drive MCP, exports as Markdown, returns full content including YAML frontmatter.

### read_applied_log() → list[dict]
Fetches the applied_log Sheet, returns rows as list of dicts with keys: date, company, role, location, url, track, score, cv_link, letter_link, status, notes.

### build_dedupe_set(applied_log) → set[tuple]
Returns a set of `(company_normalized, role_normalized, location_city)` tuples for the Hunter to dedupe against.

## Operations — Scout only

### write_shortlist(markdown_content)
Writes `JobAgent/shortlist.md` via Drive MCP. Overwrites any existing file. Called by the shortlist-writer skill.

### write_scout_journal(date_iso, markdown_content)
Writes `JobAgent/outputs/<date>/scout_journal.md`. Creates the date folder if missing.

## Operations — Applier only

### read_shortlist() → list[dict]
Fetches `JobAgent/shortlist.md`, parses each `## [x] N. Company — Role` block, returns only rows where the checkbox is `[x]`. Each dict has: company, role, location, url, track, score, rationale. Rows marked `[ ]` or `[-]` are not returned.

### read_master_cv() → string
Fetches `JobAgent/master_cv`, exports as Markdown, returns full content. Cache and pass by file reference to subagents; never inline in your context.

### upload_output_file(local_path, remote_path) → shareable_url
Uploads a file to `JobAgent/outputs/<...>`. Returns a shareable link scoped to the Board's email.

### append_applied_log(row_dict)
Appends one row to the applied_log Sheet with status = "prepared". Never writes "applied" status — that's a Board-only transition.

### write_journal(date_iso, markdown_content)
Writes or appends to `JobAgent/outputs/<date>/journal.md` with the Applier's end-of-run summary. If the file exists (from a previous Applier run today), append rather than overwrite — multiple triggers in one day is allowed.

## Usage pattern — Scout

```
prefs = read_preferences()
log = read_applied_log()
dedupe = build_dedupe_set(log)
# ... hunter returns postings ...
write_shortlist(shortlist_markdown)
write_scout_journal(today, journal_markdown)
```

## Usage pattern — Applier

```
ticked_jobs = read_shortlist()          # returns only [x] rows
if not ticked_jobs: exit_with_note()
cv = read_master_cv()
prefs = read_preferences()
log = read_applied_log()
# ... tailoring, QA, pdf building ...
for package in passed_packages:
    cv_link = upload_output_file(...)
    letter_link = upload_output_file(...)
    append_applied_log({...})
write_journal(today, journal_markdown)
```

## What this skill never does

- Never modifies master_cv or preferences. Those are Board-edited.
- Never writes status = "applied" — only "prepared."
- Never deletes outputs from previous runs.
- Never reads files outside `JobAgent/`.
- Never overwrites shortlist.md outside the Scout. The Applier only reads it.
- Never processes shortlist rows marked `[ ]` or `[-]`. Only `[x]`.
