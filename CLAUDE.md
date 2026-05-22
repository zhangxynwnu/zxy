# CLAUDE.md - AI Assistant Guide for zxy Repository

This document provides comprehensive guidance for AI assistants working on the **zxy** repository.

## Repository Overview

**Status:** New Repository (No existing codebase yet)
**Repository:** zhangxynwnu/zxy
**Primary Branch:** TBD (will be established with first commit)

## 作者信息

- **姓名：** 燕子
- **身份：** 大学老师

## 工作分区

燕子的主要工作分为以下四个部分：

---

### 一、论文

> 与学术论文相关的所有工作，包括撰写、修改、投稿、审稿等。

- 论文写作与修改
- 文献调研与整理
- 期刊/会议投稿
- 同行评审

---

### 二、课题

> 与科研课题、项目申报及研究任务相关的工作。

- 课题申报与立项
- 项目进度管理
- 研究数据整理与分析
- 结题报告撰写

---

### 三、教学

> 与日常教学相关的所有工作，包括备课、上课、考核等。

- 课程备课与课件制作
- 课堂教学
- 作业布置与批改
- 期末考试与成绩管理

---

### 四、其他

> 除以上三类之外的其他工作事项。

- 行政事务
- 会议与培训
- 学生指导与答疑
- 临时性任务

---

This is a freshly initialized repository ready for development. As the codebase grows, this document should be updated to reflect the actual structure, patterns, and conventions.

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Git Conventions](#git-conventions)
4. [Code Conventions](#code-conventions)
5. [Testing Strategy](#testing-strategy)
6. [CI/CD Pipeline](#cicd-pipeline)
7. [Documentation Standards](#documentation-standards)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)

---

## Repository Structure

### Current Structure
```
zxy/
├── .git/              # Git repository metadata
└── CLAUDE.md          # This file
```

### Recommended Future Structure
As the project develops, consider organizing it as follows:

```
zxy/
├── .github/           # GitHub workflows and configurations
│   ├── workflows/     # CI/CD workflow definitions
│   └── ISSUE_TEMPLATE/ # Issue templates
├── docs/              # Project documentation
├── src/               # Source code
│   ├── components/    # Reusable components
│   ├── utils/         # Utility functions
│   ├── config/        # Configuration files
│   └── tests/         # Test files
├── scripts/           # Build and utility scripts
├── .gitignore         # Git ignore patterns
├── README.md          # Project overview
├── CLAUDE.md          # This file
├── package.json       # Dependencies (if Node.js)
├── requirements.txt   # Dependencies (if Python)
└── LICENSE            # License information
```

**Note:** Update this section as the actual structure evolves.

---

## Development Workflow

### Branch Strategy

This repository uses a **feature branch workflow** with specific naming conventions:

- **Feature Branches:** Must start with `claude/` prefix and include session identifiers
  - Format: `claude/claude-md-mkqk5afy1tu7tl43-<feature>-<session-id>`
  - Example: `claude/claude-md-mkqk5afy1tu7tl43-FBUsv`
  - **CRITICAL:** Branch names MUST match this pattern or push operations will fail with 403 HTTP errors

- **Main Branch:** TBD (establish with project requirements)

### Development Process

1. **Create Feature Branch**
   ```bash
   git checkout -b claude/<feature-name>-<session-id>
   ```

2. **Develop Incrementally**
   - Make small, focused commits
   - Test changes locally before committing
   - Keep commits atomic and well-documented

3. **Commit Changes**
   ```bash
   git add <files>
   git commit -m "Clear, descriptive message

   https://claude.ai/code/session_<SESSION_ID>"
   ```

4. **Push to Remote**
   ```bash
   git push -u origin claude/<branch-name>
   ```

5. **Create Pull Request**
   ```bash
   gh pr create --title "Feature: Description" --body "..."
   ```

---

## Git Conventions

### Commit Messages

Follow this structure for commit messages:

```
<type>: <short summary> (50 chars or less)

<optional detailed description>

https://claude.ai/code/session_<SESSION_ID>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `style`: Code style changes (formatting, etc.)
- `perf`: Performance improvements

**Examples:**
```
feat: Add user authentication module

Implements JWT-based authentication with refresh tokens.
Includes middleware for protected routes.

https://claude.ai/code/session_015WHmSXbtujeC4rpBDT131U
```

```
fix: Resolve memory leak in data processing

Fixed unclosed file handles in the batch processor.

https://claude.ai/code/session_015WHmSXbtujeC4rpBDT131U
```

### Git Safety Rules

- **NEVER** run destructive commands without explicit user permission:
  - `git push --force`
  - `git reset --hard`
  - `git clean -f`
  - `git checkout .`
  - `git restore .`

- **NEVER** skip hooks:
  - No `--no-verify`
  - No `--no-gpg-sign`

- **NEVER** amend commits unless explicitly requested
  - After hook failures, create NEW commits

- **ALWAYS** stage specific files instead of `git add -A` or `git add .`

- **ALWAYS** use retry logic for network operations:
  - Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
  - Applies to: `git push`, `git fetch`, `git pull`

### Branch Naming Convention

- Feature branches: `claude/<feature>-<session-id>`
- **MUST** start with `claude/` prefix
- **MUST** end with matching session identifier
- Push will fail with 403 if naming convention is violated

---

## Code Conventions

### General Principles

1. **Keep It Simple**
   - Avoid over-engineering
   - Don't add features beyond requirements
   - Don't create abstractions prematurely
   - Three similar lines are better than a premature abstraction

2. **Minimal Changes**
   - Only modify what's necessary
   - Don't refactor surrounding code unless requested
   - Don't add comments/docstrings to unchanged code

3. **Security First**
   - Prevent command injection
   - Prevent XSS vulnerabilities
   - Prevent SQL injection
   - Follow OWASP Top 10 guidelines
   - Validate at system boundaries only

4. **Error Handling**
   - Only add error handling for scenarios that can actually occur
   - Trust internal code and framework guarantees
   - Don't validate impossible conditions

### Naming Conventions

**To be established based on project language and framework choices**

Examples for different languages:

**JavaScript/TypeScript:**
- camelCase for variables and functions
- PascalCase for classes and components
- UPPER_SNAKE_CASE for constants
- kebab-case for file names

**Python:**
- snake_case for functions and variables
- PascalCase for classes
- UPPER_SNAKE_CASE for constants
- snake_case for file names

**Go:**
- mixedCase for unexported names
- PascalCase for exported names
- Use meaningful names over brevity

### Code Organization

**To be defined based on project architecture**

Suggested principles:
- Group related functionality together
- Separate concerns clearly
- Keep files focused and manageable
- Use clear, descriptive names

---

## Testing Strategy

### Test Structure (To Be Implemented)

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/            # End-to-end tests
└── fixtures/       # Test data and fixtures
```

### Testing Guidelines

1. **Write tests for:**
   - New features (test-driven development encouraged)
   - Bug fixes (regression tests)
   - Critical business logic
   - Edge cases and error conditions

2. **Test naming:**
   - Describe what is being tested
   - Include expected behavior
   - Example: `test_user_login_with_invalid_credentials_returns_401`

3. **Test execution:**
   - All tests must pass before committing
   - Run tests locally before pushing
   - CI/CD should run full test suite

---

## CI/CD Pipeline

### Current Status
No CI/CD pipeline configured yet.

### Recommended Setup

When implementing CI/CD, consider:

1. **Automated Testing**
   - Run on every push
   - Run on pull requests
   - Block merges if tests fail

2. **Code Quality Checks**
   - Linting
   - Type checking
   - Code coverage
   - Security scanning

3. **Build Verification**
   - Ensure code compiles/builds
   - Check for build warnings

4. **Deployment**
   - Automated deployment to staging
   - Manual approval for production
   - Rollback capabilities

### GitHub Actions Template

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup
        run: # Setup commands
      - name: Test
        run: # Test commands
      - name: Build
        run: # Build commands
```

---

## Documentation Standards

### Code Documentation

1. **When to add comments:**
   - Complex algorithms that aren't self-evident
   - Non-obvious business logic
   - Workarounds for known issues
   - Public API documentation

2. **When NOT to add comments:**
   - Self-explanatory code
   - Code you didn't modify
   - Obvious operations

3. **Documentation format:**
   - Use language-appropriate documentation style (JSDoc, docstrings, etc.)
   - Include parameter types and descriptions
   - Include return type and description
   - Include usage examples for public APIs

### Project Documentation

Keep these files updated:
- **README.md**: Project overview, setup instructions, basic usage
- **CLAUDE.md**: This file - AI assistant guidelines
- **CONTRIBUTING.md**: Contribution guidelines (if open source)
- **CHANGELOG.md**: Version history and changes

---

## Common Tasks

### Starting a New Feature

```bash
# Create and switch to feature branch
git checkout -b claude/<feature-name>-<session-id>

# Develop the feature
# ... make changes ...

# Stage specific files
git add <specific-files>

# Commit with descriptive message
git commit -m "feat: Add <feature-name>

<description>

https://claude.ai/code/session_<SESSION_ID>"

# Push to remote
git push -u origin claude/<feature-name>-<session-id>

# Create pull request
gh pr create --title "Feature: <name>" --body "$(cat <<'EOF'
## Summary
- <summary point 1>
- <summary point 2>

## Test plan
- [ ] <test item 1>
- [ ] <test item 2>

https://claude.ai/code/session_<SESSION_ID>
EOF
)"
```

### Fixing a Bug

```bash
# Reproduce the bug
# ... understand the issue ...

# Fix the bug in code
# ... make changes ...

# Test the fix
# ... verify fix works ...

# Commit
git add <fixed-files>
git commit -m "fix: Resolve <issue-description>

<details about the fix>

https://claude.ai/code/session_<SESSION_ID>"

# Push
git push -u origin claude/<branch-name>
```

### Updating Dependencies

```bash
# Check for outdated dependencies
# npm outdated (Node.js)
# pip list --outdated (Python)

# Update dependencies
# npm update (Node.js)
# pip install --upgrade <package> (Python)

# Test thoroughly after updates
# ... run test suite ...

# Commit updates
git add package.json package-lock.json  # or requirements.txt
git commit -m "chore: Update dependencies

<list major updates>

https://claude.ai/code/session_<SESSION_ID>"
```

---

## Troubleshooting

### Git Push Fails with 403

**Problem:** Push operation fails with HTTP 403 error

**Solution:** Verify branch name follows required pattern:
- Must start with `claude/`
- Must include proper session identifier
- Example: `claude/claude-md-mkqk5afy1tu7tl43-FBUsv`

```bash
# Check current branch
git branch --show-current

# If needed, rename branch
git branch -m <new-correct-name>
```

### Network Errors During Git Operations

**Problem:** Git operations fail due to network issues

**Solution:** Operations automatically retry with exponential backoff:
- 1st retry: 2 seconds
- 2nd retry: 4 seconds
- 3rd retry: 8 seconds
- 4th retry: 16 seconds

If all retries fail, check network connectivity.

### Pre-commit Hook Failures

**Problem:** Commit fails due to pre-commit hook

**Solution:**
1. Fix the issues identified by the hook
2. Stage the fixes
3. Create a NEW commit (don't use `--amend`)

```bash
# Fix the issues
# ... make corrections ...

# Stage fixes
git add <fixed-files>

# Create NEW commit
git commit -m "fix: Address pre-commit hook issues"
```

### Tests Failing

**Problem:** Tests fail after making changes

**Solution:**
1. Read test output carefully
2. Identify which tests are failing
3. Understand what the tests expect
4. Fix code or update tests appropriately
5. Re-run tests until all pass

```bash
# Run specific test
# npm test <test-file> (Node.js)
# pytest <test-file> (Python)

# Run all tests
# npm test (Node.js)
# pytest (Python)
```

---

## Updating This Document

As the codebase evolves, keep CLAUDE.md up to date:

1. **After major architectural changes**
   - Update repository structure section
   - Update code conventions if patterns change

2. **When adding new tooling**
   - Document new build tools
   - Document new testing frameworks
   - Update CI/CD section

3. **When establishing new conventions**
   - Document agreed-upon patterns
   - Add examples
   - Update troubleshooting section

4. **Regular reviews**
   - Review quarterly or after major milestones
   - Remove outdated information
   - Add lessons learned

---

## Questions or Issues?

For questions about this repository or to report issues with this documentation:

1. Check existing GitHub issues
2. Create a new issue with detailed description
3. Tag with appropriate labels

---

**Last Updated:** 2026-02-04
**Document Version:** 1.0.1
**Status:** Initial template for new repository (reviewed and verified)
