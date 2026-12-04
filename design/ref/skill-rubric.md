# Skill rubric and starter skill list

## The scale (0–4)
| Rating | Meaning | Typical evidence |
|---|---|---|
| **0 none** | Never used it | — |
| **1 aware** | Knows what it is and when it is used; has read about it or tried a tutorial | none required |
| **2 working** | Has used it on real work or a real project, with help or by following existing patterns | a task, project or result he can describe concretely: what, when, outcome |
| **3 strong** | Uses it independently, makes design choices, can explain trade-offs, and would survive a hostile interviewer | something he built or owned, with a number or an artefact (repo, report, pipeline) and the reasons behind it |
| **4 expert** | Sets standards for others: designs frameworks or processes, teaches it, is the go-to person | standards or frameworks others adopted, mentoring, talks or writing |

## Rules
- A rating of 2 or above needs at least one evidence line that a tutor could check by asking two follow-up
  questions.
- When the evidence fits a lower level, say so kindly and propose that level. Record his choice and your note.
- Recency matters: skills unused for 3+ years drop one level unless he shows recent use (note it).
- After the intake, ratings rise only with a passed module (`source: module:<id>`) or an evidence file
  (`source: evidence:<file>`), reviewed at the monthly retro.

## Starter skill list (editable — he adds, renames or removes)
Categories match `qa-taxonomy.md`: `manual`, `automation`, `programming`, `api`, `performance`, `security`,
`mobile`, `cicd_devops`, `data`, `ai_quality`, `process`, `soft`, `domain`. Lines that say "name it" are prompts:
record each specific tool or language as its own skill, under its taxonomy name.

| Category | Skills |
|---|---|
| manual | Test design techniques · Test documentation (plans, cases, checklists) · Bug reporting · Exploratory testing · Regression strategy · Web testing and DevTools · Accessibility testing · Domain knowledge (name it) |
| automation | UI automation framework (Playwright / Selenium / Cypress — name it) · Framework design (page objects, fixtures, data, config) · Test reporting · Flaky-test diagnosis · BDD (Cucumber, Gherkin) |
| programming | Main language (Java / Python / TypeScript / JavaScript / C# — name it) · Git and code review · Clean test code · Debugging |
| api | Manual API testing (Postman, curl) · API automation (REST Assured, pytest + requests, Playwright API) · Contract testing · GraphQL / gRPC testing |
| performance | Load testing (JMeter, k6, Gatling) · Reading performance metrics |
| security | Security testing basics (OWASP Top 10) |
| mobile | Mobile testing (Android, iOS) · Appium |
| cicd_devops | CI/CD pipelines (GitHub Actions, GitLab CI, Jenkins) · Docker · Test environments · Linux command line |
| data | SQL · Test data management · Data and ETL testing |
| ai_quality | Using AI coding assistants for testing · Agentic workflows (coding agents writing and maintaining tests) · Testing LLM features (evals, LLM-as-judge) · Prompt-injection and red-team testing · Quality gates for AI-generated code |
| process | Test strategy ownership · Release decisions · Estimation and quality reporting · Agile/Scrum practice |
| soft | Mentoring · Stakeholder communication · Interviewing (English level goes in `constraints.json`, not here) |
| domain | Domains he knows (fintech, e-commerce, healthcare, igaming, gamedev, …) |
