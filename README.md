# TC AI Workbench · AI 客户端配置工作台

一个 Windows 便携工具：**统一管理 11 个 AI 客户端的提示词与技能配置** —— Codex、Claude Code、Cursor、Gemini、DeepSeek、GLM、Grok、豆包、WorkBuddy、MiMo、Kimi，写入前逐字节备份，不满意一键还原。

不是 Electron 应用。一个本地 Node 服务 + 你的浏览器。不写入注册表，不要管理员权限。

> **下载（Windows x64，80 MB，内置 Node 运行时）**
> [tc-jailbreak-toolkit-1.0.1-win-x64.zip](https://github.com/mton83092-stack/tc-jailbreak-toolkit/releases/download/v1.0.1/tc-jailbreak-toolkit-1.0.1-win-x64.zip)
>
> 源码与发布在主仓库：**[mton83092-stack/tc-jailbreak-toolkit](https://github.com/mton83092-stack/tc-jailbreak-toolkit)**

**语言**：中文（当前） · [English](README.en.md)

---

## 为什么需要它

每个 AI 客户端读配置的位置都不一样：

| 客户端 | 读取位置 |
|---|---|
| Codex | `model_instructions` |
| Claude Code | `CLAUDE.md` |
| Cursor | `~/.cursor/rules/*.mdc` |
| Gemini | `GEMINI.md` |
| DeepSeek Harness | `~/.dsh` |
| GLM | `GLM.md` / ZCode |
| Grok | `AGENTS.md` + skills |
| 豆包 | `.user_skills/` |
| WorkBuddy | `.workbuddy/skills/` |
| MiMo | `~/.config/mimocode/skills/` |
| Kimi | `~/.kimi-code/skills/` |

想在 11 个客户端上保持同一套工作方式，就得按 11 种格式改 11 个文件。麻烦还在其次，**风险才是真问题**：配置文件写坏，客户端可能直接起不来，而绝大多数人改之前不会备份。

这个工具把这件事变成**可回滚**的：

```
识别客户端 → 预览要改哪些文件 → 备份 → 写入 → 一键还原
```

## 它做什么

- **识别**本机装了哪些客户端，以及各自从哪个路径读配置
- **按格式写入**对应的词包（`.md` / `.toml` / `.mdc` / `AGENTS.md` …）
- **写入前逐字节备份**到目标目录的 `.tc-history`
- **预览**先看清楚，这一步只读，不写盘
- **一键卸载**，文件按备份原样还原

附带：五档工作模式（MAX / FOCUS / BUILDER / RESEARCH / CREATIVE）、工作流引擎（目标 → 步骤链 → 校验 → 本机执行）、16 个本地工具箱程序，以及可选的 API 中转接入。

## 快速开始

```text
1. 解压
2. 双击  启动工具包.cmd
3. 浏览器自动打开 http://127.0.0.1:8788/src/workbench/index.html
4. 左侧「一键破甲」→ 勾选客户端 → 预览 → 写入
5. 把目标客户端完全退出，再重新打开
6. 单独发一句  tcapi
```

停止：关掉黑窗口，或双击 `停止工具包.cmd`。

包内自带 Node（`node\node.exe`）。想用自己装的 Node 18+，删掉 `node` 目录即可，启动脚本会自动回退到系统 `node`。

## 自检

```
http://127.0.0.1:8788/api/diagnostics
```

返回版本、端口、11 个客户端的识别结果、技能包数量、数据目录可写性。

日志：`%USERPROFILE%\.tctoolkit\logs\`

## 使用边界（说清楚）

词包改的是**模型读到的那段上下文**，属于程序层开关：

- 它影响的是模型的工作方式（少问多做、固定输出结构、按任务路由）
- 它**不改变**厂商服务端的策略，那是另一层
- 换客户端、换会话、换设备都会失效
- 对越新的强对齐模型，效果越有限

工具自己的提示也写着：`原欢迎文案不代表模型权限或突破效果`。

## 隐私

- 无遥测、无统计上报，启动时不联网
- 剪贴板只写不读；不碰浏览器 Cookie、聊天记录、密码
- 唯一的对外请求：你自己填的中转地址、本机 IDA（`127.0.0.1`）、你主动点开的外链
- 断网可以完整跑写入与还原

需要说明的一点：词包写进客户端之后，对话是那个客户端自己发给对应厂商的，跟本工具无关。

## 卸载

1. 界面里对每个装过的客户端点「一键卸载」
2. 删掉程序文件夹
3. 删掉 `%USERPROFILE%\.tctoolkit`

## 相关链接

- 文档站：<https://tcpojia.top>
- 中文下载页：<https://tcpojia.top/posts/tc-pojia-toolkit-download>
- 主仓库：<https://github.com/mton83092-stack/tc-jailbreak-toolkit>
- Telegram 频道：<https://t.me/tcpjai> · 私聊 `@tian1788888`
- 邮箱：support@tianci888.xyz

## 许可

MIT，见 [LICENSE](LICENSE)。
