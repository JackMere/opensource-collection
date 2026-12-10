# rustyfiles

> 收录时间：2026-12-10 | 原始链接：https://github.com/gelenmedya/rustyfiles | ⭐ 5,475 | 🍴 345

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | gelenmedya（个人开发者，README 自述「Made by one person」） |
| 开源协议 | MIT |
| 技术栈 | Rust 18.9 MB、Swift 1.1 MB（macOS 层）、Python 43 KB（构建脚本）、HLSL 33 KB（GPU 着色） |
| 所属领域 | 桌面客户端 |
| 核心用途 | 本地文件浏览与管理 |
| 最近更新 | 2026-12-10（当天仍在提交） |
| 创建时间 | 2026-11-07（约 1 个月冲到 5.4k 星） |
| 文档站点 | https://rustyfiles.com（指向仓库，非商业托管版） |
| 最新版本 | v1.1.6（2026-12-09），19 个发布资产 |

## 项目简介

用 Rust 从零重写的 Windows / macOS 图形文件管理器，定位是「永不卡死的资源管理器 / 访达替代品」。核心卖点不是功能堆叠，而是把**所有可能阻塞 UI 线程的动作**（目录列举、图标、缩略图、右键菜单、复制）全部移出窗口线程——一个慢速网络共享或 10 万文件的目录都不会让窗口失去响应。

UI 层基于 **GPUI**（Zed 编辑器的 GPU 加速框架），Windows 上用 Mica / 实验性 HyperGlass 材质，视觉风格贴 Fluent Design。

## 核心功能

1. **永不阻塞 UI** — 列举、图标、缩略图、右键菜单、复制全在窗口线程之外执行
2. **标签页 + 双栏** — 传统文件管理器的双面板工作流
3. **压缩包当文件夹打开** — 不解压直接浏览归档内容
4. **空格键快速预览** — Quick Look 风格预览
5. **名称索引即时搜索** — 建索引后无需扫描目录
6. **批量重命名 + 撤销**
7. **自研复制引擎** — 对 1 万个散小文件比资源管理器快 17 倍
8. **自研归档引擎 `rarchive`** — RAR 解压比官方 UnRAR 快 10 倍
9. **回收站直通** — 2 万文件入回收站 0.02 秒（Windows 自带引擎 2.3 秒）
10. **后台常驻可关窗**（Settings › Advanced），下次开窗近乎瞬时
11. **内置测速工具**（Settings › Speed test）— 可自己在本机复现官方数字
12. **10 种语言 README**：简中、繁中、日、德、西、法、葡（巴西）、俄、土、英

## 性能实测（官方数据，README 附完整测法）

同一台机器（Ryzen 7 9800X3D / 32 GB / NVMe / Windows 11）对比：

| 场景 | rustyfiles（后台） | rustyfiles（冷启动） | 资源管理器 | Files | Arke |
|---|--:|--:|--:|--:|--:|
| 空目录 | **52 ms** | 180 ms | 972 ms | 700 ms | 74 ms |
| 1,000 文件 | **52 ms** | 195 ms | 1,147 ms | 1,489 ms | 78 ms |
| 10,000 文件 | **55 ms** | 216 ms | 1,088 ms | 1,707 ms | 84 ms |
| 100,000 文件 | **101 ms** | 237 ms | 1,148 ms | 3,962 ms | 111 ms |
| 2,000 图片 | **49 ms** | 191 ms | 1,152 ms | 1,401 ms | 51 ms |
| 10 万文件时内存 | 52 MB | 63 MB | 87 MB | 278 MB | 73 MB |

冷启动场景下 Arke 更快，这是客观事实；rustyfiles 的优势在**后台常驻时的响应**，而它默认就常驻。

## 安装与使用

```bash
# Windows（安装包，Velopack 自动更新）
https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-win-Setup.exe

# macOS（beta，Apple silicon / Intel）
https://github.com/gelenmedya/rustyfiles/releases/latest/download/rustyfiles-mac.dmg

# 或走 Scoop bucket
scoop bucket add rustyfiles https://github.com/gelenmedya/scoop-rustyfiles
```

**平台支持**：Windows 11 x64 + ARM64（正式）；macOS 26 Apple silicon + Intel（**beta**）。无 Linux 版本。

## ⚠️ 使用前必须知道的三件事

**一、安装包会被杀软误报为木马**

官方 README 明确承认：Microsoft Defender 等可能报 `Trojan:Win32/Wacatac.B!ml`。原因是安装器（Velopack）在应用旁放了一个小启动器，机器学习模型据此误判。作者称下一版会换成仓库内自建的启动器，并在**等待 SignPath 基金会的代码签名证书**。已向微软提交误报。**目前发布包尚未做代码签名。**

**二、这个项目有仿冒站投毒，官方专门发了警告**

README 顶部 IMPORTANT 区块写明：`rustyfiles.org` **不是作者的**，该站提供的下载曾被发现不是本项目的文件；其他账号下的同名仓库副本也不是。作者强调三点——
- 只从本仓库 Releases、`rustyfiles.com`（会链回这里）、Scoop bucket 或 SourceForge 镜像获取
- 每个发布文件旁 GitHub 都显示 SHA-256，每个版本的 release notes 末尾附 VirusTotal 扫描结果
- **作者不会要求你把命令粘贴进 PowerShell 或运行框来「安装或修复」**，出现这种要求的评论或消息即恶意

**三、单开发者项目，靠赞助维持**

作者明确写「Made by one person」，通过 GitHub Sponsors 和 Buy Me a Coffee 收款。代码全开、MIT、无账号、无广告、不上报任何数据（README 原文「nothing sent anywhere」），但**长期维护的人力风险需要自行评估**。

## 优势与特点

- **性能是工程结果，不是营销话术** — 应用内自带测速工具，官方数据可自行复现
- **真开源** — Rust 源码 18.9 MB 全在库内，包含自研归档引擎 `rarchive`，不是 open core
- **隐私干净** — 无账号、无遥测、无广告
- **多语言覆盖到位** — 10 种 README，含简体/繁体中文
- **发布工程成熟** — 19 个资产（win/mac × x64/arm64 × full/delta nupkg），支持增量自动更新

## 注意事项

- **macOS 版是 beta**，别拿它替换主力访达
- 安装包未签名 + 杀软误报，企业环境部署需 IT 白名单放行
- 377 个未关闭 issue（项目才 1 个月大，属于高速迭代期的正常水平，但意味着稳定性还在磨）
- 冷启动速度不是最快（Arke 更快），优势在常驻后的响应

## 标签

`#桌面客户端` `#本地文件浏览与管理` `#Rust` `#GPUI` `#文件管理器` `#MIT`
