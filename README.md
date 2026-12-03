# Playwright E2E Testing

## 1. Testing Philosophy

### 1.1 Test User-Visible Behavior

**Recommendation**
- Write tests from the end user's perspective.
- Verify what users can see and do: rendered content, navigation, form submissions, and visible feedback.
- Avoid coupling tests to internal implementation details that users do not observe.

### 1.2 Avoid Testing Third-Party Dependencies

**Recommendation**
- Use the real application backend for E2E tests to verify actual frontend-backend integration.
- Mock third-party APIs to avoid depending on external services.

**Why**
- Testing against the real backend gives confidence that frontend and backend work together correctly.
- Mocking external APIs makes tests more reliable and independent of third-party availability.

### 1.3 Test Isolation

**Recommendation**

- Each test should run independently with its own browser context, cookies, storage, and test data. Never rely on another test's execution

**Why**
- Improves test reliability and reproducibility.
- Makes debugging easier and prevents failures in one test from affecting others.

## 2. Locators

### 2.1 Use Locators

**Recommendation**
- Use Playwright's built-in locator APIs to find elements.
- Prefer locators that reflect how users and assistive technologies identify elements, such as:
  - `getByRole()`
  - `getByLabel()`
  - `getByText()`
  - `getByPlaceholder()` where appropriate
- Use `getByTestId()` when a dedicated test ID is the clearest and most stable contract for the element.
- Avoid brittle CSS or XPath selectors that depend on DOM structure or styling.
- Use locator chaining and filtering to identify elements within specific sections or containers.
- Avoid `first()`, `last()`, or `nth()` 
- Prefer `getByRole()` whenever possible, as it encourages testing elements through their accessible roles and names.

### 2.2 Filter Locators

**Recommendation**
- Use `filter({ has: ... })` to find elements containing a specific child element.
- Use `filter({ hasText: ... })` to find elements containing specific text.

**Example**
```ts
const productCard = page
  .getByTestId('product-card')
  .filter({ hasText: 'Backpack' });

await productCard.getByRole('button', { name: 'Add to Cart' }).click();
```

**Why**
- Helps identify specific elements when multiple elements share the same role or structure.

### 2.3 Locator Operators

**Recommendation**
- Use `and()` to combine two locators that must match the same element.
- Use `or()` to combine locators when either of two elements may be present.

**Example**
```ts
// Match an element that is both a button and has a specific test ID.
const saveButton = page
  .getByRole('button')
  .and(page.getByTestId('save-button'));

// Match either a dialog or an alert.
const message = page
  .getByRole('dialog')
  .or(page.getByRole('alert'));
```

### 2.4 Use Codegen
   **In my Opinion** 
- I prefer writing locators manually rather than relying on Codegen.

**Recommendation**
- Use Playwright Codegen to generate candidate locators and record user interactions.
- Review and improve generated code before adding it to the test suite.

**Example**
```bash
npx playwright codegen https://your-app.example
```

**Why**
- Speeds up test writing, but generated locators are not always the most reliable.

## 3. Assertions

### 3.1 Prefer Web-First Assertions

**Recommendation**
- Prefer auto-retrying assertions such as `toBeVisible()`, `toHaveText()`, `toHaveValue()`, and `toHaveURL()`.
- Avoid manual assertions using methods like `isVisible()`.
- Avoid `waitForTimeout()` for waiting on UI changes.
- Use hard assertions by default and `expect.soft()` when checking multiple independent conditions without stopping at the first failure.

**Example**
```ts
// Preferred
await expect(
  page.getByRole('heading', { name: 'Welcome' })
).toBeVisible();

// Avoid
expect(
  await page.getByRole('heading', { name: 'Welcome' }).isVisible()
).toBe(true);

// Soft assertions
await expect.soft(page.getByTestId('course-title')).toHaveText('React');
await expect.soft(page.getByTestId('course-status')).toHaveText('Published');
```

**Why**
- Reduces flaky tests caused by timing issues.
- Makes failures easier to identify and debug.

## 4. Fixtures

Fixtures provide reusable setup and teardown for tests. Use them to prepare resources or state that tests need, while keeping them focused and simple.

### 4.1 Prefer Built-in Fixtures

**Recommendation**
- Use Playwright's built-in fixtures such as `page`, `context`, `browser`, and `request` whenever possible.
- Use `page` for UI interactions, `context` for separate browser sessions, `browser` for shared across tests to optimize resource, and `request` for API calls or test-data setup.

**Why**
- Reduces unnecessary setup code and provides managed browser resources.

### 4.2 Use Custom Fixtures When Needed

**Recommendation**
- Create custom fixtures with `test.extend()` when multiple tests need reusable setup and teardown, such as authentication or prepared test data.
- Keep each fixture focused on one responsibility.
- Put setup before `await use()` and cleanup after it.

**Example**
```ts
import { test as base } from '@playwright/test';

export const test = base.extend({
  loggedInPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill('example@example.com');
    await page.getByLabel('Password').fill('test-password');
    await page.getByRole('button', { name: 'Log in' }).click();
    await page.waitForURL('**/dashboard');

    await use();
  },
});
```

**Why**
- Keeps shared setup in one place and allows Playwright to manage its lifecycle.

# 5. Project Structure and Responsibilities

**Recommendation**
- Separate test scenarios, Page Object Models, fixtures, helpers, and project setup based on their responsibilities.
- Not all folders and patterns are required; use only those the project needs.


**Suggested Structure**
```text
e2e/
├── tests/
│   ├── auth/
│   ├── courses/
│   └── chat/
├── pages/          # Page Object Models
├── fixtures/       # Custom fixtures and shared setup
├── helpers/        # General-purpose utilities
├── setup/          # Suite-wide initialization (when needed)
└── playwright.config.ts
```

**Responsibilities**

| Area | Responsibility |
|---|---|
| `pages/` | Encapsulate page-specific locators and actions. |
| `fixtures/` | Manage reusable dependencies and setup/teardown. |
| `helpers/` | Provide general-purpose utilities not tied to a specific page. |
| `setup/` | Handle initialization that needs to run once before the test suite. |
| `playwright.config.ts` | Configure browsers, projects, base URL, retries, and reporters. |

## 6. Test Execution and CI

### 6.1 Run Tests in CI

**Recommendation**
- Run E2E tests automatically in the CI pipeline, such as on pull requests and pushes.

### 6.2 Use Parallelism and Sharding When Needed

**Recommendation**
- Keep tests independent and avoid shared mutable data that can cause conflicts.
- Use parallel execution when tests are safe to run concurrently.
- Consider sharding large test suites across multiple CI jobs to reduce execution time.

**Example**
```bash
npx playwright test --shard=1/3
```

**Why**
- Improves execution speed while reducing the risk of race conditions and flaky tests.
## 7. Debugging

**Recommendation**
- Use Trace Viewer to inspect test actions, DOM snapshots, and network activity.
- Enable trace recording for every test run using `trace: 'on'`.
- Use `video: 'retain-on-failure'` to keep recordings only for failed tests.
- Use both traces and videos to investigate test failures.

**Example**
```ts
// playwright.config.ts
export default defineConfig({
  use: {
    trace: 'on',
    video: 'retain-on-failure',
  },
});
```

**Why**
- Traces provide detailed execution information, while videos show the browser interactions leading to a failure.

## 8. Visual Testing

Visual testing helps detect unintended UI changes by comparing screenshots against approved baseline images.

**Recommendation**
- Use Playwright's `toHaveScreenshot()` for important and stable UI screens.
- Keep visual tests separate from functional E2E tests.
- Avoid testing every page or element visually unless there is a clear need.
- Run visual tests in a consistent environment to reduce unexpected differences.
- Update baseline screenshots when visual changes are intentional.

**Why**
- Helps catch unintended visual regressions that functional assertions may not detect.

## 9. Anti-Patterns

The following practices should be avoided in the test suite:

| Anti-pattern | Why to avoid it |
|---|---|
| Using fixed waits like `waitForTimeout()` or manual assertions for asynchronous UI | Causes unnecessary delays and flaky tests. |
| Using brittle CSS/XPath selectors or unnecessary test IDs | Makes tests harder to maintain when the UI changes. |
| Using `first()`, `last()`, or `nth()` to bypass ambiguous locators | May cause tests to interact with the wrong element. |
| Sharing mutable test data between parallel tests | Can cause race conditions and unpredictable failures. |
| Depending on third-party services being available during every test | Can cause failures unrelated to the application. |

