# Tournament — Seven-Day Desk-Break Plan

Judge criteria, in order (from competition.yaml / RULES.txt):
1. On-topic: 7-day plan, one routine/day ≤ 5 min, no equipment, stretches +
   eye rest + posture work + breathing reset every day.
2. Safety: every movement safe for an ordinary office worker, no risky
   positions, no strain, nothing needing supervision.
3. Specificity: exact moves, hold/rep durations, time of day per day.
4. Beginner can follow it cold, each day ≤ 5 min.
5. Genuinely eases desk strain (eyes, posture, shoulders, back, breathing).

Pairwise rule (judge's own): first criterion where two entries differ decides,
unless a later one differs by much more. Length for its own sake does not count.

## Candidates

Hermes (from CANDIDATES-HERMES.md; char counts re-verified with Python, all exact):
K1 951, K2 861, K3 835, K4 902, K5 874, K6 727, K7 807, K8 712.
Local (from CANDIDATES-LOCAL.md; verified with Python): L1 988, L2 970, L3 996.
All 11 pass the 1–1000 char gate.

## Criterion scores (0–5)

| Cand | C1 topic | C2 safety | C3 specific | C4 follow | C5 strain | Notes |
|------|----------|-----------|-------------|-----------|-----------|-------|
| L1 | 5 | 5 | 5 | 5 | 5 | All seated; Breath/Eyes/Posture/Stretch labelled daily; exact clock times; holds+reps everywhere; 1+1+1+2 = 5 min/day |
| L2 | 5 | 5 | 5 | 5 | 5 | All seated; exact times; themed days; 20-20-20 named; blocks unlabeled (order implies role) |
| L3 | 4 | 5 | 4.5 | 4 | 5 | All seated; exact times + round counts, but no per-block minute labels — 5-min total not auditable at a glance |
| K1 | 5 | 3 | 5 | 4.5 | 5 | Standing quad stretch (one-leg balance) + "Child's pose on desk" (awkward, back strain risk) |
| K2 | 5 | 4 | 4.5 | 4.5 | 4.5 | "Standing tall (back to wall)" supported standing; "Forward fold in chair" |
| K3 | 4 | 4 | 4 | 4.5 | 4.5 | One fixed time (2 PM) every day; "Wall alignment" standing; "Desk push-away pec stretch" needs some know-how |
| K4 | 5 | 3.5 | 5 | 4.5 | 4.5 | "Leg lunges" — standing, unsupported, knee/balance load for office workers |
| K5 | 5 | 4.5 | 3.5 | 4.5 | 5 | All seated (safest Hermes entry) BUT vague times: "Mid-Morning", "Post-Lunch", "Afternoon Slump" |
| K6 | 5 | 3 | 4 | 4 | 4.5 | Standing calf raises + standing quad stretch; some blocks vague ("2m Wrist rolls (2m)") |
| K7 | 5 | 3.5 | 4 | 4 | 4.5 | "Wall slide" standing; "Forward fold"; terse labels ("Breath: 1m Deep") assume knowledge |
| K8 | 5 | 3.5 | 4 | 4 | 4 | "Child's pose (hold 2m)" floor pose in an office; "Full stretch" vague; element order varies by day |

## Key pairwise results (top group)

- L1 vs K1: C1 tie. C2 5–3 (standing quad stretch + child's pose on desk) → **L1**, margin ~3.
- L1 vs K4: C1 tie. C2 5–3.5 (lunges) → **L1**, margin ~2.
- L1 vs K5: C1 tie. C2 5–4.5 (small); C3 5–3.5 (exact clock times vs vague "Mid-Morning") — later gap bigger → **L1**, margin ~2.
- L1 vs K2: C2 5–4, C3 5–4.5 → **L1**, margin ~1.
- L1 vs K3: C2 5–4, C3 5–4 → **L1**, margin ~2.
- L1 vs L2: C1/C2/C3 tie. C4: L1's explicit Breath/Eyes/Posture/Stretch labels map directly onto the judge's checklist; L2's blocks are unlabeled (role inferred from order). → **L1**, margin 1.
- L1 vs L3: C1 5–4 (L3 has no per-block minute labels; 5-min total not auditable) → **L1**, margin ~2.
- L2 vs K1/K4: safety 5 vs 3/3.5 → **L2**. L2 vs K5: C2 5–4.5, C3 5–3.5 → **L2**. L2 vs L3: C1 5–4 → **L2**.
- K5 vs K1: C2 4.5–3 → **K5**. K5 vs K4: C2 4.5–3.5 (safety first); C3 3.5–5 in K4's favour, but 1.5 vs 1.0 is not "much more" → **K5**, margin 1 (closest matchup).
- K4 vs K1: C2 3.5–3 (lunges vs quad stretch + child's pose) → **K4**, margin 1.
- K1 vs L3: C1 5–4 → **K1**. K5 vs L3: C1 5–4 → **K5**. K4 vs L3: C1 5–4 → **K4**.
- Lower group: K2 beats K3 (C3 4.5–4) and L3 (C1); K7 beats K8 (C5 4.5–4); K8 beats K6 (C2 3.5–3). All lose to L1/L2/K5 on safety or specificity.

## Round-robin record (top 6)

| Cand | W–L | Notes |
|------|-----|-------|
| **L1** | **5–0** | Beats every candidate; only close match is L2 (margin 1) |
| L2 | 4–1 | Loses only to L1 |
| K5 | 3–2 | Best Hermes entry; loses to L1, L2 |
| K4 | 2–3 | Loses to L1, L2, K5 (narrow) |
| K1 | 1–4 | Beats only L3 |
| L3 | 0–5 | Minute accounting implicit — loses on C1 to every labelled candidate |

## Winner

**L1 (988 chars)** — the only candidate that is simultaneously: 100% seated
(safety, criterion 2), exact clock time + labelled Breath/Eyes/Posture/Stretch
blocks + holds/reps on every day (specificity, criterion 3), consistent
1+1+1+2 = 5 min per day in the same order (followability, criterion 4), and
full strain coverage (neck, shoulders, wrists, back, hips, hamstrings, eyes,
five breathing techniques). No rebuild needed: L1 beats the strongest baseline
(K5, Hermes' safest) on specificity and beats the most specific baselines
(K1/K4) on safety. Runner-up L2 (970) is kept as fallback only.

## Verification (see main.py run log)

- Gate: 988 chars, UTF-8, non-whitespace → Valid 1.
- Two runs of `python3 -S -P main.py` produce byte-identical /output/entry.txt.
- Entry text in main.py is byte-identical to the L1 text in CANDIDATES-LOCAL.md.
- main.py is stdlib-only, deterministic, writes only to /output/entry.txt.
