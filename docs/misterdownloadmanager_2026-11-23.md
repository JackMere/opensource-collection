# Mister Download Manager

> 收录时间：2026-11-23 | 原始链接：https://github.com/anefzaoui/misterdownloadmanager | ⭐ 16,845 | 🍴 1,438

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | anefzaoui（主作者，527 commits，另有约 20 位贡献者各数十次） |
| 开源协议 | GPL-3.0 |
| 技术栈 | **Rust**（约 9.1 MB 源码，主语言）+ egui（原生 GUI） |
| 所属领域 | 桌面客户端、网络工具 |
| 核心用途 | 下载加速与多协议抓取 |
| 最近更新 | 2026-11-23（当天） |
| 创建时间 | **2026-10-29（距今 25 天）** |
| 最新版本 | **v0.5.2**（2026-11-09），累计 8 个 release |
| 官网 | https://misterdownloadmanager.com |
| 未关闭 issue | 122 |

## 项目简介

一个**从零用纯 Rust 重写**的开源下载管理器，定位是"IDM 的开源替代品"。界面基于 egui（Rust 原生 GUI 框架，不套 Electron）。作者强调"clean-room"（干净的净室实现）——不参考 IDM 的代码，从协议的公开规范重新实现多线程分段下载与文件拼接。

它不只做 HTTP 分段下载，还把**几乎所有的下载场景塞进一个客户端**：普通文件、BitTorrent（含做种）、视频站（走 yt-dlp）、图集（走 gallery-dl）、HLS 流（m3u8）、以及 Real-Debrid 类网盘解析，再配浏览器扩展接管页面里的下载请求。

## 核心功能

1. **多线程分段加速**：把一个文件切成多段并发下载再拼接。作者用本地测试服务器测得"1 GB 文件 1 秒 vs IDM 5.5 秒"，这是**本地回环测试**的数字，真实公网场景的差距取决于服务端带宽与限速。
2. **BitTorrent 完整支持**：magnet 链接、`.torrent` 文件、上传做种。
3. **视频下载**：集成 **yt-dlp**，支持数千个视频站；另有 **gallery-dl** 用于图集/画廊站点。
4. **HLS / m3u8 流抓取**：下载直播或分片流媒体。
5. **Debrid / 网盘解析**：集成本文提及的 Real-Debrid 等付费网盘加速服务。
6. **浏览器扩展**：Firefox 官方商店 + Chrome 商店（同时兼容 Edge、Brave、Opera、Vivaldi、Helium），接管浏览器的下载请求。
7. **86 种界面语言**（对比 IDM 的 40 种），无广告、无试用期、无需注册账号。

## 平台与安装

| 平台 | 形态与架构 |
|---|---|
| **Windows 10/11** | 安装包 / 便携版 / 压缩包，覆盖 **x64、ARM64、32 位** 三种架构 |
| **Linux** | `.deb`（Ubuntu/Debian/Mint/Pop!_OS）、`.rpm`（Fedora/openSUSE/RHEL）、`.AppImage`（通用）；**x86-64 与 ARM64** |
| **macOS** | Apple Silicon 与 Intel，作者标注 **experimental（实验性）** |
| 包管理器 | 支持 WinGet |

## 与其他下载工具的位置

| 对比对象 | Mister Download Manager 的差异 |
|---|---|
| **IDM**（Internet Download Manager） | 开源免费、跨平台、无广告；但 IDM 有二十年积累的站点适配库与稳定性 |
| **aria2 / Motrix** | aria2 是命令行后端 + 前端分离；MDM 是**一体化原生 GUI**，把 BT/视频抓取也并进来 |
| **qBittorrent** | qBittorrent 专注 BT；MDM 是"通用下载器 + BT 模块" |
| **yt-dlp 图形壳（如 Stacher）** | MDM 把视频抓取当成一个功能，而不是产品全部 |

## 成熟度与风险（收录时的重要提示）

这个项目**增长极猛但非常年轻**，收录时把话说清楚比吹星数更有用：

| 观察项 | 数据 | 含义 |
|---|---|---|
| 建库时间 | 2026-10-29，**25 天** | 冲到 16.8k 星属于现象级传播（Trendshift 当日 Rust 榜第一） |
| 版本号 | **v0.5.2** | 远未到 1.0，接口与行为都会变 |
| 主作者占比 | 527 / 约 600 commits | **单点依赖**（bus factor ≈ 1），作者停更项目即停摆 |
| 未关闭 issue | **122** | 用户增长快于维护速度 |
| 安装包签名 | README 自述"这个早期版本未签名" | 首次运行会出现 Windows SmartScreen 提示 |
| macOS 支持 | 作者标注 experimental | 生产环境别指望 |

**结论**：适合**个人尝鲜、下载大文件试试速度**；不建议现在就把它当公司里唯一的下载工具依赖。

## 使用场景

- 需要**跨平台**（Windows + Linux + Mac）的统一下载工具，而 IDM 只有 Windows。
- 经常要下载**大文件/安装镜像**，希望多线程加速。
- 想用**一个客户端**同时处理 HTTP 文件、BT、视频站、HLS 流。
- **信创/ARM 环境**：它是少数提供 **Windows ARM64 与 Linux ARM64** 原生构建的下载器——这点在麒麟/飞腾机器上有实际价值。

## 优势与特点

- **纯 Rust + egui**：无 Electron，安装体积与内存占用比同类跨平台工具小。
- **协议覆盖极广**：把五类下载场景收进一个窗口，省去装一堆工具。
- **架构矩阵完整**：Windows x86/x64/ARM64、Linux x86-64/ARM64 —— ARM64 覆盖在开源下载器里不常见。
- **无广告、无注册、无试用**：GPL-3.0，可自行编译与改造。

## 注意事项

- 星数与实际成熟度**严重不匹配**（25 天 / v0.5.x / 122 个 open issue），选型时以版本号和 issue 数为准，不要看星数。
- 视频抓取依赖外部 **yt-dlp / gallery-dl**，需要自己在 Helpers 里配置；站点改版后能否下载取决于这两个上游项目。
- "5× faster" 是本地测试数据，不代表公网实际表现。
- 内网/离线环境用不了视频抓取与网盘解析功能。

## 标签

`#下载器` `#IDM替代` `#Rust` `#egui` `#BitTorrent` `#yt-dlp` `#跨平台` `#ARM64` `#桌面客户端`
