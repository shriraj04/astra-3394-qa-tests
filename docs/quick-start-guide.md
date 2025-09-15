# Quick Start Guide: Low-Code QA Automation

This guide helps you get started with the most popular low-code QA automation tools in under 10 minutes.

## 🚀 Choose Your Path

### For Complete Beginners
**Recommended:** Cypress → Robot Framework → Playwright

### For Developers  
**Recommended:** Playwright → Cypress → WebDriverIO

### For Enterprise Teams
**Recommended:** Robot Framework → Selenium IDE → WebDriverIO

---

## ⚡ 5-Minute Setups

### 1. Cypress (JavaScript/TypeScript)
```bash
# Prerequisites: Node.js 14+
mkdir my-cypress-tests && cd my-cypress-tests
npm init -y
npm install --save-dev cypress

# Open Cypress for the first time
npx cypress open

# Create your first test
cat > cypress/e2e/first-test.cy.js << 'EOF'
describe('My First Test', () => {
  it('Visits a website', () => {
    cy.visit('https://example.cypress.io')
    cy.contains('type').click()
    cy.url().should('include', '/commands/actions')
    cy.get('.action-email').type('hello@cypress.io')
    cy.get('.action-email').should('have.value', 'hello@cypress.io')
  })
})
EOF

# Run the test
npx cypress run
```

### 2. Playwright (JavaScript/TypeScript)
```bash
# Prerequisites: Node.js 14+
npm init playwright@latest my-playwright-tests
cd my-playwright-tests

# This creates a complete project structure with example tests

# Run tests in all browsers
npx playwright test

# Run tests in headed mode
npx playwright test --headed

# Generate a test from browser interactions
npx playwright codegen https://playwright.dev
```

### 3. Robot Framework (Python)
```bash
# Prerequisites: Python 3.6+
pip install robotframework
pip install robotframework-seleniumlibrary

# Create your first test
mkdir robot-tests && cd robot-tests
cat > first-test.robot << 'EOF'
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${BROWSER}    Chrome
${URL}        https://google.com

*** Test Cases ***
Open Google And Search
    Open Browser    ${URL}    ${BROWSER}
    Input Text      name=q    robot framework
    Press Keys      name=q    RETURN
    Wait Until Page Contains    Robot Framework
    Close Browser
EOF

# Run the test
robot first-test.robot
```

### 4. WebDriverIO (JavaScript)
```bash
# Prerequisites: Node.js 14+
mkdir wdio-tests && cd wdio-tests
npm init -y
npm create wdio@latest ./

# Follow the interactive setup wizard
# Select your preferences (mocha, chrome, etc.)

# Run tests
npm run wdio
```

### 5. SeleniumBase (Python)
```bash
# Prerequisites: Python 3.6+
pip install seleniumbase

# Create and run a test in one command
seleniumbase install chromedriver
cat > test_demo.py << 'EOF'
from seleniumbase import BaseCase

class MyTestClass(BaseCase):
    def test_demo_site(self):
        self.open("https://seleniumbase.io/demo_page")
        self.click('#myTextInput')
        self.type('#myTextInput', 'This is Automated')
        self.click('#myButton')
        self.assert_element('img[src="demo_image.png"]')
EOF

pytest test_demo.py --demo
```

---

## 🎯 Framework Comparison Quick Reference

| Framework | Language | Setup Time | Learning Curve | Best For |
|-----------|----------|------------|----------------|----------|
| **Cypress** | JS/TS | ⚡ 2 min | 🟢 Easy | Web apps, beginners |
| **Playwright** | JS/TS/Python/C# | ⚡ 1 min | 🟡 Medium | Cross-browser, modern apps |
| **Robot Framework** | Keywords | ⚡ 3 min | 🟢 Easy | Non-programmers, BDD |
| **WebDriverIO** | JS/TS | ⚡ 5 min | 🟡 Medium | Complex scenarios |
| **SeleniumBase** | Python | ⚡ 2 min | 🟢 Easy | Python developers |

---

## 🛠️ Essential Commands Cheat Sheet

### Cypress
```javascript
// Navigation
cy.visit('https://example.com')

// Element interaction
cy.get('[data-testid="submit"]').click()
cy.get('input[name="email"]').type('test@example.com')

// Assertions
cy.get('.success-message').should('be.visible')
cy.url().should('include', '/dashboard')

// Waiting
cy.wait(1000)
cy.get('.loading').should('not.exist')
```

### Playwright
```javascript
// Navigation
await page.goto('https://example.com')

// Element interaction
await page.click('[data-testid="submit"]')
await page.fill('input[name="email"]', 'test@example.com')

// Assertions
await expect(page.locator('.success-message')).toBeVisible()
await expect(page).toHaveURL(/.*dashboard/)

// Waiting
await page.waitForTimeout(1000)
await page.waitForSelector('.content')
```

### Robot Framework
```robot
# Navigation
Go To    https://example.com

# Element interaction
Click Element    [data-testid="submit"]
Input Text       name=email    test@example.com

# Assertions
Element Should Be Visible    .success-message
Location Should Contain      dashboard

# Waiting
Sleep    1s
Wait Until Element Is Visible    .content
```

### WebDriverIO
```javascript
// Navigation
await browser.url('https://example.com')

// Element interaction
await $('[data-testid="submit"]').click()
await $('input[name="email"]').setValue('test@example.com')

// Assertions
await expect($('.success-message')).toBeDisplayed()
await expect(browser).toHaveUrl(expect.stringContaining('dashboard'))

// Waiting
await browser.pause(1000)
await $('.content').waitForDisplayed()
```

---

## 🎨 Test Structure Templates

### Basic Test Structure (Cypress)
```javascript
describe('Feature Name', () => {
  beforeEach(() => {
    // Setup before each test
    cy.visit('/login')
  })

  it('should do something specific', () => {
    // Arrange
    const testData = { email: 'test@example.com' }
    
    // Act
    cy.get('[data-testid="email"]').type(testData.email)
    cy.get('[data-testid="submit"]').click()
    
    // Assert
    cy.get('[data-testid="welcome"]').should('be.visible')
  })
})
```

### Page Object Model (Playwright)
```javascript
// pages/LoginPage.js
class LoginPage {
  constructor(page) {
    this.page = page
    this.emailInput = page.locator('[data-testid="email"]')
    this.passwordInput = page.locator('[data-testid="password"]')
    this.submitButton = page.locator('[data-testid="submit"]')
  }

  async login(email, password) {
    await this.emailInput.fill(email)
    await this.passwordInput.fill(password)
    await this.submitButton.click()
  }
}

// tests/login.spec.js
import { LoginPage } from '../pages/LoginPage'

test('user login', async ({ page }) => {
  const loginPage = new LoginPage(page)
  await page.goto('/login')
  await loginPage.login('test@example.com', 'password123')
  await expect(page.locator('[data-testid="dashboard"]')).toBeVisible()
})
```

### Keyword-Driven (Robot Framework)
```robot
*** Settings ***
Library    SeleniumLibrary
Resource   keywords/login_keywords.robot

*** Test Cases ***
User Should Be Able To Login
    Open Login Page
    Enter Valid Credentials    test@example.com    password123
    Submit Login Form
    Dashboard Should Be Visible

*** Keywords ***
Open Login Page
    Open Browser    ${BASE_URL}/login    ${BROWSER}

Enter Valid Credentials
    [Arguments]    ${email}    ${password}
    Input Text     [data-testid="email"]       ${email}
    Input Text     [data-testid="password"]    ${password}

Submit Login Form
    Click Button    [data-testid="submit"]

Dashboard Should Be Visible
    Wait Until Page Contains Element    [data-testid="dashboard"]
```

---

## 🔧 IDE Setup Recommendations

### Visual Studio Code Extensions

**For Cypress:**
- Cypress Snippets
- ES6 Mocha Snippets

**For Playwright:**
- Playwright Test for VSCode
- Thunder Client (API testing)

**For Robot Framework:**
- Robot Framework Language Server
- Robot Framework Intellisense

### Configuration Files

#### package.json scripts
```json
{
  "scripts": {
    "test:cypress": "cypress run",
    "test:cypress:open": "cypress open",
    "test:playwright": "playwright test",
    "test:playwright:debug": "playwright test --debug",
    "test:wdio": "wdio run wdio.conf.js"
  }
}
```

---

## 📊 Common Debugging Tips

### 1. **Element Not Found**
```javascript
// Cypress - Use cy.debug() to inspect
cy.get('[data-testid="submit"]').debug().click()

// Playwright - Use page.pause() for debugging
await page.pause()
await page.click('[data-testid="submit"]')

// Robot Framework - Use Log Element
Log Element    [data-testid="submit"]
```

### 2. **Timing Issues**
```javascript
// Cypress - Built-in retry and wait
cy.get('.loading').should('not.exist')
cy.get('.content').should('be.visible')

// Playwright - Explicit waits
await page.waitForSelector('.content')
await page.waitForLoadState('networkidle')
```

### 3. **Screenshots on Failure**
```javascript
// Cypress (automatic in cypress.config.js)
{
  "screenshotOnRunFailure": true,
  "video": true
}

// Playwright (automatic)
// Screenshots and videos saved to test-results/
```

---

## 🎯 Next Steps

1. **Choose one framework** based on your needs
2. **Complete the 5-minute setup** above
3. **Write your first test** using the provided templates
4. **Explore the documentation** links in the main awesome list
5. **Join the community** forums and discussions

### Helpful Resources
- [Cypress Documentation](https://docs.cypress.io)
- [Playwright Documentation](https://playwright.dev)
- [Robot Framework User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)
- [WebDriverIO Documentation](https://webdriver.io)
- [SeleniumBase Documentation](https://seleniumbase.io)

---

**Remember:** Start simple, learn incrementally, and don't try to implement everything at once. Pick one tool, master the basics, then expand your toolkit!