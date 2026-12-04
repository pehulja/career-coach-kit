# Market report, forecast brief and fact-check — formats

All numbers carry n. Groups with n < 30 are marked "thin" and never compared. Use "mentioned" for keyword-pass shares
and "required" for extracted must-skills. Report strict coverage, never lenient averages.

## `report-YYYY-MM.md`
0. **Summary** — 10 bullets, each with a number and its n, written for him. What matters most for his profile comes first.
1. **Volumes:**
   - postings by source and category (snapshot counts);
   - duplicates removed;
   - change since the previous run (from a refresh onwards).
2. **Job types:** archetype × seniority table with counts and shares.
3. **Requirements:**
   - years required (median by seniority);
   - English levels;
   - remote / hybrid / office;
   - company type;
   - top domains.
4. **Skills, overall:** top 40 skills, with must % and nice % (extraction) and mentioned % (keyword pass), all with n.
5. **Skills by segment:** for each archetype × seniority with n ≥ 30, the top 15 must-skills with %. Thin segments are
   listed with their top 5 and the label "thin".
6. **Skill combinations:** the 20 most frequent must-skill pairs; typical stacks per archetype.
7. **Hands-on and leadership:** `hands_on_coding` and `leadership_scope` by archetype.
8. **AI-era lens:** `ai_practice` 0–3 by archetype × seniority; each AI-for-QA skill with mentioned % and required %;
   verbatim responsibility lines; evidence labels (strong / thin / forecast-only).
9. **Adjacent roles:** what the D06 adjacent searches found, with n and the thin-evidence flags.
10. **Pay:** a pointer to `salaries-YYYY-MM.md`, with its 3 key numbers.
11. **Responsibilities:** recurring responsibility patterns per archetype (10 lines each, verbatim).
12. **Sample postings:** 3 per main segment (title, company type, link, why it is typical).
13. **His profile against the market:**
    - strict coverage per segment;
    - his blockers (must-skills he is missing, ranked by frequency);
    - his strengths the market values.
14. **Data quality:**
    - extraction agreement numbers (`extract agree`);
    - keyword vs extraction overlap;
    - known gaps (salary coverage, JavaScript-rendered sources).
15. **International** (only if D07): a separate section, never merged with the UA numbers.

## `salaries-YYYY-MM.md`
- **Published in postings:** a table of archetype × seniority with n, median, p25–p75 and min–max; "thin" where
  n < 30.
- **Djinni statistics:** per category (`qa_manual`, `qa_automation`, `qa`) and experience band, employer offers and
  candidate asks in separate columns, with the period and n.
- **DOU survey:** QA positions by experience, with the period and n.
- **Read-out** (≤ 10 lines): where the sources agree or differ, and what that means against his minimum and target pay
  (only if he shared them).

## `forecasts-YYYY-MM.md`
**Brief** (D09 = brief): 1–2 pages. **Full** (D09 = full): the same sections, each in depth.

**Fixed source list** (use these first, newest edition, primary documents; add others only with a reason):
- World Economic Forum, *Future of Jobs Report* (latest)
- *World Quality Report* (Capgemini / OpenText; latest edition) — vendor-run; label it as such
- DOU: QA salary and market reports, and the annual developer portrait (latest)
- Djinni: yearly hiring reports and the Djinni Pulse / salary statistics
- Stack Overflow Developer Survey (latest): AI tool adoption
- US Bureau of Labor Statistics, *Occupational Outlook Handbook*: Software Developers, Quality Assurance Analysts,
  and Testers (projection and pay)
- LinkedIn Economic Graph / "Jobs on the Rise" (public pages only)
- IT Ukraine Association and National Bank of Ukraine: IT export data
- Gartner and Forrester: public press releases only (no paywalled claims)

**Sections:**
1. Ten-line summary.
2. Demand for QA roles in 1–2 years and beyond: what the sources say, and where they conflict.
3. **How AI changes QA work and hiring:** tasks that shrink, tasks that grow, new roles; adoption measured vs intended.
4. Ukraine specifics: the IT market, outsourcing vs product, remote work for foreign companies, and risks.
5. What this means for him: three scenarios (cautious, base, optimistic), each with the signal that would confirm it.
6. Leading indicators to watch at each quarterly refresh.

Every claim gets: the claim, the source with a link, the date, who said it, and the source type (official
statistics / survey / vendor / press / opinion).

## `factcheck-YYYY-MM.md`
A table, one row per headline claim (~10), each with exactly one verdict:

| # | Claim (as written) | Original source checked | Verdict | Safe wording |
|---|---|---|---|---|
| 1 | … | link + section | confirmed / partly / wrong / unverifiable | the wording that may be used in options, the plan and his CV |

Then two lists:
- **Do not use**: claims that failed, with the reason.
- **Use with care**: claims marked partly, with their limits.
