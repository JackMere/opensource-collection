# fast-anything

> 收录时间：2026-12-10 | 原始链接：https://github.com/EL4CTEO/fast-anything | ⭐ 7,176 | 🍴 564

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | EL4CTEO |
| 开源协议 | Apache-2.0 或 MIT 双协议（任选其一，`LICENSE-APACHE` + `LICENSE-MIT`） |
| 技术栈 | Rust 1.3 MB、Python 88 KB、C# 73 KB、JavaScript 73 KB、Java 39 KB、Ruby（PyO3 / napi-rs / FFI 绑定） |
| 所属领域 | 代码开发工具、AI工程实践 |
| 核心用途 | AI研发流程改造、性能剖析与热点加速 |
| 最近更新 | 2026-12-09 |
| 创建时间 | 2026-11-21（不到 3 周 7.1k 星） |
| 文档站点 | https://fastanything.com |
| 最新版本 | v1.8.2（2026-12-09），5 个预编译二进制 |

## 项目简介

一句话概括它的立场：**「别把整个应用重写成 Rust，只重写慢的那 5%。」**

多数应用的运行时间集中在少数几个函数里。fast-anything 做的是：剖析你的应用 → 找出这些热点函数 → 让编码 Agent 只把**这几个函数**移植成 Rust → **用真实录制的调用逐条回放，证明结果一致** → 换进去。整个过程可逆，一次只换一个函数。

它本身不是编译器也不是框架，而是一套**带验证闭环的 Agent 工作流工具**，同时以 CLI、Claude Code 插件、Codex 插件、MCP Server、Skill 五种形态提供。

## 工作流程

| 命令 | 作用 |
|---|---|
| `scan` | 剖析应用，按耗时和可移植性给函数排名 |
| `port [id]` | 录制真实调用，生成单函数 Rust crate + `TASK.md` |
| `verify` | 构建移植版，回放每一条录制调用做比对 |
| `enable` / `disable` | 把 Rust 实现切进去或切回来 |
| `check` | CI 用：重放所有已启用端口，校验整体正确性与性能 |
| `bench` | 整体计时，原实现 vs Rust，带 A/A 噪声对照 |
| `report` | 生成 markdown + SVG 卡片，可直接贴进 PR |
| `status` / `doctor` | 当前状态 / 环境检查 |
| `languages` | 支持哪些语言、本机装了什么、后续路线 |

典型用法：

```bash
npm i -g @el4cteo/fast-anything      # 或 cargo install fast-anything
fast-anything doctor                  # 检查运行时和 Rust 工具链
fast-anything go --agent claude -- python app.py
```

`--agent` 接受 `claude`、`codex`，或任何从 stdin 读提示词的命令。

## 核心机制：「证明，而不是感觉」

这是它区别于普通「AI 帮我优化代码」的关键设计：

1. **每个移植端口针对最多 500 条真实调用回放验证**
2. **并覆盖边界情况** — NaN、±infinity、-0.0、空值、非 ASCII、超长输入，全部由原实现给出标准答案
3. **每第 5 条调用对 Agent 保密** — 防止它针对见过的样本做特判
4. **全部用例比对通过才允许启用**，且**单次调用更慢的端口保持关闭**
5. **`FAST_ANYTHING_DISABLE=1` 可随时全局切回原实现**
6. **`scan` 会主动排除不可加速的部分** — 若函数自身代码（含一次移植能覆盖的辅助函数）占整轮耗时不到 2%，会标注「time is in callees/I/O」，因为移植解决不了数据库、网络或库调用

它还**会移植它能覆盖的最外层循环**，让应用只跨越 Rust 边界一次，而不是几百万次。

## 官方实测效果

i5-10500（12 线程）/ Windows 11，全部可用 `examples/` 复现：

| 应用 | 优化前 | 优化后 |
|---|---|---|
| Python 模糊去重 | 4.91 s | **42 ms（116×）** |
| PHP 模糊去重 | 2.94 s | **53 ms（55×）** |
| Go 模糊去重 | 3.02 s | **144 ms（21×）** |
| TypeScript 模糊去重 | 3.11 s | **155 ms（20×）** |
| Ruby 模糊去重 | 3.13 s | **228 ms（14×）** |
| PowerShell 模糊去重 | 6.85 s | **493 ms（14×）** |
| C# 模糊去重 | 4.03 s | **312 ms（13×）** |
| C mandelbrot | 431 ms | **127 ms（3.4×）** |
| Java 模糊去重 | 3.50 s | **1.18 s（3×）**（函数级 11×，其余是 JVM 启动） |
| C++ 模糊去重 | 3.02 s | **1.09 s（2.7×）** |

## ⚠️ 读这些数字前必须知道的限制

**一、加速比随线程数缩放，不是固定倍数**

官方明确提示：生成的端口是多线程的（用 `available_parallelism`），所以整机加速比取决于机器线程数。上表是 12 线程 i5-10500 的结果。官方还引用了一次独立复现：同样 Python 样例在 16 线程 i7-11700 上跑出 5.23 s → 16 ms（337×）。**换句话说，4 核机器上拿不到这些倍数。**

**二、能移植的函数范围很窄**

只支持**顶层、确定性、接收普通数据（数字、字符串、列表、map、数组）的函数**。带副作用、依赖全局状态、传对象/闭包的函数会被 `scan` 标记为「暂不可移动」。这是它最实际的天花板。

**三、Android 只排名不移植**

通过 simpleperf over adb 对设备上的 app 方法排名，但 ART 上的代码**不移植**，也禁止把 ART 耗时和主机耗时对比。

**四、CUDA 只覆盖 host 侧**

用原 nvcc 构建 + GPU kernel，只剖析并移植确定性 host 函数；`cuda-device` 仍是实验性命令。

**五、仿冒站警告**

README 顶部 IMPORTANT 明确：`fastanything.com`（无连字符）是官方站，**`fast-anything[.]com`（带连字符）与该项目的团队无关，不要从该站下载或运行任何文件**。

## 支持的语言（14 种）

| 语言 | 接入方式 |
|---|---|
| Python 3.10+ | PyO3 |
| JavaScript / TypeScript | napi-rs（node 22+ / bun / deno） |
| Ruby 3.3+ | C 入口 |
| Java 22+ | Maven / Gradle |
| Kotlin/JVM | Gradle，JDK 22+ |
| Go 1.22+ | `go run .` |
| PHP 8.1+ | FFI 扩展 |
| C / C++ | gcc / clang / icx |
| CUDA host code | nvcc |
| Swift 6+ | SwiftPM 或 xcodebuild |
| C# / .NET 8+ | `dotnet run -c Release` |
| R 4.0+ | Rscript |
| PowerShell 7+ / 5.1 | `pwsh` |
| Android (ART) | simpleperf 排名，不移植 |

Python 和 JS/TS 走原生绑定，其余语言通过单一 C 入口调用移植版，无需头文件或额外工具链。

## 四种接入形态（对 Claude Code / Codex 用户友好）

```bash
# Claude Code 插件
/plugin marketplace add EL4CTEO/fast-anything
/plugin install fast-anything@fast-anything

# Codex 插件
codex plugin marketplace add EL4CTEO/fast-anything

# 任意 MCP 客户端
claude mcp add fast-anything -- fast-anything mcp

# Skill（教任意 Agent 走这套流程）
skills/fast-anything/SKILL.md
```

## CI 集成

```bash
fast-anything check --runs 5 --max-slowdown 3
```

在基准测试前重建并回放每个已启用端口。以下情况判失败：录制源过期、回放失败、稳定输出不匹配、性能下滑同时超过 A/A 噪声带和百分比预算。**回放失败的端口自动切回原实现**。噪声带内的耗时或本来就不稳定的原始输出会判「不确定」，不确定不算失败。

`--json` 可拿到判定结果、回放详情和墙钟采样（original / original control / enabled 三组）。

## 优势与特点

- **有验证闭环** — 不是「AI 改完你看着办」，而是 500 条真实调用 + 留出样本 + 全绿才启用
- **可逆性做到极致** — 一个环境变量切回原实现，单个函数粒度
- **主动承认边界** — 2% 阈值、线程数依赖、不可移植函数类型，都写在 README 里
- **工程配套完整** — CI 检查、PR 用报告卡、噪声对照、14 种语言绑定
- **五形态提供** — CLI / 两种 Agent 插件 / MCP / Skill，接入成本低

## 注意事项

- **星数不低但项目仅 3 周大**，v1.8.x 迭代很快，接口可能变
- 加速比高度依赖机器线程数，**别把官方倍数当承诺**
- 只适合「热点明确、函数纯、数据普通」的场景；对状态重、IO 密集的应用收益有限
- 官方未公布商业托管版，homepage 是项目站而非付费入口，**不属于 open core**

## 标签

`#代码开发工具` `#AI工程实践` `#性能剖析与热点加速` `#AI研发流程改造` `#Rust` `#Agent插件` `#MCP`
