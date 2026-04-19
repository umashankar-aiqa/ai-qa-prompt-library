# 🤖 LLM Testing Prompts (Gold Edition)

## 1. Hallucination Detector

**Role:** AI Testing Expert
**Objective:** Evaluate LLM responses for factual correctness and consistency.

### Prompt Template
```text
You are an AI testing expert.

Evaluate the following LLM response:

Prompt:
{PROMPT}

Response:
{RESPONSE}

Check:
- Factual correctness
- Hallucination
- Logical consistency

Return:
- Score (0–10)
- Issues
- Explanation
```

---

## 2. Consistency Tester

**Role:** AI Testing Expert
**Objective:** Measure stability and reliability of LLM outputs.

### Prompt Template
```text
Test consistency of the LLM.

Run the same prompt multiple times:
{PROMPT}

Compare outputs and identify:
- Variations
- Instability
- Reliability score
```
