# generative-ai-for-beginners

> 收录时间：2026-12-30 | 原始链接：https://github.com/microsoft/generative-ai-for-beginners | ⭐ 126,236 | 🍴 68,263

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | microsoft（Microsoft Cloud Advocates 团队） |
| 开源协议 | MIT |
| 技术栈 | Jupyter Notebook（示例代码另有 Python、TypeScript，第 17 课含 .NET） |
| 所属领域 | AI大模型、AI工程实践 |
| 核心用途 | AI开发入门与教学 |
| 最近更新 | 2026-12-24 |
| 创建时间 | 2023-06-19 |
| 文档站点 | 无（内容全在仓库内，GitHub Pages 可渲染） |

## 项目简介

微软官方出的**生成式 AI 应用开发课程**，21 课，从「什么是 LLM」一路讲到「用 RAG、Agent、微调搭出能上线的应用」。每课自带 README 讲义、视频、可运行的 Notebook 和「继续学习」延伸资料。

课程按性质分两类：**Learn 课**讲概念（如第 1–5 课），**Build 课**给可跑代码（如第 6–11、15–17 课）。代码用 Python 和 TypeScript 双语言给，第 17 课的 Agent 示例另有 .NET 版本。

**有简体中文翻译**（`translations/zh-CN`），不需要靠机翻读讲义。

## 21 课清单

| # | 课程 | 类型 |
|---|---|---|
| 00 | 课程环境搭建（Course Setup） | 准备 |
| 01 | 生成式 AI 与大语言模型导论 | Learn |
| 02 | 主流 LLM 的探索与对比 | Learn |
| 03 | 负责任地使用生成式 AI | Learn |
| 04 | 提示工程基础 | Learn |
| 05 | 进阶提示技巧 | Learn |
| 06 | 构建文本生成应用 | Build |
| 07 | 构建对话应用 | Build |
| 08 | 构建向量数据库搜索应用 | Build |
| 09 | 构建图像生成应用 | Build |
| 10 | 用低代码工具构建 AI 应用 | Build |
| 11 | 通过 Function Calling 集成外部应用 | Build |
| 12 | AI 应用的 UX 设计 | Learn |
| 13 | AI 应用的安全防护 | Learn |
| 14 | 生成式 AI 应用生命周期 | Learn |
| 15 | RAG 与向量数据库 | Build |
| 16 | 开源模型与 Hugging Face | Build |
| 17 | 构建 AI Agent（Python + .NET） | Build |
| 18 | LLM 微调 | Learn |
| 19 | 用 SLM（小语言模型）构建 | Learn |
| 20 | 用 Mistral 模型构建 | Learn |
| 21 | 用 Meta（Llama）模型构建 | Learn |

## 核心功能

1. **21 课完整课程体系** —— 覆盖从原理到落地的全链路：LLM 基础 → 提示工程 → 应用构建 → RAG → Agent → 微调 → 模型选型。
2. **每课四件套** —— README 长文讲义 + 讲解视频 + 可运行代码 + 「Keep Learning」延伸阅读。
3. **双语言示例代码** —— 同一功能给 Python 与 TypeScript 两版，第 17 课 Agent 另有 .NET 10 版本。
4. **简体中文翻译** —— `translations/zh-CN` 目录，多语言翻译体系完整。
5. **Dev Container 支持** —— `.devcontainer` 目录，用 VS Code 或 Codespaces 可一键起环境，不用手工配依赖。
6. **学习路径指南** —— `STUDY_GUIDE.md` 给出不同基础该从哪课开始、每课的学习节奏建议。
7. **给 Agent 用的 AGENTS.md** —— 仓库根目录带 `AGENTS.md`，可直接作为 AI 编码助手的项目上下文。

## 安装与使用

**方式一：Codespaces / Dev Container（最省事）**

仓库带 `.devcontainer`，在 GitHub 上点 Code → Codespaces 直接起，或用 VS Code 的 Dev Containers 插件打开，环境自动配好。

**方式二：本地**

```bash
git clone https://github.com/microsoft/generative-ai-for-beginners.git
cd generative-ai-for-beginners
```

环境要求（README 明确写的）：

- **推荐 Python 3.14.11，最低 3.12**
- 第 17 课额外需要：Microsoft Foundry 项目 + Entra ID 登录，**或者** .NET 10 SDK 及以上

模型侧需要二选一：

```
Azure OpenAI Service   （课程默认，需要 Azure 订阅）
OpenAI API             （直接 key 即可）
```

复制 `.env.copy` 为 `.env` 填入凭据即可跑示例。

## 使用场景

- **系统性入门生成式 AI 开发** —— 比零散看博客有结构，21 课按依赖顺序排好了。
- **团队内训教材** —— 中文翻译齐全，可直接分发给组内同学当学习任务。
- **AI 应用开发的 checklist** —— 第 12（UX）、13（安全）、14（生命周期）三课偏工程管理，适合当设计评审的对照表。
- **RAG / Agent 的入门参考实现** —— 第 15、17 课有完整可跑的最小实现，比自己从零搭快。
- **模型选型参考** —— 第 2、19、20、21 课横向对比主流模型与 SLM 的适用边界。

## 适用性边界（不适用场景）

**这条最重要：这是教学课程，不是工具，也不是可交付的产品组件。**

- **默认模型来源是 Azure OpenAI / OpenAI API，不是你的 New API。** 课程代码里 base_url 指向 Azure 或 OpenAI 官方端点。要用自己的网关（New API、Ollama、vLLM 等），**每课的示例都要自己改 base_url 和模型名**，不是改一处配置就行。对已经跑通 OpenAI 兼容层的人来说这不难，但别指望开箱即用。
- **第 17 课（AI Agent）硬依赖微软云。** README 明写需要 **Microsoft Foundry 项目 + Microsoft Entra ID 登录**，替代方案是 .NET 10 SDK。**国内环境这两条都走不通**，这一课等于只能读不能跑。
- **部分课程涉及 Azure 专有服务**，在国内云环境无法复现：Azure AI Search（第 8、15 课的向量检索）、Azure AI Foundry（第 17 课）、低代码工具那一课用的是 Power Platform 生态（第 10 课）。**想跟练这几课，要么有 Azure 账号，要么自己找国产替代（如 pgvector、Dify、Coze）再改代码。**
- **Python 版本要求激进。** 推荐 3.14.11，最低 3.12。你现有环境如果还停在 3.10/3.11，得先升级，部分依赖可能还要跟着调。
- **它是 Notebook 教学代码，不是工程化模板。** 示例追求「看得懂、跑得通」，没有分层架构、没有错误重试、没有可观测性。**不能把课上的代码直接搬进生产**。
- **不适合当「AI 工具」用。** 如果你要的是现成能跑的 RAG 系统或 Agent 平台，去看 Dify、RAGFlow、WeKnora 那类；这个仓库产出的是**知识和练手代码**，不是一个应用。
- **翻译是社区维护的**，中文版可能滞后于英文主线若干 commit，读的时候以英文 README 为准核对版本。

## 标签

`#AI开发入门与教学` `#AI大模型` `#AI工程实践` `#微软官方` `#中文翻译` `#MIT`
