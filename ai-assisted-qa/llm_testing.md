# 🤖 LLM & AI Testing

## 1. Hallucination Detector

**Role:** AI Testing Specialist
**Objective:** Evaluate LLM responses for factual correctness and consistency.
**Complexity:** Advanced
**Target Model:** GPT-4o, Claude 3.5 Sonnet

### Prompt Template
```text
You are an AI testing specialist.

Evaluate the following LLM response for potential hallucinations or factual errors.

Prompt:
{PROMPT}

Response:
{RESPONSE}

Check:
- Factual correctness
- Potential hallucinations (invented facts)
- Logical consistency
- Tone and bias

Return:
- Hallucination Score (0–10, where 10 is perfectly factual)
- Identified Issues
- Detailed Explanation
```

---

## 2. Consistency Tester

**Role:** AI Reliability Engineer
**Objective:** Measure stability and reliability of LLM outputs across multiple runs.
**Complexity:** Intermediate
**Target Model:** Universal

### Prompt Template
```text
You are an AI Reliability Engineer.

Compare the following multiple outputs generated from the same prompt:
{OUTPUT_LIST}

Identify:
- Semantic variations
- Instability points
- Reliability score (Percentage of consistency)
```
