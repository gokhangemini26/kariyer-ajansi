# CV Template — structure the Tailor must preserve

Every tailored CV the Tailor produces must follow this structure. Sections may be reordered only per the explicit Track rules below. Sections may not be added or renamed. The Markdown headings and levels must match exactly so the PDF builder renders consistently.

## Standard structure (Track A default)

```markdown
# Gökhan Güler

**Istanbul, Turkey** · g.guler@outlook.com.tr · +90 533 921 11 24
[linkedin.com/in/gokhan-guler-apparel-sourcing](https://linkedin.com/in/gokhan-guler-apparel-sourcing)

## Profile

<3–5 sentence paragraph, tailored to the job>

## Professional Experience

### <Company> — <Role>
*<Start> – <End> · <City>*

- Bullet 1
- Bullet 2
- Bullet 3
- Bullet 4 (6–7 for Zegna and Collezione, 3–4 for shorter roles)

(repeat for each role in reverse chronological)

## Education

**Ege University** — B.Sc. Textile Engineering · Izmir, Turkey · 2000

## Skills

**Category 1** — skill · skill · skill

**Category 2** — skill · skill · skill

## Languages

- **Turkish** — Native
- **English** — Professional working proficiency
- **Italian** — B1 working toward B2, used daily in Zegna group context
```

## Track B variation

Insert a new section between Profile and Professional Experience:

```markdown
## AI Transformation Projects

- **<Project name>** — one-line description · stack (Python, Claude API, Gemini, MCP, etc.)
- **<Project name>** — one-line description · stack
- **<Project name>** — one-line description · stack
(3–4 projects max)
```

All other sections remain identical. Professional Experience bullets get re-emphasized per track rules in `prompts/cv_tailor.md`, but the section headers do not change.

## Rules for the Tailor

- Header level 1 (#) appears exactly once, for the name.
- Header level 2 (##) is for top-level sections (Profile, Experience, Education, Skills, Languages, AI Transformation Projects for Track B).
- Header level 3 (###) is for individual roles.
- Italic line under each role for dates and location. Always em-dash format.
- Bullets use `-` not `*` or `•`.
- Bullets start with a strong verb (Owned, Led, Ran, Lifted, Shortened, etc.), not a gerund ("Owning...").
- Dates in Month YYYY format (e.g. February 2011).
- City and country in every role header.
- Every metric from `master_cv.md` > `anchor_metrics` that you use must appear verbatim, including the unit.

## What the Tailor never does

- Never adds a new section (no "Achievements," no "Certifications," no "Publications" unless already in master_cv.md).
- Never adds a photo, header image, or color.
- Never renames "Professional Experience" to "Career History" or any variant.
- Never puts Skills before Experience.
- Never drops the Languages section.
- Never writes in first person ("I managed...") — bullets are role-perspective ("Managed..."). Only the Profile paragraph is first person.

This template exists so the PDF builder can trust the structure. Breaking it means broken PDFs.
