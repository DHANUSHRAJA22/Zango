# Zango E2E Tests Documentation

This directory contains end-to-end (E2E) tests for the Zango App Panel using Cypress with Cucumber BDD framework.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [Running Tests](#running-tests)
- [Project Structure](#project-structure)
- [Writing Tests](#writing-tests)
- [Contributor Guidelines](#contributor-guidelines)
- [Sample Output](#sample-output)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Node.js (version 12 or higher)
- npm or yarn package manager
- Chrome browser (for Cypress)
- Running Zango App Panel instance

## Setup Instructions

### 1. Install Dependencies

Navigate to the e2e-tests directory and install required packages:

```bash
cd e2e-tests
npm install
```

### 2. Install Cypress

If Cypress is not already included in dependencies, install it:

```bash
npm install cypress --save-dev
```

### 3. Verify Installation

Open Cypress Test Runner to verify installation:

```bash
npx cypress open
```

### 4. Environment Configuration

Update the `local_domains.txt` file with your local development URLs if needed.

## Running Tests

### Run All Tests in Headless Mode

```bash
npx cypress run
```

### Run Tests in Interactive Mode

```bash
npx cypress open
```

### Run Specific Feature File

```bash
npx cypress run --spec "cypress/e2e/featureFiles/1_appLaunchFeature/appLaunch.feature"
```

### Run All Scenarios with Cucumber Reports

```bash
npx cypress run
node cucumber-html-report.js
```

## Project Structure

```
e2e-tests/
├── cypress/
│   ├── e2e/
│   │   ├── featureFiles/          # Gherkin feature files
│   │   │   ├── 1_appLaunchFeature/
│   │   │   │   ├── appLaunch.feature
│   │   │   │   └── appUpdateDetails.feature
│   │   │   ├── 2_userRoleFeature/
│   │   │   ├── 3_userFeature/
│   │   │   ├── 4_policiesFeature/
│   │   │   ├── 5_taskFeature/
│   │   │   └── 6_packageFeature/
│   │   ├── stepDefinitions/       # Step implementation files
│   │   └── utils/                 # Helper utilities
│   ├── fixtures/                  # Test data files
│   └── support/                   # Support files
├── cypress.config.js              # Cypress configuration
├── package.json                   # Dependencies and scripts
├── cucumber-html-report.js        # Report generation script
├── local_domains.txt              # Local domain configuration
└── README.md                      # This file
```

## Writing Tests

### Feature File Structure

Feature files use Gherkin syntax and follow this structure:

```gherkin
Feature: Feature Name
    Background: Common setup steps
        Given Admin logins successfully and lands on the home page of App panel
    
    Scenario: Test scenario description
        When User performs an action
        And User performs another action
        Then Expected outcome should occur
```

### Step Definitions

Step definitions are located in `cypress/e2e/stepDefinitions/` and implement the steps defined in feature files:

```javascript
import { Given, When, Then } from 'cypress-cucumber-preprocessor/steps';

Given('Admin logins successfully and lands on the home page of App panel', () => {
  // Implementation
});

When('Admin clicks on the app launch button on homepage', () => {
  // Implementation
});

Then('App should be successfully Launched', () => {
  // Implementation
});
```

## Contributor Guidelines

### Adding New Test Scenarios

1. **Create Feature File**: Add new `.feature` files in the appropriate feature directory
2. **Follow Naming Convention**: Use descriptive names like `1_appLaunchFeature`, `2_userRoleFeature`
3. **Write Clear Scenarios**: Use descriptive Given-When-Then statements
4. **Implement Step Definitions**: Create corresponding step implementations
5. **Add Test Data**: Place test data in the `fixtures` directory

### Best Practices

- **Keep scenarios focused**: Each scenario should test one specific functionality
- **Use meaningful names**: Feature and scenario names should be descriptive
- **Reuse step definitions**: Create reusable steps for common actions
- **Add proper assertions**: Always verify expected outcomes
- **Handle waits properly**: Use appropriate waits for dynamic content
- **Clean up data**: Ensure tests don't leave behind test data

### Code Structure Guidelines

```javascript
// Good: Descriptive step definition
When('Admin fills the app launch form with valid data and submits', () => {
  cy.get('[data-testid="app-name"]').type('TestApp');
  cy.get('[data-testid="submit-button"]').click();
});

// Good: Proper assertion with meaningful message
Then('App should be successfully launched', () => {
  cy.contains('App Launch Initiated Successfully').should('be.visible');
  cy.url().should('include', '/apps');
});
```

### Pull Request Guidelines

1. Create descriptive PR titles referencing issue numbers
2. Include test coverage information
3. Ensure all tests pass before submitting
4. Add documentation for new features
5. Follow the project's coding standards

## Sample Output

### Successful Test Run

```bash
$ npx cypress run

  Running:  cypress/e2e/featureFiles/1_appLaunchFeature/appLaunch.feature

  Feature: App Launch and Validation
    ✓ App Launch with valid data (2.5s)

  1 passing (3s)

========================================================================================

  (Run Finished)

       Spec                                              Tests  Passing  Failing  Pending  Skipped  
  ┌────────────────────────────────────────────────────────────────────────────────────────────────┐
  │ ✓  appLaunch.feature                           00:03        1        1        0        0        0 │
  └────────────────────────────────────────────────────────────────────────────────────────────────┘
    ✓  All specs passed!                           00:03        1        1        0        0        0
```

### HTML Report Generation

```bash
$ node cucumber-html-report.js

Report generated successfully at: cypress/reports/cucumber-html-report.html
```

### Feature Test Results

The HTML reports include:
- Test execution summary
- Feature-wise results
- Step-by-step execution details
- Screenshots for failed tests
- Browser console logs

## Troubleshooting

### Common Issues

1. **Cypress not opening**
   - Ensure Node.js is properly installed
   - Clear npm cache: `npm cache clean --force`
   - Reinstall dependencies: `npm install`

2. **Tests failing due to timeouts**
   - Increase timeout values in `cypress.config.js`
   - Add appropriate waits in step definitions
   - Check application performance

3. **Element not found errors**
   - Verify element selectors
   - Check if elements are loaded dynamically
   - Add explicit waits for element visibility

4. **Feature files not executing**
   - Verify file extension is `.feature`
   - Check specPattern in `cypress.config.js`
   - Ensure step definitions exist for all steps

### Debug Mode

Run tests with debug information:

```bash
DEBUG=cypress:* npx cypress run
```

### Getting Help

- Check the [Cypress Documentation](https://docs.cypress.io/)
- Review [Cucumber Preprocessor Docs](https://github.com/TheBrainFamily/cypress-cucumber-preprocessor)
- Create an issue in the repository with detailed error information

## Contributing to E2E Tests

This E2E testing framework was created to ensure the quality and reliability of the Zango App Panel. When contributing:

1. Follow the established patterns and conventions
2. Write comprehensive test scenarios
3. Include proper documentation
4. Test your changes thoroughly
5. Reference issue #250 when applicable

For questions or assistance, please reach out to the development team or create an issue in the repository.
