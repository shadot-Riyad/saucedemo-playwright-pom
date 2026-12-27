# SauceDemo UI Automation (Selenium)

UI tests for https://www.saucedemo.com using Selenium WebDriver, Mocha, Chai and Page Object Model.

## Test Coverage
- Login
- Cart
- Checkout

## Folder Structure
```
config/      base URL and timeout settings
pages/       page classes
test-data/   users and checkout data
tests/       test files
utils/       driver setup and screenshot helper
```

## Requirements
- Node.js
- Google Chrome or the browser set in utils/driverFactory.js
- Java (for the Allure report)

## How to Run
```bash
npm install
npm run test:allure
npm run allure:generate
npm run allure:open
```
