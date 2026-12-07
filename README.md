<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->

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
    FreeBSD-compatible build, cross-compilation, and porting suite for the <a href="https://github.com/usememos/memos">memos</a> self-hosted knowledge base server.
    <br />
    <a href="README_zh.md">简体中文</a> &middot; <a href="docs/whitepaper.en.md"><strong>Read Whitepaper »</strong></a>
    <br />
    <br />
    <a href="https://github.com/LoveDoLove/memos-freebsd">View Demo</a>
    &middot;
    <a href="https://github.com/LoveDoLove/memos-freebsd/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/LoveDoLove/memos-freebsd/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#documentation--whitepaper">Documentation & Whitepaper</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

`memos-freebsd` provides a FreeBSD-compatible build and porting framework for the [memos](https://github.com/usememos/memos) self-hosted knowledge base server. It bridges the gap between Go-based modern web applications and FreeBSD environments by delivering robust cross-compilation scripts, sysroot integration, and CGO optimization.

**Key Features:**
- **Native FreeBSD Targeting**: Cross-compile memos seamlessly for FreeBSD 14.x x86_64 architectures using Clang and targeted sysroots (`/opt/freebsd`).
- **Full Upstream Compatibility**: Preserves all core features, REST APIs, SQLite support, and frontend capabilities of upstream `usememos/memos`.
- **Streamlined Tooling**: Automated `build.sh` script injecting precise Git commits, build timestamps, and Go metadata via ldflags.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

- [Go](https://golang.org/) (cross-compiled for FreeBSD)
- [Clang](https://clang.llvm.org/) (FreeBSD target toolchain)
- [memos (upstream)](https://github.com/usememos/memos)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

To build and run memos on FreeBSD, follow these steps to set up your cross-compilation environment and compile the binary.

### Prerequisites

- Go (latest recommended)
- Clang with FreeBSD cross-compilation target support
- FreeBSD sysroot (e.g., extracted at `/opt/freebsd`)
- Git

### Installation

1. Clone this repository:
   ```sh
   git clone https://github.com/LoveDoLove/memos-freebsd.git
   cd memos-freebsd
   ```
2. Ensure you have a FreeBSD sysroot and clang cross-compiler configured.
3. Build the memos binary for FreeBSD:
   ```sh
   ./build.sh
   ```
   This produces a `memos` binary in the project root optimized for FreeBSD x86_64.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

Transfer the compiled `memos` binary to your FreeBSD server and execute it:

```sh
scp memos user@freebsd-host:/path/to/deploy/
ssh user@freebsd-host
cd /path/to/deploy
./memos
```

Refer to the [upstream memos documentation](https://github.com/usememos/memos#usage) for configuration options, environment variables, and service management.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Documentation & Whitepaper

For deep technical insights, architecture overviews, and design philosophy:
- **[English Whitepaper](docs/whitepaper.en.md)**
- **[简体中文白皮书](docs/whitepaper.zh.md)**
- **[Architecture Guide](docs/architecture.md)**
- **[Cross-Compilation Guide](docs/cross-compilation.md)**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are welcome! Please use the provided issue templates for bug reports and feature requests. See [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

- [usememos/memos](https://github.com/usememos/memos) - Upstream project
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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
