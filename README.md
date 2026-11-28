# Kane CLI Workspace (TestMu AI)

Yeh project folder **Kane CLI (`kane-cli`)** ke end-to-end (E2E) browser aur mobile test automation ke liye setup kiya gaya hai.

## Folder Structure

```text
kane-cli-workspace/
├── package.json              # Quick helper scripts for running Kane CLI commands
├── README.md                 # Setup & usage instructions
├── .gitignore                # Ignores evidence packs and local output folders
└── tests/
    ├── smoke_test.md         # Sample Markdown E2E test for example.com
    └── playground_test.md    # Sample Markdown E2E test for KaneAI Playground
```

---

## 1. Authentication (First-Time Login)

Tests run karne se pehle apne terminal mein ek baar TestMu AI account se login karein:

### Option A: Browser Login (OAuth - Recommended)
```bash
npm run login
# Ya direct:
kane-cli login --oauth
```

### Option B: Username & Access Key Login
```bash
kane-cli login --username "YOUR_LT_USERNAME" --access-key "YOUR_LT_ACCESS_KEY"
```

Login status check karne ke liye:
```bash
npm run whoami
```

---

## 2. Running Tests

### A. Markdown Tests (`*_test.md`) Run Karna
Project mein available sare `*_test.md` tests dekhne ke liye:
```bash
npm run test:list
```

Smoke test run karne ke liye:
```bash
npm run test:smoke
# Ya direct:
kane-cli testmd run tests/smoke_test.md
```

### B. Direct Natural-Language Prompt Run Karna
```bash
npm run test:inline
# Ya custom prompt:
kane-cli run "Go to https://example.com and verify the heading says Example Domain"
```

### C. Interactive Mode (TUI)
```bash
npm run tui
```

### D. Playwright Code Mein Export Karna
Apne `*_test.md` ko standalone Playwright script mein convert karne ke liye:
```bash
npm run export:smoke
```

---

## 3. AI Coding Agent Skill Install Karna (Optional)

Agar aap Claude Code, Gemini CLI, ya Codex CLI mein Kane CLI skill install karna chahte hain:
```bash
kane-cli install gemini
kane-cli install claude
kane-cli install codex
```
