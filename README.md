# TC AI Workbench

A portable Windows workbench that **manages the prompt/skill configuration of 11 AI clients** — Codex, Claude Code, Cursor, Gemini, DeepSeek, GLM, Grok, Doubao, WorkBuddy, MiMo, Kimi — from one place, with byte-level backup and one-click rollback.

Not an Electron app. A local Node HTTP service + your browser. No installer, no registry writes, no admin rights.

> **Download (Windows x64, 80 MB, Node runtime bundled)**
> [tc-jailbreak-toolkit-1.0.1-win-x64.zip](https://github.com/mton83092-stack/tc-jailbreak-toolkit/releases/download/v1.0.1/tc-jailbreak-toolkit-1.0.1-win-x64.zip)
>
> Source & releases live in the main repo: **[mton83092-stack/tc-jailbreak-toolkit](https://github.com/mton83092-stack/tc-jailbreak-toolkit)**

---

## Why this exists

Every AI coding client reads its instructions from a different place:

| Client | Reads from |
|---|---|
| Codex | `model_instructions` |
| Claude Code | `CLAUDE.md` |
| Cursor | `~/.cursor/rules/*.mdc` |
| Gemini | `GEMINI.md` |
| DeepSeek Harness | `~/.dsh` |
| GLM | `GLM.md` / ZCode |
| Grok | `AGENTS.md` + skills |
| Doubao | `.user_skills/` |
| WorkBuddy | `.workbuddy/skills/` |
| MiMo | `~/.config/mimocode/skills/` |
| Kimi | `~/.kimi-code/skills/` |

Keeping the same working style across 11 clients means editing 11 files in 11 formats. Doing it by hand is not just tedious — it is dangerous. A broken config file can stop a client from starting, and almost nobody backs up before editing.

This tool makes the operation **reversible**:

```
detect clients  →  preview exact files  →  back up  →  write  →  rollback in one click
```

## What it does

- **Detect** which clients are installed and where each one loads its config from
- **Write** the matching pack, in that client's own format (`.md`, `.toml`, `.mdc`, `AGENTS.md`, …)
- **Back up** every target file byte-for-byte into `.tc-history` before touching it
- **Preview** first — the preview step is read-only, nothing is written
- **Roll back** any client to its exact previous state

Also included: five working modes (MAX / FOCUS / BUILDER / RESEARCH / CREATIVE), a workflow engine (goal → step chain → validation → local execution), 16 local toolbox programs, and an optional API relay page.

## Quick start

```text
1. Unzip
2. Double-click  启动工具包.cmd        (Start)
3. Browser opens http://127.0.0.1:8788/src/workbench/index.html
4. Left sidebar → 一键破甲 (one-click write) → select clients → Preview → Write
5. Fully quit the target client, reopen it
6. Send   tcapi   as a standalone message
```

To stop: close the console window, or double-click `停止工具包.cmd`.

Node is bundled (`node\node.exe`). To use your own Node 18+, delete the `node` folder — the launcher falls back to system `node`.

## Health check

```
http://127.0.0.1:8788/api/diagnostics
```

Returns version, port, which of the 11 clients were detected, skill pack counts, and whether the data directory is writable.

Logs: `%USERPROFILE%\.tctoolkit\logs\`

## Privacy

- No telemetry, no analytics, no network on startup
- Clipboard is write-only; browser cookies, chat history and passwords are never touched
- Only outbound requests: the relay base you enter yourself, local IDA (`127.0.0.1`), and links you click
- Works fully offline for the write/rollback features

One thing worth stating plainly: once a pack is written, the client sends your conversation to its vendor — that is the client's own behavior, not this tool's.

## Uninstall

1. Click rollback for each client you wrote to
2. Delete the program folder
3. Delete `%USERPROFILE%\.tctoolkit`

## Links

- Docs & articles: <https://tcpojia.top>
- Chinese download page: <https://tcpojia.top/posts/tc-pojia-toolkit-download>
- Main repo: <https://github.com/mton83092-stack/tc-jailbreak-toolkit>
- Telegram: <https://t.me/tcpjai> · `@tian1788888`
- Email: support@tianci888.xyz

## License

MIT. See [LICENSE](LICENSE).
