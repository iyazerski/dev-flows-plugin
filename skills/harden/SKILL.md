---
name: harden
description: Simplify, de-slop, and harden a codebase chunk by chunk on a branch, then merge through a PR. Use when the user asks to harden, de-slop, clean up, or review and fix code.
metadata:
  when-files: .git
---

# Harden

Simplify and harden the requested scope in small chunks, preserving current user-facing behavior. Obsolete migrations, dead compatibility paths, and real bugs can be fixed directly. If the user specifies focus areas, prioritize those. Otherwise apply all six lenses to every chunk.

1. **Map (metadata only).**
   - Create a branch from the updated default branch.
   - Inspect directory layout, file line counts, manifests, and CI/deploy config only. Never read source file bodies during this step.
   - If the scope fits in one chunk (`<= 5` files and `<= ~1,500` lines), skip splitting and run it as a single chunk.
   - Otherwise, split the scope into small, coherent chunks of **~1–5 files or ~1,000–2,000 lines** each (a single large file can be its own chunk). Pair source files with their unit tests. Include a dedicated chunk for cross-cutting wiring (shared state/locks, IPC, deploy/CI) when relevant.

2. **Work one chunk at a time.**
   - Read only the files in the current chunk. Use targeted search or LSP to verify external callers, types, schemas, or history. Don't read other chunks ahead of time.
   - Read the matching language best-practices skill when available and apply it in both passes, including its docstring rules.
   - Run **Pass A** first so you simplify before hardening, then **Pass B** on what remains:
     - **Pass A: cut and simplify**
       1. **Structure and duplication.** Collapse single-use wrappers and unnecessary indirection, inline tiny pass-through files, deduplicate repeated logic/structs/builders, and flatten convoluted flow. Prefer deletion and existing helpers over new abstractions.
       2. **Dead code and defensive slop.** Verify assumptions against callers, types, schemas, data, and history, then delete unused code, obsolete version migrations/compat shims, impossible checks, silent fallbacks, speculative safeguards, and costly handling for extremely rare cases. Keep real security, I/O, concurrency, and data-integrity protections. Fail clearly on unsupported cases.
       3. **Readability and tests.**
          - Preserve required comments and legal notices. Keep docstrings and short comments that explain a block's purpose or constraints. Update stale explanations and trim line-by-line narration. Prefer one line above the block to a paragraph. Separate logical steps with a blank line.
          - Keep a small set of meaningful tests for production behavior and real regressions. Delete redundant, trivial, implementation-detail, coverage-only, and non-production-path tests (judge by behavior, not directory: a production migration is a production path). Merge overlapping tests, remove orphaned fixtures/test-only deps, and never add replacement tests just to keep coverage.
     - **Pass B: harden what remains**
       4. **Bugs, concurrency, and state.** Fix real, likely bugs, races, leaks, and tangled implicit state machines. Drop rare edge cases, theory, small harmless state, and fixes that cost more than they give.
       5. **Performance and language workarounds.** Cut obvious hot-path waste, lock-held I/O, unnecessary copies/allocations, and language workarounds. In Rust, remove clones, intermediate collections, dummy state, and indirection added only to appease the borrow checker. Prefer moves, shorter borrows, disjoint fields, and methods on the owning type. Never drop needed copies or add `unsafe`, unchecked ops, or runtime borrow checks to shorten code.
       6. **Best practices and library reuse.** Replace custom logic with stdlib, derives, or existing dependencies, adapting to their interface. Suggest a well-maintained new library when it cuts real custom code.
   - **Account for every lens.** Record a one-line verdict for all six lenses (what changed, or `clean` with a brief reason) so none are skipped.
   - **Verify and commit.** Run relevant checks for the chunk and commit it with the `commit` skill (skip committing if no changes were needed).
   - **Checkpoints.**
     - If the map has more than 5 chunks, pause after Chunk 1 to show the remaining map and Chunk 1's per-lens summary, and wait for approval or reordering.
     - Mid-run, pause only before adding a new third-party dependency or making an intentional user-facing behavior change.

3. **Cross-chunk sweep.** Run project-wide checks (compiler/typecheck, lint, unused-dep/dead-code checks, full tests) to catch anything orphaned across chunk boundaries without re-reading the repo. Commit any cleanup.

4. **Land.** Open a draft PR with the `draft-pr` skill, mark it ready, and merge it once CI passes. Switch back to the updated default branch and delete the merged branch. Stop there: don't cut a release, push tags, or run release workflows unless asked.

5. **Wrap up.** Summarize per chunk what changed (including user, developer, and performance impact), which meaningful tests and protections remain, checks run, anything unmeasured, and rare cases or suggestions left out.
