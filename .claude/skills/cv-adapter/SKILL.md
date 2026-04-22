---
name: cv-adapter
description: Produce a tailored CV in Markdown given a job posting and master_cv.md. Reorders bullets to match the job's top requirements, selects which roles get more or less emphasis based on the track, and adds the AI Transformation Projects section for Track B roles. Never fabricates — every claim traces to master_cv.md.
---

# cv-adapter

Core skill for the cv-tailor subagent. Converts master_cv.md into a role-specific tailored CV.

## Input

- `master_cv_markdown`: full content of master_cv.md as string.
- `job_post`: dict with `company`, `role`, `description_text`, `track` (A or B).
- `scoring_rationale`: the one-line rationale from the Hunter (gives hint about what to emphasize).

## Procedure

1. **Parse requirements.** Read the job description. Extract the 5–7 hardest requirements. Rank them by prominence in the posting.

2. **Match bullets.** For each requirement, identify the 1–3 bullets in `master_cv.md` that best match. Build a weighted list.

3. **Rewrite Profile paragraph.**
   - Track A: 3–5 sentences emphasizing operational scope, supplier network, 2–3 hardest metrics from `anchor_metrics`. No AI mention unless job post mentions digital tools.
   - Track B: 3–5 sentences opening with the rare combination (20+ years apparel + hands-on AI building). Name one or two concrete AI projects. Reference operations as credibility.

4. **Track B only: insert AI Transformation Projects section.** Pull 3–4 projects from the relevant block in master_cv.md. One line each, include stack.

5. **Reorder bullets within each role.** Top bullets = most job-relevant. Drop bullets that don't serve the job, but keep roles at minimum 2 bullets so they don't look empty.

6. **Compress older roles.** H&M, Sarar, Beretti → 2–4 bullets each for most jobs. Zegna and Collezione → 5–7 bullets each.

7. **Preserve everything structural.** Section order, section names, dates, company names, metrics (verbatim), skills (only those in master_cv.md), languages (never upgrade).

## Output

Full Markdown content following `style/cv_template.md`. Typical length 800–1100 words, rendering to 1.5–2 pages.

## Self-check before returning

- Every metric in output appears in master_cv.md verbatim.
- Every employer named is in master_cv.md.
- No skill claimed that isn't in master_cv.md Skills block.
- Italian is B1 working toward B2 (not "fluent").
- English is professional working (not "native").
- The Profile paragraph visibly addresses at least 2 of the job's top 5 requirements.
- Track A profile is operations-led. Track B profile names the rare combination.

If any check fails, fix before returning. The QA Reviewer will catch it otherwise and the package gets delayed.
