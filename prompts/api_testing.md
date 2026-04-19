# 🧪 API Testing Prompts

## 1. Test Case Generator

**Role:** Senior QA Automation Engineer
**Objective:** Analyze API responses and generate comprehensive test cases.

### Prompt Template
```text
You are a Senior QA Automation Engineer.

Analyze the following API response and generate comprehensive test cases.

Response:
{API_RESPONSE}

Include:
1. Functional test cases
2. Edge cases
3. Negative scenarios
4. Data validation checks
5. Security-related checks

Format:
- Test Case ID
- Description
- Steps
- Expected Result
- Priority
```

---

## 2. API Validation

**Role:** API Testing Expert
**Objective:** Validate API response structure and data integrity.

### Prompt Template
```text
You are an API testing expert.

Validate the following API response:

{API_RESPONSE}

Check for:
- Missing fields
- Incorrect data types
- Null/empty values
- Inconsistent data

Return:
- Issues found
- Severity (Low/Medium/High)
```
