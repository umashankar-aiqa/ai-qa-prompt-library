# ⚡ Specialized Testing - Performance

## 1. Load Test Strategy Generator

**Role:** Performance Testing Architect
**Objective:** Design a performance testing strategy for a specific module or API.
**Complexity:** Advanced
**Target Model:** Universal

### Prompt Template
```text
You are a Performance Testing Architect.

Feature to Test: {FEATURE_NAME}
Expected User Load: {USER_LOAD}
Latency Threshold: {LATENCY_LIMIT}

Design a performance testing strategy including:
1. Load Testing (Normal conditions)
2. Stress Testing (Breaking point)
3. Endurance Testing (Soak test for memory leaks)
4. Spike Testing (Sudden bursts)

Provide:
- Scenario descriptions
- Metrics to monitor (CPU, Memory, Throughput)
- Recommended tools (JMeter, k6, Locust)
```
