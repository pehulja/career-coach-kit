# Example module (synthetic — the depth every full module needs)

- This example is invented for illustration: it shows the depth, not his plan.
- It assumes a TypeScript + Playwright lab project and the `self` mode for `write_tests`; adapt the language, tools
  and wording to his choices.
- The URLs were checked live on 2026-12-04.

```json
{
  "id": "R2.3",
  "title": "API tests with contract checks in the lab project",
  "detail": "full",
  "priority": "core",
  "month": "2027-02",
  "weeks": "W1–W2",
  "hours": 10,
  "activity": "write_tests",
  "mode": "self",
  "concepts": [
    "what an API test checks beyond the status code: body shape, types, headers, error format",
    "HTTP status code classes and which codes an API should return for validation, auth and not-found errors",
    "request contexts in Playwright: base URL, auth headers, reusing a context across tests",
    "JSON Schema basics: type, required, properties, additionalProperties; validating a response against a schema",
    "test data for API tests: create through the API, clean up after, never depend on test order",
    "consumer-driven contract testing: who owns the contract, what the provider verifies, why it catches breaking changes earlier than end-to-end tests",
    "the difference between a contract test and a functional API test, and when each is worth writing",
    "the Pact workflow at a high level: consumer test → pact file → provider verification",
    "negative tests: invalid input, missing auth, wrong method; which ones are worth automating",
    "keeping API tests fast and independent so they can run on every push"
  ],
  "resources": [
    {"name": "Playwright docs — API testing", "url": "https://playwright.dev/docs/api-testing",
     "note": "free · 30 min · whole page; skip the 'Using request context' section until test 3"},
    {"name": "MDN — HTTP response status codes", "url": "https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status",
     "note": "free · 15 min · read the 2xx, 4xx and 5xx lists only"},
    {"name": "JSON Schema — Creating your first schema", "url": "https://json-schema.org/learn/getting-started-step-by-step",
     "note": "free · 30 min · whole tutorial"},
    {"name": "Martin Fowler — Contract Test", "url": "https://martinfowler.com/bliki/ContractTest.html",
     "note": "free · 10 min · whole article"},
    {"name": "Pact docs — How Pact works", "url": "https://docs.pact.io/getting_started/how_pact_works",
     "note": "free · 20 min · consumer and provider sections; skip the Pact Broker for now"}
  ],
  "practice": "You write the API test suite for the lab app's orders endpoints (create, read, list, cancel) in the lab project: positive and negative tests, a JSON Schema check on every response, test data created and removed through the API. Then you add one consumer contract test for the 'create order' call. Claude reviews each of your diffs and asks you to explain one design choice per test file.",
  "acceptance": [
    "≥ 20 API tests for the orders endpoints, written by you, merged in the lab repo",
    "every response body is validated against a committed JSON Schema",
    "tests pass in any order and in parallel (run with 4 workers, 3 times, 0 failures)",
    "one consumer contract test produces a pact file committed in the repo",
    "the API tests run in CI on every push and finish in under 2 minutes"
  ],
  "deliverable": "tests/api/ in the lab repo, schemas/ folder, one pact file, CI job for API tests",
  "achievement": "22 API tests + 1 contract test, 0 failures in 3 parallel runs, CI time 74 s",
  "self_check": [
    "Why is a 200 status code not enough for an API test to pass? Give two checks you added and what each catches.",
    "Your create-order test leaves data behind when it fails halfway. How do you make cleanup reliable?",
    "What does a consumer contract test catch that your functional API tests don't, and what does it not catch?",
    "Walk through what happens between the consumer test and the provider verification in Pact.",
    "Which negative tests did you decide not to automate, and why?"
  ],
  "area": "test automation",
  "unlocks": [{"skill": "API testing", "level": 2}, {"skill": "Contract testing", "level": 1}],
  "okr": "2027-Q1/O2/KR1"
}
```

## Why this passes the lint
- 10 concepts (≥ 8); 5 resources, each scoped; 5 acceptance criteria (3–6); the achievement has numbers; 5 viva
  questions (3–5); `activity` and `mode` are set.
- The practice names the lab project and says who types (`self`); the criteria prove **his** work ("written by you").
- **Under `claude_reviewed`,** the practice would read "Claude writes the suite from your test list; you review every
  diff and explain it back". The criteria would prove understanding instead: "explain each test's purpose without
  notes", "find the defect Claude planted in one test".
