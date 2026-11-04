---
summary: Shared Up/Down and picker snapshots through Pi 1.5.0 editor-factory composition.
read_when:
  - Changing history seeding, session-start snapshots, or editor composition.
---

# Shared snapshot editor

The user accepted shared snapshot history instead of strictly current-session Up
history. At each TUI `session_start`, read the last 100 JSONL entries once. Capture
that array in the editor factory and keep it for `/history` as well. Changes from
other processes remain invisible until the next session start. Pi's own submissions
continue to enter live native history normally; the picker remains a fixed snapshot.

Capture `ctx.ui.getEditorComponent()` before setting a new factory. Create the
preceding editor, or a native `CustomEditor` if none exists, then call its public
`addToHistory()` oldest first. A preceding editor without that API fails explicitly.
Modal independently decorates the preceding editor using the same composition
pattern. Neither package detects, imports, or calls the other in production.

Pi 1.5.0 recreates runtimes on new/resume/fork/reload and does not transfer native
history to replacement editors. Snapshot seeding avoids reconstructing conversation
history and avoids startup-specific branches. Pi can still populate conversation
prompts after startup seeding; its normal deduplication and 100-entry limit apply.
Slash/extension commands are not recorded by existing input events. Recording,
file format, permissions, limits, and picker-selection behavior are unchanged.

## Validation

Development dependencies target Pi 1.5.0 and Node.js 22 types. Node.js 22.22.1
passes strict TypeScript checking and all nine unit tests. Development-only `tsx`
also supports Node distributions compiled without native TypeScript support; no
runtime dependency or build step is required. Pi 1.5.0's fuzzy scorer changed the
ranking of unequal matches; the test now uses genuine equal-score entries when
checking newest-first tie ordering.

The sibling modal integration suite loads both real packages in either order,
recreates extension closures on all five start reasons, and instantiates each
factory immediately as Pi does. It verifies modal keys run once, shared Up/`k`
recall includes shell commands and multiline prompts, post-start records only
appear after the next start, and the picker does not submit, reseed, or reinstall
an editor. All test history is synthetic and isolated from the user's JSONL file.

A live Pi 1.5.0 tmux smoke check also passed with both package orders, isolated
agent directories, offline mode, no credentials, and synthetic history. It checked
Up in insert mode, `k` in normal mode, recording a real `!printf` command, recalling
that command after `/new` and `/reload`, and restoring an older entry with
`/history`. No model request or desktop clipboard operation was performed.
