---
name: playwright-ui-testing
description: Design, implement, refactor, and review TypeScript Playwright UI automation for web apps. Use when Codex needs to create or maintain end-to-end or UI-focused integration tests, choose resilient locators, structure fixtures and page objects, debug flaky tests, replace brittle waits or selectors, or teach Playwright testing patterns to a learner.
---

# Playwright UI Testing

## Overview

Use this skill to produce maintainable TypeScript + Playwright UI tests that behave like a user and fail with useful diagnostics. Prefer patterns that improve reliability, readability, and onboarding over abstractions that hide intent.

Read [references/spec-template.md](references/spec-template.md) when creating a new test file or refactoring a brittle one.
Read [references/review-checklist.md](references/review-checklist.md) when reviewing an existing suite or debugging flakiness.
Read [references/learning-path.md](references/learning-path.md) when the user is learning TypeScript + Playwright and needs a staged practice plan.

## Working Style

1. Inspect the existing Playwright setup before proposing new structure.
2. Identify the test intent first: smoke, regression, workflow, permission, validation, or visual confidence.
3. Automate user-observable behavior rather than framework internals.
4. Start with the smallest reliable path, then expand coverage.
5. Explain tradeoffs when teaching. Do not only provide code; explain why the pattern is safer.

## Test Design Defaults

- Prefer one spec file per feature or user journey.
- Keep each test focused on one business outcome.
- Use `test.step()` for long journeys with meaningful checkpoints.
- Use page objects only when they reduce duplication across tests. Do not create a page object for every page by default.
- Put shared setup in fixtures when it represents reusable state or capabilities. Do not hide core test intent inside fixtures.
- Keep assertions close to the action that should cause them.

## Locator Policy

Choose locators in this order unless the product gives a stronger contract:

1. `getByRole()` with accessible name
2. `getByLabel()` for form controls
3. `getByPlaceholder()` or `getByText()` when the text is the contract
4. `getByTestId()` for intentionally stable hooks
5. CSS or XPath only as a last resort

When writing locators:

- Prefer semantic uniqueness over positional uniqueness.
- Avoid `nth()` unless the order itself is the requirement.
- Avoid long CSS chains tied to DOM shape.
- If the UI is hard to target reliably, recommend adding accessibility labels or test ids instead of encoding fragility into the test.

## Waiting And Assertions

- Rely on Playwright auto-waiting before adding explicit waits.
- Prefer `expect(locator)` assertions over manual polling.
- Assert visible user outcomes such as text, URL, enabled state, toast messages, table rows, and persisted values.
- Use `waitForResponse` or request inspection only when the test intent depends on a specific backend event.
- Never add `waitForTimeout()` except for temporary local debugging. Remove it before finishing.
- If a test is flaky, first suspect race conditions, shared state, ambiguous locators, background animations, and hidden network dependencies.

## State, Data, And Isolation

- Reuse authenticated state with `storageState` when login is not the behavior under test.
- Create or seed data through APIs, fixtures, or controlled setup instead of relying on leftover environment state.
- Keep tests independent and runnable in any order.
- Mock network calls only when the test is intentionally isolating UI behavior. Do not mock away the core path of an end-to-end test.

## TypeScript Guidance

- Use explicit helper return types when they improve readability.
- Model repeated data with typed factories instead of ad hoc object literals spread across specs.
- Keep helper utilities small and composable.
- Prefer straightforward async code over abstraction-heavy wrappers around Playwright primitives.

## Review Heuristics

Flag these issues early:

- brittle selectors tied to classes or DOM depth
- assertions that do not prove the user outcome
- hard waits and hidden retries
- oversized page objects that become a second test framework
- fixtures with side effects that make tests order-dependent
- tests that cover too many concerns and fail unclearly

## Teaching Mode

When the user is learning:

- explain the reason behind each Playwright primitive you choose
- show the minimal good pattern before advanced abstractions
- compare the recommended approach against a common anti-pattern
- keep examples short enough to type and run in one sitting

## Delivery Expectations

When using this skill, aim to leave the project with:

- a clear spec layout
- resilient locators
- deterministic setup
- assertions that describe behavior
- concise comments only where the test intent would otherwise be unclear
