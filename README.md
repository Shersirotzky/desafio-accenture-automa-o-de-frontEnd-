# DemoQA Frontend Test Automation

Cypress and Cucumber coverage for five flows in the public DemoQA application. The suite uses specification by example, reusable page objects, synthetic test data, and failure evidence.

## Run locally

Use Node.js 24 (`.nvmrc`), npm and Chrome. Tests need access to the public DemoQA site. Do not point them at private or production systems.

```sh
npm ci
npm run lint
npm run format:check
npm test
```

Use `npm run cy:open` for interactive debugging. Run `npm run test:form`, `npm run test:windows`, `npm run test:tables`, `npm run test:progress` or `npm run test:sortable` to isolate a feature.

## Architecture and coverage

```text
Cucumber feature → Cypress step definition → Page Object → DemoQA browser UI
                                              ↘ Cucumber report and failure artifacts
```

The specifications live in `cypress/e2e/features/`; step definitions and page objects isolate browser mechanics from intent. The browser-window plugin checks a real child target via Puppeteer.

- **Practice Form:** synthetic input, upload and confirmation. Escape closes the popup; this does not verify its Close button.
- **Browser Windows:** verifies a distinct new window and recovery of the original page.
- **Web Tables:** creates, updates and removes generated rows, and verifies the original rows are preserved. A bonus case covers 12 generated rows.
- **Progress Bar:** verifies pause, resume, completion and reset using a controlled clock.
- **Sortable:** checks the resulting order after drag-and-drop.

## Reports and evidence

Open `reports/cucumber-report.html` for the human-readable results or `reports/cucumber-report.json` for structured output. Failure screenshots and videos are generated under `cypress/screenshots/` and `cypress/videos/`.

The [execution log](docs/EXECUTION.md) documents historical 6/6 local runs in Chrome and Electron on October 20, 2026. It is not evidence of a current CI pass. The [known issues](docs/KNOWN_ISSUES.md) distinguish tested behavior from remaining application defects.

[A documentação original em português](docs/README-historical-pt-BR.md) foi preservada.
