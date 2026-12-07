# plannotator

> 收录时间：2026-12-07 | 原始链接：https://github.com/backnotprop/plannotator | ⭐ 16,722 | 🍴 1,439

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | backnotprop |
| 开源协议 | **Apache-2.0 或 MIT 双重许可**（任选其一） |
| 技术栈 | TypeScript（94 MB，主体）、Swift（1.8 MB，原生端）、CSS、HTML、Shell、PowerShell、Batchfile |
| 所属领域 | 代码开发工具、AI工程实践 |
| 核心用途 | AI研发流程改造 |
| 最近更新 | 2026-12-07（当日仍在提交） |
| 创建时间 | 2025-12-28 |
| 最新版本 | v0.29.21（2026-12-06，36 个发布资产） |
| 文档站点 | https://plannotator.ai |

## 项目简介

Plannotator 是面向 AI 编程智能体的**本地浏览器审阅界面**。它不参与生成，只负责补上"人看一遍"这一环：当智能体提出计划、给出 HTML 产物、或完成一次代码修改时，Plannotator 在浏览器里打开对应界面，你可以在上面画标记、写评论，然后把**结构化的反馈直接发回智能体**，由它据此修改。

核心思路是把智能体工作流里最容易走偏的一步——"计划提交后人没细看就点了同意"——变成一次有留痕、可批注、带差异对比的正式审阅。项目建仓不足一年即达 16.7k⭐，属于当下 AI 编码工具链里成长最快的品类之一。

作者把 Inbox 定位成"你与多智能体工作之间的审阅环节"：多个智能体的决策、原型、变体、计划集中呈现，你按需处理，期间会话可以关掉。

## 核心功能

1. **文档 / 计划 / 智能体消息批注** — 给计划、规格说明、Markdown、智能体回复、HTML 加行内标记与评论，一键回传。
2. **代码审阅** — 审阅本地改动或远程 PR，并排差异 + 文件树，在 diff 上发评论、提代码建议。支持 **Git、GitButler、Jujutsu（`jj`）、Perforce（`p4`）**，以及 **GitHub / GitLab** 的 PR/MR。
3. **引导式审阅（Guided Review）** — 对大改动，由智能体先把 diff 按章节重组、按重要性排序，再逐段过。解决"2,000 行 diff 从哪看起"。
4. **HTML 产物与运行中网站的批注** — 不只静态文件，运行中的站点页面也能标注。
5. **Plannotator Inbox** — 本地窗口，多智能体在此留言、提问、交文件；你有空再答，回复会送回提问的那个会话，期间会话不必保持打开。
6. **内置 AI** — 就正在审阅的内容向 AI 提问，或让 AI 先出一轮审阅意见、把评论加到 diff 上。
7. **分享** — 计划以链接发给队友，队友批注后你导入其反馈交给智能体。
8. **计划决策留档** — `plannotator archive` 只读浏览历史已批准/否决的计划决定。
9. **编辑器与笔记集成** — VS Code 扩展、Obsidian（自动存库 + YAML frontmatter + 标签 + 反链）、Bear、Notion。
10. **终端形态** — 配套项目 [Herdr Annotate](https://github.com/plannotator/herdr-annotate) 把同样的批注能力搬进 TUI。

## 工作机制

计划审阅是**零命令**的，靠钩子自动触发：

```
Agent calls ExitPlanMode
  → PermissionRequest hook fires
  → 本地服务器从 hook 输入里读出计划
  → 浏览器打开审阅界面
  → 你批注并 批准/否决
  → 批准：智能体继续
  → 否决：结构化反馈回传，智能体据此修改
  → 修改后展示 plan diff，告诉你改了什么
```

代码审阅走 CLI：`plannotator review`、`review --gitbutler`、`review --patch-file reading.diff`。

## 兼容矩阵

**已支持的编程智能体**（10 个）：Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、DeepSeek Harness、Pi。

**Inbox 额外支持的个人助理**：Grok Bot、Muse、**Hermes**、OpenClaw。
（注：Hermes 即本站主人在用的 agent 框架。Claude Code / Pi / OpenCode 通过 Plannotator 插件接入，回复作为下一轮消息到达；其余智能体通过 `plannotator inbox mcp` 走 MCP 接入——与本机的 graphify-mcp 是同一类接入方式。）

**版本控制 / 代码托管**：Git、GitButler、Jujutsu、Perforce、GitHub、GitLab。

**编辑器 / 笔记**：VS Code、Obsidian、Bear、Notion。

## 安装与使用

一键安装（会装 `plannotator` 二进制并接好几乎所有智能体）：

```bash
curl -fsSL https://plannotator.ai/install.sh | bash

# 精简安装
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --minimal

# 锁版本
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --version vX.Y.Z

# 验证发布证明
curl -fsSL https://plannotator.ai/install.sh | bash -s -- --verify-attestation

# 卸载 / 含配置一并清除
plannotator uninstall
plannotator uninstall --purge
```

**最省事的试用方式**——不用装，直接在智能体里调：

```
/plannotator-last                   # 批注智能体的上一条回复
/plannotator-review                 # 按 PR 方式审阅当前 diff
/plannotator-annotate report.html   # 批注任意文件 / 文件夹 / URL
```

（多数智能体用斜杠命令；Codex 用 `$plannotator-*` 技能；Amp 用命令面板。）

**远程 / SSH / devcontainer**：自动检测 SSH 会话并切到固定端口 `19432`，也可显式接管：

```bash
export PLANNOTATOR_REMOTE=1
export PLANNOTATOR_PORT=9999  # 转发这个端口
```

SSH 直连时在 `~/.ssh/config` 加 `LocalForward 19432 localhost:19432`；VS Code devcontainer 会自动转发。

源码级开发需要 Bun：

```bash
bun install
bun run dev:hook       # 计划审阅服务器
bun run dev:review     # 代码审阅编辑器
bun run build          # 主目标（hook + opencode + dsh）
```

## 使用场景

- **把"计划批准"变成真审阅**：智能体提计划 → 浏览器里逐条批注 → 否决并给出结构化理由 → 看计划 diff 确认改对了。避免"闭眼点同意、后面返工"。
- **大 diff 的切片阅读**：引导式审阅让智能体自己把 2,000 行改动按重要性排好，最要紧的放最前。
- **多人评审同一计划**：分享链接 → 队友批注 → 导入反馈一并交给智能体，不用手工汇总意见。
- **多智能体并行时的收件箱模式**：同时跑几个 agent，它们的提问堆在 Inbox 里，闲下来批量处理，不用守着每个会话。
- **非 Git 版本控制环境**：Perforce、Jujutsu 这类非常规 VCS 也有对应支持，这在同类工具里罕见。

## 优势与注意

**优势**

- **审阅这一步做得很实**：不是简单的评论框，而是有 plan diff（改了什么一目了然）、结构化反馈（智能体能直接执行而非猜）、历史留档三件套。
- **VCS 覆盖罕见地广**：GitButler、Jujutsu、Perforce 都在内，几乎只有它做到。
- **发布合规做得比多数同类项目认真**：每个二进制带 SHA256 校验文件，v0.17.2 起提供 SLSA 来源证明，发布流程附 CycloneDX SBOM、用 Grype 数据库扫描后才出证明，并产出 GitHub/Sigstore SBOM 证明。
- **无命令负担**：计划审阅靠 hook 自动开浏览器，不需要记命令。
- **本地优先**：审阅界面跑在本机浏览器，代码和计划不出本机。

**⚠️ 先说开源边界（open core 特征，但边界较清晰）**

- **本地审阅能力：完全开源**。仓库是完整 monorepo（`apps/` `packages/` `bin/` `build/` `docs/`），TypeScript 源码 94 MB 全在库内，Apache-2.0 或 MIT 双许可，36 个发布资产从源码构建，可自行编译。这一点与只开源前端的项目不同，**核心能力没有藏。**
- **分享功能依赖其服务**：小体积分享直接编进链接本身；**大体积分享会先加密再上传到其服务，7 天后过期**。可用 `PLANNOTATOR_SHARE=disabled` 彻底关闭。也就是说默认配置下，"分享给队友"这条链路会经过 plannotator.ai 的基础设施。
- **团队协作 Workspaces 尚未开源、也未开放**：README 里给的是「加入 Workspaces 候补名单」（`plannotator.ai/workspaces`），即多人实时协作（同一空间多光标）是**未来商业产品**，不是当前仓库能力。按团队协作需求评估时要按"还没有"算，不能按"开源版已有"算。

**⚠️ 远程模式的安全默认值是开放的**

SSH / `PLANNOTATOR_REMOTE=1` 时，本地服务器监听 `0.0.0.0` 且**无需登录**——任何能访问该端口的人都能用，即使套了 SSH 隧道也一样。README 明确要求自行阻断非可信网络。放到公司内网或公网 VPS 上时必须配防火墙，不能只依赖隧道。

**其他注意**

- 建仓 2025-12-28，至今不到一年，版本号已到 v0.29.x，**迭代极快**——接口与命令可能变动，别把当前 CLI 形态当长期契约。
- Inbox 目前只有 Claude Code、Pi、OpenCode 走原生插件；**其余智能体（含 Hermes）走 MCP**，接法多一层，能力一致但配置要自己搭。
- 二进制安装脚本来自其官网域名（`plannotator.ai/install.sh`）而非 GitHub Release，介意供应链的话请用 `--version` 锁版本并配合 `--verify-attestation` 校验。

## 与本站已收录项目的定位差异

| 已收录 | 定位 | 与 Plannotator 的关系 |
|---|---|---|
| [superpowers](https://github.com/obra/superpowers) | 15 个自动触发技能，把「澄清→方案→TDD→复审」七步**固化为强制规范** | 管**流程该怎么走**；Plannotator 管**人怎么在关键节点介入**。前者是规范，后者是界面 |
| [OpenCodeReview](https://github.com/alibaba/open-code-review) | 「确定性工程 × Agent 混合架构」的代码评审 CLI | 都做代码评审，但 OpenCodeReview 是**自动评审**（机器看），Plannotator 是**人评审的界面**（人看、机器收反馈） |
| [The AI-Native SDLC Playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) | 方法论框架 | 方法论层面；Plannotator 是其「审阅」环节的可落地工具 |

一句话：**superpowers 规定要复审，OpenCodeReview 让机器先审，Plannotator 让人审得动、且意见能回到智能体手里。**

## 标签

`#代码开发工具` `#AI工程实践` `#AI研发流程改造` `#人机协同审阅` `#智能体工作流` `#代码审阅` `#本地优先`
