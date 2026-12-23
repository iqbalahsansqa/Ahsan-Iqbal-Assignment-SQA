SauceDemo Test Automation Framework
Project Overview

This project is developed as part of the Part 2: Automation Framework assignment.

The objective is to build an automated testing framework for SauceDemo using Cypress and JavaScript.

The framework covers the main application workflows, including user authentication, product navigation, shopping cart operations, checkout, and Dynamic Catalog navigation.

The project follows a modular approach by using reusable Cypress commands, organized test files, application locators, and assertions to keep the test scripts maintainable.

Technology Stack
Automation Tool: Cypress
Programming Language: JavaScript
Testing Framework: Mocha
Assertion Library: Chai (integrated with Cypress)
Application Under Test: SauceDemo
Test Runner: Cypress Test Runner
Test Coverage

The automation framework currently contains three main test suites.

1. Login Automation

Tests the login functionality using the available SauceDemo user accounts.

Test scenarios:

Login with standard_user.
Login with locked_out_user.
Login with problem_user.
Login with performance_glitch_user.
Login with error_user.
Login with visual_user.
Verify successful login and inventory page navigation.
Verify the appropriate error message for a locked-out user.
2. Complete E2E Purchase Workflow

Covers the complete shopping and checkout process.

Test scenarios:

Login to the application.
Open Sauce Labs Backpack product details.
Verify product image visibility.
Return to the products page.
Open Sauce Labs Bike Light product details.
Add the product to the shopping cart.
Verify the cart badge and selected product.
Proceed to checkout.
Enter customer information.
Verify checkout overview.
Complete the order.
Verify successful order confirmation.
Generate the PDF order.
Return to the products page.
3. Dynamic Catalog Navigation

Tests navigation through the Dynamic Catalog section.

Test scenarios:

Login to the application.
Open the hamburger menu.
Navigate to the Dynamic Catalog section.
Open Lazy Load.
Navigate to Spinner.
Navigate to Slider.
Project Structure
text
SauceDemo-Automation/
¦
+-- cypress/
¦   +-- e2e/
¦   ¦   +-- login.cy.js
¦   ¦   +-- purchase.cy.js
¦   ¦   +-- dynamic-catalog.cy.js
¦   ¦
¦   +-- fixtures/
¦   ¦
¦   +-- screenshots/
¦   ¦
¦   +-- support/
¦   ¦   +-- commands.js
¦   ¦   +-- e2e.js
¦   ¦
¦   +-- videos/
¦
+-- node_modules/
¦
+-- cypress.config.js
+-- package.json
+-- package-lock.json
+-- README.md

Framework Implementation
1. Reusable Custom Commands

To avoid repeating the same login steps in multiple test files, a reusable custom command has been implemented.

File: cypress/support/commands.js

javascript
Cypress.Commands.add('login', (
  username = 'standard_user',
  password = 'secret_sauce'
) => {

  cy.visit('https://www.saucedemo.com/');

  cy.get('[data-test="username"]')
    .should('be.visible')
    .type(username);

  cy.get('[data-test="password"]')
    .should('be.visible')
    .type(password);

  cy.get('[data-test="login-button"]')
    .should('be.visible')
    .click();

  cy.url().should('include', '/inventory.html');

});


The command accepts custom credentials and uses default credentials when no parameters are provided.

Usage:

javascript
// Login using default credentials
cy.login();

// Login using a specific user
cy.login('problem_user', 'secret_sauce');


The command is reused in both the Purchase Workflow and Dynamic Catalog Navigation test suites.

The Login Automation suite uses the same command for successful login scenarios. The locked-out user is tested separately because the expected result is an error message rather than successful navigation.

2. Test Setup

Custom commands are imported through the Cypress support file.

File: cypress/support/e2e.js

javascript
import './commands';


This makes the custom login command available across the test suites.

3. Test Organization

Each workflow is maintained in a separate spec file:

Test file	Description
login.cy.js	Login scenarios for different user accounts
purchase.cy.js	End-to-end product purchase and checkout
dynamic-catalog.cy.js	Dynamic Catalog navigation

The beforeEach() hook is used in workflows that require authentication so the application is opened and the user is logged in before each test.

4. Locators and Assertions

The framework primarily uses SauceDemo's data-test attributes to identify application elements.

Examples:

javascript
cy.get('[data-test="username"]');
cy.get('[data-test="password"]');
cy.get('[data-test="login-button"]');
cy.get('[data-test="checkout"]');


Assertions are used to verify application behavior and expected results.

Examples:

javascript
cy.get('[data-test="shopping-cart-badge"]')
  .should('be.visible')
  .and('contain', '1');

javascript
cy.get('[data-test="complete-header"]')
  .should('contain', 'Thank you for your order!');

Installation and Setup
Prerequisites

Make sure the following are installed:

Node.js
npm
Visual Studio Code or another code editor
Git
Step 1: Clone the Repository
bash
git clone YOUR_GITHUB_REPOSITORY_URL


Navigate to the project directory:

bash
cd SauceDemo-Automation

Step 2: Install Dependencies
bash
npm install

Step 3: Open Cypress
bash
npx cypress open


Select E2E Testing, choose a browser, and select the test file you want to execute.

Running Tests
Run all test suites in headless mode
bash
npx cypress run

Run a specific test suite

Login Automation:

bash
npx cypress run --spec "cypress/e2e/login.cy.js"


Purchase Workflow:

bash
npx cypress run --spec "cypress/e2e/purchase.cy.js"


Dynamic Catalog Navigation:

bash
npx cypress run --spec "cypress/e2e/dynamic-catalog.cy.js"

Open Cypress Test Runner
bash
npx cypress open

Test Results and Reporting

Cypress provides test execution results in the terminal and through its interactive Test Runner.

The framework can also capture screenshots when tests fail during headless execution.

Test screenshots are stored in:

text
cypress/screenshots/


Video recording can be enabled in cypress.config.js:

javascript
video: true


When enabled, videos from headless test execution are stored in:

text
cypress/videos/

Test Credentials

The SauceDemo application provides sample user accounts on its login page.

The automation scripts use the following accounts:

Username	Purpose
standard_user	Standard application testing
locked_out_user	Negative login testing
problem_user	Problem user behavior
performance_glitch_user	Performance-related behavior
error_user	Error-related behavior
visual_user	Visual behavior testing

Password: secret_sauce

GitHub Repository

The source code for this automation framework is maintained in a public GitHub repository.

Repository: YOUR_GITHUB_REPOSITORY_URL

Conclusion

This project demonstrates the use of Cypress to automate the main workflows of the SauceDemo application.

The framework separates test scenarios into individual spec files and uses reusable custom commands to reduce code duplication.

It covers login validation, product navigation, cart management, checkout, order confirmation, and Dynamic Catalog navigation.

The implementation provides a foundation for extending the framework with additional test scenarios, test data management, and reporting capabilities.