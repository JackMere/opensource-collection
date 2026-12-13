# freebie-radar（资源雷达 · Resource Radar）

> 收录时间：2026-12-13 | 原始链接：https://github.com/ZiChuanLan/freebie-radar | ⭐ 5,535 | 🍴 672

## 基础信息

| 项 | 内容 |
|----|------|
| 作者 | ZiChuanLan |
| 开源协议 | MIT |
| 技术栈 | TypeScript 3.16 MB、Dart 407 KB（Flutter Android 客户端）、JavaScript 59 KB、Python 22 KB、CSS 21 KB、Kotlin 18 KB |
| 所属领域 | 信息聚合与监控 |
| 核心用途 | 福利好价与开源资讯聚合 |
| 最近更新 | 2026-12-12（创建仅一个月，已发到 v1.10.0） |
| 创建时间 | 2026-11-12 |
| 文档站点 | https://radar.zichuanlan.top（在线演示）；https://zichuanlan.github.io/freebie-radar/（文档站） |
| 最新版本 | v1.10.0（2026-12-12），含 Android APK（arm64 18.6 MB / universal 53 MB） |
| 仓库体积 | 约 17.3 MB |
| 未关闭 issue | 0 |

---

## 项目简介

一款**开箱即用的多兴趣信息聚合与精准推送工作台**。它从开发者社区、游戏平台、软件限免站、GitHub、Reddit、Bluesky、Telegram 与自定义 RSS 采集内容，按「规则初筛与统一屏蔽 → AI 语义定级 → 分频道目录 → 多路由精准推送」四段流程，把内容送到该去的位置。

设计上的核心取舍是**分流而非混流**：只蹲羊毛的用户首页只看「真福利精选」（严格锁定经 AI 验真的 `freebie`），不会被付费好价、拼车或新闻污染；想看黑五 VPS、合规拼车、开源项目或重大新闻就切对应兴趣频道。

## 核心能力

**一、正交分类**

6 大内容形态（`freebie` 免费 / `deal` 好价 / `opensource` 开源 / `news` 新闻 / `info` 资讯 / `noise` 噪音）× 28 个垂直领域 × 6 级获取方式（区分抽奖、试用、推广等），8 个兴趣频道各有独立下级分类。

**二、三层治理（省钱设计是重点）**

1. **统一屏蔽词**——命中即跳过，**连 AI 调用都不发**，直接省额度
2. **AI 语义定级 + 跨源去重**——输出 `keep / kind / category / obtain / quality`
3. **`enforceFreebieEvidence` 证据校验**——防止把普通推广当成免费福利，管理员可单条覆盖

**三、多路由推送**

每条路由独立设定形态、分类、价格区间、关键词、即时或攒批，支持推前过 AI、先推后审、夜间静默与命中诊断。

**四、116 个内置源**

LINUX DO、NodeSeek、V2EX、NGA、B 站、微博、Epic、Steam、GamerPower、Reddit、Bluesky、Telegram 频道等，**默认精选启用 67 个**，其余按需开。

**五、外部检索**

独立 `#search` 页面，内置 3 个第三方源（SearchGal / PanSou / SearXNG）+ 13 个可一键安装的商店条目，**结果只带去源头、永不入库**。

**六、零外部依赖**

`node:24-alpine` + Node 内置的 `node:sqlite`，自动迁移，**常驻内存 < 100 MB**。不需要 Redis、不需要 Postgres。

**七、两种部署形态**

一个 `SITE_MODE` 变量切换：单用户自建（`selfhost`）或公开多用户（`public`，带 OAuth、邀请码、个人 Bot 与 RSS）。

## 工作流架构

```mermaid
flowchart LR
  S["116 个内置源 + 自定义 RSS + 回环/油猴"] --> E["规则初筛与特征抽取（14 路封面图 / 兑换码 / 价格 / 双语去重指纹）"]
  E --> F{"统一屏蔽与噪音初筛（block_rules + NOISE_TITLE）"}
  F -->|命中屏蔽/硬噪音| D["跳过 AI 省额度并隔离"]
  F -->|通过| M{"AI 审核分流"}
  M -->|白嫖专源免审| A1["直标 freebie · 进精选"]
  M -->|AI 语义定级| Q["输出 keep · kind · category · obtain · quality"]
  Q -->|freebie / deal / opensource / info| P["Web 多频道工作台"]
  Q -->|命中多路由规则| R["Telegram 多专题路由"]
```

## 部署方式

**方式一：Docker 一条命令**（镜像已发布到 Docker Hub）

```bash
docker run -d --name radar --restart unless-stopped \
  -p 127.0.0.1:8788:8788 \
  -v "$PWD/data:/data" \
  -e TZ=Asia/Shanghai \
  -e ADMIN_TOKEN=换成你自己的24位随机串 \
  zichuanlan/freebie-radar:latest
```

**方式二：docker compose**（可固定版本、可带 FlareSolverr）

```bash
git clone https://github.com/ZiChuanLan/freebie-radar.git && cd freebie-radar
cp .env.example .env      # 填 ADMIN_TOKEN / 代理 / Telegram
docker compose pull && docker compose up -d
```

健康检查：`curl http://127.0.0.1:8788/health`

关键环境变量：

| 变量 | 作用 |
|---|---|
| `ADMIN_TOKEN` | 管理区密码，公网部署必须设强密码 |
| `DATABASE_PATH` | SQLite 路径，默认 `./data/radar.db` |
| `PUSH_CHANNEL` + `TELEGRAM_*` | 设 `telegram` 并填 Bot Token / Chat ID 才推送 |
| `AI_BASE_URL` / `AI_API_KEY` / `AI_MODEL` | 首次启动的 AI 默认值，之后在「AI 引擎」页热改 |
| `SITE_MODE` | `auto` / `selfhost` / `public` |
| `FLARESOLVERR_URL` | 采集 Cloudflare 站点（如 LINUX DO）时的过盾地址 |
| `ENABLE_SCHEDULER` | 关掉后只提供网页与 API，不跑采集/推送 |

AI 模型、提示词、推送路由、屏蔽词等策略都在网页管理区热改，重启不丢——这一点比很多同类工具（改配置要重启）体验好。

---

## ⚠️ 对我们环境的适用性判断

**能用的部分：**

- **省钱设计正好对上我们的关切**。屏蔽词命中直接跳过 AI 调用，是「先花小钱省大钱」的思路；AI 的 `AI_BASE_URL` 可以指向自建网关（我们已有 New API），用免费组模型做语义定级，边际成本可压到接近零
- **资源占用极小**。常驻内存 < 100 MB、无 Redis / Postgres 依赖，我们 8 GB 的 VPS 跑得动
- **自托管 + MIT**，源码完整可改，不受厂商约束
- 116 个源里 LINUX DO、NodeSeek、V2EX、GitHub 这些偏技术社区，和我们的关注面重合度高

**不能直接用、需要改的部分：**

1. **推送渠道只有 Telegram 和 RSS，没有飞书。** 这是我们最大的障碍——我们日常在飞书里，要落地必须自己加一层飞书 webhook 适配（RSS 中转也能凑合，但会丢掉路由级的精细控制）。这是选型时必须先算进去的改造工作量。
2. **抓 Cloudflare 站点需要额外的 FlareSolverr 容器。** LINUX DO 这类站默认过不去，多一个容器、多一份维护。
3. **登录态采集有账号风险。** 项目支持知乎 / 小红书 / 小黑盒的登录态采集（`docs/login-sites.md`），但把自己账号的 Cookie 交给采集器长期使用，一旦触发电商或平台风控，损失的是账号本身。**不建议在有价值的账号上开。**
4. **116 个源常驻采集会对外发出大量请求**，可能触发目标站限流甚至封 IP。默认只启用 67 个是对的，自己加源要控制频率。
5. **创建仅一个月，v1.10.0 迭代很快**，接口和配置项还可能变；0 未关闭 issue 看着漂亮，但样本量还小。

**完全不适用的场景：**

- 需要**严格合规的金融/企业内部信息采集**——它抓的是公开社区和电商站，没有面向内网的采集连接器，也缺少审计留痕
- 需要**精确到分钟的实时告警**——它是定时轮询模型，不是事件流

## 开源边界

**不属于 open core，核心未藏。** 源码完整在仓库内（TypeScript 主程序 + Flutter Android 客户端 + 文档站），Docker 镜像公开在 Docker Hub，可用 MIT 协议自行编译、修改、商用。homepage 指向作者自己运营的在线演示站，但该站跑的就是这份开源代码，不是另有一个付费旗舰版。

## 优势与特点

- **分流设计克制**：6 形态切得干净，不会让羊毛和新闻互相污染
- **三层治理有工程感**：屏蔽词省钱 → AI 定级 → 证据校验，逐层收窄，比「一股脑丢给 AI 分类」务实
- **零外部依赖**：node:24-alpine 内置 SQLite，没有 Redis / Postgres 编排负担
- **配置热生效**：策略在网页里改，不用重启
- **文档完整**：能力清单、部署运维、数据源清单、多路由、AI 审核、CLI、登录态采集、Android 资源、公网安全、账号隔离，共 10 篇文档
- **有移动端**：Android APK 直接装
- **中英日三语 README**

## 注意事项

- 定时采集依赖目标站的结构，站点改版会导致解析失败，需要跟维护
- `ADMIN_TOKEN` 务必设强密码；公网部署前先读 `docs/security.md`（反代、限流、管理域隔离）
- 项目默认关闭了大部分源，第一次跑起来要看采集日志，确认哪些源在本机网络下可达
- 与我们已有体系的关系：它是「发现和推送」层，不替代 New API 的模型管理，也不替代 WeKnora 的知识管理

## 标签

`#信息聚合与监控` `#福利好价与开源资讯聚合` `#TypeScript` `#Docker` `#自托管` `#AI语义过滤` `#Telegram推送` `#MIT`
