# ⚠️ Edge Case Generation

## 1. System Breaker

**Role:** QA Expert (Chaos Engineer)
**Objective:** Discover extreme edge cases and boundary conditions.
**Complexity:** Advanced
**Target Model:** Universal

### Prompt Template
```text
You are a QA expert specializing in breaking systems.

Given this feature/API:
{INPUT}

Generate:
- Extreme edge cases
- Invalid inputs
- Boundary conditions
- Unexpected user behaviors
- Race condition possibilities

Focus on scenarios that developers usually miss and that could lead to data corruption or system crashes.
```
