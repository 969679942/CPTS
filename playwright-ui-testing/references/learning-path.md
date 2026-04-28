# Learning Path

Use this plan for someone learning TypeScript + Playwright from a testing perspective rather than a pure API perspective.

## Stage 1: Core TypeScript For Tests

Learn enough TypeScript to read and write tests comfortably:

- `type` and `interface`
- function parameters and return types
- async/await
- arrays of typed test data
- object destructuring in fixtures

Practice:

- write a typed `LoginUser` object
- write a helper `createUser(overrides)` that returns typed defaults
- refactor a plain JavaScript async function into typed TypeScript

## Stage 2: Core Playwright Mental Model

Understand these ideas before deep framework features:

- browser, context, page
- locator vs element handle
- auto-waiting
- assertions with `expect`
- isolation between tests

Practice:

- open a page and assert a heading
- fill a form and assert validation
- compare a brittle CSS selector against a resilient `getByRole` locator

## Stage 3: Real UI Test Design

Learn how to decide what belongs in a UI test:

- happy path checkout or sign-in
- validation errors
- role-based access
- save-and-refresh persistence
- search and filtering

Practice:

- write one smoke test
- write one negative validation test
- extract duplicated setup into a fixture

## Stage 4: Maintainability And Flake Resistance

Focus on making tests survive product change:

- replace positional selectors
- remove hard waits
- isolate state
- shrink page objects
- use traces and screenshots to debug failures

Practice:

- take one intentionally flaky test and stabilize it
- review one spec file with the checklist in `review-checklist.md`

## Stage 5: Expert Habits

Start thinking like a senior UI automation engineer:

- choose the cheapest level of test that proves the behavior
- protect the suite from accidental complexity
- design tests as executable product examples
- push for accessibility and testability improvements in the app

Teaching rule:

When explaining Playwright to a learner, always answer both questions:

1. What code should we write?
2. Why is this the safer testing choice?
