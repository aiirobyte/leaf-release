# Leaf — Leaf Agent (Leaf AI) CLI & Releases

Official CLI releases and installation guide for **[Leaf Agent](https://leaf.rowan.today)** (**[Leaf AI](https://leaf.rowan.today)**) — run, customize, and share local or cloud AI agents anywhere on the web.

Connect **Claude Code**, **Codex**, **DeepSeek Harness (DSH)**, **Gemini CLI**, and 20+ local ACP agents from your computer with one command—or run cloud agents—and control them from any desktop or mobile browser with live terminals and end-to-end encryption (E2EE).

- **Website**: [Leaf Agent (leaf.rowan.today)](https://leaf.rowan.today)
- **Features**: [Remote Agent, Live Terminal & Share Pages](https://leaf.rowan.today/features)
- **Documentation**: [Leaf Docs](https://leaf.rowan.today/docs)
- **Playbooks**: [Remote Claude Code](https://leaf.rowan.today/playbook/claude-code) · [Remote Codex, DeepSeek Harness (DSH) & Gemini CLI](https://leaf.rowan.today/playbook/codex-and-gemini-cli)
- **Changelog**: [Product Updates](https://leaf.rowan.today/updates)

## Install Leaf CLI

**macOS / Linux:**

```bash
curl -fsSL https://leaf.rowan.today/install.sh | sh
```

**Windows (PowerShell):**

```powershell
irm https://leaf.rowan.today/install.ps1 | iex
```

**Upgrade an existing installation:**

```bash
leaf upgrade
```

## Quick Start

1. Install the CLI on the computer running your local coding agents (`Claude Code`, `Codex`, `DeepSeek Harness / dsh`, `Gemini CLI`, etc.).
2. Start the background daemon and link your machine to [**Leaf**](https://leaf.rowan.today):

   ```bash
   leaf service
   ```

3. Open [**leaf.rowan.today**](https://leaf.rowan.today) from any phone or desktop browser to chat, inspect diffs/files, open a live remote terminal, or publish an E2EE share link.

## Key Capabilities

- **20+ Local ACP Agents**: Plug-and-play remote access for Claude Code, Codex, DeepSeek Harness (DSH), Gemini CLI, Cursor, Cline, OpenCode, Qwen Code, and more—no port forwarding required.
- **Cloud & Local Runtimes**: Run agents on your own machine or in cloud sandboxes with MCP tools and knowledge bases.
- **Live Browser Terminal**: Full interactive terminal sessions over end-to-end encrypted WebRTC Direct Transport.
- **Shareable Custom Pages**: Publish any agent as a link with invite codes, collaborator permissions, workspace boundaries, and custom UI pages via `@leaf/page-sdk`.

## 中文简介

[**Leaf Agent（Leaf AI）**](https://leaf.rowan.today/zh-cn) 让你在手机或任意浏览器中，随时随地运行、操控与分享本地或云端 AI Agent：

- 一行命令 `leaf service` 接入本机 **Claude Code、Codex、DeepSeek Harness (DSH)、Gemini CLI** 等 20+ ACP Agent，无需端口映射；
- 支持端到端加密（E2EE）WebRTC 直连、实时网页终端、文件与 Diff 查看；
- 一键生成加密分享链接，支持邀请码、协作者权限、工作区隔离与自定义分享页。

前往官网体验：[**Leaf Agent 官网**](https://leaf.rowan.today/zh-cn) · [**产品文档**](https://leaf.rowan.today/zh-cn/docs) · [**实战指南**](https://leaf.rowan.today/zh-cn/playbook)

## Release Automation & Artifacts

The `release` workflow builds a requested Leaf source ref and publishes the artifacts to this repository and the R2 download mirror. Pushing a `v*` tag to this repository starts a release; the same tag must exist in the Leaf source repository.

Each `v<version>` release contains:

- `leaf-darwin-arm64.gz`
- `leaf-darwin-x64.gz`
- `leaf-linux-x64.gz`
- `leaf-windows-x64.js.gz`
- `bun-windows-x64.exe.gz`
- `latest.json`
- `SHA256SUMS.txt`

All downloads are checksummed by the installer and the CLI updater. The primary download origin is `https://releases.rowan.today`; GitHub Releases is the archival mirror.
