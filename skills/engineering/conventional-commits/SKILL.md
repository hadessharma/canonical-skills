---
name: conventional-commits
description: >
  Validates and formats commit messages to follow Conventional Commits and 
  the 50/72 rule. Ensures imperative mood, correct types, and proper formatting.
  WHEN: write commit message, validate commit, review commit, git commit, conventional commits, check commit message, format commit, 50/72 rule.
license: Apache-2.0
metadata:
  author: Canonical
  version: "1.0.0"
  summary: Validates commit messages against Conventional Commits and 50/72 formatting rules.
  tags:
    - engineering
    - git
---

# Conventional Commits

## Overview

This skill ensures that commit messages follow Canonical's standard engineering practices, which adhere to the [Conventional Commits](https://www.conventionalcommits.org/) specification and the 50/72 formatting rule.

## Structure

A conventional commit message follows this structure:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Types

The `<type>` must be one of the following:
- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation only changes
- **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **perf**: A code change that improves performance
- **test**: Adding missing tests or correcting existing tests
- **build**: Changes that affect the build system or external dependencies
- **ci**: Changes to our CI configuration files and scripts
- **chore**: Other changes that don't modify src or test files

## 50/72 Formatting Rules

1. **Subject Line**: 
   - Maximum 50 characters.
   - Use the **imperative mood** (e.g., "add feature", not "added feature" or "adds feature").
   - Do not end with a period.
2. **Body**: 
   - Must be separated from the subject line by one blank line.
   - Wrap text at 72 characters.
   - Focus on *what* and *why* instead of *how*.
3. **Footer**: 
   - Use for tracking IDs (e.g. Jira/Launchpad tags) or `BREAKING CHANGE:` indicators.

## Validation Checklist

When asked to write or validate a commit message, strictly follow this checklist:
- [ ] Is the type one of the allowed types?
- [ ] Is the subject line <= 50 characters?
- [ ] Is the subject line in the imperative mood?
- [ ] Is there no trailing period in the subject line?
- [ ] Is there a blank line between the subject and body?
- [ ] Is the body wrapped at 72 characters?
- [ ] Does the body explain *what* and *why* (if applicable)?
