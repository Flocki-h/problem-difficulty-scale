# Problem Difficulty Scale

**English** · [Русский](README.ru.md)

**One number for how hard a math problem is: 1 is school arithmetic, 100 is the hardest IMO problems ever set.**

This is a skill for Claude. Ask how hard a problem is, and you get a level from 1 to 100, the reason for it, and the contest it compares to. The number rates the problem, not the person solving it, so you can compare an AIME problem with an APMO one and plan your training by level.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/scale-dark.png">
  <img src="assets/scale-light.png" alt="The scale from 1 to 100: school arithmetic up to 5, AMC 8 up to 15, AMC 10/12 up to 25, AIME from 25 to 55, national olympiads from 55 to 65, IMO P1 and P4 from 65 to 75, P2 and P5 from 75 to 85, P3 and P6 from 85 to 95, the hardest IMO problems from 95 to 100. MOHS ratings run alongside from level 62.">
</picture>

## Example

> **You:** How hard is IMO 2011/2, the windmill problem?
>
> **Claude:**
>
> **Level: 92/100**, the level of an IMO P3 or P6, although it was set as P2
>
> **Why:** one idea that fits no standard technique, and nothing to compute your way through
>
> **Anchor:** 45M on MOHS, which maps to 91–94

## What it does

- Rates one problem or a whole list on the same scale
- Converts [MOHS](https://web.evanchen.cc/upload/MOHS-hardness.pdf) ratings, used for IMO and USAMO problems, to the 1–100 scale
- Picks problems at a target level, with a time guide for each
- Estimates a student's level from written solutions: what they solve reliably, and their ceiling
- Avoids spoilers: if you haven't solved the problem yet, you get the number without the key idea

## Install

**Claude app, on the web or desktop**

1. Download [problem-difficulty-scale.skill](dist/problem-difficulty-scale.skill).
2. Open [claude.ai/plugins](https://claude.ai/plugins) and choose **Add › Upload plugin**.
3. Select the file.

**Claude Code**

```bash
claude plugin marketplace add Flocki-h/problem-difficulty-scale
claude plugin install problem-difficulty-scale@flocki-h
```

## Use it

Just ask, in English or Russian:

- "How hard is this problem?"
- "Give me five geometry problems around level 60."
- "Here are my solutions from today's mock. What level am I?"

## How far to trust the number

- It is good to about ±3. A 62 and a 64 are the same difficulty.
- The bands and the MOHS conversion are my own calibration, not an official standard.
- Ratings for the Kyrgyz national final (2024 and 2026) are my estimates. Some rest on how many finalists solved the problem, so allow ±5 there.

The whole skill is one readable file: [SKILL.md](skills/problem-difficulty-scale/SKILL.md). If you think an anchor is off, open an issue with the problem and the level you'd give it.

## Credits

Made by Nurel Abdisamatov. The MOHS scale is by [Evan Chen](https://web.evanchen.cc/); this project is not affiliated with him or with OTIS.

## License

[MIT](LICENSE)
