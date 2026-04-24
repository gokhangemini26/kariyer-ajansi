---
name: pdf-builder
description: Render CV and cover letter Markdown into polished A4 PDFs.
---

# pdf-builder

## Input
- `cv_markdown_path`, `letter_markdown_path`, `output_dir`

## Settings
- A4, 2cm margins, clean sans-serif 10.5pt body, 18pt name, 13pt sections
- Line spacing 1.15, plain bullet glyphs, no color, no photo

## Filenames
- `Gokhan_Guler_CV_<CompanySlug>.pdf`
- `Gokhan_Guler_CoverLetter_<CompanySlug>.pdf`

## Verify
- CV: 1–2 pages. Letter: 1 page. If over, return error — never ship overlong.

## Rules
- Never edit Markdown content, only convert
- Never add header/footer/logo/photo
- Fallback to docx→PDF if pdf skill unavailable (warn in journal)
