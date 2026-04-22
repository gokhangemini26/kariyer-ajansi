---
name: job-scorer
description: Apply the scoring rubric from style/scoring_rubric.md to a single job posting and return a score from 0 to 10 plus a one-line rationale. Uses the track-specific modifier lists in preferences.md. Used by the job-hunter subagent to score each candidate posting before returning.
---

# job-scorer

Converts a job posting into a score and a rationale.

## Input

- `posting`: dict with at minimum `company`, `role`, `location`, `description_text` (fetched from the URL), optionally `salary_range` and `reports_to`.
- `preferences`: the parsed YAML and prose from `preferences.md`.
- `track`: "A" or "B" — assigned by the Hunter based on the role family match.

## Procedure

1. **Hard filter check.** If the posting matches any `*_rejected_hard`, `deal_breakers_hard`, or fails the `geographies_allowed` check, return `None` — the Hunter will drop it without logging a score.

2. **Anchor.** Read `style/scoring_rubric.md` anchors. Match the posting to the closest anchor (10/10 or 7/10 template from `preferences.md` for the assigned track).

3. **Modifiers.** Apply the track-specific modifier list from `preferences.md` > `scoring adjustments by track`:
   - Track A modifiers: employer whitelist match (+1), mentions Italy/Turkey/China production (+1), salary disclosed and clears floor (+1), 5+ direct reports (+1), luxury/premium positioning (+1).
   - Track B modifiers: employer whitelist match (+1), apparel industry named (+2), AI/ML/LLM explicitly in scope (+1), budget mentioned (+1), reports to COO/CEO/CTO (+1), fractional with named premium clients (+1).

4. **Soft deal-breakers.** Apply penalties from `preferences.md` > `deal_breakers_soft`.

5. **Clamp** the result to [0, 10].

6. **Rationale.** Write one line naming the 2–3 strongest positive or negative signals. Example: "Luxury menswear + Italy+Turkey scope + 10 reports — Milan not Istanbul."

## Output

```json
{
  "score": 9,
  "rationale": "Luxury menswear + Italy+Turkey scope + 10 reports — Milan not Istanbul",
  "track": "A",
  "modifiers_applied": ["employer_whitelist+1", "italy_turkey+1", "salary+1", "reports+1", "luxury+1", "milan_not_istanbul-1"]
}
```

## When uncertain

Prefer a 6 over a 7. The 7-threshold is the Tailor's gate; being too generous wastes a tailoring cycle. `style/scoring_rubric.md` section "When you're not sure" has the fuller guidance.
