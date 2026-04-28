# Review Checklist

Use this checklist for code review, flaky test triage, or suite hardening.

## Reliability

- Does the test rely on `waitForTimeout()` or arbitrary sleeps?
- Are locators semantic and stable?
- Is shared state leaking between tests?
- Can the test run in isolation and in parallel?
- Does the assertion wait on the actual user-visible outcome?

## Maintainability

- Is the test intent obvious from the title?
- Is the setup proportionate to the scenario?
- Are helpers and page objects reducing duplication instead of hiding behavior?
- Are comments explaining intent instead of narrating code?
- Is test data close to the scenario and clearly named?

## Playwright-Specific Smells

- `locator('div > div > ...')` style selectors
- repeated `page.reload()` to work around race conditions
- assertions against implementation details such as internal IDs unless they are the product contract
- a single page object owning every action for the whole app
- retries used as a substitute for deterministic waits

## Preferred Fix Order

1. Fix locator quality.
2. Fix state isolation.
3. Fix waiting strategy and assertions.
4. Simplify overgrown helpers or fixtures.
5. Reevaluate whether the test belongs at UI level at all.
