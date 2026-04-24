---
name: cv-adapter
description: Produce a tailored CV from master_cv.md for a specific job posting.
---

# cv-adapter

## Input
- `master_cv_markdown`, `job_post` (with company, role, description, track), `scoring_rationale`

## Procedure
1. Extract 5–7 hardest requirements from job post
2. Match to master_cv bullets, build weighted list
3. Rewrite Profile: Track A → operations-led; Track B → rare combination + AI
4. Track B only: insert AI Transformation Projects section (3–4 from master_cv)
5. Reorder bullets per job relevance, keep ≥2 per role
6. Compress older roles (H&M/Sarar/Beretti: 2–4 bullets; Zegna/Collezione: 5–7)

## Output
Full Markdown per `style/cv_template.md`. 800–1100 words, 1.5–2 pages.

## Self-check
- Every metric, employer, skill, date matches master_cv.md verbatim
- Italian = B1→B2, English = professional, never upgraded
- Profile addresses ≥2 top job requirements
- Track A = operations-led, Track B = rare combination
