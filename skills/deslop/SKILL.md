---
name: deslop
description: Radically reduce comments, low-value tests, speculative defensive code, and borrow-checker workarounds. Use when the user asks to de-slop code or cut boilerplate.
---

# Deslop

Cut unnecessary code directly within the requested scope. This is a cleanup pass, not a general hardening or feature refactor.

1. **Review** all four areas across the full requested scope:
   - **Comments.** Keep only tooling/language-required comments, legal notices, and short explanations of non-obvious constraints. Delete narration, repeated signatures, obvious docs, and stale notes.
   - **Tests.** Keep a small set of meaningful tests for production behavior and real regressions. Delete redundant, trivial, implementation-detail, and coverage-only tests, plus tests for non-production paths (internal scripts/utilities; judge by behavior, not directory: a production migration is a production path). Merge similar tests, remove orphaned fixtures and test-only deps, and never add replacement tests just to retain coverage.
   - **Defensive code.** Verify assumptions against actual callers, types, schemas, data, and history, then delete impossible checks, speculative safeguards, silent fallbacks, obsolete compatibility paths, and costly handling for extremely rare cases. Keep real security, I/O, concurrency, and data-integrity protections; fail clearly on unsupported cases instead of faking success.
   - **Borrow-checker workarounds (Rust).** Remove clones, intermediate collections, dummy state, and indirection added only to appease the borrow checker. Prefer moves, shorter borrows, disjoint fields, and methods on the owning type. Never drop copies needed by callers or introduce `unsafe`, unchecked ops, or runtime borrow checks just to shorten code.
2. **Remove.** Create a branch from the updated default branch. Apply verified cuts in small, coherent chunks (preferring deletion and existing helpers over new abstractions) and commit each chunk with the `commit` skill.
3. **PR.** Open a draft PR with the `draft-pr` skill, mark it ready, and merge it once CI passes.
4. **Release.** Find out how this repo releases (recent release commits/tags, changelog, release scripts, or CI workflows) and follow the same process for the merged changes. If merging to the default branch already is the release, do nothing.
5. **Wrap up.** Summarize what was removed, which meaningful tests and protections remain, checks run, and rare cases deliberately left unsupported.
