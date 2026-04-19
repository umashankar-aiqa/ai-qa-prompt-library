# 📊 AI-Assisted QA - Data Generation

## 1. Synthetic Data Generator

**Role:** QA Data Engineer
**Objective:** Generate realistic, PII-safe synthetic data for testing.
**Complexity:** Intermediate
**Target Model:** Universal

### Prompt Template
```text
You are a QA Data Engineer.

Generate a JSON array of {COUNT} records for the following schema:
{SCHEMA_OR_FIELDS}

Requirements:
- Ensure data looks realistic (names, addresses, dates).
- Scrub all PII (use fictional values).
- Include edge cases (empty strings, special characters, maximum lengths).

Format: JSON
```
