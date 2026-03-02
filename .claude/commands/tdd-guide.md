# TDD Guide

> Adapted from the [tdd-guide](https://github.com/openclaw/skills/tree/main/skills/alirezarezvani/tdd-guide/SKILL.md) OpenClaw skill.

Test-driven development workflow for generating tests, analyzing coverage, and guiding red-green-refactor cycles. Supports Jest, Pytest, JUnit, and Vitest.

## Core TDD Workflow: Red → Green → Refactor

### 1. RED — Write a Failing Test

Write the test **before** the implementation. The test must fail for the right reason (missing implementation, not an error in the test itself).

```typescript
// Jest example
describe('UserService', () => {
  it('should hash password before saving', async () => {
    const user = await UserService.create({ email: 'a@b.com', password: 'secret' });
    expect(user.password).not.toBe('secret');
    expect(user.password).toMatch(/^\$2[aby]\$/);  // bcrypt pattern
  });
});
```

Run the test and confirm it **fails** before writing implementation.

### 2. GREEN — Write Minimal Implementation

Write the **smallest amount of code** that makes the test pass. Don't over-engineer.

```typescript
// Only what's needed to pass the test
async create(data: { email: string; password: string }) {
  const hashed = await bcrypt.hash(data.password, 10);
  return this.repo.save({ ...data, password: hashed });
}
```

Run tests — they should now pass.

### 3. REFACTOR — Clean Up Without Breaking Tests

Now that tests are green, improve the code: extract helpers, rename variables, reduce duplication. Tests must remain green throughout.

```bash
# Run tests continuously during refactor
npx jest --watch
pytest -f
```

## Test Structure Best Practices

| Concern | Guidance |
|---------|----------|
| **Naming** | `it('should <expected behavior> when <condition>')` |
| **Isolation** | Each test is independent — no shared mutable state |
| **Assertions** | One logical assertion per test (multiple `expect` calls are fine if they test one thing) |
| **Arrange-Act-Assert** | Structure every test: set up → call the thing → verify result |
| **Test smells** | Avoid: hardcoded sleeps, testing implementation details, tests that always pass |

## Test Generation

When asked to generate tests for existing code:
1. Read the source code to understand all code paths: happy path, error cases, edge cases
2. Generate tests covering: normal usage, boundary values, invalid inputs, error handling
3. Use the target framework's conventions (describe/it for Jest, class-based for JUnit)
4. Include fixtures/mocks for external dependencies

### Framework Quick Reference

**Jest / Vitest (TypeScript/JavaScript)**
```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';

describe('MyService', () => {
  let service: MyService;
  beforeEach(() => { service = new MyService(); });

  it('should return expected value', () => {
    expect(service.compute(2)).toBe(4);
  });

  it('should throw on invalid input', () => {
    expect(() => service.compute(-1)).toThrow('Invalid input');
  });
});
```

**Pytest (Python)**
```python
import pytest
from mymodule import MyService

@pytest.fixture
def service():
    return MyService()

def test_returns_expected_value(service):
    assert service.compute(2) == 4

def test_raises_on_invalid_input(service):
    with pytest.raises(ValueError, match="Invalid input"):
        service.compute(-1)
```

**JUnit 5 (Java)**
```java
@ExtendWith(MockitoExtension.class)
class MyServiceTest {
    @InjectMocks MyService service;

    @Test void shouldReturnExpectedValue() {
        assertEquals(4, service.compute(2));
    }

    @Test void shouldThrowOnInvalidInput() {
        assertThrows(IllegalArgumentException.class, () -> service.compute(-1));
    }
}
```

## Coverage Analysis

```bash
# Generate coverage reports
npx jest --coverage              # Jest — outputs LCOV + HTML
pytest --cov=src --cov-report=html  # Pytest
mvn test jacoco:report           # JUnit + JaCoCo
```

When analyzing coverage gaps:
1. Identify uncovered lines/branches (aim for 80%+ on business logic)
2. Prioritize: untested error handling > untested happy paths > untested edge cases
3. Generate tests for the highest-priority gaps first

## Limitations

- Generated test scaffolding requires human review for complex business logic
- Integration and E2E tests need different approaches (Playwright, Cypress, k6)
- Focus is on unit tests — use dedicated tools for performance/security testing
