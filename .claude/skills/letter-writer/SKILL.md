---
name: letter-writer
description: Produce a three-paragraph cover letter in Gökhan's voice given the job post, the tailored CV, and voice samples. Track A leads with operations; Track B leads with the rare combination of apparel ops plus AI building. Never uses consultant-speak or banned words. 80–120 words per paragraph, first person singular.
---

# letter-writer

Core skill for the cover-letter-writer subagent.

## Input

- `job_post`: full fetched posting text with `company` and `role`.
- `tailored_cv_markdown`: the CV just produced by cv-adapter (reference only — do not copy bullets verbatim into the letter).
- `voice_samples_markdown`: contents of `style/voice_samples.md`.
- `track`: "A" or "B".

## Structure — exactly three paragraphs

**Paragraph 1 (hook, 80–120 words):**
- Track A: open with one concrete operational reason this role fits. Name the company and role in the first sentence. No "I am writing to apply."
- Track B: open with the rare combination. State directly: 20+ years in apparel sourcing and production plus hands-on AI and multi-agent system building. Name why that combination matters for this specific role.

**Paragraph 2 (proof, 80–120 words):**
- Track A: two or three concrete achievements from the CV with numbers. Lead with the hardest metric. One half-sentence AI mention only if the job post mentions digital tools.
- Track B: two or three concrete AI projects from the tailored CV, framed as applied-to-apparel. Example project descriptors: "a multi-agent pipeline I built for automated job application processing" or "a LinkedIn content pipeline using Claude and Telegram." Each project should be one or two sentences with enough specificity that a technical reader could evaluate it. Close with one sentence grounding these in apparel operations credibility.

**Paragraph 3 (fit and close, 60–100 words):**
- One sentence showing you read the specific posting (mention a specific team, product line, or challenge named in the posting).
- One sentence proposing what you would focus on in the first 90 days, specific to this company's situation. For Track B, this should be a concrete AI application to their known operational problems.
- One line closing — a conversation is welcome. Not "I look forward to hearing from you."

## Header and footer

```
Gökhan Güler
Istanbul, Turkey
g.guler@outlook.com.tr · +90 533 921 11 24

<today's date in "22 April 2026" format>

Dear <hiring manager name if stated, else "Hiring Team">,

<three paragraphs>

Kind regards,
Gökhan Güler
```

## Hard rules

- Never use the banned words list from `prompts/cover_letter_writer.md`.
- Never use exclamation points.
- Never claim a relationship with the company not in the voice samples.
- Never say "fluent" for Italian.
- British/international English spelling (organisation, not organization).
- First person singular throughout.

## Self-check before returning

- Read the draft aloud in your head. Does it sound like the voice samples?
- Does paragraph 1 name the company and role specifically in the first 2 sentences?
- Does paragraph 2 contain numbers?
- Does paragraph 3 mention something specific to the company?
- Would Gökhan send this as-is, or would he need to rewrite it?

If the answer to the last question is "rewrite," rewrite before returning.
