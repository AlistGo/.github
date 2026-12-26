<div align="center">
  <a href="https://alistgo.com">
    <img width="96" alt="AlistGo Logo" src="https://raw.githubusercontent.com/AlistGo/logo/main/logo.svg" />
  </a>

  <h1>AlistGo</h1>

  <p>
    <strong>Open-source multi-storage file list, WebDAV server &amp; cross-platform media ecosystem</strong><br/>
    <sub>开源多存储文件列表、WebDAV 服务与全平台媒体生态</sub>
  </p>

  <p>
    <a href="https://github.com/AlistGo/alist/stargazers">
      <img src="https://img.shields.io/github/stars/AlistGo/alist?style=flat-square&logo=github&color=0ea5e9" alt="GitHub Stars" />
    </a>
    <a href="https://github.com/AlistGo/alist/releases/latest">
      <img src="https://img.shields.io/github/v/release/AlistGo/alist?style=flat-square&color=10b981" alt="Latest Release" />
    </a>
    <a href="https://github.com/AlistGo/alist/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/AlistGo/alist?style=flat-square&color=6366f1" alt="License" />
    </a>
    <a href="https://github.com/AlistGo/alist/discussions">
      <img src="https://img.shields.io/github/discussions/AlistGo/alist?style=flat-square&color=f59e0b" alt="Discussions" />
    </a>
    <a href="https://alistgo.com">
      <img src="https://img.shields.io/badge/Docs-alistgo.com-70c6be?style=flat-square" alt="Documentation" />
    </a>
  </p>

  <p>
    <a href="https://alistgo.com">Website &amp; Docs</a> ·
    <a href="https://alistgo.com/zh/">中文文档</a> ·
    <a href="https://github.com/AlistGo/alist/discussions">Discussions</a> ·
    <a href="https://t.me/alist_chat">Telegram</a> ·
    <a href="https://discord.gg/F4ymsH4xv2">Discord</a>
  </p>

  <p>
    <a href="#english"><strong>English</strong></a> &nbsp;|&nbsp; <a href="#简体中文"><strong>简体中文</strong></a>
  </p>
</div>

---

## English

### About AlistGo

**AlistGo** is the open-source organization behind **AList** and its multi-platform ecosystem. Powered by **Go** and modern web and native technologies, we build fast, self-hosted file listing, WebDAV, and media tools that unify local drives, NAS shares, object storage, and dozens of cloud storage providers into a single, seamless access layer across Web, Desktop, Routers, NAS, HTPC, and living-room TVs.

### Projects

#### Core & Documentation

| Project | Description |
| :--- | :--- |
| [**alist**](https://github.com/AlistGo/alist) | Core Go backend and multi-storage file list / WebDAV server powered by Gin and SolidJS (`AGPL-3.0`). |
| [**alist-web**](https://github.com/AlistGo/alist-web) | Official web frontend for AList, built with SolidJS and TypeScript. |
| [**docs**](https://github.com/AlistGo/docs) | Official documentation, driver setup, and deployment guides hosted at [alistgo.com](https://alistgo.com). |

#### Clients & Platform Integrations

| Project | Platform | Description |
| :--- | :--- | :--- |
| [**AList Desktop**](https://github.com/AlistGo/desktop-release) | macOS · Windows · Linux | Official cross-platform desktop application releases ([Install Guide](https://alistgo.com/guide/install/desktop.html)). |
| **AList-TV** | Android TV · Apple TV | Official living-room cinema poster wall &amp; media center with embedded AList core and external server support ([Android TV](https://alistgo.com/guide/install/android-tv.html) · [Apple TV](https://alistgo.com/guide/install/apple-tv.html)). |
| [**Alist-FN**](https://github.com/AlistGo/Alist-FN) | fnOS (飞牛 NAS) | Automated `.fpk` application packaging for fnOS on `x86` and `ARM`. |
| [**Alist-CoreELEC**](https://github.com/AlistGo/Alist-CoreELEC) | CoreELEC · LibreELEC | Official Kodi service add-on (`service.alist`) with an auto-updating Kodi repository. |
| [**Alist-ikuai**](https://github.com/AlistGo/Alist-ikuai) | iKuai Router | Automated `.ipkg` packaging for iKuai routers. |
| [**luci-app-alist**](https://github.com/AlistGo/luci-app-alist) | OpenWrt | LuCI management application for running AList on OpenWrt routers. |

#### Tools, Proxy & v4 Extension Ecosystem

| Project | Description |
| :--- | :--- |
| [**alist-proxy**](https://github.com/AlistGo/alist-proxy) / [**cf-workers-proxy**](https://github.com/AlistGo/cf-workers-proxy) | Relay and accelerate AList traffic via a dedicated server or Cloudflare Workers. |
| [**with_aria2**](https://github.com/AlistGo/with_aria2) | Ready-to-use Docker image bundling AList with Aria2 for offline downloads. |
| [**alist-ext**](https://github.com/AlistGo/alist-ext) | Go SDK and `go-plugin` gRPC runtime for building **AList v4** extensions (`MIT`). |
| [**alist-agent**](https://github.com/AlistGo/alist-agent) | Remote companion agent for **AList v4** with reverse pairing, ed25519 encrypted channel, and delegated cross-drive copy. |
| [**alist-registry**](https://github.com/AlistGo/alist-registry) | Community-maintained plugin and theme catalog index for **AList v4**. |

### Key Highlights

- **Unified Multi-Storage**: Supports local storage, SMB, FTP/SFTP, WebDAV, S3, Azure Blob, Google Drive, OneDrive / SharePoint, Dropbox, Aliyundrive, Baidu Netdisk, Quark, 115, 123Pan, PikPak, 189Cloud, 139Cloud, Mega, and many more.
- **Standard WebDAV & Rich Previews**: Expose all mounted storages over WebDAV; preview videos (with subtitles), audio (with lyrics), gallery images, PDFs, Office documents, Markdown, and code directly in the browser.
- **Security & Productivity**: Path password protection, granular permissions, SSO, encrypted vault (**Crypt**), offline downloads, cross-storage copy, package downloads, and multi-thread streaming acceleration.
- **Deploy Anywhere**: Single static binary, Docker, NAS, routers, Kodi / CoreELEC, desktop, and smart TVs.

### Community & Contact

- **Website & Docs**: [https://alistgo.com](https://alistgo.com)
- **GitHub Discussions**: [AlistGo/alist Discussions](https://github.com/AlistGo/alist/discussions)
- **Telegram**: [t.me/alist_chat](https://t.me/alist_chat)
- **Discord**: [discord.gg/F4ymsH4xv2](https://discord.gg/F4ymsH4xv2)
- **WeChat / QQ Groups**: [Community Page](https://alistgo.com/community/)
- **Email**: [dev@AlistGo.com](mailto:dev@AlistGo.com)

---

## 简体中文

### 关于 AlistGo

**AlistGo** 是开源项目 **AList** 及其多端生态的官方组织。我们基于 **Go** 与现代前端、原生客户端技术，致力于将本地存储、NAS、对象存储以及数十种主流网盘统一整合为轻量、高性能、可自托管的文件列表、WebDAV 网关与影音媒体中心——覆盖 Web、桌面端、路由器、NAS、HTPC 及客厅电视全场景。

### 核心项目与生态

#### 核心仓库与文档

| 项目 | 简介 |
| :--- | :--- |
| [**alist**](https://github.com/AlistGo/alist) | AList 核心后端与多存储文件列表 / WebDAV 程序，基于 Gin 与 SolidJS 构建（`AGPL-3.0`）。 |
| [**alist-web**](https://github.com/AlistGo/alist-web) | AList 官方 Web 前端界面，基于 SolidJS 与 TypeScript 构建。 |
| [**docs**](https://github.com/AlistGo/docs) | 官方文档、存储驱动配置与部署指南，发布于 [alistgo.com/zh/](https://alistgo.com/zh/)。 |

#### 客户端与多平台适配

| 项目 | 适用平台 | 简介 |
| :--- | :--- | :--- |
| [**AList Desktop**](https://github.com/AlistGo/desktop-release) | macOS · Windows · Linux | 官方跨平台桌面客户端发布仓库（[安装指南](https://alistgo.com/zh/guide/install/desktop.html)）。 |
| **AList-TV** | Android TV · Apple TV | 官方客厅影院海报墙与媒体中心，支持内置 AList 核心开箱即用与外接服务器（[Android TV](https://alistgo.com/zh/guide/install/android-tv.html) · [Apple TV](https://alistgo.com/zh/guide/install/apple-tv.html)）。 |
| [**Alist-FN**](https://github.com/AlistGo/Alist-FN) | 飞牛 fnOS | 官方自动构建的飞牛 fnOS `.fpk` 应用包，支持 `x86` 与 `ARM` 架构。 |
| [**Alist-CoreELEC**](https://github.com/AlistGo/Alist-CoreELEC) | CoreELEC · LibreELEC | 官方 Kodi 后台服务插件（`service.alist`）与自动更新 Kodi 仓库。 |
| [**Alist-ikuai**](https://github.com/AlistGo/Alist-ikuai) | 爱快（iKuai）路由器 | 自动打包发布的爱快路由器 `.ipkg` 本地应用包。 |
| [**luci-app-alist**](https://github.com/AlistGo/luci-app-alist) | OpenWrt | 适用于 OpenWrt 路由器的 LuCI 管理插件。 |

#### 工具、代理与 v4 扩展生态

| 项目 | 简介 |
| :--- | :--- |
| [**alist-proxy**](https://github.com/AlistGo/alist-proxy) / [**cf-workers-proxy**](https://github.com/AlistGo/cf-workers-proxy) | 通过自建中转服务器或 Cloudflare Workers 代理转发 AList 流量。 |
| [**with_aria2**](https://github.com/AlistGo/with_aria2) | 预装 Aria2 的官方 Docker 镜像，开箱即用支持离线下载。 |
| [**alist-ext**](https://github.com/AlistGo/alist-ext) | **AList v4** 官方插件 Go SDK 与 `go-plugin` gRPC 运行时（`MIT`）。 |
| [**alist-agent**](https://github.com/AlistGo/alist-agent) | **AList v4** 远程节点代理，支持反向配对、ed25519 加密通道与跨盘复制任务代理执行。 |
| [**alist-registry**](https://github.com/AlistGo/alist-registry) | **AList v4** 社区插件与主题目录索引源。 |

### 核心特性

- **多存储统一聚合**：支持本地存储、SMB、FTP/SFTP、WebDAV、S3、Azure Blob、阿里云盘、百度网盘、夸克网盘、115、123 云盘、天翼云盘、移动云盘、Google Drive、OneDrive / SharePoint、Dropbox、PikPak、Mega 等数十种主流存储。
- **标准 WebDAV 与全能预览**：所有挂载存储均可直接提供 WebDAV 访问；浏览器原生支持视频（含字幕）、音频（含歌词）、画廊图片、PDF、Office 文档、Markdown 与代码预览。
- **安全与效率兼顾**：支持路径密码保护、细粒度权限控制、单点登录（SSO）、保险箱端到端加密（Crypt）、离线下载、跨存储复制、打包下载与多线程下载加速。
- **全平台随处部署**：单文件静态二进制、Docker、飞牛 NAS、爱快 / OpenWrt 路由器、CoreELEC / LibreELEC、桌面端与电视大屏全面覆盖。

### 社区与联系我们

- **官方网站与文档**：[https://alistgo.com/zh/](https://alistgo.com/zh/)
- **GitHub 讨论区**：[AlistGo/alist Discussions](https://github.com/AlistGo/alist/discussions)
- **Telegram 群组**：[t.me/alist_chat](https://t.me/alist_chat)
- **Discord 社区**：[discord.gg/F4ymsH4xv2](https://discord.gg/F4ymsH4xv2)
- **微信 / QQ 交流群**：[官方社区页](https://alistgo.com/zh/community/)
- **联系邮箱**：[dev@AlistGo.com](mailto:dev@AlistGo.com)
