# Kane CLI - AI Coding Agent Guidelines

> Reference: [testmuai.com/kane-cli/agents.md](https://testmuai.com/kane-cli/agents.md)

This repository uses **Kane CLI (`@testmuai/kane-cli`)** for browser automation and end-to-end UI verification. 

When you (the AI coding agent) modify UI code, add new features, or fix bugs, you must use Kane CLI to verify your changes in a real browser instead of manually writing or executing Playwright/Puppeteer/Selenium scripts.

---

## 1. Core Agent Rules

1. **Do Not Write Manual Automation Scripts**:
   - Never write boilerplate Playwright, Cypress, Puppeteer, or Selenium scripts for ad-hoc verification.
   - Use Kane CLI's natural-language commands or Markdown test specifications (`tests/*_test.md`).

2. **Always Use the `--agent` Flag**:
   - Run commands with `--agent` to receive machine-parsable NDJSON output and deterministic exit codes.
   - Keep operations non-interactive and headless.

3. **Verify Before Declaring Done**:
   - After modifying frontend code or flows, trigger a Kane CLI verification run to confirm the application renders and functions properly in a real Chrome browser.
   - Check the exit code:
     - `0`: Success (verification passed).
     - `1`: Test assertion failure (inspect `.evidence` or error output, fix code, and retry).
     - `2`: Setup / Authentication / Configuration error.
     - `3`: Timeout.

4. **Task Splitting**:
   - Keep individual objective sentences concise and focused.
   - If an end-to-end journey exceeds 15 steps, break it down into smaller, sequential or parallel verification steps.

5. **Data Extraction ("Store As" Pattern)**:
   - When extracting values or states from a web page, use explicit store commands:
     - Example: `Go to https://example.com and store the main heading as 'title'`

---

## 2. Command Reference for Agents

### A. Run Natural-Language Verifications
```bash
kane-cli run "Go to <url> and <objective>" --agent
```
*Example:*
```bash
kane-cli run "Go to https://example.com and verify the heading says Example Domain" --agent
```

### B. Run Existing Markdown Test Specs (`tests/*_test.md`)
```bash
kane-cli testmd run tests/smoke_test.md --agent
```

### C. Save Re-usable Flow Tests
To record a critical user flow for future regression runs without recurring LLM costs:
```bash
kane-cli run "Go to <url> and complete checkout" --name checkout-flow --agent
```

---

## 3. Evidence & Self-Healing

- In case of test failure, Kane CLI generates an evidence pack (`.evidence/` or `.testmuai/evidence/`).
- Inspect screenshots, console logs, and network logs to diagnose why the assertion failed.
- Self-correct the application code and re-run the verification.
