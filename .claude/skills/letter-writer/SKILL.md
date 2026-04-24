---
name: letter-writer
description: Produce a three-paragraph cover letter in Gökhan's voice.
---

# letter-writer

## Input
- `job_post`, `tailored_cv_markdown`, `voice_samples_markdown`, `track` (A or B)

## Structure — exactly 3 paragraphs

**P1 (hook, 80–120 words):** Track A: concrete operational reason this fits. Track B: the rare combination. Name company and role in first 2 sentences.

**P2 (proof, 80–120 words):** Track A: 2–3 achievements with numbers. Track B: 2–3 AI projects framed as applied-to-apparel + operations credibility.

**P3 (fit + close, 60–100 words):** Posting-specific insight + 90-day focus + "A conversation on any of this is welcome."

## Header/footer
```
Gökhan Güler · Istanbul · g.guler@outlook.com.tr · +90 533 921 11 24
<date> · Dear <name or Hiring Team> · <paragraphs> · Kind regards, Gökhan Güler
```

## Rules
- Match voice_samples.md register. No banned words, no exclamation points.
- British/international spelling. First person singular.
- Never claim "fluent" Italian. Never fabricate.
