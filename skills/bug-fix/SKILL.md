---
name: bug-fix
description: Use when user asks to fix a bug, patch an issue, or resolve an error. Also use when provided with an issue ID from GitHub/Jira, a stack trace, or error logs that need diagnosis and correction.
---

# Bug Fix Skill

## Overview

Apply a disciplined, test-driven approach to fixing bugs that ensures reliable, regression-free fixes.

## Workflow

### 1. Context Gathering

Before starting, gather:
- Issue Description (what should happen vs what happens)
- Stack Trace / Error Logs
- Environment Metadata (OS, language version, dependencies)
- Reproduction steps if available

### 2. Pre-Flight Check

```bash
git status  # Verify clean working directory
git fetch origin
git log main..origin/main  # Verify main is up-to-date
```

Stash any uncommitted work before proceeding.

### 3. Branch Creation

Create an isolated branch for the fix:

```bash
git checkout -b fix/[issue-id]-[short-description]
# Example: fix/GH-102-auth-token-leak
```

### 4. Red-Green-Refactor Loop (TDD)

**RED - Write Failing Test First:**
1. Create a minimal reproducible test that demonstrates the bug
2. Run the test - it MUST fail
3. Do NOT write fix code until test fails

**GREEN - Implement Fix:**
1. Apply the logic fix in source code
2. Run the reproduction test
3. Test must pass

**REFACTOR - Clean Up:**
1. Improve code quality while maintaining passing tests
2. Ensure test still passes

### 5. Regression Testing

Run the full test suite:
```bash
# Run all tests
npm test  # or pytest, cargo test, etc.
```

Verify no existing tests break.

### 6. Linter/Static Analysis

Run project linters:
```bash
# ESLint, Pylint, Prettier, clippy, etc.
npm run lint
```

Fix any style/quality issues.

### 7. Integration Testing (if applicable)

For fixes involving external APIs or databases:
- Run containerized tests (Docker Compose)
- Or use mock servers

### 8. Human-in-the-Loop Report

Before merging, present:

**Summary:** One sentence explaining root cause and fix.

**Test Coverage:** "1 new test added, X existing tests passed."

**Diff Preview:** Show key changes:
```bash
git diff --stat
```

**Confirmation Prompt:** `[Approve & Merge]` | `[Request Revisions]` | `[Abort]`

### 9. Merge & Cleanup

Merge using `--no-ff` or squash merge:
```bash
git checkout main
git merge --no-ff fix/branch-name
git push origin main
git branch -d fix/branch-name
git push origin --delete fix/branch-name
```

### 10. Update Changelog

Append to CHANGELOG.md using Keep a Changelog format:

```markdown
## [Unreleased]
### Fixed
- Description of fix (#issue-id)
```

## Common Mistakes

| Mistake | Why It's Wrong |
|---------|----------------|
| Fixing without test | No regression protection, bug may recur |
| Skipping regression tests | Fix may break other functionality |
| Not creating branch | Pollutes main history, harder to revert |
| Skipping linter | Introduces technical debt |

## Quick Reference

| Step | Command/Tool |
|------|--------------|
| Check status | `git status` |
| Create branch | `git checkout -b fix/...` |
| Run tests | `npm test` / `pytest` / `cargo test` |
| Run linter | `npm run lint` / `clippy` |
| View diff | `git diff` |
| Merge | `git merge --no-ff` |
