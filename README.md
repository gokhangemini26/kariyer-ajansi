# Applier Branch — README

This branch powers the **Applier Routine** of the Kariyer Ajansı job-application agent. The Scout micro-routines live on the `scout` branch.

## What the Applier does

Takes jobs ticked `[x]` by the Board in `shortlist.md` and produces:
- Tailored CV (Markdown → PDF)
- Cover letter (Markdown → PDF)
- QA report
- Gmail digest draft with PDF links

**Max 2 jobs per run** to fit Pro plan token limits.

## File structure (this branch)

```
kariyer-ajansi/
├── CLAUDE.md                              # Applier-specific brief
├── prompts/
│   ├── applier_orchestrator.md            # Main SOP
│   ├── cv_tailor.md                       # CV tailoring rules
│   ├── cover_letter_writer.md             # Letter writing rules
│   └── qa_reviewer.md                     # QA audit rules
├── style/
│   ├── scoring_rubric.md                  # Reference for track logic
│   ├── voice_samples.md                   # 1 calibration sample
│   └── cv_template.md                     # Structure for PDF builder
└── .claude/
    ├── agents/
    │   ├── cv-tailor.md
    │   ├── cover-letter-writer.md
    │   └── qa-reviewer.md
    └── skills/
        ├── cv-adapter/SKILL.md
        ├── letter-writer/SKILL.md
        ├── pdf-builder/SKILL.md
        ├── drive-state/SKILL.md
        └── gmail-digest/SKILL.md
```

## Deployment

At `claude.ai/code/routines`:

- **Repo:** gokhangemini26/kariyer-ajansi (branch: `applier`)
- **Model:** Claude Sonnet 4.6
- **Connectors:** Google Drive, Gmail
- **Trigger:** Manual (API / "Run now")
- **Prompt:** `Read CLAUDE.md, then follow prompts/applier_orchestrator.md exactly. Process max 2 ticked jobs.`

## Token budget

| Component | Est. tokens |
|---|---|
| CLAUDE.md + orchestrator + prompts | ~6k |
| Agents (3) | ~4k |
| Skills (5) | ~6k |
| Drive files (shortlist, master_cv, preferences) | ~8k |
| Tailoring work (2 jobs) | ~8k |
| **Total** | ~32k |

Fits within Pro plan's ~40-45k token window. Uses 1-2 of the remaining daily routine runs.
