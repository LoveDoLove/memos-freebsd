# Architecture & Technical Design

This document outlines the system architecture, component breakdown, and design decisions underpinning **memos-freebsd**.

---.md

## 1. Architectural Principles

- **Separation of Concerns**: The project separates upstream memo application logic from FreeBSD-specific cross-compilation infrastructure.
- **Minimalist Footprint**: Zero modifications to upstream memos code; all adaptation happens via compilation flags, environment variables, and external scripts.
- **Portability and Native Performance**: Ensuring SQLite and CGO operate smoothly within FreeBSD's kernel and userland limits.

---

## 2. Component Architecture

### 2.1 Build Orchestrator (`build.sh`)
The build orchestrator performs the following runtime checks and actions:
1. **Metadata Harvesting**: Collects Git commit hashes (`git log`), tags (`git description`), current timestamps, and Go compiler versions.
2. **Path Discovery**: Locates upstream source directories (`./bin/memos` or `./cmd/memos`).
3. **Toolchain Configuration**: Sets `GOOS=freebsd`, `CGO_ENABLED=1`, and points `CC` to Clang with the target triple `x86_64-unknown-freebsd14.1` and sysroot `/opt/freebsd`.
4. **Linker Optimization (`ldflags`)**: Strips debugging symbols (`-w -s`) while injecting versioning variables into `github.com/usememos/memos/server/conf`.

### 2.2 Execution Environment on FreeBSD
- **Stateless Binary Deployment**: The resulting `memos` executable is a self-contained statically/dynamically linked Go binary.
- **Database Layer**: Utilizes SQLite via CGO, benefiting from FreeBSD file locking and ZFS transaction guarantees.
- **Process Supervision**: Can be managed via FreeBSD `service(8)`, `daemon(8)`, or inside isolated FreeBSD Jails (`iocage`).

---

## 3. Data Flow & Compilation Lifecycle

1. **Trigger**: Developer runs `./build.sh`.
2. **Environment Setup**: Clang cross-compiler loads FreeBSD 14.x headers from `/opt/freebsd`.
3. **Compilation**: Go compiler compiles packages with CGO enabled against SQLite bindings.
4. **Packaging**: Binary ready for deployment via `scp` or local installation.
