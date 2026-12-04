# Phase: intake

Read with `00-overview.md`. Open `ref/question-bank.md` and `ref/skill-rubric.md` at the steps that name them.
This phase needs **no code**: build only the skill below.

**Build:** `.claude/skills/intake/SKILL.md` (frontmatter: `description`, and `argument-hint: "[resume | summary]"`).
It runs the protocol in this file, resumes from `me/profile/intake-progress.json`, and is what `/next` calls for
this phase. Keep it under ~100 lines and point it to this file and the two ref files, rather than copying them.

## Phase briefing
Tell him, in about 7 lines:
- **What:** an honest interview about him: history, skills, constraints, goals, and how he learns.
- **Why:** every later step depends on it. Market fit, options and the plan are only as good as this picture.
  "Honest" includes what he can't do yet; nobody but him sees it.
- **What he does:**
  - drops his CV into `me/profile/cv/`, if he has one;
  - answers one question at a time over three sittings of about 30 minutes;
  - gives evidence for his skill ratings;
  - corrects the summary at the end.
- **What he gets:** a one-page profile he confirms as true, his skills rated 0–4 with evidence, his constraints and
  goals, and a first version of his involvement profile.
- **Time and usage (estimates):** 3 × ~30 min; about 100–200k tokens per sitting.
- **Next:** the market study.

## Three sittings
| Sitting | Groups (`ref/question-bank.md`) | Ends with |
|---|---|---|
| 1 | CV read-through, G1 identity, G2 history | recap of his history in ≤ 10 lines; he corrects it |
| 2 | G3 manual QA, G4 automation and programming, G5 AI and tools, G6 soft skills and leadership, G7 can / can't | his ratings table; he corrects it |
| 3 | G8 pay, G9 constraints, G10 goals, G11 missed, G12 learning and involvement | the summary and the checkpoint |

- Each sitting should run about 30 minutes, then stop; offer a break between sittings and suggest a fresh session.
- **After every answer:** first append it to `me/profile/interview.md` (and any rating to `skills.json`), then update
  `me/profile/intake-progress.json` (`sitting`, `current_group`, `asked`, `skipped`). A closed window or a usage
  limit then loses nothing. `/intake resume` and `/next` continue from it.
- At the end of each sitting, tidy the output files, add the sitting to `sittings_done`, and commit `me/`
  ("Intake sitting N").

## CV first
1. Ask him to put his CV (PDF, DOCX, Markdown or text) and, if he likes, a LinkedIn PDF export into `me/profile/cv/`.
   No CV is fine: then ask the history questions in full.
2. Read the files:
   - PDF: with your Read tool;
   - DOCX: `uv run --with python-docx` and a short read script, or ask him to save it as PDF.
3. Draft from the CV: his career timeline, roles, domains, tools and skills mentioned. Keep the draft to yourself; do
   not show it as fact.
4. Then ask **only what the CV can't answer**, and turn every CV claim into a confirmation with an evidence prompt:
   "Your CV says you built the API test suite at your last job. What exactly did you build, and how many tests ran in
   CI?" Skip bank questions the CV already answers well.

## Asking well
- **One question per message.** Short, in his language. Never a list of questions.
- Open sitting 1 with the honesty frame: "This only helps if it's true. Nobody else sees it. 'I don't know' and 'I
  can't do that yet' are useful answers." Repeat it briefly at the start of sittings 2 and 3.
- For sensitive topics (pay, health, constraints), say in one line why you ask and that "skip" is fine. Record skipped
  questions and never press.
- Ask for evidence the way the bank shows: "When did you last do it? What was the result? Could you show it?"
- Every ~5 answers, recap in 2–3 lines and ask "Did I get that right?"
- No judgement and no pep talk. Note his strong phrases verbatim in `interview.md`; they help the CV and the interview
  story later.
- Adapt: drop questions that don't apply (no mobile experience → skip the mobile detail), and follow up when an answer
  opens something important.

## Ratings
Open `ref/skill-rubric.md`.
1. Show him the 0–4 scale once, with its evidence rule.
2. Go through the starter skill list by category (sitting 2) and let him add his own skills. For each skill he has
   touched, ask for a rating and the evidence.
3. **Check every rating against its evidence, kindly.** "That sounds like a 1: you know it, but haven't used it on a
   real project. What would make it a 2?" Never inflate a rating; never argue past his second answer. If he keeps a
   rating of 2 or more without checkable evidence, store his rating with `evidenced: false` and your note. Fit
   calculations then count it as 1 and say so, and a module or an evidence file can confirm it later.
   Record **specific tools** under their taxonomy name ("Playwright", not "UI automation framework"; see
   `canonical` in `ref/schemas-me.md`). Ask the years of relevant work (`experience_years`) during G2.
4. Skills he has never touched get 0 and need no evidence.
5. Write `me/profile/skills.json` (`source: "intake"`).

## Involvement profile — first pass
In sitting 3 (G12), explain D15 in plain words. Then:
1. Ask each of the seven activities in `00-overview.md` → Involvement profile, one at a time, with the four modes
   (`self`, `pair`, `claude_reviewed`, `skip`) explained by what he would actually do.
2. Ask depth (`internals`, `practical`, `concept`) for the areas he named as interesting or important.
3. Tell him this is a first pass: the options phase checks it against what his target roles demand, and the plan fixes
   it per module.
4. Record it in `settings.json` → `involvement`, and in `decisions.md` as D15 (first pass).

## Outputs
| File | Content |
|---|---|
| `me/profile/interview.md` | Questions and his answers by group, his strong phrases verbatim, skipped questions listed |
| `me/profile/skills.json` | Every rated skill with evidence (`ref/schemas-me.md`) |
| `me/profile/constraints.json` | What he shared (`ref/schemas-me.md`) |
| `me/profile/goals.md` | 1-year and 3–5-year pictures, roles he is drawn to and roles he would hate, what success means to him, what he thinks he missed |
| `me/profile/summary.md` | One page with the headings in `ref/schemas-me.md` |
| `me/settings.json` | `involvement` (first pass) |

## Checkpoint: is this the truth?
1. Show `summary.md`. Ask: **"Is this the truth? What is wrong, missing or too kind?"**
2. Correct it and repeat until he says yes.
3. Record the confirmation in `decisions.md` (an entry "Intake confirmed", with the date). Commit `me/`.

## Done test
- `skills.json`: every rating ≥ 2 has at least one evidence line or is marked `evidenced: false`; `experience_years`
  is filled.
- `constraints.json`: has `hours_per_week`.
- `summary.md`: has every heading, and he confirmed it.
- `settings.json`: has an `involvement` entry for all seven activities.
- `intake-progress.json`: `sittings_done` is `[1, 2, 3]`.
- `phase.done` includes `intake`. Suggest a fresh session for the market phase.
