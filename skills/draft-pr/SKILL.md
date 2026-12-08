---
name: draft-pr
description: Create a draft pull request matching the user's latest PR in this repo. Use when the user asks to open, create, publish, or draft a PR.
metadata:
  when-files: .git
---

# Draft PR

## Workflow

1. Choose the base branch: use what the user specified, or infer the parent branch from conversation context. If ambiguous, ask before proceeding.
2. Inspect the branch diff against the base branch.
3. Fetch the newest PR opened by the current user in this repo:
   `gh pr list --state all --author "@me" --limit 1 --json number,title,body,url,createdAt`
4. Write the title and body from the current diff only, following [Style](#style).
5. Push the current branch if the remote is missing or behind `HEAD`, then open the draft PR with `gh pr create --draft`.
6. Report the PR URL, title, base, head, and whether the branch was pushed.

Do not mark ready, merge, approve, request review, add labels, or push unrelated branches unless the user explicitly asks.

## Style

When a reference PR exists, treat it as a template to mirror closely:
- **Structure:** same sections, order, and Markdown elements. Don't add sections it lacks (like "Testing" or "Files changed"); drop reference sections that don't apply instead of writing filler.
- **Scope and tone:** match its length, level of detail, and voice.
- **Title:** follow its conventions (ticket prefixes, conventional-commit types, capitalization).
- **Content:** derive everything from the current diff; never copy stale facts, links, or ticket IDs.

Without a reference PR, use the repo's PR template if present. Otherwise:
- **Title:** short, specific, imperative mood ("what" over "how").
- **Why:** 1-2 sentences on the problem solved or feature added.
- **What:** concise summary of the new behavior.
