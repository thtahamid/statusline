# VS Code Statusline Overlay Extension — Feasibility Notes

**Date:** 2026-05-16
**Question:** Can we build a VS Code extension that shows Claude Code's live statusline overlayed on the VS Code activity bar / Claude/Copilot chat window?

## Verdict
Doable, but **not as a true overlay** on another extension's chat webview. VS Code sandboxes each extension's webview, so we cannot draw on top of Anthropic's (or GitHub Copilot's) chat panel from outside. We can only dock our own UI *next to* it (status bar item, sidebar view container, panel view, or secondary sidebar webview).

## Hurdles

### 1. Claude Code does not expose a live event stream
The `statusLine` command in `settings.json` is invoked *by Claude Code itself* at turn boundaries, with a session JSON blob piped to stdin (model, cwd, transcript path, cost). There is no public IPC, socket, or pub/sub an extension can subscribe to. We cannot just "mirror the statusline live" — we have to reconstruct the inputs ourselves.

### 2. Three viable side channels for the data
- **Tail the transcript JSONL** at `~/.claude/projects/<encoded-cwd>/<session>.jsonl`. Most-recent mtime = active session. Parse for tokens / cost / model. Robust *until* the undocumented format changes.
- **Hooks → file → `fs.watch`.** Register `Stop`, `PostToolUse`, `SessionStart` hooks in `settings.json` that append a JSON blob to e.g. `~/.claude/status.json`. Extension watches the file. Cleanest mechanism, but fires only on hook events — not continuously.
- **Re-run the user's statusline script on a timer** with fabricated stdin. Works, but we're guessing at session state and we double-trigger any side effects the script has.

### 3. Window ↔ session mapping is the gnarly bit
Claude Code runs inside an integrated terminal. The extension has to figure out *which* JSONL belongs to *this* VS Code workspace. `encoded-cwd` matching covers the common case, but multi-root workspaces and multiple concurrent sessions in the same cwd will mis-attribute.

### 4. Cannot inject into the Claude Code / Copilot chat UI
Different extension, isolated webview. Best we can do is dock alongside:
- `contributes.viewsContainers.activitybar` — new activity bar icon + view
- `contributes.views.panel` — bottom panel tab
- Secondary sidebar webview — adjacent placement to the chat

## Recommended MVP
1. Hooks-to-file via `settings.json` (`Stop` + `PostToolUse` + `SessionStart`) writing to `~/.claude/status.json`.
2. Extension uses `fs.watch` on that file.
3. Render to a VS Code status bar item (cheap), plus an optional webview view in a sidebar container for richer display.
4. Skip trying to mirror the user's statusline script exactly — consume the same inputs (model, cwd, transcript path, cost) and render fresh.

## Open questions
- Format stability of `~/.claude/projects/**/*.jsonl` across Claude Code versions.
- Whether Anthropic's official Claude Code VS Code extension already emits any extension API events we could piggyback on (would replace hurdle #1 entirely).
- Multi-session disambiguation in the same workspace.
