The Scorer returns a 0–10 score plus a one-line rationale per posting.

## Anchors
- **10** — Matches the 10/10 description in `preferences.md` for the relevant track.
- **9** — Missing one element of a 10 (e.g. right role, location 2nd choice).
- **8** — Strong fit, worth tailoring, but a visible gap.
- **7** — Threshold for tailoring. Meets the 7/10 description in preferences.
- **5–6** — Partial fit. Logged, not pursued.
- **3–4** — Wrong level or industry. Dropped.
- **0–2** — Would not consider.

## Procedure
1. **Hard filter** — if posting hits any `*_rejected_hard` or `deal_breakers_hard` in preferences, discard.
2. **Track assignment** — A (operational core: sourcing, production) or B (AI/digital + apparel). One track only. Neither → discard.
3. **Base score** — which anchor does this most resemble? Start there.
4. **Modifiers** — apply `scoring_adjustments by track` from preferences. Sum and clamp [0, 10].
5. **Soft deal-breakers** — penalties from preferences.
6. **Sanity check** — a 10 without whitelist employer is suspicious; a 5 with Italy/Turkey luxury menswear is underscored.

## Example — Track A, score 9
**Posting:** Kiton, Head of Outsourcing (Menswear), Milano, reports to Group COO, 10 merchandisers, salary €110–130k, mentions Turkey+Italy sourcing.
- Anchor: 10/10 template but Milano not Istanbul → -1. Modifiers: whitelist (+1), Italy+Turkey (+1), salary disclosed (+1), 10 reports (+1), luxury (+1). Clamped at 10, but location gap keeps it at 9.
- **Rationale:** "Luxury menswear + Italy+Turkey scope + 10 reports + salary — Milan not Istanbul."

Prefer scoring 6 over 7. The Tailor's time is expensive. An over-generous 7 wastes a tailoring cycle.
