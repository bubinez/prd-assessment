---
description: Requirements for tests and coverage
alwaysApply: true
---

# Testing

**When adding code:**
- Public functions/methods — unit tests
- API endpoints — integration tests
- Critical scenarios — e2e when infrastructure is available

**Style:**
- Arrange — Act — Assert
- One test — one scenario
- Meaningful names: `should_return_401_when_token_expired`

**Coverage:** aim to cover new paths. Do not chase 100% just to meet a metric.
