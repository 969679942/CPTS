# Spec Template

Use this template when creating a new Playwright spec. Adapt naming and fixture setup to the existing repo before adding new conventions.

```ts
import { test, expect } from '@playwright/test';

test.describe('checkout flow', () => {
  test('user can submit an order with valid details', async ({ page }) => {
    await page.goto('/checkout');

    await page.getByLabel('Email').fill('buyer@example.com');
    await page.getByLabel('Card number').fill('4242 4242 4242 4242');
    await page.getByRole('button', { name: 'Place order' }).click();

    await expect(
      page.getByRole('heading', { name: 'Thanks for your order' })
    ).toBeVisible();
    await expect(page).toHaveURL(/confirmation/);
  });
});
```

## Authoring Notes

- Name tests from the user outcome, not the click sequence.
- Keep one primary assertion theme per test.
- If setup is noisy, move only the repeated setup into fixtures or helper functions.
- If multiple tests share the same area, create a focused page object around business actions, not around every DOM node.

## Refactor Triggers

Refactor when you see:

- three or more tests repeating the same setup steps
- locators copied across files with different wording
- helper methods that return raw CSS selectors instead of locators
- tests failing because setup responsibilities are spread across before hooks, fixtures, and inline code
