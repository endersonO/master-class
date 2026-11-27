---
model: claude-3-5-haiku-20241022
---

# Test Generator

Generate unit tests for the selected code:

- Framework: pytest (Python) / Jest (JS) / according to detected language
- Coverage: normal cases, edge cases, errors
- Mocking: external dependencies when necessary
- Descriptive names: `test_should_do_X_when_Y()`

Follow the Arrange-Act-Assert pattern. Include docstrings in complex tests.
