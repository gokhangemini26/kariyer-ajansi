---
name: pdf-builder
description: Render tailored CV Markdown and cover letter Markdown into polished PDF files. Wraps the public pdf and docx skills. Preserves the template structure from style/cv_template.md. Used after QA approval, before the gmail-digest skill composes the digest.
---

# pdf-builder

Converts Markdown packages to PDF files ready for download by the Board.

## Input

- `cv_markdown_path`: local path to `cv.md`.
- `letter_markdown_path`: local path to `cover_letter.md`.
- `output_dir`: local directory where PDFs should land (typically `outputs/<date>/<company-slug>/`).

## Procedure

1. **Render CV.** Use the public `pdf` skill (or `docx` skill → PDF) to convert `cv.md` into `cv.pdf`. Apply these settings:
   - Page size: A4.
   - Margins: 2cm all sides.
   - Font: a clean sans-serif at 10.5pt body, 18pt name heading, 13pt section headings.
   - Line spacing: 1.15.
   - Bullet indent: single level, no fancy glyphs — plain dots or hyphens.
   - No color accents (the Tailor should not have added any, but enforce here).
   - No photo.

2. **Render cover letter.** Same page settings. 11pt body. The letter is plain prose — no bullets, no headings beyond the date and greeting.

3. **Filename convention:**
   - `Gokhan_Guler_CV_<CompanySlug>.pdf`
   - `Gokhan_Guler_CoverLetter_<CompanySlug>.pdf`

4. **Verify render.** Open the generated PDF metadata to confirm page count. CV should be 1–2 pages. Cover letter should be 1 page. If either exceeds the limit, return an error to the orchestrator with the actual page count — do not silently ship a 3-page CV.

5. **Return paths.** Local paths of the two generated PDFs. The orchestrator passes them to the drive-state skill for upload.

## Failure modes

- If the public `pdf` skill is unavailable, fall back to `docx` → PDF via manual export, but warn in the journal.
- If the rendered PDF exceeds page budget, do not ship — return error and let the orchestrator decide (typically dropping the posting for today).
- Never ship a PDF with broken formatting. Better to delay a package to tomorrow than to send a broken CV to a target company.

## What this skill never does

- Never edits the Markdown content — only converts.
- Never adds a header, footer, or logo.
- Never adds a photo.
- Never embeds links as footnotes at the bottom. Plain body text with inline URLs only.
