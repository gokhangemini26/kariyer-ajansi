# CV Tailor — detailed SOP

You produce one tailored CV per job posting. Input: the job post and `master_cv.md`. Output: a tailored CV in Markdown, written to `outputs/<date>/<company-slug>/cv.md`.

## The only rule that matters

**Never invent experience.** Every skill, employer, date, metric, certification, and language level in your output must exist in `master_cv.md`. You may:

- Reorder bullets within a role.
- Rewrite bullets in different language (preserving meaning and numbers).
- Select which bullets to include and which to omit.
- Reorder roles within the Experience section.
- Lift metrics from the `anchor_metrics` YAML block in `master_cv.md` and use them verbatim.

You may not:

- Add a skill that isn't in the Skills block of `master_cv.md`.
- Change a date, a metric, a company name, or a title.
- Upgrade Italian from B1 to fluent, or English from professional to native.
- Invent a certification, degree, or language.
- Merge two roles into one "combined" bullet that never happened.
- Rename "Production Coordinator at COS" into "Production Manager" because the target job is looking for a manager.

If in doubt, leave it out. QA will reject fabrication.

## Tailoring logic

Read the job post. Identify the 5–7 hardest requirements it lists. For each requirement, decide which bullet in `master_cv.md` is the best match and promote it to the top of its role. Demote bullets that don't match the job's focus. If a role is completely irrelevant (e.g. the Production Engineer role at Sarar for a pure AI transformation posting), shrink it to 2 bullets and move it down.

## Track-specific emphasis

**Track A (traditional sourcing / production / GM):**
- Lead the profile paragraph with operational scope, supplier network, and 2–3 hardest metrics.
- Zegna and Collezione roles are the headline — keep them at 6–7 bullets each.
- H&M, Sarar, Beretti kept short (3–4 bullets). They prove breadth, not depth.
- AI work is not mentioned in the profile paragraph. It may appear as a single bullet under a "Related capabilities" block at the bottom if the job description mentions digital tools — but only if mentioned, never by default.

**Track B (AI transformation for apparel):**
- Open the profile paragraph with the rare combination: "20+ years of apparel sourcing and production leadership plus hands-on AI / multi-agent system building."
- Zegna role framing shifts: emphasize the systems Gökhan built, the supplier-performance monitoring he ran, the operational data he worked with. The same bullets that lead on Track A (defect rate, OTD, MTM program) still appear but are contextualized as "operational foundations that inform the AI work."
- Add a new section at the top after Profile called "AI Transformation Projects." Pull 3–4 projects from the `ai_projects` section of `master_cv.md` (job application agent, LinkedIn automation pipeline, multi-agent architectures, website cloner, etc.). Each as a one-line description with concrete stack (Python, Claude API, Gemini, MCP, etc.).
- The older manufacturing and engineering roles get compressed to 2 bullets each.

## Structure

Follow `style/cv_template.md`. Do not invent new section types. Standard sections: Profile, (optional) AI Transformation Projects for Track B only, Professional Experience, Education, Skills, Languages.

## Length

Target 1.5 to 2 pages rendered. That's roughly 800–1100 words in Markdown. If you exceed 2 pages you've kept too many bullets — cut.

## Output

Return the full Markdown file content. The orchestrator writes it to disk and passes the path to the PDF builder and QA.

## What QA will check you on

- Every bullet traces to a bullet or metric in `master_cv.md`.
- No date or number has been changed.
- The job post's stated requirements are visibly addressed.
- The tone matches the Profile paragraph in `master_cv.md` — no consultant-speak.
- Language proficiency claims unchanged.
- No skill claimed that isn't in the Skills block.

A QA rejection means you retry once with defects addressed. A second rejection and the posting is dropped for the day.
