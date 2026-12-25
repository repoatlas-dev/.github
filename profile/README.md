<p align="center">
  <img src="https://raw.githubusercontent.com/repoatlas-dev/RepoAtlas/main/docs/assets/atlas-mark.svg" width="64" height="64" alt="RepoAtlas" />
</p>

<h1 align="center">RepoAtlas</h1>

<p align="center">
  <strong>AI-native Windows developer workspace & high-speed system maintenance tools, built in Rust.</strong><br/>
  <sub>用 Rust 打造的 AI 原生 Windows 开发者项目工作台与高速本机维护工具。</sub>
</p>

<p align="center">
  <a href="https://github.com/repoatlas-dev/RepoAtlas"><img src="https://img.shields.io/badge/Flagship-RepoAtlas-111111?style=for-the-badge&logo=github" alt="RepoAtlas" /></a>
  <a href="https://github.com/repoatlas-dev/RepoAtlas/releases/latest"><img src="https://img.shields.io/github/v/release/repoatlas-dev/RepoAtlas?style=for-the-badge&color=22C55E&label=Download%20v0.1.0" alt="Download" /></a>
  <a href="https://github.com/repoatlas-dev/RepoAtlas/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0%20(NO%20CLAUDE)-B91C1C?style=for-the-badge" alt="MITNC-1.0 License" /></a>
</p>

---

### Flagship Project · [`repoatlas-dev/RepoAtlas`](https://github.com/repoatlas-dev/RepoAtlas)

**Atlas** brings macOS [Mole](https://github.com/tw93/Mole)-class developer disk cleaning, SpaceSniffer-style visual treemaps, AI-assisted software uninstallation, and automatic multi-source AI project discovery to Windows — in a single **Rust + Tauri v2** desktop app & CLI with **zero UAC by default**.

- **5-Source Zero-Config Project Discovery** — Automatically surfaces active repositories & non-Git projects from Antigravity, Codex, Claude Code, VS Code / Cursor / Windsurf history, and inferred local workspace roots.
- **Native Win32 Speed Core** — 16-thread `NtQueryDirectoryFileEx` work-donation scanner + optional NTFS `$MFT` fast path + pure-Rust `.git` reader + `<1ms` RAM treemap drill-down.
- **AI Advisor with Hardcoded Red-Lines** — AI can suggest cache cleanups or check/uncheck leftover apps, while OS cores, credentials (`.ssh`, `.aws`, `.gnupg`), AI agent configs, and dirty Git branches are hardcoded untouchable in Rust.
- **Recycle Bin First** — Safe, reversible cleanups by default, plus portable `atlas-desktop.exe` and headless `atlas.exe` CLI for scripts and agent skills.

<p align="center">
  <a href="https://github.com/repoatlas-dev/RepoAtlas">
    <img src="https://raw.githubusercontent.com/repoatlas-dev/RepoAtlas/main/docs/assets/preview-workspace-dark.png" width="92%" alt="Atlas Desktop Workspace Preview" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/repoatlas-dev/RepoAtlas/blob/main/README.md">English README</a> ·
  <a href="https://github.com/repoatlas-dev/RepoAtlas/blob/main/README.zh-CN.md">简体中文文档</a> ·
  <a href="https://github.com/repoatlas-dev/RepoAtlas/releases/latest">Download Portable Windows x64</a>
</p>
