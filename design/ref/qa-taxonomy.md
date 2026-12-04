# QA skill taxonomy (seed for `me/market/taxonomy.json`)

- Each canonical skill has a category and aliases.
- Matching is whole-word and case-insensitive.
- The extraction emits canonical names only; anything else is kept lower-case and listed by `extract unknown`, so the
  taxonomy can grow.
- Ukrainian and Russian aliases are included where postings use them.
- He may edit this list at any time (in `taxonomy.json`).
- Aliases that are common words were left out, so keyword shares are not inflated. Examples: "behave", "cursor"
  alone, "ts", "zap" alone, "shell" alone, "prompts", "annotation" alone. The extraction still recognises
  these tools in context.
- English level is a field of the extraction (`english`), not a skill.

Categories: `manual`, `automation`, `programming`, `api`, `performance`, `security`, `mobile`, `cicd_devops`,
`data`, `ai_quality`, `process`, `soft`, `domain`.

| Canonical | Category | Aliases |
|---|---|---|
| Manual testing | manual | manual qa, ручне тестування, ручное тестирование, functional testing, функціональне тестування |
| Test design techniques | manual | test design, boundary value, equivalence partitioning, decision table, pairwise, тест-дизайн |
| Test documentation | manual | test cases, test plan, checklists, test strategy document, тест-кейси, тест-кейсы, чек-листи |
| Exploratory testing | manual | exploratory, дослідницьке тестування |
| Regression testing | manual | regression, регресійне тестування, регрессионное тестирование |
| Web testing | manual | web testing, cross-browser, devtools, chrome devtools |
| Accessibility testing | manual | accessibility, a11y, wcag |
| Usability testing | manual | usability, ux testing |
| Bug tracking | manual | jira, youtrack, bug reports, баг-репорти, баг-репорты |
| Test management tools | manual | testrail, zephyr, qase, xray, testlink |
| Selenium | automation | selenium webdriver, webdriver, selenide, selenium grid |
| Playwright | automation | playwright test |
| Cypress | automation | cypress.io |
| WebdriverIO | automation | wdio |
| BDD | automation | cucumber, gherkin, specflow, serenity bdd |
| Test frameworks (unit) | automation | junit, testng, pytest, jest, mocha, nunit, xunit, vitest |
| Framework design | automation | page object, page object model, test framework from scratch, automation framework architecture |
| Test reporting | automation | allure, extent reports, reportportal |
| Visual testing | automation | visual regression, applitools, percy |
| Java | programming | java 11, java 17, java 21, jvm |
| Python | programming | python3 |
| JavaScript | programming | js, node.js, nodejs |
| TypeScript | programming | — |
| C# | programming | c#, .net, dotnet |
| Kotlin | programming | — |
| Git | programming | github, gitlab, bitbucket, code review, pull requests, merge requests |
| API testing | api | rest api testing, api testing, тестування api, тестирование api |
| Postman | api | newman |
| REST Assured | api | restassured, rest-assured |
| Contract testing | api | pact, consumer-driven contracts, spring cloud contract |
| GraphQL | api | — |
| gRPC | api | protobuf |
| SOAP | api | soapui, wsdl |
| Load testing | performance | performance testing, навантажувальне тестування, нагрузочное тестирование, stress testing |
| JMeter | performance | apache jmeter |
| k6 | performance | grafana k6 |
| Gatling | performance | — |
| Security testing | security | owasp, penetration testing, pentest, burp suite, owasp zap |
| Mobile testing | mobile | мобільне тестування, мобильное тестирование, android testing, ios testing |
| Appium | mobile | — |
| Native mobile tools | mobile | espresso, xcuitest, detox |
| CI/CD | cicd_devops | jenkins, github actions, gitlab ci, azure devops, teamcity, circleci, ci/cd pipelines |
| Docker | cicd_devops | docker compose, containers |
| Kubernetes | cicd_devops | k8s, helm |
| Linux | cicd_devops | bash, shell scripting, command line |
| Cloud | cicd_devops | aws, azure, gcp |
| Monitoring and logs | cicd_devops | grafana, kibana, elk, datadog, sentry |
| SQL | data | mysql, postgresql, postgres, ms sql, oracle, sql queries |
| NoSQL | data | mongodb, redis, cassandra, dynamodb |
| Data / ETL testing | data | etl testing, data validation, dwh testing, data quality, great expectations |
| Test data management | data | test data, synthetic data, faker |
| AI coding assistants | ai_quality | github copilot, copilot, cursor ai, cursor ide, claude code, chatgpt, codeium, windsurf |
| Agentic test development | ai_quality | ai agents for testing, agentic testing, autonomous testing agents, coding agents, self-healing tests |
| MCP-based test tooling | ai_quality | mcp, model context protocol, playwright mcp |
| AI-assisted test design | ai_quality | ai-generated test cases, ai test generation, test generation with llm |
| LLM evaluation | ai_quality | evals, llm evals, evaluation datasets, golden dataset, llm-as-judge, llm as a judge, promptfoo, ragas, deepeval |
| AI red-teaming | ai_quality | prompt injection, jailbreak testing, red teaming, adversarial testing, guardrails |
| Testing LLM features | ai_quality | testing ai features, ai testing, llm testing, chatbot testing, rag testing, non-deterministic outputs |
| Quality gates for AI-generated code | ai_quality | ai code review, review of ai-generated code, ai-generated code quality |
| LLM observability | ai_quality | langfuse, langsmith, arize phoenix, llm tracing |
| Prompt engineering | ai_quality | prompting, prompt design |
| Data annotation | ai_quality | data labeling, data annotation, rlhf, ai trainer |
| Test strategy | process | test strategy, test approach, quality strategy |
| Agile / Scrum | process | scrum, kanban, agile |
| Release management | process | release testing, go/no-go, release sign-off |
| Shift-left / quality engineering | process | shift left, quality engineering, qa process improvement |
| ISTQB | process | istqb certified, istqb foundation |
| Mentoring | soft | mentor, mentorship, onboarding juniors |
| Team leadership | soft | qa lead, team lead, lead a team, people management |
| Stakeholder communication | soft | communication with stakeholders, client communication |
| Domain: fintech | domain | fintech, banking, payments, trading |
| Domain: e-commerce | domain | e-commerce, ecommerce, retail |
| Domain: healthcare | domain | healthcare, medtech, hipaa |
| Domain: igaming | domain | igaming, gambling, betting |
| Domain: gamedev | domain | game testing, gamedev, game qa |
