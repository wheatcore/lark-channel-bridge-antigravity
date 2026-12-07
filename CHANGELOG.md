# Changelog

## v0.7.1-antigravity.1 (2026-12-07)

Extended from upstream [`zarazhangrui/feishu-claude-code-bridge`](https://github.com/zarazhangrui/feishu-claude-code-bridge) (`v0.7.1`, MIT License).

### Features

- **Antigravity CLI (`agy`) Support**:
  - Added `--agent agy` / `--agent antigravity` / `--agent gemini` profile creation and runtime support (mapped internally to `agentKind: "gemini"`).
  - Implemented `agy` Headless Stream-JSON protocol (`--input-format stream-json --output-format stream-json --disable-slash-commands`) with streaming `text_delta`, tool call lifecycle (`ACTIVE` / `DONE` / error), token usage tracking, and multi-turn session continuity via `--conversation`.
  - Mapped bridge access levels to `agy` flags:
    - `read-only` → `--mode plan`
    - `workspace` → `--mode accept-edits`
    - `full` → `--dangerously-skip-permissions`
  - Added attachment directory mounting via `--add-dir` for media/files outside the workspace.
  - Added Gemini 4 models (`gemini-4-neon-*`, `gemini-4-carbon-*`, `gemini-4-hydrogen-*`) to `/config` and the web console.

### Packaging & Cross-Platform

- Removed the source-build `prepare` script and shipped prebuilt `dist/` artifacts so users can install directly via `npm i -g github:wheatcore/lark-channel-bridge-antigravity`.
- Normalized LF line endings via `.gitattributes` for macOS, Linux, and Windows compatibility.
