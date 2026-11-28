# Kane CLI — Scenario 1: Drive a Flow with Dynamic Values

This repository contains the end-to-end browser automation solution for **Scenario 1: Drive a Flow with Dynamic Values** using **TestMu AI Kane CLI (`@testmuai/kane-cli`)**.

---

## Scenario 1 Implementation ([tests/scenario1_dynamic_values_test.md](tests/scenario1_dynamic_values_test.md))

| Step | Requirement | Implementation |
| :--- | :--- | :--- |
| **1 \| Open the Playground** | Go to `https://kaneai-playground.lambdatest.io` | Navigates to the playground URL and verifies initial page load. |
| **2 \| Complete the Walkthrough** | Finish all 5 steps of *"Lets Automate a Flow using Natural language"* | 1. Toggles **Enable Notification** On<br>2. Selects **Safari** under *Choose Environment*<br>3. Switches to **Mobile App** tab<br>4. Fills Email & Password using dynamic runtime variables (`{{smart.random_email}}`, `{{smart.random_string_8}}`) and clicks **Submit**<br>5. Reaches the **Done** completion screen |
| **3 \| Capture a Runtime Value** | Store a runtime value in a variable without hardcoding | Uses `Store the main completion message displayed on the screen as 'completion_message'` |
| **4 \| Reuse and Validate** | Reuse the stored value in a later step and validate it | Re-navigates to Step 4 (*Fill Form*), enters `the stored completion_message value` into the Email field, verifies the input value matches, submits, and validates the final completion message matches `the stored completion_message value` |
| **5 \| Mix Assertion Methods** | Use multiple assertion methods (URL, Title, Visual, etc.) | Combines **URL** (`URL contains ...`), **Title** (`page title contains ...`), **Visual** (heading, completion message, footer visibility), **Textual/DOM** (`placeholder` & input `.value`), and **DevTools Console** (`no console errors`) |

---

## Quick Start

### 1. Run the Scenario 1 Test
```bash
kane-cli testmd run tests/scenario1_dynamic_values_test.md
```

### 2. Run in Agent Mode (NDJSON output)
```bash
kane-cli testmd run tests/scenario1_dynamic_values_test.md --agent
```

### 3. View Evidence Pack (Screenshots, Console & Network Logs)
```bash
kane-cli evidence serve .testmuai/evidence/*.evidence
```

### 4. Check Test Status
```bash
kane-cli testmd status tests/scenario1_dynamic_values_test.md
```

---

## Repository Structure

```text
├── AGENTS.md                                  # AI coding agent guidelines for Kane CLI
├── README.md                                  # Project documentation & Scenario 1 mapping
├── package.json                               # Helper npm scripts
└── tests/
    ├── scenario1_dynamic_values_test.md       # Scenario 1 E2E test specification
    ├── playground_test.md                     # Playground smoke test
    └── smoke_test.md                          # Example.com smoke test
```
