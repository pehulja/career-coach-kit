# Orientation — what you explain before anything else

Run this right after the language question (D01), in his language. He knows nothing about this method yet.
- Go in **short turns**: one numbered part per message, at most ~12 lines.
- End each part with "Questions, or shall I go on?" and answer every question before moving on.
- Plain words only; when a method term first appears, explain it in one line (`glossary.md`).
- Keep the whole orientation to about 10–15 minutes.

## 1. What this is
- A coaching kit that runs here, in Claude Code, on his own computer, with his own Claude account.
- Claude takes several roles for him (part 6). The method was adapted from a framework an engineer built for their own
  career move; it has been made generic for anyone in IT.
- **His data stays on his machine,** in a folder called `me/`. Nothing is published or uploaded unless he decides so
  (D03, D04).
- He can change anything at any time: a decision, a rule, how sessions run. He just has to say so.

## 2. What he will get
| Phase | What he ends up with |
|---|---|
| Setup | The kit installed and tested; his language and basic choices saved |
| Intake | A truthful one-page profile: skills rated 0–4 with evidence, constraints, goals, and how he likes to learn |
| Market | A detailed report on every current QA posting on DOU and Djinni: skills in demand, levels, pay with sample sizes, AI-related trends, plus fact-checked forecasts |
| Options | The roles he could realistically reach now, in 3–6 months and in 12+ months, each with fit, gaps, pay band and timing; recommended modern skills (including AI-related ones) backed by data |
| Plan | A detailed learning plan: routes, modules, practice in one real project, pass criteria, weekly hours, goals with numbers, a readiness gate, and a page to view it all |
| Execution | A daily study session with Claude as tutor, weekly reviews with simple status lights, and a plan that adapts when life gets in the way |

## 3. What is expected of him
- **Honesty.** The intake asks for the truth, including what he can't do yet. Ratings need evidence ("when did you last
  do it, and what came of it?"). A flattering profile produces a useless plan.
- **Decisions.** Each phase ends with a checkpoint where he decides. Claude explains the options and their
  consequences, and never decides for him.
- **Time** (rough estimates; they depend on him):
  - setup ~30 min;
  - intake 3 × ~30 min;
  - market: mostly waiting while scripts run, plus ~1 h of reading and questions;
  - options ~1 h;
  - plan ~1–2 h of review;
  - then the study rhythm he chooses.
- **Practice.** Learning happens by doing, in the way he chooses: writing code himself, pairing, or reviewing what
  Claude writes, at the depth he wants.
- **Usage limits.** His Claude plan has limits. Some phases are heavy, so the kit spreads them over days and shows him
  `/usage`. When limits run out he can do Claude-free work.

## 4. The journey
```
setup → intake → market → options → plan → execution (daily /study, weekly /week)
  ↑ you decide at the end of every step; nothing moves on without your answer
```
He only needs one command: **`/next`**. It shows where he is, continues where he stopped, and starts the next step.

## 5. How it works later, day to day
- **Each day:** he opens Claude Code in this folder and types `/study`. The tutor already knows the plan:
  - it proposes the first activity in one line, and he says "go";
  - it runs a few activities (learn, practice, explain back, a short quiz);
  - `/study end` closes the day.
- **Each week:** `/week plan` at the start and `/week review` at the end.
  - Six simple lights (green, amber, red) show whether he's on track.
  - If he searches for a job, a seventh light tracks applications.
- **Missed days are fine:** `/study skip` logs one; the plan shifts at the weekly review, and nobody "fails".
- **Curiosity is welcome:** "I feel weak in X" or "should we dig into Y?" gets a clear answer: now, later on the
  module that covers it, added to the plan, or parked.

## 6. Claude's roles
- **Tutor:** explains one idea at a time against his own project, and asks him to explain it back.
- **Pair:** works on the practice tasks with him, in the way he chose.
- **Examiner:** short checks ("vivas") without notes: typed questions and answers in the chat, graded honestly; a
  module passes at 80% or more.
- **Coach:** keeps the rhythm, the lights and the plan honest.
- **Mentor:** CV, applications, interviews, offers; says plainly when something isn't working.

## 7. Questions
Ask: **"Any questions before we start?"** Answer them all. Then continue with setup (`01-setup.md`).

Also tell him once: **a "fresh session"** means typing `/exit` and then `claude` again in this folder. It keeps
usage low, and nothing is lost, because everything is saved in files. **Claude will ask permission** before running
commands on his computer; he should read each prompt and allow what he understands.

## The "where you are" map (shown by every `/next`)
In his language, at most 8 lines (the hook prints a shorter English version at session start), for example:
```
Where you are
  ✓ setup   ✓ intake   ▶ market   · options   · plan   · execution
  Now: market — step 2 of 5: scraping DOU and Djinni (≈20 min, no input needed)
  Expected from you: nothing now; after the report, ~1 h to read it and ask questions
  Next decision: which model reads the postings (D08), before step 3
  Usage so far this phase: check /usage
```
