---
name: integration-tests
description: Use when user asks to write, add, create, or implement integration tests. Also use when testing multiple components together, API integrations, database interactions, or end-to-end workflows.
---

# Integration Tests Skill

## Overview

Write integration tests that verify multiple components work correctly together. Follow TDD discipline: write tests first, then implement.

## Workflow

### 1. Context Gathering

Before starting, understand:
- What components/modules need to be tested together
- External dependencies (databases, APIs, services)
- Test environment requirements
- Existing test patterns in the codebase

### 2. Pre-Flight Check

```bash
git status  # Verify clean working directory
git fetch origin
```

Stash any uncommitted work before proceeding.

### 3. Branch Creation

Create an isolated branch:

```bash
git checkout -b test/[feature-name]-integration
# Example: test/auth-api-integration
```

### 4. Test Design

Identify:
- **Happy path**: Main workflow that should work
- **Error paths**: What happens when things fail
- **Edge cases**: Boundary conditions, timeouts, partial failures

### 5. Red-Green-Refactor Loop (TDD)

**RED - Write Failing Test First:**
1. Write integration test that calls real components together
2. Test should fail (components not yet integrated or contract mismatch)
3. Do NOT implement fix until test fails

**GREEN - Implement Integration:**
1. Implement the integration code to connect components
2. Run the test - must pass

**REFACTOR - Clean Up:**
1. Improve test readability and maintainability
2. Ensure test still passes

### 6. Test Implementation

Structure integration tests:
```python
# Example structure
class TestUserAuthentication:
    
    @pytest.fixture(autouse=True)
    def setup(self):
        # Setup test database, mock services
        pass
    
    def test_successful_login(self):
        # Test happy path
        pass
    
    def test_invalid_credentials(self):
        # Test error handling
        pass
    
    def test_token_expiry(self):
        # Test edge case
        pass
    
    def teardown(self):
        # Cleanup
        pass
```

### 7. Run Integration Tests

```bash
# Run integration tests
npm run test:integration  # or pytest tests/integration/, cargo test --integration

# Run with coverage
npm run test:integration -- --coverage
```

### 8. Linter/Static Analysis

```bash
npm run lint  # or pylint, flake8
```

### 9. Human-in-the-Loop Report

Present before merging:

**Summary:** What integration scenarios are tested.

**Coverage:** "X integration tests added covering [component A], [component B]."

**Test Results:** Pass/fail status of new tests.

**Confirmation Prompt:** `[Approve & Merge]` | `[Request Revisions]` | `[Abort]`

### 10. Merge & Cleanup

```bash
git checkout main
git merge --no-ff test/branch-name
git push origin main
git branch -d test/branch-name
```

## Best Practices

| Practice | Why |
|----------|-----|
| Test real components | Integration tests verify actual interactions |
| Use test fixtures | Set up/teardown for consistency |
| Mock external services | Use mocks for third-party APIs |
| Clean up after tests | Prevent test pollution |
| Name tests descriptively | `test_user_cannot_login_with_expired_token` |
| One assertion per test | Easier to diagnose failures |

## Quick Reference

| Step | Command |
|------|---------|
| Create branch | `git checkout -b test/...` |
| Run integration | `npm run test:integration` |
| Run with coverage | `--coverage` flag |
| Run linter | `npm run lint` |
| View diff | `git diff` |
| Merge | `git merge --no-ff` |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Testing too much | One test = one scenario |
| No cleanup | Use fixtures/teardown |
| Skipping happy path | Always test success case first |
| No error tests | Add failure scenarios |
