# Scoring Rubric — how the Hunter converts a posting to a number

The Hunter returns a 0–10 score for each posting plus a one-line rationale. This file defines what the numbers mean and how to compute them.

## Anchors

- **10** — The job I stop looking for. Matches the 10/10 description in `preferences.md` for the relevant track.
- **9** — Missing one element of a 10 (e.g. right role, right company, location 2nd choice).
- **8** — Strong fit, worth tailoring, but a visible gap (e.g. company is mid-premium not luxury, or reports-to is unclear).
- **7** — Threshold for tailoring. Meets the 7/10 description in `preferences.md`. Below this, the Tailor does not get involved.
- **5–6** — Partial fit. Tailor would waste effort. Logged, not pursued.
- **3–4** — Wrong level or wrong industry angle. Dropped.
- **0–2** — Would not consider. Dropped without logging rationale.

## Scoring procedure

1. **Hard filter pass.** If the posting hits any `*_rejected_hard` rule or `deal_breakers_hard` rule in `preferences.md`, discard. Do not score.

2. **Track assignment.** Decide whether the posting fits Track A, Track B, or neither. A posting can only be in one track. If neither, discard. Rough rule: if the job description's hardest requirement is operational (sourcing, production, supplier management), Track A. If the hardest requirement is digital / AI / transformation *and* the employer is apparel-adjacent, Track B.

3. **Base score from the anchor.** Ask: which anchor description from `preferences.md` (10/10, 7/10) does this posting most resemble? Start at that anchor.

4. **Apply modifiers from `preferences.md` > `scoring_adjustments by track`.** Each modifier shifts the score by its stated amount. Sum and clamp to [0, 10].

5. **Apply soft deal-breakers.** From `preferences.md` > `deal_breakers_soft`. These are penalties.

6. **Sanity check.** A 10 without an employer match on the whitelist is suspicious — recheck. A 5 that mentions Italy/Turkey production *and* is luxury menswear is underscored — recheck.

## Worked examples

### Example 1 — Track A, clear 9

**Posting:** Kiton, Head of Outsourcing (Menswear), Milano, reports to Group COO, team of 10 merchandisers and QCs, salary €110–130k disclosed, mentions Turkey and Italy sourcing explicitly.

- Anchor: 10/10 template says "Italian luxury menswear brand with active Turkey and Italy production, reports to COO, Istanbul-based." This is Milano not Istanbul → drop 1.
- Modifiers: employer on whitelist (+1), mentions Italy+Turkey (+1), salary disclosed and clears €9.5k floor (+1), 10 reports (+1), luxury (+1).
- Base 9, plus 5 modifiers = 14, clamped to 10. But the Milano-not-Istanbul gap keeps it at 9.
- **Score: 9.** Rationale: "Luxury menswear + Italy+Turkey scope + 10 reports + salary — Milan not Istanbul."

### Example 2 — Track B, a real 10

**Posting:** Inditex, Director of Digital Transformation — Sourcing, Amsterdam or remote-EU, reports to CTO, explicit mandate to deploy AI across sourcing operations, budget authority mentioned, team of 6 analysts and engineers, salary above floor.

- Anchor: matches Track B 10/10 description closely.
- Modifiers: employer on whitelist (+1), apparel industry (+2), AI explicit in scope (+1), transformation budget (+1), reports to CTO (+1), amsterdam or remote-EU (no penalty).
- Score clamped at 10.
- **Score: 10.** Rationale: "Inditex + explicit AI-for-sourcing mandate + CTO reporting + budget — perfect Track B fit."

### Example 3 — borderline 7 vs 6

**Posting:** Hugo Boss Turkey, Sourcing Manager, Istanbul, 4 direct reports, no salary disclosed, mentions supplier evaluation and QC.

- Anchor: 7/10 template asks for Director-level. "Manager" is below that but the reports-to and scope suggest an actual Director role under a weak title. Ambiguous — base 6.
- Modifiers: employer on whitelist (+1), Istanbul and fashion (no explicit Italy/Turkey production line), 4 reports close to 5 threshold but under (+0).
- Soft deal-breakers: no salary disclosed (-2).
- Final: 6 + 1 - 2 = 5.
- **Score: 5.** Rationale: "Right company wrong title — Manager not Director, no salary visible."
- Below threshold, dropped.

### Example 4 — Track B landmine

**Posting:** A generic tech company (not apparel) hiring Head of AI Transformation, mentions "deploying LLM agents at scale," €140k salary.

- Anchor: no match — employer is not apparel-adjacent.
- Hard filter: `ai_transformation.industry_rejected_hard` includes "Generic AI startups with no fashion vertical." **Drop, do not score.**
- Even without the hard filter, the modifier "AI transformation role with no apparel industry mention: -4" would drag it below threshold.

This is the failure mode the two-track logic exists to prevent. Do not get excited about AI titles without apparel industry.

## When you're not sure

Prefer a 6 over a 7. The Tailor's time is expensive. A posting scored 6 is logged and visible in the journal — the Board can raise a flag if they think you're being too strict. An over-generous 7 produces a wasted tailoring cycle and a package that QA might reject anyway.
