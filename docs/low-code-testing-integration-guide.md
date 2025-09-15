# Low-Code Testing Integration Guide

This guide demonstrates how to integrate popular low-code testing frameworks with your existing QA processes, specifically in the context of the ASTRA-3394 project.

## 🎯 Integration Strategies

### 1. **Cypress Integration for ASTRA-3394**

#### Setup for Business Model Testing
```javascript
// cypress/support/commands.js
Cypress.Commands.add('testBusinessModelFields', (remitterType, beneficiaryType) => {
  const expectedModel = getBusinessModel(remitterType, beneficiaryType);
  
  cy.visit('/transfer');
  cy.selectRemitterType(remitterType);
  cy.selectBeneficiaryType(beneficiaryType);
  
  // Verify business model derivation
  cy.get('[data-testid="business-model"]').should('contain', expectedModel);
  
  // Verify field visibility based on model
  cy.verifyFieldsForModel(expectedModel);
});

// Test the pix_key dependency logic
Cypress.Commands.add('testPixKeyDependency', () => {
  cy.get('[data-testid="pix-key"]').type('test@example.com');
  
  // Verify dependent fields become required
  cy.get('[data-testid="beneficiary-email"]').should('have.attr', 'required');
  cy.get('[data-testid="sender-address"]').should('have.attr', 'required');
  cy.get('[data-testid="sender-city"]').should('have.attr', 'required');
  
  // Verify bank fields become optional
  cy.get('[data-testid="bank-code"]').should('not.have.attr', 'required');
  cy.get('[data-testid="branch-code"]').should('not.have.attr', 'required');
});
```

#### Configuration
```json
// cypress.config.js
{
  "e2e": {
    "baseUrl": "http://localhost:3000",
    "supportFile": "cypress/support/commands.js",
    "specPattern": "cypress/e2e/**/*.cy.{js,jsx,ts,tsx}",
    "viewportWidth": 1280,
    "viewportHeight": 720,
    "video": true,
    "screenshotOnRunFailure": true
  }
}
```

### 2. **Playwright Integration for ASTRA-3394**

#### Cross-Browser Business Model Testing
```javascript
// tests/business-models.spec.js
import { test, expect } from '@playwright/test';

test.describe('Business Model Validation', () => {
  ['chromium', 'firefox', 'webkit'].forEach(browserName => {
    test(`B2B flow validation - ${browserName}`, async ({ page }) => {
      await page.goto('/transfer');
      
      // Select Company to Company (B2B)
      await page.selectOption('[data-testid="remitter-type"]', 'Company');
      await page.selectOption('[data-testid="beneficiary-type"]', 'Company');
      
      // Verify B2B model is derived
      await expect(page.locator('[data-testid="derived-model"]')).toHaveText('B2B');
      
      // Test field requirements for B2B
      await page.fill('[data-testid="company-name"]', 'Test Corp');
      await page.fill('[data-testid="company-registration"]', '12345678');
      
      // Submit and verify
      await page.click('[data-testid="submit-transfer"]');
      await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
    });
  });
});
```

#### API Testing Integration
```javascript
// tests/api/business-model-api.spec.js
import { test, expect } from '@playwright/test';

test.describe('API Business Model Validation', () => {
  test('POST /transactions with B2C model', async ({ request }) => {
    const response = await request.post('/api/transactions', {
      data: {
        remitter_type: 'Company',
        beneficiary_type: 'Individual',
        amount: 1000,
        currency: 'USD',
        pix_key: 'user@example.com',
        beneficiary_email: 'beneficiary@example.com',
        sender_address: '123 Main St',
        sender_city: 'Anytown'
      }
    });
    
    expect(response.status()).toBe(201);
    
    const responseBody = await response.json();
    expect(responseBody.business_model).toBe('B2C');
    expect(responseBody.validation_passed).toBe(true);
  });
});
```

### 3. **Robot Framework Integration**

#### Business Model Keywords
```robot
*** Settings ***
Library    SeleniumLibrary
Library    RequestsLibrary
Resource   ../resources/common.robot

*** Variables ***
${BASE_URL}    http://localhost:3000
${API_URL}     http://localhost:3000/api

*** Keywords ***
Test Business Model Derivation
    [Arguments]    ${remitter_type}    ${beneficiary_type}    ${expected_model}
    
    Go To Transfer Page
    Select Remitter Type    ${remitter_type}
    Select Beneficiary Type    ${beneficiary_type}
    
    ${actual_model}=    Get Text    id=derived-business-model
    Should Be Equal    ${actual_model}    ${expected_model}

Test PIX Key Dependencies
    Go To Transfer Page
    Input Text    id=pix-key    test@example.com
    
    Element Should Be Visible    xpath=//input[@id='beneficiary-email'][@required]
    Element Should Be Visible    xpath=//input[@id='sender-address'][@required]
    Element Should Be Visible    xpath=//input[@id='sender-city'][@required]
    
    Element Should Not Have Attribute    id=bank-code    required
    Element Should Not Have Attribute    id=branch-code    required

Test Bulk CSV Upload
    [Arguments]    ${csv_file_path}    ${expected_status}
    
    Choose File    id=bulk-csv-upload    ${csv_file_path}
    Click Button    id=upload-button
    
    Wait Until Element Is Visible    id=upload-result
    ${result_text}=    Get Text    id=upload-result
    Should Contain    ${result_text}    ${expected_status}
```

#### Test Cases
```robot
*** Test Cases ***
Verify B2B Business Model
    Test Business Model Derivation    Company    Company    B2B

Verify B2C Business Model
    Test Business Model Derivation    Company    Individual    B2C

Verify PIX Key Field Dependencies
    Test PIX Key Dependencies

Test Valid Bulk CSV Upload
    Test Bulk CSV Upload    ${CURDIR}/../testdata/bulk_models_minimal_valid.csv    Success

Test Invalid Bulk CSV Upload
    Test Bulk CSV Upload    ${CURDIR}/../testdata/bulk_models_invalid_permutations.csv    Error
```

### 4. **WebDriverIO Integration**

#### Configuration for ASTRA-3394
```javascript
// wdio.conf.js
export const config = {
  specs: ['./test/specs/**/*.js'],
  capabilities: [{
    browserName: 'chrome',
    'goog:chromeOptions': {
      args: ['--headless', '--disable-gpu']
    }
  }],
  framework: 'mocha',
  reporters: ['spec', 'json'],
  mochaOpts: {
    ui: 'bdd',
    timeout: 60000
  },
  
  // Custom commands for ASTRA-3394
  before: function() {
    browser.addCommand('selectBusinessModelFields', function(model) {
      const fieldMap = {
        'B2B': ['company-name', 'company-registration', 'tax-id'],
        'B2C': ['company-name', 'individual-name', 'individual-id'],
        'C2B': ['individual-name', 'company-name', 'company-registration'],
        'C2C': ['individual-name', 'individual-id']
      };
      
      fieldMap[model].forEach(field => {
        $(`[data-testid="${field}"]`).waitForDisplayed();
      });
    });
  }
};
```

### 5. **SeleniumBase Integration**

#### Business Model Test Class
```python
# tests/test_business_models.py
from seleniumbase import BaseCase

class BusinessModelTests(BaseCase):
    
    def test_b2b_model_derivation(self):
        self.open("http://localhost:3000/transfer")
        self.select_option_by_text('[data-testid="remitter-type"]', 'Company')
        self.select_option_by_text('[data-testid="beneficiary-type"]', 'Company')
        
        self.assert_text('B2B', '[data-testid="derived-model"]')
        
        # Verify B2B specific fields are visible
        self.assert_element('[data-testid="company-registration"]')
        self.assert_element('[data-testid="tax-id"]')
    
    def test_pix_key_dependencies(self):
        self.open("http://localhost:3000/transfer")
        self.type('[data-testid="pix-key"]', 'test@example.com')
        
        # Verify dependent fields become required
        self.assert_attribute('[data-testid="beneficiary-email"]', 'required')
        self.assert_attribute('[data-testid="sender-address"]', 'required')
        self.assert_attribute('[data-testid="sender-city"]', 'required')
        
        # Bank fields should not be required
        self.assert_false(self.get_attribute('[data-testid="bank-code"]', 'required'))
    
    def test_bulk_csv_upload(self):
        self.open("http://localhost:3000/bulk-transfer")
        
        csv_path = os.path.join(os.path.dirname(__file__), 
                               '../testdata/bulk_models_minimal_valid.csv')
        self.choose_file('[data-testid="csv-upload"]', csv_path)
        self.click('[data-testid="upload-btn"]')
        
        self.assert_text('Upload successful', '[data-testid="upload-status"]')
```

## 🔧 Data-Driven Testing Integration

### Using Test Data from ASTRA-3394

#### Cypress with JSON Test Data
```javascript
// cypress/fixtures/business-models.json
{
  "validCombinations": [
    {
      "remitterType": "Company",
      "beneficiaryType": "Company",
      "expectedModel": "B2B",
      "requiredFields": ["company_name", "company_registration", "tax_id"]
    },
    {
      "remitterType": "Company", 
      "beneficiaryType": "Individual",
      "expectedModel": "B2C",
      "requiredFields": ["company_name", "individual_name", "individual_id"]
    }
  ]
}

// cypress/e2e/business-models.cy.js
import businessModels from '../fixtures/business-models.json';

describe('Data-Driven Business Model Tests', () => {
  businessModels.validCombinations.forEach((testData) => {
    it(`should handle ${testData.expectedModel} model correctly`, () => {
      cy.visit('/transfer');
      cy.selectOption('[data-testid="remitter-type"]', testData.remitterType);
      cy.selectOption('[data-testid="beneficiary-type"]', testData.beneficiaryType);
      
      cy.get('[data-testid="derived-model"]').should('contain', testData.expectedModel);
      
      testData.requiredFields.forEach(field => {
        cy.get(`[data-testid="${field}"]`).should('be.visible');
      });
    });
  });
});
```

## 📊 CI/CD Integration

### GitHub Actions Workflow
```yaml
# .github/workflows/qa-automation.yml
name: QA Automation Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  cypress-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: cypress-io/github-action@v5
        with:
          build: npm run build
          start: npm start
          wait-on: 'http://localhost:3000'
          spec: 'cypress/e2e/business-models/**/*.cy.js'
  
  playwright-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright
        run: npx playwright install
      - name: Run Playwright tests
        run: npx playwright test
      - uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
  
  robot-framework-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      - name: Install Robot Framework
        run: |
          pip install robotframework
          pip install robotframework-seleniumlibrary
          pip install robotframework-requests
      - name: Run Robot tests
        run: robot --outputdir results tests/
      - uses: actions/upload-artifact@v3
        if: always()
        with:
          name: robot-results
          path: results/
```

## 🎯 Best Practices for Low-Code Integration

### 1. **Test Data Management**
- Use external JSON/CSV files for test data
- Implement data factories for consistent test data generation
- Version control test data alongside tests

### 2. **Page Object Model**
- Create reusable page objects even in low-code frameworks
- Maintain separation between test logic and UI interactions
- Use descriptive selectors and data attributes

### 3. **Assertion Strategies**
- Implement custom assertions for business logic
- Use visual comparisons for UI consistency
- Validate both frontend and backend state

### 4. **Reporting Integration**
- Configure rich HTML reports
- Include screenshots and videos for failed tests
- Integrate with test management tools

### 5. **Parallel Execution**
- Configure parallel test execution for faster feedback
- Use containerization for consistent environments
- Implement proper test isolation

## 📈 Migration Strategy

### From Manual to Automated Testing
1. **Start with Critical Paths**: Automate the most important business model flows first
2. **Incremental Adoption**: Begin with one framework and expand gradually
3. **Training**: Provide team training on selected low-code tools
4. **Maintenance**: Establish processes for test maintenance and updates

### Framework Selection Criteria
- **Team Skills**: Choose frameworks matching team expertise
- **Application Technology**: Ensure compatibility with your tech stack
- **Maintenance Overhead**: Consider long-term maintenance requirements
- **Integration**: Evaluate CI/CD and reporting integration capabilities

---

This integration guide provides practical examples for implementing low-code testing solutions within the ASTRA-3394 project context while maintaining the existing manual test structure.