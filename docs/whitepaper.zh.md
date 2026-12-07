# memos-freebsd 技术白皮书

**作者：** LoveDoLove 及贡献者  
**版本：** 2.1.0  
**日期：** 2026年12月  

---

## 1. 执行摘要与项目愿景

### 1.1 愿景
`memos-freebsd` 致力于打破现代容器化/Linux 优先的 Web 应用与企业级 UNIX 操作系统之间的壁垒。通过将备受欢迎的自托管知识库与备忘录服务 [memos](https://github.com/usememos/memos) 原生引入 FreeBSD，我们的愿景是为 FreeBSD 管理员、隐私倡导者以及开发者提供一个轻量级、安全且极速的个人及团队知识管理平台，同时无需妥协其对操作系统内核的偏好。

### 1.2 背景与痛点
现代 Go 语言编写的应用程序往往默认面向 Linux 运行时，严重依赖 Linux 特有的系统调用、glibc/musl 特性以及容器生态（Docker/Kubernetes）。而 FreeBSD 以其坚如磐石的稳定性、先进的网络栈（Netmap、pf）、Jails 隔离机制和 ZFS 文件系统闻名，但对于包含 CGO 依赖（如 SQLite）的复杂应用，长期缺乏开箱即用的原生预编译二进制文件或简便的交叉编译工作流。`memos-freebsd` 正是为了解决这一痛点而生。

---

## 2. 设计理念

1. **零上游偏离（Zero Upstream Drift）**：保持与 `usememos/memos` 100% 的功能对齐。我们不修改核心业务逻辑，而是专注于构建、打包与跨平台适配层。
2. **确定性交叉编译（Deterministic Cross-Compilation）**：通过 Clang 精准定位 `x86_64-unknown-freebsd14.1` 目标，并借助纯净的系统根目录（`/opt/freebsd` sysroot）实现可复现构建。
3. **透明与极简（Transparency & Simplicity）**：采用清晰易懂的 Shell 脚本（`build.sh`）而非臃肿复杂的构建系统，便于任何系统管理员审计。
4. **安全与性能（Security & Performance）**：充分利用 FreeBSD 原生安全原语（如 Jails）以及 ZFS 文件系统上的 SQLite 事务性能。

---

## 3. 整体架构

```
┌────────────────────────────────────────────────────────┐
│               开发者主机 / CI 构建流水线                 │
│   (Linux x86_64 + Go 工具链 + Clang + FreeBSD Sysroot)   │
└───────────────────────────┬────────────────────────────┘
                             │
                             │ 执行 ./build.sh
                             ▼
┌────────────────────────────────────────────────────────┐
│                   交叉编译引擎                         │
│  - GOOS=freebsd, CGO_ENABLED=1                         │
│  - CC="clang --target=x86_64-unknown-freebsd14.1"      │
│  - LDFLAGS 注入 (Version, GitCommit, BuiltAt)          │
└───────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌────────────────────────────────────────────────────────┐
│                   FreeBSD 目标服务器                   │
│            (原生 FreeBSD 14.x x86_64 Server)           │
│                                                        │
│   ┌────────────────────────────────────────────────┐   │
│   │               memos 二进制文件                 │   │
│   │   ┌──────────────┐      ┌──────────────────┐   │   │
│   │   │  Go 运行时   │◄────►│   SQLite (CGO)   │   │   │
│   │   └──────┬───────┘      └──────────────────┘   │   │
│   │          │ HTTP / REST API                         │   │
│   │          ▼                                         │   │
│   │   [Web UI / 客户端请求]                            │   │
│   └────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────┘
```

---

## 4. 核心概念

- **Sysroot 隔离**：编译带 CGO 的 Go 二进制文件必须具备目标 FreeBSD 用户态的头文件与库文件。我们的构建链引用 `/opt/freebsd` 来满足编译时的 C 库依赖。
- **元数据链接（LDFLAGS）**：构建脚本将构建时间、Go 版本、Git 提交哈希和版本号准确注入上游包变量（`github.com/usememos/memos/server/conf`），确保在 FreeBSD 运行时可观测版本详情。
- **ZFS 协同**：Memos 使用 SQLite 进行数据存储。在 FreeBSD 上运行可天然享受 ZFS 的写时复制（CoW）快照、透明压缩及卓越的事务安全性。

---

## 5. 技术设计

### 5.1 构建流水线（`build.sh`）
构建脚本统一调度环境变量与源码路径解析：
```bash
export CGO_ENABLED=1
export CC="clang --target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd"
export GOOS=freebsd
```
它自动识别上游源码目录（`./bin/memos` 或 `./cmd/memos`），并通过优化标志（`-w -s`）与 jsoniter 标签进行编译。

### 5.2 FreeBSD 运行部署
编译完成后，生成的是独立的二进制文件，无需庞大的外部解释器运行时（如 Python 或 Node.js），极为适合部署于 FreeBSD Jails（如 `iocage` 或原生 `jail`）中。

---

## 6. 未来发展方向

- **第一阶段（当前）**：建立针对 FreeBSD 14.x x86_64 的稳定交叉编译流水线及完整的专业文档体系。
- **第二阶段**：引入 GitHub Actions CI/CD 自动化工作流，产出面向 FreeBSD 的预编译发行版 Release 构件。
- **第三阶段**：推进 FreeBSD Ports 收录（`/usr/ports` 集成）与原生 `rc.d` 服务管理脚本支持。
- **第四阶段**：发布基于 ZFS 的性能调优白皮书与 FreeBSD Jail 安全加固最佳实践指南。
