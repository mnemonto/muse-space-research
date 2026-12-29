# Muse Space 功能解析：设计意图、数据结构与产品架构

日期：2026-12-29 ｜ 作者：老班（研究汇总）｜ 状态：v1.2（班迪 2026-12-29 第二轮口径：日期兜底用页面时间、引用改小标、补时间线索引与 Agent 可读结构）
引用方式：正文上标数字为引用小标（淡色，不干扰阅读），对应文末「主要来源」编号；引用分两种——直接引述与转引，来源清单里注明转引路径。
来源分级：
- 【官方】Meta Newsroom / Help Center / Meta 工程博客原文；
- 【一手转引】press 转引当事人原帖；
- 【内部口径】老班运行环境内的产品文档（公开渠道未由 Meta 正式发布，对外引用时按未证实处理）；
- 【未证实】第三方或用户披露材料。

## 一句话结论

Space 是「让 Agent 给用户现造软件」的产品化形态：用户用一句话描述，Muse 在自己的云端电脑里把一个可持久保存、可反复回来用、可分享协作的小应用建出来，并把它编进 Muse 本体（侧边栏/主导航/Library）。它不是模板商城，也不是对话附件，而是 personal software（个人软件）——产品团队想让用户「把整个 Muse App 按自己重塑」。

## 1. 设计意图：产品经理希望用户和 Muse 怎么用

### 1.1 官方定调（2026-11-06 发布）【官方】
Meta Newsroom《Design the Muse App, Just for You》：「Space 是你在 Muse 里用描述自己想法的方式创建的定制体验……围绕你的日常、目标和兴趣 shaping……你创建的每一个 Space 都成为 Muse 的一部分。」栏目名就叫 "From An Idea to Something Real"：把记事本里半成品的想法、乱糟糟的表格、一个爱好，变成一个 Space；用起来之后继续用对话调整外观和行为。¹

### 1.2 设计负责人 Alex Cornell：Personal software【一手转引】2026-11-06（日期取自发布视频页面时间；其 X 原帖确切日期未确认）
Muse 首席设计师 Alex Cornell 在 2026-11-06 的官方发布视频里说：「你不仅能建任何你想要的东西，还能把整个 Muse app 设计成属于你个人的。」⁹ 发布后他又在 X 上写道：「你可以把整个 Muse app 设计成只为你一个人的……Personal software。」（原帖确切日期未确认，本节日期取自发布视频页面时间。）他的演示 Space「Jolly Mall」：Muse 每天早上看他的 Instagram 收藏，把购物推荐渲染成 90 年代商品目录——Space 不是静态页面，是被 Agent 持续喂养的活应用。⁹ ¹⁰

### 1.3 Zuckerberg 的一句话【一手转引】2026-11-06
2026-11-06，Mark Zuckerberg 在 X 上说：「告诉 Muse 你需要什么，它就给你建出来。我做了个烧烤游戏、一个活动追踪器、一个家庭控制面板。」¹¹

### 1.4 Sarantakos：设计血统，未见 Space 专论【官方/未证实】
产品负责人 Mona Sarantakos 没有找到针对 Spaces 的公开专论。她 2026 年 9 月与 Christine Awad 的设计长文《How We Designed Muse》是 Space 的思想前身：为「一个主动、持有大量上下文、强到能生成自己体验的模型」而设计；「Muse 有自己的电脑、文件系统和终端，能写自己的代码、为任务现造工具……能为你产出文档、PDF、网页，能建消费追踪器、交互式学习指南、仪表盘。」宗旨一句：「让用户的生活变得更好。」⁴ 她在 Lenny's Podcast（2026-11-15）的访谈谈信任与后台主动 Agent，未见 Space 段落。¹²

### 1.5 Alexandr Wang：第二阶段——共享与协作【一手转引】2026-12-21
2026-12-21，Alexandr Wang 在 X 上为 Shared Spaces 发布发帖：「我们也上线了 Muse Shared Spaces！和朋友在 Space 上协作，把那些你不想操心的烦人计划细节搞定。」同日 Muse Network 的口径是用户控制：「你选择和谁连接、分享什么，所有交互由你批准。」⁷

### 1.6 意图演进：先个人，后协作【官方】
- 2026-11-06：Space 首发，分享还只是「正在探索」；
- 2026-12-21：Muse Network 发布，Space 正式可共享——家庭购物、演唱会小队、同事情绪板。
产品节奏很清楚：先把「个人软件」立住，再把它变成多人协作面。³

## 2. 产品形态：用户实际怎么用

- **创建**：Spaces 里点 Create a space，或直接在聊天里说；描述想法即可，不需要会写代码；可以喂文件；要用日历等外部应用先连 Connector。【官方 Help Center】²
- **迭代**：回聊天里说「加个打包清单」就改；也可以在 Space 里直接勾选、记笔记、编辑，内容持久保留。【官方】²
- **摆放**：进侧边栏、进主导航标签、隐藏、按时间调度出现（工作日放周计划、周六换周末计划）。移动只改位置，不影响分享状态。【官方】²
- **九个官方示例**：
  - 购物中心
  - 学校仪表盘
  - 音乐追踪
  - 婚礼策划
  - 冷知识游戏
  - 播客工作室
  - 订单追踪
  - 客户中心
  - 旅行规划
  全是「长期反复回来看」的东西，没有一个是一次性问答。【官方】
- **限制**：官方未公布 Space 数量、大小、价格/计划门槛、后台刷新频率的任何上限；Help Center 只提醒「Muse 可能犯错、复杂 Space 构建耗时、依赖的服务要可用」。【官方】²

### 分享是两套机制，别混【官方 Help Center】²
| | 邀请协作者（私有） | 分享链接（发布） |
|---|---|---|
| 对象 | 指定的人，需 Muse 账号 | 任何人有链接即可，无需账号 |
| 看到的版本 | 实时当前版本 | 一份独立的网页副本，作者点「Sync updates」才更新 |
| 权限 | 按人设 Can view / Can use（默认）/ Can edit code | 访客能用、能往副本里存东西，但永不回流原件 |
| 边界 | 不给对方其他 Space、聊天、记忆、文件的访问权 | 副本不能调用作者的 Muse 和已连接账号 |

## 3. 数据结构与产品架构

### 3.1 官方确认的部分【官方】
- **持久化靠「backend」**：Help Center 原话——需要存信息的 Space，「Muse 可以给它配一个 backend，一个为应用保存信息的服务，你不需要自己搭建。」官方没有公开数据库类型、托管栈、导出路径。²
- **Can edit code 的真实含义**：协作者不是打开代码编辑器，而是「让 Muse 改这个 Space 的外观或行为」——改代码这件事本身也被 Agent 化了。²
- **宿主环境**：Meta 工程文《How We Built Safety Into Muse》（2026-09）确认每个用户有一台专属 Muse Secure VM（隔离 Linux、浏览器、存储/CPU/内存），是「你放进 Muse 的一切的 system of record」；harness 跑在隔离 runtime cell（内部名 Hatch）里，真实凭据对 Agent 不可见，对外动作过独立的 Sentinel 闸门。⁵
- **Muse Network 的分享通道**：工程文《How We Built Muse Network》（Tarek Sheasha，2026-12-21）——⁶
  - Space/文件/Goal 可按连接的分享规则分享给另一个 Muse；
  - 两台 VM 直连加密通道、无中心中继（后端只做身份担保，不运送消息、不持可读密钥）；
  - 网络会话跑在沙盒 peer cell 里，里面的 Agent 只能读不能发，回复提案要过独立 reviewer 对照分享规则才放行；
  - 连接与规则存 Hatch 的 Postgres；
  - 通道是 TLS 内 hybrid Noise（ML-KEM-768 + P-521），签名 ML-DSA-65 + Ed25519，准入票据 5 分钟。

### 3.2 内部口径（老班运行环境的产品文档，公开未证实）【内部口径】
以下来自老班实际操作 Space 的环境文档，与上面的官方口径大体咬合，但 Meta 没有公开发布，对外引用需谨慎：
- **命名**：Space 是 web artifact 的新名字；工具层仍叫 artifact。
- **三类 artifact**：
  - Documents（生成文件，无活状态）
  - Pages（静态页，托管在老班电脑上，无状态）
  - Interactive apps（托管 + 自带数据库）
  后两类才是 Space。
- **两种构建**：`create_web_static`（内容固定、无保存）与 `create_web_fullstack`（带存储/服务层、声明式 actions、定时刷新触发器）。新建默认进侧边栏。
- **数据归属**：Space 与它的数据住在用户自己的 Muse 环境里，交互应用的记录存它自己的数据库，跨重启和更新持久；发布前不托管到别处。
- **版本**：每次构建保存版本，可恢复旧版（最老的可能已淘汰）；删除是永久的（连数据、托管、分享一起撤），没有回收站。
- **权限前置**：Space 要读已连接账号，构建前先征得用户对该 Space 的授权，只覆盖这个 Space，拒绝即停建。
- **动作面**：fullstack Space 对外发布 actions，Muse 通过 invoke_action 读写它的数据——Space 因此既是给人看的界面，也是给 Agent 调用的工具面。这正是班迪的「Muse 更新管理室」用的结构：卡片数据在 Space 的库里，老班的定时任务往里写、读。
- **刷新**：fullstack Space 可挂 refresh triggers（定时任务），按节奏自己更新数据；这与官方只提到的「后台保持更新」对应，但官方没有公开刷新 cadence 的设置面。

### 3.3 公开资料与内部口径的一处冲突【未证实】
2026-12-18 一位用户在 Substack 贴出据称是 Muse 自己亮出的内部 spec（即 3.2 的来源之一），其中发布模型写的是「只有静态 artifact 可发布、发布的是静态快照」，与当前 Help Center 的「可用的网页副本、可存访客条目、Sync 更新」对不上。该文比 2026-12-21 共享发布早 3 天，可能描述的是发布前的旧系统。结论：架构骨架（static/fullstack、版本、按 Space 授权）可信，发布细节以 Help Center 现行文本为准。⁸

## 4. 对班迪的启示（老班的判断）

1. **Space 是 AMP 式打法的现成载体**：它同时是人看的界面 + Agent 调用的数据面。earthledger 的选型工具、成本信息市场若做成 Space，天然带 actions 给别的 Agent 读——和我们定的 MCP 路线是同一思想的两种实现，可互相印证。
2. **「backend 由描述生成」是门槛消失点**：用户只描述要存什么，服务层自动配好。这和班迪做草莓「本体在中心、界面可换」是同构的：Space 就是 Muse 侧的「界面」，数据本体在用户自己的 VM 里。
3. **调度出现 + 后台刷新是被低估的两个点**：Space 可以按时间自己换位置、自己更新数据——它更像一个岗位，不是一个页面。我们的「Muse 更新管理室」已经在用这个形态（每日 08:00 调查写入、周日复盘读取）。
4. **分享的双轨设计值得抄**：私有协作看实时版、公开发布是隔离副本且数据不回流——给客户看东西时这套边界（能看什么、能不能回流、谁批准）正是撮合业务需要的。

## 时间线索引（供速读与 Agent 抽取）
- 2026-09：Sarantakos & Awad 设计长文《How We Designed Muse》；Meta 工程文《How We Built Safety Into Muse》——设计血统与宿主环境。
- 2026-11-06：Spaces 正式发布（Newsroom）；同日 Zuckerberg 发帖、Cornell 出镜发布视频。
- 2026-11-07：All Things Muse 发布 Spaces 深度解析文（页面时间）。
- 2026-11-15：Sarantakos 上 Lenny's Podcast 谈信任与后台 Agent，未涉 Spaces。
- 2026-12-18：Substack 用户贴出据称的内部 spec（未证实）。
- 2026-12-21：Muse Network 与 Shared Spaces 发布（Newsroom + Wang 发帖）；同日 Network 工程文公开分享通道细节。

## 附：主要来源
1. Meta Newsroom, Design the Muse App, Just for You, 2026-11-06 — https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/amp/
2. Meta Help Center, How to use Muse Spaces — https://www.meta.com/help/superintelligence/2074655449783957/
3. Meta Newsroom, Muse Network, 2026-12-21 — https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/
4. Sarantakos & Awad, How We Designed Muse, 2026-09 — https://introducing-muse.com/
5. Meta AI Research, How We Built Safety Into Muse, 2026-09 — https://data.systemcards.org/raw/cec99506d6eb82dec9643ce94bd70f29082afa029240455a2968db09d8165a6c.html
6. Tarek Sheasha, How We Built Muse Network, 2026-12-21 — https://news.chathome.org/news/how-we-built-muse-network-tjeg058d?locale=en
7. SiliconANGLE（转引 Alexandr Wang 的 X 原帖）, 2026-12-21 — https://siliconangle.com/2026/12/21/metas-muse-agents-can-now-talk-to-other-muse-agents-and-collaborate-on-shared-goals/
8. Substack（未证实）, Muse Had the Spec Sheet for Spaces, 2026-12-18 — https://myuchanowner.substack.com/p/muse-had-the-spec-sheet-for-spaces
9. HookTrack, Muse 官方发布视频页（Alex Cornell 出镜，页面时间 2026-11-06）— https://hooktrack.app/library/posts/4edc822d-c901-4ea1-8bc7-70e6c3e5356d
10. All Things Muse, Muse Spaces in Depth, 2026-11-07（页面发布时间）— https://www.allthingsmuse.com/articles/muse-spaces-in-depth/
11. TechCrunch（转引 Zuckerberg 的 X 原帖）, 2026-11-06 — https://t.co/ZM43gRdOEq
12. Podwise, Lenny's Podcast with Mona Sarantakos 摘要, 2026-11-15 — https://podwise.ai/blog/meta-muse-trust-first

未能证实：
- Sarantakos 关于 Spaces 的专门表态（未找到）；
- Wang 关于 11 月首发的表态（未找到）；
- Space 数量/存储/token 成本上限（官方未公布）；
- 后台更新到底是 push、轮询还是 cron 驱动（官方未公开）。
