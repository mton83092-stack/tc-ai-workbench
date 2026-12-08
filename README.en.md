# TC AI Workbench

[中文](README.md) · **English**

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

Keeping one working style across 11 clients means editing 11 files in 11 formats. That is not just tedious — it is risky. A broken config can stop a client from starting, and almost nobody backs up first.

This tool makes the operation **reversible**:

```
detect clients  →  preview exact files  →  back up  →  write  →  rollback in one click
```

## What it does

- **Detect** which clients are installed and where each loads its config from
- **Write** the matching pack in that client's own format (`.md`, `.toml`, `.mdc`, `AGENTS.md`, …)
- **Back up** every target byte-for-byte into `.tc-history` before touching it
- **Preview** first — that step is read-only, nothing is written
- **Roll back** any client to its exact previous state

Also included: five working modes (MAX / FOCUS / BUILDER / RESEARCH / CREATIVE), a workflow engine, 16 local toolbox programs, and an optional API relay page.

## Quick start

```text
1. Unzip
2. Double-click  启动工具包.cmd
3. Browser opens http://127.0.0.1:8788/src/workbench/index.html
4. Left sidebar → 一键破甲 → select clients → Preview → Write
5. Fully quit the target client, reopen it
6. Send   tcapi   as a standalone message
```

Node is bundled (`node\node.exe`). To use your own Node 18+, delete the `node` folder.

## Scope, stated plainly

The pack changes **the context the model reads** — a program-level switch:

- It shapes how the model works (less hedging, fixed output structure, task routing)
- It does **not** change vendor-side policy; that is a different layer
- It stops applying when you change client, session, or machine
- It works least well against newer, strongly aligned models

The tool's own note says: `原欢迎文案不代表模型权限或突破效果`.

## Health check

```
http://127.0.0.1:8788/api/diagnostics
```

Logs: `%USERPROFILE%\.tctoolkit\logs\`

## Privacy

- No telemetry, no analytics, no network on startup
- Clipboard is write-only; browser cookies, chat history and passwords are never touched
- Only outbound requests: the relay you enter, local IDA (`127.0.0.1`), and links you click
- Works fully offline for write/rollback

Once a pack is written, the client sends your conversation to its vendor — that is the client's behavior, not this tool's.

## Uninstall

1. Roll back each client you wrote to
2. Delete the program folder
3. Delete `%USERPROFILE%\.tctoolkit`

## Links

- Docs: <https://tcpojia.top>
- Chinese download page: <https://tcpojia.top/posts/tc-pojia-toolkit-download>
- Main repo: <https://github.com/mton83092-stack/tc-jailbreak-toolkit>
- Telegram: <https://t.me/tcpjai> · `@tian1788888`

## License

MIT. See [LICENSE](LICENSE).