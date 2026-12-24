---
name: "problem-difficulty-scale"
description: "Custom 1–100 math difficulty scale (100 = hardest IMO). Use whenever rating a problem or a student's level (оцени сложность, по нашей шкале, уровень задачи) or picking problems at a target level."
---

# Problem difficulty scale (1–100)

A custom, absolute scale for how hard a math problem is: 1 is routine school arithmetic, 100 is the hardest IMO-level problems ever set. It rates the problem, not how it felt to one solver, so numbers from different chats, topics and contests can be compared and used to plan training. That only works if 60 means the same thing every time, so stick to the anchors below.

## The scale

| Level | What sits here |
|---|---|
| 1–5 | Basic school arithmetic, routine computation |
| 5–15 | AMC 8, easy AMC 10 |
| 15–25 | AMC 10/12 medium-hard |
| 25–35 | Easy AIME (about #1–5) |
| 35–45 | Medium AIME (about #6–10) |
| 45–55 | Hard AIME (about #11–15), entry-level national olympiad |
| 55–65 | Easy-medium national olympiad (USAMO / Russia style), easy ISL |
| 65–75 | IMO P1/P4, medium ISL |
| 75–85 | IMO P2/P5, hard ISL (e.g. C6–C7, N6–N7) |
| 85–95 | IMO P3/P6, hardest ISL (C8, N8, A7–A8, G8) |
| 95–100 | Legendary IMO-level problems with near-zero solve rates |

A rating on a band edge (25, 55, 75...) means the problem sits between the two bands.

## MOHS conversion (OTIS)

Evan Chen's MOHS scale (0M–60M in steps of 5M, used in OTIS) only covers olympiad level, so it maps onto the top of this scale. Use it to translate MOHS ratings and to cross-check IMO-level numbers.

| MOHS | Level | Evan's examples |
|---|---|---|
| 0M | ≤ 62 | sub-IMO |
| 5M | 65–67 | IMO 2019/1, 2017/1 |
| 10M | 68–71 | IMO 2019/4, 2018/1 |
| 15M | 72–75 | IMO 2019/5, 2018/4 |
| 20M | 76–78 | IMO 2018/5 |
| 25M | 79–81 | IMO 2019/2 |
| 30M | 82–84 | IMO 2018/2 |
| 35M | 85–87 | IMO 2019/6, 2017/5 |
| 40M | 88–90 | IMO 2019/3 |
| 45M | 91–94 | IMO 2024/3, 2018/6 |
| 50M+ | 95–100 | solved by only a handful |

## Position priors for other contests

Starting guesses only. The actual problem overrides them, and years vary a lot.

- APMO: P1 ≈ 55–65, P2–P3 ≈ 62–75, P4 ≈ 70–82, P5 ≈ 80–90
- IZhO: P1/P4 ≈ 58–68, P2/P5 ≈ 68–80, P3/P6 ≈ 78–90
- IGO Intermediate: P1 ≈ 40–50, P2 ≈ 50–58, P3 ≈ 58–66, P4 ≈ 65–75, P5 ≈ 75–85
- IGO Advanced: P1 ≈ 55–65, P2–P3 ≈ 65–78, P4 ≈ 75–85, P5 ≈ 85–92
- Kyrgyz national final (Stage IV of IMO selection; 3 days × 4 problems, one per topic each day): P1 ≈ 30–64 (usually 40–55), P2 ≈ 50–72, P3 ≈ 58–80, P4 ≈ 58–86 (usually 68+). Ratings already given, by day: 2024 — 40/64/64/70, 30/58/58/58, 42/50/60/68; 2026 — 55/62/72/85, 47/72/80/86, 64/54/62/78 (2024 D3 P4 and most 2026 ratings set partly from solve counts, ±5). In both years every problem that ≥5 finalists fully solved was rated 30–64, and problems rated 68+ were fully solved by 0–1. Top-6 (team) cutoff: 40/84 in 2024, 20 in 2025, 25 in 2026.
- Other Kyrgyz stages (районка, область, респа): no fixed anchor yet. Rate the problem itself; if the user gives a calibration, use it and suggest adding it here.

## How to rate

1. **Solve it first**, or at least find the key idea. Difficulty lives in how hard the key step is to find, so a number without the solution is a guess. If you can't crack it, say so and give a range from the source and position, marked as unverified.
2. **Start from the source** as a prior (a known IMO P2 starts at 75–85), then move it by what the problem actually demands.
3. **Weigh what makes it hard.** Push up for: a non-standard key idea, several independent ideas, long technical work, messy casework or traps that invite a fake-solve, theory that is truly needed. Push down for: many different working approaches, a short solution strong students would find, a reliable bash (coordinates, complex numbers, case check) that a strong student can finish in contest time.
4. **Compare with the nearest anchor** above and give one integer.
5. **Know the precision.** The number is good to about ±3, so gaps under ~5 points are noise: don't draw conclusions from 62 vs 64, and don't spend the answer arguing over them.

The same problem gets the same number in every chat. If an earlier rating of it is visible, keep it unless there's a real reason to change, and say what changed.

## Output

Answer in the user's language (usually Russian). For one problem:

```text
**Уровень: 62/100** — нац. олимпиада, лёгкая-средняя
Почему: what makes it hard or easy, in one or two lines
Ориентир: the anchor it was compared with
```

For several problems, use a table: problem | level | band | what makes it hard.

## No spoilers

If the user hasn't solved the problem yet, or it's for a set they're about to do, give the number and band and describe the difficulty only by its shape (for example, "one non-standard idea plus medium technical work"). Leave out the key idea, the trick and the source, and offer the full reasoning for after they've tried. When it's unclear, stay spoiler-free and offer the breakdown in one line. A rating helps training most when it doesn't give the solution away.

## Other uses

- **Sets at a target level:** choose problems within about ±5 of the target and list each one's level. Prefer real contest problems, never invent a source, and if you compose a problem yourself, say so. Keep sources hidden until the attempt is done. Time guide used so far: ~30 → 20 min, ~45 → 35 min, ~55 → 50 min, ~65 → 75 min, 70+ → 90 min.
- **A person's level:** judge it from their actual written solutions under time, not from self-report. Give two numbers on this scale: the level they solve reliably, and their ceiling (the hardest problem they've fully solved).