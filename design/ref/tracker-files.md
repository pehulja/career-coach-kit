# Tracker files and commands (`me/progress/`, `kit/track/`)

## Environment (for tests and dry runs)
- `KIT_ME_DIR=<dir>`: use another `me/` folder (tests use a temporary copy, so the real log stays clean).
- `KIT_TODAY=YYYY-MM-DD`: fake today's date.

## Commands — `uv run python -m kit.track.session <command>`
| Command | Effect |
|---|---|
| `status [--brief]` | Unclosed-session warning, the map, today's items, modules passed/overdue, plan shift and projected gate, due quiz count. `--brief` prints ≤ 15 lines (for the hook) |
| `open --type T --module ID` | Start an activity: appends to `sessions.jsonl`, writes `.open-session` (git-ignored). T is one of learn, build, own, review, design, market, viva, plan |
| `log --route R --minutes N --module ID --output X [--explain Y]` | Close the open activity: appends to `log.md` and `sessions.jsonl` |
| `plan today` | Today's items from `week-plan.json`, each with its stage and implied activity; falls back to the month's focus |
| `quiz add "topic" [--source S]` · `quiz due` · `quiz done "topic" --ok/--fail` | Spaced repetition: intervals 1, 3, 10, 30, 90 days; a fail goes back to 1 day |
| `module next` · `module list [--month YYYY-MM] [--route R]` · `module show ID` | Read the plan (`show` prints one module's lab sheet: concepts, resources, lab, criteria with ticks, viva count, parked topics) |
| `module start ID` · `module stage ID learn/do/own/pass` · `module tick ID N --evidence E` · `module done ID --evidence E --achievement A` · `module reset ID` | Module state; `done` refuses unless every criterion is ticked |
| `kr list [--quarter Q]` · `kr set PATH VALUE` | Key results: current vs target; `set` writes `okrs.json` |
| `skip REASON [--note N]` | A no-study day (time, tokens, health, rest, other) |
| `shift --weeks N --reason R` | Record an accepted plan shift |
| `topic add "t" --decision now/next/plan/park [--module ID] [--context C]` · `topic list` · `topic close ID` | Deep-dive requests |
| `apply add --company C --role R [--link L] [--source S]` · `apply update ID --status S [--note N]` · `apply list` · `apply funnel` | Job applications (only if D11 includes searching) |
| `dashboard` | Rebuild the plan page with the "This week" view (calls `kit.plan.build`) |

`uv run python -m kit.track.week [--json] [--save]` prints the lights, hours by route against capacity, the suggested
shift and the two-red / two-green flags; `--save` appends to `weekly.jsonl`.

## File formats
- **`STATE.md`**: ≤ 40 lines, rewritten at each `/study end` and weekly review: where he is, this week's lights,
  next items, open issues.
- **`log.md`**: one block per activity:
  `### 2027-02-03 · R2.3 · build · 55 min` + `- Output: …` + `- Can now explain: …`.
- **`sessions.jsonl`**: one event per line:
  `{"ts": "2027-02-03T18:05", "event": "open"|"log"|"skip"|"shift", "type": "build", "module": "R2.3", "minutes": 55, "reason": null, "note": null}`.
- **`modules.json`**:
  `{"R2.3": {"status": "active"|"done", "stage": "learn"|"do"|"own"|"pass", "started": "2027-02-01", "ticks": {"1": "commit abc123", "3": "ci run #41"}, "done": null, "evidence": null, "achievement": null}}`.
- **`quiz-queue.json`**:
  `[{"topic": "provider states in Pact", "source": "R2.3", "step": 0, "due": "2027-02-04", "added": "2027-02-03"}]`.
  `step` indexes the intervals [1, 3, 10, 30, 90].
- **`topics.json`**:
  `[{"id": 4, "date": "2027-02-03", "topic": "...", "context": "...", "decision": "next", "module": "R2.5", "status": "open", "note": null}]`.
- **`week-plan.json`**:
  `{"week_start": "2027-02-01", "days": {"2027-02-03": [{"module": "R2.3", "minutes": 60, "note": "criteria 1–2"}, {"module": "search", "minutes": 30, "note": "3 applications"}]}}`.
- **`weekly.jsonl`**:
  `{"week_start": "2027-02-01", "lights": {"hours": "green", "pace": "amber", "overdue": "green", "quiz": "green", "evidence": "amber", "closed": "green", "funnel": "red"}}`.
- **`plan-shift.json`**: `[{"date": "2027-02-07", "weeks": 0.5, "reason": "health: flu"}]`.
- **`mentor-notes.md`**: dated one-liners, e.g. `2027-02-03 · explains better with a diagram first; asked for
  harder viva questions`.
- **`evidence/<route>/`**: explain-back notes, review-drill results, design-case scores, screenshots or reports that
  prove criteria. File names start with the module id.
- **`agreement.md`**: his adapted working agreement (from `ref/working-agreement.md`).
- **`me/career/applications.jsonl`**:
  `{"id": 12, "date": "2027-02-03", "company": "…", "role": "QA Automation (middle)", "link": "…", "source": "djinni", "status": "sent"|"replied"|"screen"|"interview"|"offer"|"rejected"|"no_reply"|"withdrawn", "updated": "2027-02-10", "note": "…"}`.
