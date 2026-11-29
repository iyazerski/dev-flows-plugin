---
name: status-update
description: Draft a short spoken daily standup update from work tickets, recent harness sessions, and live PR state. Use when the user asks for a standup or daily status update.
---

# Status Update

## Workflow

1. **Window.** Cover work since the last standup (usually the previous working day and today so far, or back to Friday on Monday).
2. **Work board first.** Inspect the user's board/sprint and recently updated assigned or reported items via the available tracker CLI, MCP, or browser tool. This anchors the update and identifies work projects and ticket prefixes.
3. **Work-only scope.** Exclude personal projects and local meta/tooling work (editor, dotfile, or agent config tweaks), even if they mention a work ticket ID in passing. Separate work from personal using the tracker, work skills, remotes, work email, or folders; ask once if still ambiguous.
4. **Local harness sessions.** Read the active harness's session store (e.g., `~/.pi/agent/sessions`, `~/.claude/projects`, `~/.codex/sessions`) for work projects only:
   - Filter by **message timestamps**, not session creation date (one session often spans days and tickets).
   - Capture board-invisible work: finished tasks that disappeared (e.g., Asana), unblocking work while a ticket sat Blocked/In Progress (infra/DevOps requests, investigations, cross-repo fixes), and the concrete "what and why".
5. **Live PR state.** When a PR/git CLI is available, check referenced PRs using work credentials without mutating global auth. Reflect merges, approvals, or draft changes not yet synced to the board.
6. **Draft** following [Output Format](#output-format).

## Output Format

### Spoken update

- Plain text ready to read aloud. No headers (Yesterday/Today/Blockers), and don't split one item across days.
- Short paragraphs by logical item (e.g., one per ticket, or issue + fix, plus a short paragraph for what's next if separate).
- Short, simple spoken sentences. Avoid long clauses ("which ...", "even though ..."), trailing "-ing" phrases ("..., bringing ..."), robotic phrasing, and unnecessary jargon. Plain casual speech beats polished prose.
- Explain **what** you worked on and **why** so teammates in other areas can follow along, not just status labels.
- Mention visible ticket IDs naturally (e.g., Jira keys). Without a visible ID (e.g., Asana), use a short natural task name instead of full titles or service prefixes.

### Notes (optional)

- Add brief bullets below the spoken block only when useful (e.g., board vs. live PR mismatches or unchecked sources).
