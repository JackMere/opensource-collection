# CLIProxyAPI

> 收录时间：2026-11-24 | 原始链接：https://github.com/router-for-me/CLIProxyAPI | ⭐ 59,370 | 🍴 9,116

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | luispater（主作者 2,954 commits）+ hkfires、sususu98、LTbinglingfeng 等 |
| 开源协议 | **MIT** |
| 技术栈 | **Go**（约 35.8 MB 源码，唯一主语言）+ Docker |
| 所属领域 | AI大模型、网络工具 |
| 核心用途 | CLI 订阅转 API 网关 |
| 最近更新 | **2026-11-24（当天）** |
| 创建时间 | 2025-07-01（约 17 个月） |
| 最新版本 | **v8.1.2**（2026-11-23），累计 30 个 release |
| 未关闭 issue | **974**（高热度项目的典型水位） |
| 文件数 | 2,641 |

## 项目简介

**把你已经付费的 AI 编程订阅（CLI 账号）变成一个标准 API 服务。**

现在的局面是：ChatGPT Plus 的 Codex、Claude Code 的 Opus、Google 的 Antigravity、Kimi Code、Grok Build——这些都是**月订阅制**，额度充足但只能在各自的 CLI 里用，不能接进自己的程序或网关。CLIProxyAPI 就是解决这个断层的：它通过 OAuth 让你登录这些账号，然后把它们统一暴露成 **OpenAI / Gemini / Claude / Codex 兼容的 API**。

核心机制是**多账号池化**：同一个 provider 可以挂多个账号，请求自动轮转，一个账号额度用尽就换下一个。

## 支持的上游（8 类）

| Provider | 接入方式 | 可用模型 |
|---|---|---|
| **Kimi** | OAuth 或 Kimi Code 订阅 / API key | K3.1 Pro、K3.1 Pro Highspeed、K3、K2.8 Preview |
| **OpenAI** | **Codex OAuth** 或 API key | GPT-6 Astra / 6.1 Sol / 6.1 Terra / 6 Luna |
| **Anthropic** | **Claude Code OAuth** 或 API key | Claude Fable 5.1、Opus 5.5、Sonnet 5.5、Haiku 5.5 |
| **Google** | Gemini API、AI Studio、Vertex AI、**Gemini CLI**、**Antigravity** | Gemini 4 Argon、Gemini 3.8 Flash |
| **xAI** | OAuth | Grok 4.7、Grok 4.7 Build Fast |
| **Meta** | Meta 登录 / Meta Model API key | Muse Wonder Full、Muse Wonder、Muse Spark 1.3 |
| **Devin** | `--devin-login` | SWE-2、SWE-2 Flash、GPT-6 Astra、Claude Fable 5.1 |

## 核心功能

1. **六种协议兼容**：OpenAI（含 Responses API）、Gemini（含 Interactions）、Claude、Codex——任何兼容客户端/SDK 都能直接连。
2. **多账号池化轮转**：同一 provider 挂多个账号，自动负载均衡与故障切换。
3. **流式 + 非流式 + WebSocket**（上游支持时）。
4. **Function calling / tools** 完整支持（含 native tool 混用场景的处理）。
5. **凭证隔离**：最近的提交在修 Antigravity 的「签名缓存按凭证隔离」「凭证替换后隔离连接池」，说明多账号场景下状态污染是重点处理项。
6. **单二进制 + 配置文件**：`config.yaml` 起服务；也提供 Docker 镜像。
7. **SDK 可扩展**：提供 executors / translators 的 SDK，可以自己写 provider（`examples/custom-provider`）。

## 生态周边（配套管理台）

项目本身从 v6.10.0 起**不再内置用量统计**，改由社区项目补齐：

| 项目 | 定位 |
|---|---|
| **EasyCLIProxyAPI** | 官方推荐的桌面客户端，图形配置、自动更新、系统托盘 |
| **CPA-Manager-Plus** | 自托管管理台 + 可观测面板，含请求历史、失败诊断、token/延迟/估算成本 |
| **Oh-My-CPA** | 基于 shadcn/ui 的 Web 控制台，含可视化路由、配额窗口预热与预测 |
| **CPA Usage Keeper** | 独立持久化与可视化用量服务（SQLite） |

## 使用场景

- **已有 Codex / Claude Code / Gemini 订阅，想接进自己的应用或网关**：这是它最核心的价值。
- **想集中管理多个 CLI 账号**：避免在每台机器上重复登录、手动切号。
- **给团队共享订阅额度**（⚠️ 注意下方风险）。
- **对比测试不同模型**：一个端点下切换 8 家 provider，省去逐个接 API 的麻烦。

## 优势与特点

- **⭐59k + 17 个月 + 每天多次提交**，是这个细分方向里维护最积极的。
- **MIT 协议**，比 GPL 类更适合内部改造。
- **纯 Go 单二进制**：没有 Node/Python 运行时依赖，ARM64 友好。
- **协议覆盖最全**：同时支持 OpenAI Responses、Gemini、Claude 三套协议，而不是只做 OpenAI 兼容。
- **多账号池化**是这个项目相对同类工具的核心差异点。

## 注意事项（务必读完再用）

| 风险 | 说明 |
|---|---|
| **⚠️ 违反服务条款** | OpenAI / Anthropic / Google 的用户协议普遍禁止「把订阅凭证用于第三方客户端或共享给他人」。项目自身也在赞助页里大量出现「官方渠道 38% 价格」这类中转服务，说明这个生态本身就处在前述条款的灰色地带。 |
| **⚠️ 账号封禁** | 官方能通过请求特征（UA、指纹、并发模式）识别非官方客户端。多账号池化 + 高并发是最容易触发的形态。 |
| **⚠️ 不要把公司/生产凭证挂上去** | 本项目适合个人折腾与实验；接入公司账号前先确认合规。 |
| **974 个未关闭 issue** | 上游协议一变就要跟，问题积压说明维护压力大。 |
| **凭证集中存放** | 所有 OAuth 令牌落在一个配置文件里，这台机器被拿下等于全部账号失守。 |
| **赞助商密集** | README 里夹了大量中转站/代理服务广告，阅读时注意区分「项目能力」与「广告」。 |

## 标签

`#AI网关` `#OAuth` `#Codex` `#ClaudeCode` `#Gemini` `#Kimi` `#订阅转API` `#多账号池化` `#Go` `#MIT`
