---
name: commit
description: >-
  Create well-formatted git commits following conventional commit standards.
  Analyzes staged changes and generates a conventional commit message. Use
  when the user runs /commit or asks to commit staged changes with a proper
  commit message.
license: MIT
disable-model-invocation: true
---

# Git Commit Skill

Create well-formatted git commits following conventional commit standards.

## Usage

```
/commit
```

## Behavior

1. Analyze staged changes with `git diff --staged`
2. Generate a conventional commit message
3. Create the commit with proper formatting

## Commit Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

## Types

- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code style changes
- refactor: Code refactoring
- test: Adding or modifying tests
- chore: Maintenance tasks

## Rules

- Do not add `Co-authored-by` trailers or any other AI attribution to the commit message.

## Example Output

```
feat(auth): add password reset functionality

- Add forgot password form
- Implement email verification flow
- Add password reset endpoint
```
