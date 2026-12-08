---
name: commit
description: Create a git commit from current changes. Use when the user asks to commit or save changes in git.
metadata:
  when-files: .git
---

# Commit

## Workflow

1. Inspect staged changes. If nothing is staged, run `git add -A` and inspect the staged diff.
2. Write the commit message from the staged diff only (never unstaged changes unless step 1 staged them).
3. Commit with `git commit -m "<subject>" -m "<body>"`. Other forms, like `-F` with a heredoc, often drop the blank line after the subject.
4. Report the commit hash, subject, and any checks that ran.

Do not push, create a branch, amend, or use `--no-verify` unless the user explicitly asks.

## Message Format

- Subject: capitalized, imperative mood, 72 chars max, no trailing period.
- Body: 0-5 `- ` bullets, 72 chars max per line, each describing one concrete staged change and why it matters.
