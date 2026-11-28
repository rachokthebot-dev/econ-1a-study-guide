# ECN 1A Microeconomics Study Guide — interactive, free (UC Davis Principles of Microeconomics)

**Free interactive study guide for introductory microeconomics**, built for UC Davis
ECN 1A against Mateer, Coppock & Nietfeld. Eleven chapters with live economic models
you can drag (supply and demand, elasticity, tax incidence, price controls,
externalities, cost curves), spaced retrieval checkpoints, and practice quizzes and
exams. Useful for any Econ 101 / principles of microeconomics course.

**▶ Start studying:** https://rachokthebot-dev.github.io/econ-1a-study-guide/

[![Chapter 4, Supply and Demand: "The model the rest of the course runs on"](docs/screenshots/chapter-04.webp)](https://rachokthebot-dev.github.io/econ-1a-study-guide/ch04-supply-and-demand.html)

| Live supply-and-demand model | All eleven chapters |
|---|---|
| ![Shift one thing, find the new equilibrium: demand and supply curves with sliders for income, substitutes, input cost and technology](docs/screenshots/supply-demand-model.webp) | ![Chapter hub listing all eleven chapters](docs/screenshots/chapter-hub.webp) |

## Chapters

1. Five foundations of economics (incentives, trade-offs, opportunity cost, marginal thinking, trade)
2. Gains from trade and comparative advantage
3. The production possibilities frontier
4. Supply and demand
5. Elasticity
6. Market outcomes: consumer and producer surplus
7. Tax incidence
8. Price controls
9. Externalities and public goods
10. Business costs
11. Competitive firms

One self-contained HTML file per chapter: no build step on the host, no
dependencies, no network calls. Opens from `file://` and deploys to GitHub Pages as-is.

## What each chapter contains

- **Short reading chunks** rather than one long wall, so a checkpoint is never far away.
- **Live models.** Each applet computes the real arithmetic from the slider values — no lookup
  tables, no tweening between pre-baked answers. Every model publishes what it computes and what
  it simplifies in the chapter's fidelity ledger.
- **Retrieval checkpoints between chunks**, scheduled rather than merely listed: miss an item and
  it returns at the next checkpoint; get it right and it returns two later; two correct recalls
  retire it to the quiz.
- **A chapter quiz** with the five foundations interleaved rather than blocked, and a per-topic
  breakdown of where to revise.
- **Export** — copies your outstanding missed items as a ready-to-paste prompt.

The mastery bar counts the checkpoint items you have answered correctly, so answering every
checkpoint in a chapter reads 100%; an item you missed and have not yet re-earned holds it back
until it comes round again. Multiple-choice options are permuted on load, balanced across the four
positions, so no single letter is worth guessing.

Progress is saved in `localStorage`, so it survives a reload but does not follow you to another
device or browser.

## Why it's built this way

| Choice | Evidence |
|---|---|
| Retrieval checkpoints spaced through the chapter, not a quiz bolted on the end | Spaced retrieval practice vs massed, g ≈ 0.74 — the largest effect available |
| A deliberately plain schedule (miss → next, hit → two later, two hits → retire) | Expanding vs uniform intervals, g = 0.034 — indistinguishable. Number of successful retrievals is what matters, so the schedule only has to guarantee them |
| Quiz interleaved across topics, not blocked by topic | Interleaved quizzing, d ≈ 0.35 |
| Every distractor is a named misconception with its own rebuttal | Plausible, misconception-based distractors discriminate; implausible ones measure nothing. The usual failure mode of generated quizzes |
| Models compute rather than assert | Several traps (living expenses in opportunity cost, "keep going while total benefit rises") only land when you can watch the number move |

## Example: Chapter 1 models

| Applet | Computed | Teaches |
|---|---|---|
| Plastic-bag fee | Switching share, bags, revenue, plastic avoided, bin-liner offset | Direct vs indirect incentives; why a tax that works collects less |
| Degree cost | Explicit, implicit, economic cost, break-even years | Implicit costs; why ordinary living expenses don't count |
| Marginal thinking | MB/MC per unit, totals by summation, net benefit at every quantity | MB = MC, and what the two wrong stopping rules actually cost |
| Trade surplus | Consumer surplus, producer surplus, total value, bargaining range | Trade is positive-sum; price splits the gain, it doesn't create it |

## Verify before claiming it works

A page like this fails silently — one thrown error gives you a clean-looking screen with dead
sliders. `verify.mjs` loads the page in headless Chromium, fails on any console error, asserts the
model arithmetic against hand-computed values, exercises every question type, reloads to confirm
the spaced-recall queue actually brings items back, and submits the quiz against a known key.

```bash
python3 -m http.server 8777 &
npm i -D playwright && npx playwright install chromium
node verify.mjs http://localhost:8777/ch01-five-foundations.html src/ch01/spec.json
```

## Deploy

`python3 build.py` assembles the chapters from `src/` at authoring time. Push to GitHub, then
Settings → Pages → deploy from branch, root. The host builds nothing.

## Quizzes and written practice exams

Eleven chapters. 1–7 end in a graded multiple-choice quiz. 8–11 (price controls, externalities and
public goods, business costs, competitive firms) end in a **10-question written practice exam** in
the course's exam format: a scenario, lettered parts with point values, and one answer box. Prose
can't be marked offline, so the learner writes first, then opens a model answer and a points
rubric and ticks what they earned. "Copy answers for Claude to grade" exports answers plus rubric
as a grading prompt. A chapter whose `QUIZ` items are `type: 'frq'` gets this layout automatically.

Each chapter page and the hub show an **Updated** date: the last commit touching `src/chNN/`, or
the newest file time when that folder has uncommitted edits. `build.py` fills both.

Verify every chapter with `node verify.mjs file://$PWD/chNN-*.html src/chNN/spec.json`.

## Licence / scope

An independent study aid, not affiliated with UC Davis or the publisher. Concepts are paraphrased
and drilled; no textbook text, figures or problem sets are reproduced.

Code is MIT licensed, see [`LICENSE`](LICENSE).
