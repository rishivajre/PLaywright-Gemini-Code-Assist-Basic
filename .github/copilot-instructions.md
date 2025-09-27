# Copilot Instructions for Playwright + AI Testing Project

## Project Overview
This is a Playwright test automation project enhanced with AI-powered code generation capabilities. The project focuses on end-to-end testing with intelligent test creation and maintenance.

## Architecture & Structure
```
├── tests/                  # Main test files
├── pages/                  # Page Object Model classes
├── fixtures/               # Test data and custom fixtures
├── utils/                  # Helper functions and utilities
├── config/                 # Environment and browser configurations
├── reports/                # Test execution reports
└── playwright.config.js    # Main Playwright configuration
```

## Development Patterns

### Test Organization
- **Page Object Model**: Create page classes in `pages/` directory with descriptive method names
- **Test Structure**: Use `test.describe()` blocks to group related tests logically
- **Data-Driven Testing**: Store test data in `fixtures/` as JSON or JS modules
- **Custom Fixtures**: Define reusable setup/teardown logic in `fixtures/`

### Naming Conventions
- Test files: `*.spec.js` or `*.test.js`
- Page objects: `*.page.js` (e.g., `login.page.js`)
- Utilities: `*.util.js` or `*.helper.js`
- Use descriptive test names: `test('should login with valid credentials and redirect to dashboard')`

### AI-Enhanced Testing Patterns
- **Smart Selectors**: Prefer data-testid, role-based, or accessible selectors over fragile CSS/XPath
- **Visual Testing**: Use `expect(page).toHaveScreenshot()` for UI regression detection
- **Auto-Wait**: Leverage Playwright's auto-waiting; avoid manual `page.waitForTimeout()`
- **Parallel Execution**: Design tests to run independently for maximum parallelization

## Key Commands & Workflows

### Running Tests
```bash
npx playwright test                    # Run all tests
npx playwright test --headed          # Run with browser visible
npx playwright test --debug          # Debug mode with inspector
npx playwright test --ui             # Interactive UI mode
```

### Code Generation
```bash
npx playwright codegen [URL]         # Generate test code from browser actions
npx playwright codegen --target=javascript # Generate JS code specifically
```

### Debugging & Reports
```bash
npx playwright show-report           # Open HTML report
npx playwright show-trace [trace-file] # Analyze test traces
```

## Critical Integrations
- **AI Code Generation**: Use codegen for initial test scaffolding, then refine manually
- **Screenshot Comparison**: Visual tests should use consistent viewport sizes
- **CI/CD**: Tests run in headless mode by default; configure browsers in `playwright.config.js`
- **Cross-Browser**: Configure multiple browser projects for comprehensive coverage

## Best Practices for AI Assistance
- When generating tests, provide context about the application flow and expected behavior
- Use semantic selectors (getByRole, getByLabel) that AI can understand and maintain
- Structure assertions clearly: state what you're testing and why
- Include error handling for flaky elements with retry logic
- Document complex test scenarios with comments for AI context

## Common Patterns
```javascript
// Page Object example
class LoginPage {
  constructor(page) {
    this.page = page;
    this.usernameInput = page.getByLabel('Username');
    this.submitButton = page.getByRole('button', { name: 'Login' });
  }
  
  async login(username, password) {
    await this.usernameInput.fill(username);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }
}

// Test with custom fixture
test('user workflow', async ({ page, loginPage }) => {
  await loginPage.login('user@example.com', 'password');
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

## Configuration Notes
- Browser contexts are isolated by default
- Screenshots and videos are captured on failure
- Traces are recorded for debugging failed tests
- Multiple environments supported through config files