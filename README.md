# Kariyer Ajansı — Scout Branch

This branch powers the **three Scout micro-routines** of the Kariyer Ajansı job-application agent. The Applier lives on the `applier` branch.

## Why separate branches?

Claude Code Routines load **all** files in `.claude/agents/` and `.claude/skills/` at startup. The original monolithic repo loaded ~47k tokens of context before the routine even started working — exceeding the Pro plan's ~40–45k token budget per 5-hour window. Splitting Scout and Applier into separate branches ensures each routine only loads the files it needs.

## Architecture

```
Daily flow:

  09:00 Harvester ──→ harvest_raw.json (Drive)
  09:15 Scorer    ──→ shortlist.md     (Drive)
  09:30 Reporter  ──→ Gmail draft + journal

  Board reviews shortlist → ticks [x] → triggers Applier (separate branch)
```

### Routine 1a — Harvester (weekdays 09:00)
Searches LinkedIn, Kariyer.net, and target company career pages. Writes raw results to `JobAgent/harvest_raw.json`. No scoring, no subagents. ~12k tokens.

### Routine 1b — Scorer (weekdays 09:15)
Reads harvest, deduplicates against applied_log, scores each posting using the rubric. Writes `JobAgent/shortlist.md`. No web access. ~12k tokens.

### Routine 1c — Reporter (weekdays 09:30)
Reads shortlist, creates Scout email draft, writes journal. ~5k tokens.

## File structure (this branch)

```
kariyer-ajansi/
├── CLAUDE.md                          # Scout-specific brief
├── prompts/
│   ├── harvester.md                   # Micro-routine 1a SOP
│   ├── scorer.md                      # Micro-routine 1b SOP
│   └── reporter.md                    # Micro-routine 1c SOP
├── style/
│   └── scoring_rubric.md              # Compressed rubric (1 example)
└── .claude/
    └── skills/
        ├── shortlist-writer/SKILL.md  # Writes shortlist.md
        └── gmail-digest/SKILL.md      # Scout email draft only
```

## Deployment

At `claude.ai/code/routines`, create 3 routines:

### Harvester
- **Repo:** gokhangemini26/kariyer-ajansi (branch: `scout`)
- **Model:** Claude Sonnet 4.6
- **Connectors:** Google Drive
- **Schedule:** Weekdays 09:00 Europe/Istanbul
- **Prompt:** `Read CLAUDE.md, then follow prompts/harvester.md exactly.`

### Scorer
- **Repo:** gokhangemini26/kariyer-ajansi (branch: `scout`)
- **Model:** Claude Sonnet 4.6
- **Connectors:** Google Drive
- **Schedule:** Weekdays 09:15 Europe/Istanbul
- **Prompt:** `Read CLAUDE.md, then follow prompts/scorer.md exactly.`

### Reporter
- **Repo:** gokhangemini26/kariyer-ajansi (branch: `scout`)
- **Model:** Claude Sonnet 4.6
- **Connectors:** Google Drive, Gmail
- **Schedule:** Weekdays 09:30 Europe/Istanbul
- **Prompt:** `Read CLAUDE.md, then follow prompts/reporter.md exactly.`

## Token budget (Pro plan)

| Routine | Est. tokens | Fits Pro? |
|---|---|---|
| Harvester | ~12k | ✅ |
| Scorer | ~12k | ✅ |
| Reporter | ~5k | ✅ |
| **Daily Scout total** | ~29k | ✅ (across 3 windows) |

Uses 3 of 5 daily routine runs, leaving 2 for the Applier.
