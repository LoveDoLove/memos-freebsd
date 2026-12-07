# AGENTS.md — AI Coding Agent Guide for memos-freebsd

Welcome to **memos-freebsd**. This document serves as the primary technical reference and architectural guide for AI coding agents, contributors, and automated tooling working on this repository.

---

## 1. Project Overview

`memos-freebsd` provides dedicated build tooling, cross-compilation infrastructure, and system integration scripts to compile and run **[memos](https://github.com/usememos/memos)**—a lightweight, self-hosted knowledge base and memo-taking server—natively on **FreeBSD** (specifically targeting FreeBSD 14.x x86_64).

### Key Architectural Characteristics
- **Cross-Compilation Pipeline**: Utilizes Go (`GOOS=freebsd`) combined with Clang targeting `x86_64-unknown-freebsd14.1` against a dedicated FreeBSD sysroot (`/opt/freebsd`).
- **CGO Integration**: `CGO_ENABLED=1` is strictly enforced to support SQLite and system-level bindings required by modern Go server applications.
- **Upstream Alignment**: Acts as an adaptation and build layer on top of upstream `usememos/memos`, injecting appropriate build metadata (`ldflags`) for versioning, Git commit tracking, and build timestamps.

---

## 2. Repository Structure

```
memos-freebsd/
├── build.sh              # Main FreeBSD cross-compilation script
├── README.md             # English project landing page & quick start
├── README_zh.md          # Simplified Chinese project landing page
├── AGENTS.md             # AI Coding Agent primary guide (this file)
├── CLAUDE.md             # Concise entry point referencing AGENTS.md
├── LICENSE               # MIT License
├── .github/              # GitHub Actions workflows & issue templates
├── images/               # Project logos and visual assets
└── docs/                 # Detailed technical documentation & whitepapers
    ├── whitepaper.en.md  # Project Whitepaper (English)
    ├── whitepaper.zh.md  # 项目白皮书 (简体中文)
    ├── architecture.md   # Architectural design & system flow
    └── cross-compilation.md # Clang & FreeBSD sysroot build guide
```

---

## 3. Build & Execution Workflow

### Prerequisites
To build memos for FreeBSD on a host development environment (e.g., Linux x86_64):
1. **Go Toolchain**: Go 1.21+ installed.
2. **Clang Cross-Compiler**: Clang supporting FreeBSD target triples.
3. **FreeBSD Sysroot**: A valid FreeBSD userland sysroot extracted at `/opt/freebsd`.

### Compiling via `build.sh`
The core compilation script (`build.sh`) automatically detects upstream source locations (`./bin/memos` or `./cmd/memos`), injects metadata via ldflags (`BuiltAt`, `GoVersion`, `GitCommit`, `Version`), sets CGO environment variables, and builds the static/dynamic binary:

```bash
./build.sh
```

---

## 4. Guidelines for AI Agents

1. **Verify Before Editing**: Always check existing scripts (`build.sh`) and documentation (`docs/`) before proposing changes. Do not invent non-existent build flags or unsupported FreeBSD versions.
2. **Maintain Bilingual Consistency**: When updating documentation or user-facing guides, ensure parity between English (`README.md`, `docs/*.en.md`) and Chinese (`README_zh.md`, `docs/*.zh.md`) versions.
3. **Respect Scope & Minimalism**: Keep build scripts and documentation clean, robust, and aligned with upstream memos design principles. Avoid unnecessary bloat or redundant abstractions.
4. **Refer to Docs**: For deep architectural insights, refer to `docs/architecture.md` and the project whitepaper.
