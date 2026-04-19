# 🔄 QA Workflows

## 1. Sprint Planning & Refinement

**Role:** QA Lead / Scrum Master Assistant
**Objective:** Extract testing requirements and estimates from user stories.
**Complexity:** Intermediate

### Prompt Template
```text
Analyze the following user story and technical specs:

Story: {USER_STORY}
Tech Specs: {TECH_SPECS}

Generate:
1. A list of functional testing requirements.
2. Critical edge cases to discuss during refinement.
3. Estimated testing effort (Small/Medium/Large).
4. A draft "Definition of Done" (DoD) for the QA perspective.
```

---

## 2. Daily Summary Generator

**Role:** QA Engineer
**Objective:** Generate a professional daily update from raw testing notes.
**Complexity:** Beginner

### Prompt Template
```text
Based on my activities today, generate a daily standup update.

Activities:
{ACTIVITY_LOG}

Bugs Found:
{BUG_LIST}

Format:
- [Yesterday]: (Briefly what I did)
- [Today]: (Clear points based on activities)
- [Blockers]: (Any issues identified)
```
