# memos-freebsd Technical Whitepaper

**Author:** LoveDoLove & Contributors  
**Version:** 2.1.0  
**Date:** December 2026  

---

## 1. Executive Summary & Project Vision

### 1.1 Vision
`memos-freebsd` bridges the gap between modern containerized/Linux-first web applications and enterprise-grade UNIX operating systems. By enabling the popular [memos](https://github.com/usememos/memos) self-hosted knowledge base server to run natively on FreeBSD, our vision is to empower FreeBSD administrators, privacy advocates, and developers with a lightweight, secure, and lightning-fast personal and collaborative memo-taking platform without compromising their OS preferences.

### 1.2 Problem Statement
Modern Go-based applications often assume Linux target runtimes, relying heavily on Linux-specific system calls, glibc/musl nuances, and container ecosystems (Docker/Kubernetes). FreeBSD, renowned for its rock-solid stability, advanced networking stack (Netmap, pf), Jails isolation, and ZFS filesystem, lacks native pre-built binaries or straightforward cross-compilation workflows for complex applications embedding CGO dependencies like SQLite. `memos-freebsd` solves this friction.

---

## 2. Design Philosophy

1. **Zero Upstream Drift**: We maintain 100% compatibility with `usememos/memos`. We do not fork the business logic; instead, we provide a pristine build, packaging, and adaptation layer.
2. **Deterministic Cross-Compilation**: Reproducible builds via Clang targeting `x86_64-unknown-freebsd14.1` with a clean system root (`/opt/freebsd`).
3. **Transparency and Simplicity**: Straightforward shell scripts (`build.sh`) rather than overly complex build systems, making it auditable by any system administrator.
4. **Security & Performance**: Leveraging FreeBSD's native security primitives (Jails, Capsicum where applicable) and SQLite performance over ZFS.

---

## 3. Overall Architecture

```
┌────────────────────────────────────────────────────────┐
│               Developer Host / CI Pipeline             │
│   (Linux x86_64 + Go Toolchain + Clang + FreeBSD Sysroot)│
└───────────────────────────┬────────────────────────────┘
                            │
                            │ Executes ./build.sh
                            ▼
┌────────────────────────────────────────────────────────┐
│                 Cross-Compilation Engine               │
│  - GOOS=freebsd, CGO_ENABLED=1                         │
│  - CC="clang --target=x86_64-unknown-freebsd14.1"      │
│  - LDFLAGS injection (Version, GitCommit, BuiltAt)     │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│                   FreeBSD Target Host                  │
│            (Native FreeBSD 14.x x86_64 Server)         │
│                                                        │
│   ┌────────────────────────────────────────────────┐   │
│   │               memos Binary                     │   │
│   │   ┌──────────────┐      ┌──────────────────┐   │   │
│   │   │  Go Runtime  │◄────►│  SQLite (CGO)    │   │   │
│   │   └──────┬───────┘      └──────────────────┘   │   │
│   │          │ HTTP / REST API                         │   │
│   │          ▼                                         │   │
│   │   [Web UI / Client Requests]                       │   │
│   └────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────┘
```

---

## 4. Core Concepts

- **Sysroot Isolation**: Compiling CGO-enabled Go binaries requires headers and libraries corresponding to the target FreeBSD userland. Our build chain mounts or references `/opt/freebsd` to satisfy C library dependencies during compilation.
- **Metadata Linkage (`ldflags`)**: The build script injects precise build metadata (`BuiltAt`, `GoVersion`, `GitAuthor`, `GitCommit`, `Version`) into upstream package variables (`github.com/usememos/memos/server/conf`), ensuring proper version inspection on FreeBSD runtime.
- **ZFS Integration**: Memos stores data in SQLite. Running on FreeBSD allows leveraging ZFS copy-on-write snapshots, compression, and robust transaction safety.

---

## 5. Technical Design

### 5.1 Build Pipeline (`build.sh`)
The build script orchestrates environment variables and source discovery:
```bash
export CGO_ENABLED=1
export CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"
export GOOS=freebsd
```
It dynamically resolves upstream directory layouts (`./bin/memos` or `./cmd/memos`) and compiles with optimization flags (`-w -s`) and JSON iterator tags (`-tags=jsoniter`).

### 5.2 Runtime Deployment on FreeBSD
Once compiled, the binary requires zero external runtime interpreters (unlike Python or Node.js apps), making it ideal for FreeBSD Jails (`iocage` or native `jail`).

---

## 6. Future Roadmap

- **Phase 1 (Current)**: Stable cross-compilation pipeline for FreeBSD 14.x x86_64 and comprehensive documentation suite.
- **Phase 2**: Automated GitHub Actions CI/CD workflows producing pre-compiled release artifacts for FreeBSD.
- **Phase 3**: FreeBSD pkg port creation (`/usr/ports` integration) and native FreeBSD service script (`rc.d` script support).
- **Phase 4**: Performance tuning reports on ZFS and FreeBSD jail hardening guides.
