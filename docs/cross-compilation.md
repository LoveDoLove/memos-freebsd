# Cross-Compilation & Sysroot Guide

Building Go applications with CGO enabled for a non-native target (such as compiling for FreeBSD from a Linux host) requires a properly configured sysroot and a target-aware C compiler. This guide details how **memos-freebsd** achieves this.

---

## 1. Why Cross-Compilation is Needed

Upstream `memos` uses SQLite for data storage. SQLite requires C bindings (CGO). Therefore:
- `CGO_ENABLED=1` is mandatory.
- The C compiler (`CC`) must produce object files matching the target ABI (`x86_64-unknown-freebsd14.1`).
- Target header files (`/usr/include`, `/usr/lib`) from FreeBSD must be accessible via `--sysroot`.

---

## 2. Setting Up the Toolchain

### 2.1 Installing Clang with FreeBSD Targets
On your build machine (e.g., Ubuntu/Debian Linux):
```bash
sudo apt update
sudo apt install clang llvm lld
```

### 2.2 Preparing the FreeBSD Sysroot
Extract the FreeBSD userland base system (for version 14.1-RELEASE) into `/opt/freebsd`:
```bash
sudo mkdir -p /opt/freebsd
# Obtain base.txz from FreeBSD release mirrors or official distribution
sudo tar -xf base.txz -C /opt/freebsd
```

---

## 3. Understanding `build.sh`

The build script automates these flags:
```bash
export CGO_ENABLED=1
export CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"
export GOOS=freebsd
```

### Metadata Injection (`ldflags`)
To ensure `memos` correctly reports its version and build information on FreeBSD, `build.sh` injects:
- `BuiltAt`
- `GoVersion`
- `GitAuthor`
- `GitCommit`
- `Version`

into `github.com/usememos/memos/server/conf`.
