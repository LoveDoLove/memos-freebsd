<a id="readme-top"></a>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License][license-shield]][license-url]

<br />
<div align="center">
  <a href="https://github.com/LoveDoLove/memos-freebsd">
    <img src="images/icon.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">memos-freebsd</h3>

  <p align="center">
    面向 FreeBSD 系统的开源轻量级知识库与备忘录服务（<a href="https://github.com/usememos/memos">memos</a>）构建与跨平台编译适配方案。
    <br />
    <a href="docs/whitepaper.zh.md"><strong>查看中文白皮书 »</strong></a>
    <br />
    <br />
    <a href="https://github.com/LoveDoLove/memos-freebsd">浏览 Demo</a>
    &middot;
    <a href="https://github.com/LoveDoLove/memos-freebsd/issues/new?labels=bug&template=bug-report---.md">报告 Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/memos-freebsd/issues/new?labels=enhancement&template=feature-request---.md">提出新特性</a>
  </p>
</div>

<details>
  <summary>目录</summary>
  <ol>
    <li><a href="#关于项目">关于项目</a></li>
    <li><a href="#核心优势">核心优势</a></li>
    <li><a href="#快速上手">快速上手</a></li>
    <li><a href="#架构设计">架构设计</a></li>
    <li><a href="#参与贡献">参与贡献</a></li>
    <li><a href="#开源许可">开源许可</a></li>
  </ol>
</details>

## 关于项目

`memos-freebsd` 是专为 FreeBSD 操作系统打造的现代化知识管理服务构建与适配项目。它将优秀的自托管轻量级备忘录工具 [memos](https://github.com/usememos/memos) 无缝引入 FreeBSD 生态，为崇尚稳定、高性能与开源自由的 FreeBSD 用户提供原生运行支持。

本项目提供完整的交叉编译工具链脚本、CGO 优化配置及详尽的技术文档，让开发者和系统管理员能够在类 Unix 的 FreeBSD 环境下轻松部署与维护高效的个人及团队知识库。

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

## 核心优势

- **原生 FreeBSD 支持**：打通 Go 语言与 FreeBSD 14.x 系统的交叉编译通路，解决跨平台构建中的 CGO 与依赖挑战。
- **现代化架构兼容**：完全对齐上游 `usememos/memos` 的功能特性，支持 SQLite、多用户管理、API 扩展及高响应式前端。
- **自动化构建工具有效简化**：提供精心调优的 `build.sh` 脚本，一键注入 Git 版本、构建时间及 Go 运行环境元数据。

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

## 快速上手

在类 Linux 主机或 FreeBSD 构建机上编译 memos 客户端二进制文件的简明指南：

### 前置条件

- Go (推荐最新稳定版)
- 支持 FreeBSD 目标架构的 Clang 编译器
- FreeBSD Sysroot 运行库（例如置于 `/opt/freebsd`）
- Git

### 安装与编译

1. 克隆仓库：
   ```sh
   git clone https://github.com/LoveDoLove/memos-freebsd.git
   cd memos-freebsd
   ```
2. 配置交叉编译环境（确保 Clang 路径与 FreeBSD Sysroot 已正确安装）。
3. 运行构建脚本：
   ```sh
   ./build.sh
   ```
   编译成功后，将在项目根目录下生成适用于 FreeBSD x86_64 的 `memos` 二进制文件。

4. 部署至 FreeBSD 服务器：
   ```sh
   scp memos user@freebsd-host:/path/to/deploy/
   ssh user@freebsd-host
   cd /path/to/deploy
   ./memos
   ```

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

## 架构设计

`memos-freebsd` 采用模块化构建设计：
- **编译时注入（LDFLAGS）**：精准注入版本标签、Git 提交哈希与构建时间戳。
- **系统边界守卫**：通过 `CGO_ENABLED=1` 与特定 sysroot（`--target=x86_64-unknown-freebsd14.1 --sysroot=/opt/freebsd`）保障系统调用和数据库底层稳定。

详细技术白皮书请参阅 [docs/whitepaper.zh.md](docs/whitepaper.zh.md)。

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

## 参与贡献

欢迎贡献代码、提交 Issue 或提出宝贵建议！请参阅 [CONTRIBUTING.md](.github/CONTRIBUTING.md) 了解贡献流程。

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

## 开源许可

本项目基于 MIT 许可证开源。详见 [LICENSE](LICENSE) 文件。

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

## 友情链接与致谢

- [usememos/memos](https://github.com/usememos/memos) - 上游优秀开源项目
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">回到顶部</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->

[contributors-shield]: https://img.shields.io/github/contributors/LoveDoLove/memos-freebsd.svg?style=for-the-badge
[contributors-url]: https://github.com/LoveDoLove/memos-freebsd/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/LoveDoLove/memos-freebsd.svg?style=for-the-badge
[forks-url]: https://img.shields.io/github/LoveDoLove/memos-freebsd/network/members
[stars-shield]: https://img.shields.io/github/stars/LoveDoLove/memos-freebsd.svg?style=for-the-badge
[stars-url]: https://github.com/LoveDoLove/memos-freebsd/stargazers
[issues-shield]: https://img.shields.io/github/issues/LoveDoLove/memos-freebsd.svg?style=for-the-badge
[issues-url]: https://img.shields.io/github/issues/LoveDoLove/memos-freebsd/issues
[license-shield]: https://img.shields.io/github/license/LoveDoLove/memos-freebsd.svg?style=for-the-badge
[license-url]: https://img.shields.io/github/license/LoveDoLove/memos-freebsd/blob/main/LICENSE
