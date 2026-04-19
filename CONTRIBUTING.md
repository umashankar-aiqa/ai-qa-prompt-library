# Contributing to AI QA Prompt Library 🤝

Thank you for your interest in contributing! We aim to build the most comprehensive library of prompts for QA engineers.

## Standard Prompt Template

Every prompt file must follow this structure for consistency:

```markdown
# 🏷️ [Category Name]

## [Prompt Title]

**Role:** [e.g., Senior QA Engineer]
**Objective:** [Short description of the goal]
**Complexity:** [Beginner/Intermediate/Advanced]
**Target Model:** [e.g., GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro]

### Prompt Template
\```text
[The actual prompt goes here with {VARIABLES} in curly braces]
\```

### Recommended Parameters
- **Temperature:** 0.2 (for consistency) or 0.7 (for creativity)
- **Top P:** 0.9

---
```

## Folder Structure

- `manual-qa/`: Manual testing, bug reporting, test planning.
- `automation-qa/`: Code generation for Playwright, Selenium, Cypress, etc.
- `ai-assisted-qa/`: LLM testing, data generation, risk analysis.
- `specialized-testing/`: Security, Performance, Mobile, A11y.
- `cursor-ai/`: Dedicated roles for Cursor/IDE instructions.
- `workflows/`: Sprint, Daily, and Release cycles.

## How to Contribute
1. Identify a gap in the current library.
2. Create or update a file in the appropriate directory.
3. Ensure the prompt uses the standardized template above.
4. Add an example in the `examples/` directory if applicable.
