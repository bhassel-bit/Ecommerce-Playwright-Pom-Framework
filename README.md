# Ecommerce Playwright POM Framework

Day 30 CloudBerry automation training project by Brook Hassel.

## Architecture
- pages/: reusable page objects, locators and actions
- tests/: six business-readable test specifications
- utils/: JSON login data and environment-based credential validation
- playwright.config.js: browser projects, retries and reporting

## Coverage
TC01 launch; TC02 five login scenarios; TC03 cart; TC04 checkout; TC05 wishlist; TC06 affiliate.
Ten scenarios across Chromium, Firefox, Edge and WebKit (40 executions).

## Setup
Run npm ci and npx playwright install chromium firefox webkit.
Microsoft Edge must be installed. Use only an authorized training account.
Set TEST_EMAIL and TEST_PASSWORD in your terminal (do not commit credentials).

## Execution
- npm test — all browser projects
- npm run regression — regression tests
- npm run sanity — launch and valid login
- npm run datadriven — five login scenarios per browser
- npx playwright test --project=firefox — one browser
- npx playwright show-report — local HTML report

Four local workers, one CI worker, one retry, screenshots on failure,
video and trace on first retry. Reports can contain sensitive data;
do not upload them. Checkout and affiliate tests modify training account data.

## Validation status
All 40 tests discovered successfully. Launch and add-to-cart passed across
all four browser projects (8 executions). The remaining 32 executions require
training-account credentials and have not yet been verified in this framework.

## CI
The GitHub Actions workflow supports manual execution.
Configure TEST_EMAIL and TEST_PASSWORD as repository secrets before running it.
