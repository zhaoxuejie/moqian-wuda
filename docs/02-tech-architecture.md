# 舞搭 MVP 技术实现方案

> **文档版本：v1.0（自测版方案）** ｜ 对应产品版本：v1.0（自测版） ｜ 作者：架构师 ｜ 日期：2026-12-21
> 适用产品：选择式 AI 跳舞短视频工具（**PC 优先的响应式 Web 应用**，同一套代码兼容手机）｜首版范围：1 模特 × 6 个 look（原装 + 5 套试穿）× 3 舞蹈 = 18 条视频
> 阅读对象：产品原型师（确认业务字段）、全栈工程师（按此实现）、业务负责人（确认边界与节奏）
> 状态：待评审。本文只给方案，不含代码与界面原型。

---

## 版本说明

**当前版本：v1.0（自测版）** —— 本文所有"首版""MVP"字样均指 v1.0。

| 版本 | 定位 | 生成方式 | 范围 | 准入 | 切换条件 |
|---|---|---|---|---|---|
| **v1.0 自测版**（本文） | 团队内部自测，验证"三步选择 + 试穿确认 → 直接出片"这一核心体验 | **全量预生成 + 查表**（5 个 look + 18 条视频都提前跑好）；异步契约，但任务"命中即完成" | 1 模特 ×（原装 + 5 套服装）= **6 个 look** × 3 舞蹈 = **18 条**；邀请码进入；**送次数、无支付**；无后台界面；无上传/换脸/背景/字幕/配乐 | 人工发邀请码 | — |
| **v1.1 内测版** | 小范围内测（50～200 人），验证留存与素材吸引力 | 同为预生成（素材可小幅追加） | 在 v1.0 上增加：素材扩充、埋点看板、额度发放脚本化、SSE 进度优化；仍无支付 | 邀请码 +（可选）手机号 | v1.0 稳定运行 2 周、无 P0；且需要更多素材 |
| **v2.0 实时生成版** | 规模化与个性化 | **异步任务 + worker 实时调上游**；预生成降级为"热点缓存池" | 用户上传照片/服装、可选背景等（按需扩展） | 待定（大概率仍邀请制） | 满足 §5.6 任一触发条件：组合数 >40、每周上新、或出现"上传换脸"类需求 |

**三个版本的关系（这是本文最重要的结构性承诺）**

1. **v1.0 与 v2.0 共用同一套接口契约、同一张任务表、同一套状态枚举**（见 §6.7、§6.8）。v2.0 只替换"执行器"（`catalog_hit` → `upstream`），**前端代码不改**。
2. v1.1 是 v1.0 的**运维与素材增强**，不改架构、不改契约。
3. 版本切换由配置开关（`GENERATION_MODE`）控制，不靠散落各处的 `if (version)` 分支。
4. v1.0 的价值不是"临时凑合的同步版"，而是"**异步架构在零上游依赖下的一个特例**"——这样从自测到实时生成是一条连续的路，而不是一次推倒重来。

---

## 0. 结论先行（TL;DR）

| # | 结论 | 一句话依据 |
|---|---|---|
| 1 | **"点完直接出片"成立，同步返回现实** | 首版 5 个 look + 18 条视频全部离线预生成好，运行时只做「查表 + 签一个 CDN 地址」，服务端耗时 5～20ms，不是"边生成边等" |
| 2 | 用户感知的等待不在服务端，在网络和首帧 | 点击→接口返回 <150ms；点击→画面出现 0.5～1.5s，其中服务端占比 <5%，所以"慢"的锅不在架构，在 CDN 边缘命中与播放器起播 |
| 3 | 必须写死一条铁律：**运行时绝不调用上游模型** | 预生成的全部价值就在于把不可控的上游（排队、失败、耗时几十秒到几分钟）关在离线侧；一旦运行时"缺组合就现生成"，同步承诺立刻破产 |
| 4 | 单人维护的最优解是「一个单体 + 一套脚本」，不是微服务 | 1 个 API 容器 + 1 个 Postgres + 1 个 OSS/CDN + 1 个 CLI 脚本目录；6 张试穿图 + 18 个视频、内测量级，任何中间件都是负债 |
| 5 | 真正的时间风险是**备案**和**上游出片质量**，不是研发 | 备案 7～20 个工作日、上游挑片返工不可控；这两件事必须在第 1 天并行启动，研发 20 人日可以压缩，这两件不行 |
| 6 | 素材扩张的成本是**乘法**，不是加法 | 加 1 套服装 = +1 个 look + 3 条视频；加 1 个模特 = +5 个 look + 18 条视频；首版应锁死素材，扩张前先算钱（见 §5.4、§9） |
| 7 | 接口**按异步任务契约定义**，v1.0 只是"命中即完成" | 提交返回 `task_id`，前端按任务状态渲染；v1.0 首次响应里状态已是 `succeeded`，v2.0 换执行器即可，前端不改（见 §6.7、§6.8） |

**给业务的一句话**：这个 MVP 的技术风险很低，产品风险全在"6 个 look 和 18 条片子够不够好看"。技术上唯一的硬约束是——**上线前 5 个 look 必须人工确认、18 条视频必须全部 ready 且验收通过**，否则前台会出现"这个服装/这支舞蹈暂时不能选"的尴尬。

---

## 1. 可行性结论与成立条件

### 1.1 结论

**能做到，而且是毫秒级的同步。** 但要把"出片"定义清楚：

- 本文所说"同步返回"= **一次 HTTP 请求内（无轮询、无 WebSocket、无队列）返回一个可直接播放的签名地址 + 作品记录 ID**。
- 注意：接口**契约**按异步任务定义（提交 → `task_id` → 状态查询，见 §6.7）。v1.0 是这个契约的特例——任务在受理请求内即到达 `succeeded`，所以用户侧仍然是一次请求拿到成片；两者不矛盾。
- 不等于"用户 0ms 看到画面"。画面出现时间取决于 CDN 边缘缓存命中、手机网络、播放器起播策略，与我们的服务端无关。

因为 **5 张试穿图 + 18 条视频**都已经在对象存储里躺好了，运行时的两个"生成"动作都是查表：

1. 校验 token（本地验签，无 IO）
2. 按 `look_id`（试穿）或 `look_id + dance_id`（视频）查一条记录（唯一索引命中，<1ms）
3. 在同一个数据库事务里扣 1 次视频额度 + 写 1 条生成记录（<5ms）；试穿不扣额度
4. 用固定密钥对 CDN 路径做一次 URL 鉴权签名（纯 CPU，<1ms）
5. 返回 JSON（<2KB）

**没有任何一步需要等待外部模型。** 这就是"同步"能成立的物理原因——**口径是"成品已预生成"，不是"模型跑得快"。**

### 1.2 延迟预算（点击到看见画面）

| 环节 | 预估耗时 | 谁决定 | 优化手段 |
|---|---|---|---|
| 终端 → 接入网络 RTT（宽带/Wi-Fi/4G） | 10～80ms | 运营商 | 同城多线 BGP，内地节点 |
| Nginx + API 鉴权、查表、扣额度、签名 | **5～20ms** | 我们 | 索引、本地验签、单事务 |
| JSON 响应回传 | 10～50ms | 网络 | 响应体 <2KB，开 gzip |
| **接口总耗时（点击 → 拿到可播地址）** | **约 50～150ms** | — | 目标 P95 <200ms |
| 播放器发起视频请求 → CDN 边缘首字节 | 30～150ms（边缘已缓存） | CDN | 提前预热 18 个文件 |
| 首帧解码 + 渲染 | 80～400ms | 终端性能/播放器 | H.264 + faststart + 首帧非黑场封面兜底 |
| **点击 → 画面出现（用户感知）** | **约 0.5～1.5s** | CDN + 手机 | 生成成功先展示封面，避免白屏 |

> 结论：服务端只占 5% 以内。要给业务一个可承诺的 SLO：**接口 P95 < 300ms，点击到起播 P95 < 2s（4G 环境）**。不要承诺"秒开无感"，那是播放器的活。
>
> 按 **PC 优先**后，上表有两项会明显变好：桌面多为宽带/Wi-Fi（RTT 更低）、桌面 CPU 解码更快；但**不要因此把 SLO 收紧**——手机端仍在支持范围内，按手机的最差情况承诺才安全。

### 1.3 成立必须同时满足的 8 个条件

| # | 条件 | 不满足的后果 | 保障手段 |
|---|---|---|---|
| C1 | **5 个 look + 18 条视频（含未来全部在售组合）100% 预生成并人工验收** | 用户选到空组合，信任崩塌 | 覆盖率闸门（look 与视频两级），见 §4.3 |
| C2 | 运行时链路**不存在**任何上游模型调用 | 同步承诺破产 | 架构上不给运行时上游凭证，代码评审卡死 |
| C3 | 组合查询走唯一索引，**不做全表扫描/JOIN 聚合** | 延迟抖动 | `combo.combo_key` 唯一索引（`look_key + dance_code`） |
| C4 | 视频存私有 Bucket，**CDN 按路径缓存、鉴权在边缘校验** | 每次播放都回源，成本与延迟双升 | CDN URL 鉴权 + 开启"忽略鉴权参数"缓存策略（见 §7.5），TTL 2h |
| C5 | 必须支持 **HTTP Range 与 Accept-Ranges** | iOS Safari 无法播放/无法拖动 | 转码加 `-movflags +faststart`，CDN 开 Range |
| C6 | 额度扣减**单事务原子**，且幂等 | 重复点击扣两次、并发超扣 | 唯一约束 + 条件更新，见 §6.6 |
| C7 | 桌面与移动端都**不依赖自动播放带声音视频** | 视频黑屏不播，被当成"生成失败" | 先出封面 + 播放按钮，用户手势内起播 |
| C8 | 前端选项由**可用集合**驱动（可用 look × 可用舞蹈） | 缺组合仍可点，必然报错 | `/catalog` 返回可用 look 与可用组合，见 §4.3 |

### 1.4 什么情况下这个方案不成立（提前说清）

- 产品要"用户上传自己的照片换脸"→ 必须实时生成，"查表即完成"失效，需切到异步任务模式（架构已就绪，见 §6.7/§6.8；业务触发条件见 §5.6）。
- 素材要"每周上新 20 套"→ 预生成组合数爆炸（20 套 × 3 舞 = 60 条/周），成本与人工挑片不可持续，应转实时生成 + 缓存池。
- 舞蹈时长要"15 秒以上/可换 BGM"→ 单文件体积、版权、转码成本都上一个量级，需重新评估。

---

## 2. 系统架构

### 2.1 设计原则（按优先级）

1. **离线做重活，在线做轻活。** 在线只允许"读 + 签名 + 记一笔"。
2. **一套语言、一个进程、一个库。** 单人维护，减少上下文切换比"技术先进性"值钱 10 倍。
3. **一切素材与组合由配置/脚本驱动，不做后台。** 管理动作 = 改 YAML + 跑脚本 + 写审计日志。
4. **能买的不自建。** 存储、CDN、数据库、短信全用云托管；自建的只有业务 API 和生产脚本。
5. **为将来留接口，不为将来留实现。** 表结构留 `status`/`version` 字段，但代码里不写分支。

### 2.2 分层

| 层 | 组成 | 职责 | 明确不做 |
|---|---|---|---|
| 客户端层 | Web 应用（Vue3 + Element Plus），**桌面优先 + 响应式**，同一套代码覆盖 ≥1024 桌面与 <768 手机 | 三步选择（桌面多栏/手机堆叠）、预览、下载、"我的" | 不做 App、不做小程序（首版）、不做 PWA 离线、不做桌面客户端 |
| 接入层 | 云 CDN（静态页 + 视频）+ Nginx（反代/TLS/限流/安全头） | HTTPS 终止、静态托管、视频分发、URL 鉴权、限流 | 不做 WAF 高级版、不做 API 网关 |
| 应用层 | 单体 API 服务（Node/TypeScript + Fastify） | 鉴权、额度、目录查询、**试穿（look）受理与确认**、**视频任务受理与状态机**（v1.0 均命中即完成）、签名 URL、作品列表、审计 | 不做支付；v1.0 不部署 worker、不接上游 |
| 任务执行层 | **逻辑上独立、v1.0 不部署**：worker（同代码库，独立进程/容器） | 消费任务、调上游、合音轨、转存、落库、推进状态机（v2.0 启用，见 §6.7） | v1.0 不引入队列中间件、不做分布式调度 |
| 数据层 | PostgreSQL（云 RDS）+ 每日逻辑备份 | 素材元数据、组合、成品资产、用户、额度、生成任务、生成记录、审计 | 不做分库分表；Redis 非必需（见 §7.4） |
| 存储层 | 对象存储 OSS（私有）+ CDN | 成品 mp4、封面图、原始素材归档 | 不做自建存储、不做 DRM |
| 离线生产层 | 生产机上的 CLI 脚本（Node）+ ffmpeg/ffprobe + 人工挑片表格 | 组合枚举、批量调上游、挑片、合音轨、转码、上传、入库、校验、覆盖率报告 | 不做可视化后台、不做调度平台 |
| 运维层 | 云监控 + 应用 JSON 日志（SLS）+ 拨测告警 + 每日巡检脚本 | 存活、5xx、生成成功率、覆盖率、备份成功 | 首版不上 APM/链路追踪 |

### 2.3 架构图

```mermaid
flowchart TB
  subgraph CLIENT["客户端层"]
    U["用户浏览器（桌面优先）<br/>Chrome / Edge / Safari；响应式兼容手机<br/>三步选择 · 预览 · 下载 · 我的"]
  end

  subgraph EDGE["接入层（云 CDN + Nginx）"]
    CDN_S["CDN：静态页<br/>（HTML/JS/CSS）"]
    CDN_V["CDN：视频分发<br/>URL 鉴权 · Range · 边缘缓存"]
    NGX["Nginx<br/>TLS 终止 · 反向代理 · 限流 · 安全头"]
  end

  subgraph APP["应用层（单体服务，Docker）"]
    API["API 服务（Node + Fastify）<br/>鉴权 / 额度 / 目录 / 生成（任务受理）/ 签名 / 作品 / 审计"]
    CAT["目录缓存（进程内，60s TTL）"]
  end

  subgraph DATA["数据层"]
    PG[("PostgreSQL（云 RDS）<br/>model · outfit · dance · combo<br/>video_asset · app_user · quota<br/>generation · generation_task · audit_log")]
    BK["每日 pg_dump → OSS 备份桶"]
  end

  subgraph STORE["存储层"]
    OSS[("对象存储 OSS（私有）<br/>videos/ posters/ archive/")]
  end

  subgraph OFFLINE["离线生产层（生产机，不入公网服务）"]
    CFG["catalog.yaml<br/>素材与编码唯一事实源"]
    PIPE["生产 CLI<br/>枚举组合 → 批量调上游 → 挑片<br/>→ 合音轨 → 转码 → 上传 → 入库 → 校验"]
    HUMAN["人工挑片<br/>评分表 CSV · 返工"]
    UP["上游视频生成 API<br/>（第三方，按次/按秒计费）"]
  end

  subgraph OPS["运维层"]
    MON["云监控 · 拨测 · 日志 · 告警"]
  end

  U -->|HTTPS| CDN_S
  U -->|HTTPS| CDN_V
  U -->|HTTPS API| NGX
  CDN_S -.回源.-> NGX
  CDN_V -.回源鉴权.-> OSS
  NGX --> API
  API --> CAT
  API --> PG
  API -->|签发 URL| CDN_V
  PG --> BK
  BK --> OSS
  CFG --> PIPE
  PIPE -->|批量调用| UP
  PIPE --> HUMAN
  HUMAN --> PIPE
  PIPE -->|上传成品| OSS
  PIPE -->|写资产与组合状态| PG
  API --> MON
  PIPE -->|覆盖率报告/失败告警| MON
```

**一张图读懂的关键点：**
- 用户流量分三条腿：静态页走 CDN、视频走 CDN、API 走 Nginx→单体。
- **应用层与上游模型之间没有任何连线**——这是同步承诺的结构性保证。v2.0 引入 worker 后，也只新增"worker → 上游"这一条线，且 worker 与 API 分进程部署（见 §6.7）。
- 离线层是唯一接触上游的地方，产出直接落到 OSS + PG，运行时"只读"。

### 2.4 部署拓扑（首版）

```
阿里云（单地域，华东1）
├── ECS 2C4G（1 台）      Docker Compose: nginx + api
├── RDS PostgreSQL 2C4G（基础版，单可用区，够用）
├── OSS Bucket（私有）      videos/ posters/ archive/ backups/
├── CDN（2 个加速域名）     static.example.com（静态页）、media.example.com（视频/封面）
├── 短信服务               登录验证码
└── 日志服务 SLS           应用 JSON 日志（7 天）
```

- 单机足以支撑内测（API 为 IO 极轻的查表服务，单实例可撑数百 QPS；36 个对象＝18 视频 + 18 封面，CDN 命中率接近 100%）。
- 不做负载均衡、不做多可用区：单人维护，故障恢复靠"重启容器 + 快照回滚"，比双活便宜且可验证。

### 2.5 关键取舍（含替代方案）

| 决策 | 选择 | 理由 | 替代方案与代价 |
|---|---|---|---|
| 生成模式 | 全量预生成（查表） | 同步、零等待、成本可控、可人工挑片保质量 | 实时生成：延迟 30s～5min，必须异步 + 队列 + 轮询，首版复杂度翻倍 |
| 生成执行模型 | **异步任务契约 + v1.0 命中即完成** | 契约一次定对：前端按任务状态渲染，v1.0 首次响应就是完成态，v2.0 只换执行器，前端零改动（见 §6.7/§6.8） | 纯同步契约：v2.0 要重写接口、前端、判重规则各一遍，且历史作品语义不一致 |
| 服务形态 | 单体 | 1 个进程、1 套部署、1 份日志 | 前后端分离为两个服务：多一份部署与联调成本，无收益 |
| 视频分发 | 私有 OSS + CDN URL 鉴权 | 防盗链、可设 TTL、CDN 可缓存 | 公开可读：链接一泄到底，被白嫖流量钱；OSS 原生签名：查询参数随签名变化会击穿 CDN 缓存 |
| 视频协议 | 直接 mp4（H.264/AAC） | 3～5 秒短片无需切片，兼容性最好 | HLS：多一套切片与播放器，首版无必要 |
| 组合缺失处理 | 前台隐藏 + 接口 409 | 不给用户"点了报错"的体验 | 排队现生成：破坏同步承诺（明确禁止） |
| 额度实现 | PG 单表 + 条件更新 | 无需 Redis，事务内原子 | Redis 计数器：多一个组件，崩了要对账 |
| 管理侧 | YAML + CLI 脚本 | 首版素材 <30 条，后台开发 3～5 人日不值 | 简易管理页：等素材 >100 条再说 |

---

## 3. 数据模型

### 3.1 实体关系（文字版）

```
model 1 ──< model_asset      （全身 / 半身 / 头像三张参考图）
model 1 ──< look >── 1 outfit （试穿结果：这个模特穿这件衣服；默认原装不建 look）
outfit 1 ──< look             （一件衣服可被多个模特试穿；服装库全局共享）
model 1 ──< combo >── 1 dance （combo 的第二维是 look，不是 outfit）
           combo 1 ── 1 video_asset   （成品视频，版本化）
app_user 1 ── 1 quota_account
app_user 1 ──< generation >── 1 combo / 1 video_asset
app_user 1 ──< generation_task >── 1 combo   （生成任务，v1.0 命中即完成）
app_user 1 ──< quota_ledger
任意实体 ──< audit_log
production_batch 1 ──< production_item ── 1 combo
```

model / outfit / dance / model_asset 四张素材表均带 `source`（`official` / `user`）与 `owner_user_id` 两个预留字段，v1.0 恒为 `official` + `NULL`（见 §3.4）。

设计取舍说明：
- **服装库是全局的，服装图是"别人穿这件衣服"的实拍/参考图**，不是固定模特。服装与模特**解耦**，靠 `look` 建立"某模特穿某衣服"的绑定——固定模特是在生成试穿图时才"换上去"的。这样一件衣服换模特不需要重做素材，只新增一个 look。
- **look 是一等公民**：视频组合的第二维是 look（已确定的人+衣），不是服装库里的衣服。默认"原装"不建 look 行，直接用模特封面图（虚拟 look `O00`）。
- **combo 是一等公民**，不是运行时用 `look×dance` 临时拼出来的。所有"能不能出片"的判断都落在 combo 的 `status` 上。
- **成品视频独立成 `video_asset`**，combo 只引用当前生效版本。这样换片/重跑不会让已分享的旧链接 404，也让"追加素材"变成可回滚的操作。
- **任务（generation_task）与作品（generation）分表**：任务表示"一次生成请求的执行过程"（可排队、可失败、可重试），作品表示"用户资产"（成功后长期存在）。v1.0 两者在同一事务里一起落库，任务直接是终态；v2.0 任务会先于作品存在数分钟，表结构不用改。

### 3.2 表定义

#### model（模特）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| code | varchar(16) | UNIQUE, NOT NULL | 稳定短码，如 `M01`，参与组合 key，**上线后不可改** |
| name | varchar(32) | NOT NULL | 前台展示名 |
| source | varchar(16) | NOT NULL, DEFAULT 'official' | 素材来源：`official`（官方预制）/ `user`（用户上传，v2.0 才启用，v1.0 恒为 official） |
| owner_user_id | bigint | FK → app_user, NULL | 仅 `source='user'` 时有值，标记素材归属；v1.0 恒为 NULL |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | `draft` / `active` / `offline` |
| sort | int | NOT NULL, DEFAULT 0 | 展示顺序 |
| created_at / updated_at | timestamptz | NOT NULL | |

> **model 只保留"身份信息"（谁），不再存图片路径。** 封面统一从 `model_asset` 里取 `is_cover=true` 的那一张；同一 model **有且仅有一张** `is_cover`（部分唯一索引 `UNIQUE(model_id) WHERE is_cover` 保证）。接口返回的 `cover` 字段是**派生值**（查询时 JOIN 得到），不是 model 表字段。

#### model_asset（模特参考图：全身 / 半身 / 头像）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| model_id | bigint | FK → model, NOT NULL | 所属模特 |
| type | varchar(16) | NOT NULL | `full_body` / `half_body` / `headshot` |
| file_url | text | NOT NULL | 图片在 OSS 的路径（私有读，签发访问） |
| width / height | int | NOT NULL | 像素尺寸，用于校验与前端占位 |
| source | varchar(16) | NOT NULL, DEFAULT 'official' | 同 model：`official` / `user`（v1.0 恒为 official） |
| owner_user_id | bigint | FK → app_user, NULL | 仅 `source='user'` 时有值；v1.0 恒为 NULL |
| license_note | varchar(256) | NULL | **授权凭证说明**（授权方、范围、期限、凭证编号/存放位置）；official 素材必填 |
| is_cover | boolean | NOT NULL, DEFAULT false | 是否为该模特的封面；同一 model **只能有一张为 true** |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | `draft` / `active` / `offline` |
| created_at | timestamptz | NOT NULL | |
| **索引** | | `(model_id, type)` | 按模特取图的主查询路径 |
| **唯一** | | `(model_id, type) WHERE status='active'` | 同一模特同一类型只有一张在用（换图 = 旧图置 offline 再插新图） |

**三张图各自的用途（不是"同一张图三个尺寸"，而是三个不同职责）**

| 类型 | 管什么 | 生成时怎么用 |
|---|---|---|
| `full_body` | **身材比例、身高、姿态基准** | 作为主体参考，决定头身比与整体体态；决定 9:16 画幅里的人占多大 |
| `half_body` | **脸部 + 上半身一致性**（发型、肩颈、衣服领口） | 需要上半身细节或服装上身效果时优先用它 |
| `headshot` | **脸部身份锚点**（五官、脸型、肤色） | 换装/长时长生成时防止"中途换脸"的锚点；也是按需裁剪脸部参考的来源 |

- **前台模特卡只露封面**（`is_cover=true`，通常是 `full_body` 或 `half_body` 的构图更好的一张），**三张参考图都不直接展示**——它们是生成素材，不是展示物料。
- **生成链路按需取用**：由适配层根据 `capabilities` 与任务类型选一张或组合（见 §6.9.2 的 `subjectImage`），业务层只传 `model_id`/`combo_key`。
- **完整性要求**：一个模特要 `status='active'` 对外可选，三张图必须齐备且均 `active`，否则前台不可见（同 §5.2 素材校验）。

**来源与授权**

- `source` 预留给未来用户上传（v2.0）：用户上传的三张图走同一张表，`source='user'` + `owner_user_id`，**仅本人可见**；v1.0 用 CHECK 约束禁止写入 `user`（与 §3.4 一致）。
- `license_note` 存**授权凭证说明**（谁授权、授权范围、期限、凭证存放位置），不存图片、不存合同正文。官方素材必须有此说明，否则不得上线——模特肖像权是这类产品最容易被投诉的点。

#### outfit（服装库，全局共享）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| code | varchar(16) | UNIQUE, NOT NULL | 如 `O01`…`O05`；**`O00` 保留给"原装"但不建行**（虚拟项） |
| name | varchar(32) | NOT NULL | 如"粉色卫衣" |
| cover_url | text | NOT NULL | 前台服装卡展示图（通常取 `source_image_urls` 里构图最好的一张） |
| source_image_urls | jsonb | NOT NULL | **多张 source 图**（3～8 张），内容都是"**不同的人穿着这件衣服**"的实拍/参考图；喂给试穿模型做服装还原 |
| source_image_count | int | **生成列** `jsonb_array_length(source_image_urls)` | 便于校验与运营排查 |
| source / owner_user_id | varchar(16) / bigint | DEFAULT 'official' / NULL | 同 model：v1.0 恒为官方预制；v2.0 支持用户上传自己的衣服 |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | `draft` / `active` / `offline` |
| sort | int | NOT NULL, DEFAULT 0 | 展示顺序 |
| created_at / updated_at | timestamptz | NOT NULL | |

> **关键口径**：outfit **不绑定模特、不存"穿在模特身上的图"**（原 `on_model_url` 已废弃）。它只是"一件衣服 + 若干张别人穿它的图"。把衣服穿到固定模特身上，是 `look` 这一步做的事。
>
> **边界**：`O00`（原装）是**虚拟服装**，不建 outfit 行、不建 look，直接用模特的封面图；但它仍然是一个真实的组合维度，必须有对应的 3 条视频，不能靠"不选衣服就直接返回模特视频"糊过去——否则舞蹈动作和音轨就没有了。

#### look（试穿结果：某模特 × 某服装）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| model_id | bigint | FK → model, NOT NULL | 哪个模特 |
| outfit_id | bigint | FK → outfit, NOT NULL | 哪件衣服（**不含 `O00`**，原装不建 look） |
| image_url | text | NOT NULL | 试穿图（9:16 或 3:4 竖版），既是确认页展示图，也是视频生成的首帧/角色锚点 |
| status | varchar(16) | NOT NULL, DEFAULT 'generating' | `generating` / `ready` / `failed` / `approved` |
| version | int | NOT NULL, DEFAULT 1 | 重跑一次 +1（试穿图成本低，不保留历史版本，只留痕在 `audit_log`） |
| approved_at | timestamptz | NULL | 人工/用户确认时间；`approved` 时必非空 |
| created_at | timestamptz | NOT NULL | |
| **索引** | | `(model_id, outfit_id)` | 取"这个模特穿这件衣服的 look"的主查询路径 |
| **唯一** | | `(model_id, outfit_id)` | 同一对模特+服装只有一个当前 look（重跑改版本，不新增行） |

配套字段：`look_key` 为**派生值** = `{model.code}-{outfit.code}`（如 `M01-O03`），不落库也能算；默认原装 look 的 key 为 `{model.code}-O00`，无对应行。

> **状态与使用约束**：只有 `approved` 的 look 才能用于视频生成；`ready` 表示试穿图已出但未确认（v1.0 由运营离线确认，v2.0 由用户点确认）。`failed` 可重跑（`version+1`）。
>
> **为什么 look 不建 task 行**：试穿是秒级短任务（或离线预生成），状态直接挂在 `look.status` 上，不需要 `generation_task` 的排队/租约/退次机制；视频任务仍走任务表（见 §6.7）。

#### dance（舞蹈模板）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| code | varchar(16) | UNIQUE, NOT NULL | 如 `D01` |
| name | varchar(32) | NOT NULL | |
| cover_url | text | NOT NULL | 封面/动图（前端展示用） |
| duration_ms | int | NOT NULL | 成品时长，约束 3000～5000 |
| audio_key | text | NOT NULL | 音轨源文件在 OSS 的 key（离线合成用，不对外） |
| audio_rights | varchar(32) | NOT NULL | 授权依据标记：`self` / `licensed` / `royalty_free`（见 §10.2） |
| source / owner_user_id | varchar(16) / bigint | DEFAULT 'official' / NULL | 舞蹈模板首版只可能来自官方（用户上传不产生新舞蹈模板），保留字段统一结构 |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | |
| sort | int | NOT NULL, DEFAULT 0 | |

#### combo（组合：可生成的最小单位）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| model_id / dance_id | bigint | FK, NOT NULL | |
| look_id | bigint | FK → look, **NULL** | NULL = 默认原装 look（不建行，用模特封面） |
| outfit_id | bigint | FK → outfit, **NULL** | 冗余自 look，便于按服装统计；默认 look 为 NULL |
| look_version | int | NOT NULL, DEFAULT 0 | 快照：生成时 look 的版本；默认 look 为 0 |
| combo_key | varchar(48) | UNIQUE, NOT NULL | `M01-O00-D01`（第二段是 look，见 §4.1） |
| status | varchar(16) | NOT NULL, DEFAULT 'draft' | `draft` / `producing` / `ready` / `failed` / `offline` |
| current_asset_id | bigint | FK → video_asset, NULL | 当前对外生效的成品；`ready` 时必非空 |
| ready_at | timestamptz | NULL | 首次 ready 时间 |
| fail_reason | varchar(256) | NULL | 最近一次失败原因（脚本写入） |

约束（应用层 + 数据库 CHECK 双保险）：
- `status='ready'` ⇒ `current_asset_id IS NOT NULL AND ready_at IS NOT NULL`
- `look_id NULL` ⇔ `combo_key` 第二段为 `O00`（原装），二者必须一致
- 非空的 `look_id` 必须 `look.status='approved'` 且 `look.model_id = combo.model_id`
- combo 的唯一性由 `combo_key` 唯一索引保证（不要用 `(model_id, look_id, dance_id)`：默认 look 的 `look_id` 为 NULL，PG 的唯一索引对 NULL 不去重，会重复插入）

#### video_asset（成品视频资产）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| combo_id | bigint | FK → combo, NOT NULL | |
| version | int | NOT NULL, UNIQUE(combo_id, version) | 从 1 递增；换片时 +1，旧版保留 |
| object_key | text | UNIQUE, NOT NULL | `videos/M01-O00-D01/v2.mp4` |
| poster_key | text | NOT NULL | 首帧封面 `posters/M01-O00-D01/v2.jpg` |
| duration_ms | int | NOT NULL | ffprobe 实测，必须 3000～5000 |
| width / height | int | NOT NULL | 1080 / 1920（或 720/1280 降级档） |
| size_bytes | bigint | NOT NULL | |
| sha256 | char(64) | NOT NULL | 上传校验与去重用 |
| video_codec / audio_codec | varchar(16) | NOT NULL | `h264` / `aac` |
| has_audio | boolean | NOT NULL | **必须 true**，否则校验不通过 |
| status | varchar(16) | NOT NULL | `uploaded` / `verified` / `active` / `superseded` |
| upstream_ref | varchar(128) | NULL | 上游任务/素材标识，便于追溯与申诉 |
| created_at | timestamptz | NOT NULL | |

> 版本策略：`active` 同时只有 1 条（部分唯一索引 `UNIQUE(combo_id) WHERE status='active'`），旧版降为 `superseded`，**保留至少 2 个版本**再清理，避免已分享链接失效。

#### app_user（用户）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| phone | varchar(20) | UNIQUE, NULL | 手机号（若启用短信登录则必填；加密存储或至少脱敏展示） |
| invite_code | varchar(32) | NOT NULL | 注册时使用的邀请码（用于归因与封禁批次） |
| nickname | varchar(32) | NULL | 默认"舞搭用户xxxx" |
| status | varchar(16) | NOT NULL | `active` / `disabled` / `deleted` |
| created_at / last_login_at | timestamptz | | |

配套 `invite_code` 表：`code`（PK）、`max_uses`、`used_count`、`expires_at`、`status`、`note`。准入方式待定，但**邀请码是唯一入口**这一点先定死，将来换成微信授权也不改这张表。

#### quota_account（额度账户）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| user_id | bigint | PK, FK → app_user | 一人一账户 |
| total_granted | int | NOT NULL, DEFAULT 0 | 累计发放 |
| used | int | NOT NULL, DEFAULT 0 | 累计消耗 |
| remaining | int | **生成列** `total_granted - used` | 只读，避免三处不一致 |
| updated_at | timestamptz | NOT NULL | |

#### quota_ledger（额度流水，对账用）

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigserial PK | |
| user_id | bigint | |
| delta | int | 正=发放，负=消耗 |
| reason | varchar(32) | `signup_grant` / `admin_grant` / `generate` / `admin_refund` |
| ref_type / ref_id | varchar(16) / bigint | 关联 generation 或操作人 |
| balance_after | int | 当时的 remaining，便于排查 |
| created_at | timestamptz | |
| **UNIQUE** | `(user_id, reason, ref_type, ref_id)` | 保证同一笔消耗不会重复入账 |

#### generation（生成记录 = 用户看到的"作品"）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| public_id | char(22) | UNIQUE, NOT NULL | 对外暴露的 ID（防遍历），如 base62 随机串 |
| user_id | bigint | FK, NOT NULL | |
| combo_id | bigint | FK, NOT NULL | |
| task_id | bigint | FK → generation_task, NULL | 产出该作品的任务；v1.0 也写（同一事务），便于"任务→作品"追溯与 v2.0 兼容 |
| video_asset_id | bigint | FK, NOT NULL | 快照：记录当时生效的版本 |
| request_id | varchar(64) | NOT NULL | 生成该作品的任务幂等键（与 `generation_task.request_id` 同值），见 §6.7.5 |
| status | varchar(16) | NOT NULL, DEFAULT 'ready' | 首版只会是 `ready`；**预留** `failed` 供将来实时生成 |
| quota_cost | int | NOT NULL, DEFAULT 1 | 本次消耗 |
| play_count | int | NOT NULL, DEFAULT 0 | 可选，播放埋点累计 |
| download_count | int | NOT NULL, DEFAULT 0 | 可选 |
| client_ip / user_agent | inet / varchar(256) | NULL | 风控与排查 |
| created_at | timestamptz | NOT NULL | "我的"列表按此倒序 |
| **UNIQUE** | `(user_id, combo_id)` | 同一用户同一组合只有一条作品（见 §6.6 取舍） |
| **UNIQUE** | `(user_id, request_id)` | 网络重试去重（与任务表同键，v2.0 保留） |

索引：`(user_id, created_at DESC)` 支撑"我的"分页；`(combo_id)` 支撑单组合统计。

#### generation_task（生成任务：v1.0 与 v2.0 共用）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | 内部主键 |
| task_id | char(26) | UNIQUE, NOT NULL | 对外任务 ID（ULID：时间有序、不可枚举） |
| user_id / combo_id | bigint | FK, NOT NULL | 谁、要哪一套 |
| request_id | varchar(64) | NOT NULL | 幂等键。客户端每次"点击生成"生成一个 UUID；v1.0 未传时由 `(user_id, combo_id)` 派生 |
| status | varchar(16) | NOT NULL, DEFAULT 'queued' | `queued` / `generating` / `mixing` / `reviewing` / `succeeded` / `failed` / `canceled` / `expired` |
| progress | smallint | NOT NULL, DEFAULT 0 | 0～100，仅用于展示，不参与判定 |
| executor | varchar(16) | NOT NULL | `catalog_hit`（v1.0 恒为此值）/ `upstream`（v2.0） |
| attempt / max_attempts | int | NOT NULL, DEFAULT 0 / 3 | 已尝试次数 / 上限（含首次；见 §6.7.5） |
| upstream_provider / upstream_job_id | varchar(24) / varchar(128) | NULL | 上游定位；`upstream_job_id` 加部分唯一索引用于回调去重 |
| upstream_raw_key | text | NULL | 上游原始产物在 OSS 的暂存 key（v2.0 用，v1.0 恒为 NULL） |
| result_asset_id | bigint | FK → video_asset, NULL | 成功后的成品 |
| generation_id | bigint | FK → generation, NULL | 成功后关联的作品 |
| error_code / error_message | varchar(32) / varchar(256) | NULL | 内部错误码：`UPSTREAM_TIMEOUT` / `UPSTREAM_REJECTED` / `MIX_FAILED` / `TRANSCODE_FAILED` / `QUOTA_EXHAUSTED` |
| quota_state | varchar(16) | NOT NULL | `none` / `held`（冻结）/ `committed`（已扣）/ `refunded`（已退） |
| lease_owner / lease_expires_at | varchar(64) / timestamptz | NULL | worker 租约，防同一任务被两个进程消费 |
| queued_at / started_at / finished_at | timestamptz | | |
| expires_at | timestamptz | NULL | 排队过期时刻（`queued` 超过 10 分钟 → `expired` 并退款） |
| created_at / updated_at | timestamptz | NOT NULL | |
| **UNIQUE** | | `(user_id, request_id)` | **幂等主键**：重复提交返回同一任务 |
| **索引** | | `(status, queued_at)`、`(user_id, created_at DESC)` | worker 拉取 / 用户查最近任务 |

> 关键：**v1.0 只用到这张表的 3 个字段值**（`status='succeeded'`、`executor='catalog_hit'`、`quota_state='committed'`），但字段与枚举全部按 v2.0 定义好。这样 v2.0 不需要 migration 加列，也不需要改前端解析逻辑。

#### production_batch / production_item（离线生产台账，运维可见）

| 表 | 关键字段 | 用途 |
|---|---|---|
| production_batch | id, name, started_at, finished_at, total, succeeded, failed, upstream_cost_note | 一次全量或增量生产的批次台账 |
| production_item | id, batch_id, combo_id, attempt, upstream_ref, result(`ok`/`rejected`/`error`), review_score, reviewer_note, cost_note | 每次上游调用与挑片结果，构成成本与失败率的数据基础 |

> 这两张表是"失败处理"和"增量成本核算"的依据，不做就永远算不清一笔素材到底花了多少钱。

#### audit_log（操作日志）

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigserial PK | |
| actor_type | varchar(16) | `admin_script` / `system` / `user` |
| actor_id | varchar(64) | 脚本名 + 操作者，如 `grant_quota:ops@xxx` |
| action | varchar(48) | `combo.activate` / `combo.offline` / `asset.promote` / `quota.grant` / `user.disable` |
| target_type / target_id | varchar(24) / varchar(64) | |
| before / after | jsonb | 变更前后关键字段 |
| created_at | timestamptz | |

所有 CLI 脚本的写操作**必须**落审计；这是没有后台界面时唯一的追责手段。

### 3.3 状态机

**look（试穿）**：状态直接挂在 look 行上，不进任务表（秒级任务，不需要排队/租约）

```
generating → ready → approved
     └─────→ failed ──(重跑 version+1)→ generating
```

- `generating`：试穿图生成中（v2.0 是秒级真实异步；v1.0 预生成时不会出现，直接 `ready`/`approved`）。
- `ready`：图已出，等待确认（v1.0 由运营离线确认；v2.0 由用户点"确认"）。
- `approved`：确认通过，**才允许用于视频生成**；`approved_at` 必填。
- `failed`：可重跑，`version+1` 覆盖同一行（试穿图不保留历史版本）。

**combo**

| 当前 | 事件 | 目标 | 约束 |
|---|---|---|---|
| draft | 生产成功且挑片通过入库 | ready | 必须有 active asset |
| draft | 开始批量生产 | producing | |
| producing | 上游失败/挑片全否 | failed | 写 fail_reason |
| failed | 重试 | producing | |
| ready | 下架（运营） | offline | 前台立即不可见 |
| ready | 换片新版生效 | ready | 旧 asset → superseded |
| offline | 重新上架 | ready | 必须仍有 active asset |

**video_asset**：`uploaded → verified → active → superseded`（校验不通过停在 `uploaded`，前端不可见）

**generation**：`ready`（首版唯一终态）。预留 `created → ready|failed`，供将来实时生成使用，**现在不写这段代码**。

**generation_task**（正式状态机，v1.0 只走第一条路径）

```
queued → generating → mixing → [reviewing] → succeeded
   │         │            │          │
   └─────────┴────────────┴──────────┴──→ failed（任一非终态可失败）
   └──→ canceled（用户取消）/ expired（排队超时）
```

- v1.0：创建即为 `succeeded`（`executor='catalog_hit'`），**其余状态不出现**，但枚举已冻结。
- 前端只消费 **4 个归一态**：`pending`（queued）/ `running`（generating、mixing、reviewing）/ `succeeded` / `failed`（含 canceled、expired）。这样 v1.0 与 v2.0 的前端分支完全一致。
- 迁移规则见 §6.7.2（CAS 条件更新，禁止跳跃、禁止回退）。

**app_user**：`active → disabled`（封禁即刻失效 token，见 §6.1）

### 3.4 素材来源扩展（official / user）

**设计目标：将来支持"用户上传自己的照片/服装"时，是"加来源"，不是"改结构"。**

| 机制 | v1.0（自测版） | v2.0（实时生成版） | 是否需要改结构 |
|---|---|---|---|
| `source` 字段 | 恒为 `official` | `official` / `user` | 不改（字段已在） |
| `owner_user_id` | 恒为 NULL | 用户上传时写上传者 | 不改 |
| `code` 命名空间 | `M01` / `O01` / `D01` | 用户素材用 `U` 前缀（如 `UM7F3`），与官方码物理隔离 | 不改（规则约束即可） |
| 素材可见性 | 全部公开可选 | 用户素材**仅本人可见**（`/catalog` 按 `owner_user_id` 过滤） | 不改（查询条件加一项） |
| 组合归属 | 全部 `official × official` | `combo.source` 自动派生（任一维度为 user 即 user） | 增加 1 个派生字段，不改表关系 |
| 覆盖规则 | 要求 6 × 3 全覆盖 | 用户素材**不要求覆盖率**（按需实时生成，或标记"生成中"） | 不改表，只改校验脚本的过滤条件 |
| 存储与生命周期 | 长期保留 | 用户素材与其作品按账号生命周期清理（`source='user'` 的资产走独立清理策略） | 不改表，脚本加条件 |
| 审核 | 无 | 用户上传需内容审核（图片/视频），失败则 `status='rejected'` | `status` 枚举加一个值 |

**为什么现在就要写这两个字段**：如果没有 `source`/`owner_user_id`，v2.0 上线用户上传时，必须对 model/outfit/dance 三张表做 migration + 回填 + 全部查询加过滤条件，且很容易出现"用户 A 的衣服出现在用户 B 的选项里"这类越权 bug。**现在加两个带默认值的列，成本近乎为零**；将来只需要在查询里加 `AND (source='official' OR owner_user_id = :me)`。

**边界**：v1.0 **不做任何上传入口**，`source` 字段不允许出现 `user`（用 CHECK 约束在 v1.0 阶段直接禁掉，v2.0 放开）。这样既预留了结构，又不会让"上传"以半成品形态漏进自测版。

---

## 4. 组合 Key 设计与覆盖率规则

### 4.1 Key 设计

```
look_key  = {model.code}-{outfit.code}          // 如 M01-O03；默认原装为 M01-O00（虚拟 look，不建行）
combo_key = {look_key}-{dance.code}             // 如 M01-O03-D02
例：M01-O00-D01   M01-O03-D02   M01-O05-D03
```

规则：
- 三段用 `-` 连接，各段定长（`M`/`O`/`D` + 2 位数字），**可读、可排序、可按前缀筛**（`M01-*` 该模特全部组合，`M01-O03-*` 该 look 全部舞蹈）。
- **第二段语义是 look，不是服装库里的衣服**：`O03` 表示"M01 穿 O03 的试穿结果"，而不是"O03 这件衣服"。因为一个模特对一件衣服只有一个当前 look，所以 look 的编码直接沿用 outfit code，天然唯一。
- 编码一旦上线**不可修改**（会破坏 OSS 路径、已分享链接、埋点）。改名只改 `name`，不改 `code`。
- 不使用 ID 拼接、不使用哈希：人眼要能在 OSS 目录、日志、挑片表里直接对上号。
- 原装固定 `O00`（虚拟 look，图用模特封面），排首位。

> **取舍说明**：也可以给 look 单独发一套 `L01…` 编码，但那样 18 条视频的 OSS 路径、埋点、已分享链接全部要跟着改，而收益只是"看起来更像 look"。**编码沿用 outfit code + 语义改为 look**，是改动最小且不损失可读性的做法；如果将来出现"同一模特同一件衣服要多个 look（不同姿态/不同光线）"，再引入 `-v2` 后缀或独立 look code，届时只改 look 表与 key 生成函数。

### 4.2 期望组合数（覆盖率分母）

```
expected_looks(model) = 1 + 该模特 active 服装数        // 1 = 原装（虚拟 look）
                      = 1 + 5 = 6
expected_videos(model)= expected_looks × active 舞蹈数
                      = 6 × 3 = 18
expected(全部)         = Σ expected_videos(model)
```

首版：**5 个试穿 look + 1 个原装 look = 6 个 look；6 × 3 = 18 条视频**。`1` 是"原装"这个必然存在的状态，不是"跳过服装"。

### 4.3 覆盖率规则（look 与视频两级）

| 指标 | 定义 | 用途 |
|---|---|---|
| `look_coverage` | `count(look.status='approved') / (Σ 模特 active 服装数)` = 5/5 | 试穿闸门 |
| `coverage` | `count(combo.status='ready') / expected_videos` = 18/18 | 视频闸门 |
| 闸门 A（全量开放） | `look_coverage = 100%` **且** `coverage = 100%` 且资产可播 | 才允许对外发邀请码 |
| 闸门 B（灰度） | `coverage ≥ 90%`（≥17 条）且 look 齐全时允许内测，但**只能按"可用组合"开放** | 个别视频失败时不必阻塞整体上线 |
| 巡检 | 每日脚本跑两级覆盖率 + 资产可访问性（HTTP 200/Range/时长/音轨） | 发现掉片立即告警 |

**前台如何表现（核心体验规则）**

`GET /catalog` 返回的不是"模特/服装/舞蹈列表"，而是**可用 look 集合 + 可用组合集合**：

```json
{
  "models": [{ "code": "M01", "name": "...", "cover": "..." }],
  "looks": [
    { "look_key": "M01-O00", "outfit_code": "O00", "outfit_name": "原装", "is_original": true,
      "image": "<模特封面>", "status": "approved" },
    { "look_key": "M01-O01", "outfit_code": "O01", "outfit_name": "白色连衣裙", "is_original": false,
      "image": "<试穿图>", "status": "approved" },
    { "look_key": "M01-O02", "outfit_code": "O02", "outfit_name": "牛仔外套", "is_original": false,
      "image": "<试穿图>", "status": "approved" }
  ],
  "outfits": [{ "code": "O01", "name": "白色连衣裙", "cover": "..." }],
  "dances":  [{ "code": "D01", "name": "...", "duration_ms": 4200, "cover": "..." },
              { "code": "D02", "name": "...", "duration_ms": 3800, "cover": "..." },
              { "code": "D03", "name": "...", "duration_ms": 4600, "cover": "..." }],
  "available": ["M01-O00-D01","M01-O00-D02","M01-O00-D03",
                "M01-O01-D01","M01-O01-D02","M01-O01-D03",
                "M01-O03-D01","M01-O03-D03"]
}
```

> 上例是**故意不完整**的示意：O02 的 look 已 approved 但视频未就绪、O04/O05 尚未出现，O03 只缺 D02。这正是"禁用粒度必须到 look×舞蹈"的意思。首版上线时 `looks` 应有 6 项、`available` 应为完整 18 条。
>
> **服装库列表（`outfits`）用于"选服装"这一步展示原图**；用户选定后，预览区展示的是**该 look 的试穿图**（`looks[].image`），不是服装原图——这是"人衣分离"的直接体现。

- 前端**以 `available` 为唯一判据**做联动禁用：选定 look 后，只把"该 look 下有片"的舞蹈亮起。
- **不做"先让用户选满、再报错"**。缺组合的表现是"选项置灰/隐藏"，而不是点击后失败。
- 若用户在页面停留期间该组合被下架：`POST /videos` 返回 `409 COMBO_NOT_READY`，前端自动刷新 `/catalog` 并提示"该组合正在维护，换一支舞蹈试试"，**不扣额度**。
- 极端情况（某个 look 的某支舞蹈缺片）：只禁用这一对，不禁用整套服装——最小可生成单位是 look×舞蹈，禁用粒度也必须是 look×舞蹈。

> 这套设计让"缺组合"从"事故"降级为"功能未开放"，是首版体验安全垫。

---

## 5. 预生成生产流水线

### 5.1 总体流程

```
catalog.yaml（唯一事实源）
   │  ① 校验 + 同步入库（upsert model / model_asset / outfit / dance）
   ▼
第 A 段：试穿（look）
   │  A1 枚举 look（每模特 × 每件 active 服装，原装不建）        A1
   │  A2 批量调上游「试穿/换装」→ 试穿图                          A2
   │  A3 人工确认试穿图（不合格则重跑）→ look.status=approved      A3
   ▼
第 B 段：视频（combo = look × dance）
   │  ② 组合枚举 & 差集（期望 18 条 − 已 ready）                 ②
   │  ③ 批量调用上游（首帧 = 该 look 试穿图）                    ③
   │  ④ 人工挑片（评分表 CSV，每组合选 1 + 备 1）                 ④
   │  ⑤ 音轨合成（ffmpeg 替换模板音轨 + 时长对齐 + 淡入淡出）      ⑤
   │  ⑥ 统一转码（1080×1920 / H.264 / AAC / faststart）          ⑥
   │  ⑦ 上传 OSS（私有桶，版本化路径）                            ⑦
   │  ⑧ 入库（asset + combo 事务）                                ⑧
   │  ⑨ 自动校验 + 人工抽检 → 覆盖率报告（look + 视频两级）        ⑨
```

> **顺序是硬约束**：look 未 `approved` 就不允许跑该 look 的视频——否则视频首帧会锚定在一张没确认的人脸上，返工成本是试穿图的十几倍。

### 5.2 各环节职责与约束

**① 素材登记与校验**

- 唯一事实源是仓库里的 `catalog.yaml`（模特/服装/舞蹈的 code、name、封面、舞蹈音轨 key、时长、授权标记）。DB 是运行时权威，二者由 `sync-catalog` 脚本单向同步，**禁止两边手改**。
- 校验项：code 唯一且格式合法、`duration_ms` 落在 3000～5000、音轨文件存在且可解码、封面存在。
- **模特素材按 `model_asset` 校验**：`full_body` / `half_body` / `headshot` 三类各**恰好一张** `active`，且每模特 `is_cover=true` 恰好一张；缺任一张则模特不可 `active`（三张图的职责见 §3.2）。
- **服装素材按 `outfit` 校验**：`source_image_urls` 至少 3 张、最多 8 张，均为"别人穿这件衣服"的图；服装**不绑定模特**，不需要"穿在固定模特身上"的图。

**A1 试穿枚举**

- 待试穿集合 = 所有 `active` 模特 × 所有 `active` 服装（不含原装）。首版：1 × 5 = **5 个 look**。
- 每个 look 的生成参数快照：`model_id` + 所用 `model_asset`（三张的 id）+ `outfit_id` + `source_image_urls` + prompt 模板版本，**全部落库**（`look` 行 + `audit_log`），否则无法复现。

**A2 批量试穿（离线）**

- 调上游「试穿 / 换装」能力（复用同一 Provider 适配层，见 §6.9.2 的 `taskKind='tryon'`），单张秒级到十几秒。
- 产物 `looks/{look_key}/v{n}.jpg`，**先落 `look.status='ready'`**，不自动 approved。
- 失败按指数退避重试 2 次；仍失败记 `look.status='failed'`，该 look 的所有视频组合自动不可用（前台该服装置灰）。

**A3 人工确认试穿图（质量闸门）**

| 维度 | 通过标准 | 常见否决点 |
|---|---|---|
| 脸一致 | 与 `model_asset` 的 headshot 一致 | 换脸、五官漂移 |
| 衣服还原 | 颜色/版型/图案与 `source_image_urls` 一致 | 改款、换色、加图案 |
| 体型 | 与 `full_body` 的头身比、肩宽一致 | 拉长腿、瘦成纸片 |
| 可用作首帧 | 人物完整、姿态中性、光线干净、9:16 或可裁成 9:16 | 裁头、扭曲、背景脏 |
| 干净度 | 无水印、无文字伪影 | 上游带 logo |

- 确认动作 = `look.status='approved'` + `approved_at`，写 `audit_log`（`look.approve`）；不合格则重跑，`version+1`。
- **只有 approved 的 look 才进入第 B 段**，也才会出现在 `/catalog` 的可用集合里。

**② 组合枚举与差集**

- 期望 key 全集 = `Σ (approved look 数 × active 舞蹈数)`，与 DB 中 `status='ready'` 求差集，得到本次待生产清单。
- 输出 `to_produce.jsonl`，每行一个 `combo_key` + 生成参数快照（prompt、seed、**该 look 的 `look_id` / `version` / `image_url` 作为首帧**、舞蹈动作参考），**参数必须固化并入库**，否则同一条片无法复现、无法申诉。

**③ 批量调用上游（必须离线）**

- 上游：第三方图生视频/换装舞蹈类 API（**主用可灵，备即梦，第三家待小样定**；接口与切换见 §6.9）。
- **视频生成的输入 = 该 look 的试穿图（首帧 / 角色锚点）+ 舞蹈动作参考 + prompt**，不再直接喂服装库原图（原图里有别人，会污染身份）。
- 并发 2～3，单条超时 10～15 分钟；失败按指数退避重试 **最多 2 次**，仍失败则 `production_item.result='error'` 并继续下一条（**单条失败绝不阻塞整批**）。
- 断点续跑：每完成一条即追加写 `runs/{batch}/progress.jsonl`，重跑时跳过已完成项。
- 每条调用的费用备注写 `cost_note`，这是 §9 成本公式的输入。
- 产物落本地 `raw/{combo_key}/attempt{n}.mp4`，**不直接进 OSS**（还没挑片）。

**④ 人工挑片标准（这是质量闸门，不能省）**

| 维度 | 通过标准 | 常见否决点 |
|---|---|---|
| 人物一致性 | 与模特形象一致，脸不换人、不"塑料化" | 中途换脸、崩脸、五官漂移 |
| 服装还原 | 颜色/版型/图案与服装图一致，不"自己改款" | 换色、凭空加图案、衣服消失 |
| 肢体合理性 | 手部无多指/融合，关节不反折，无穿模 | 手糊成一团、腿穿进身体 |
| 动作与舞蹈 | 前 1 秒即进入动作，动作与模板舞蹈一致 | 站立不动、动作错乱 |
| 首尾帧 | 首帧清晰可作封面，尾帧不突然定格/黑屏 | 首帧糊、结尾突切 |
| 构图 | 9:16 竖屏，人物完整在安全区，头顶留白合理 | 裁头、裁脚、横屏黑边 |
| 干净度 | 无水印、无字幕、无平台角标、无文字伪影 | 上游带 logo |
| 音轨 | 若上游自带音轨，仅作参考；最终一律用模板音轨覆盖 | — |

- 每组合选 **1 条主片 + 1 条备用**（备用存 `archive/`，不占前台，但换片时可免重跑）。评分表用 CSV 记录 `combo_key, attempt, 各项评分, 结论, 备注`。
- 一档 18 条，单人挑片约 3～5 分钟/条，**一轮约 1.5 小时**；按经验首轮淘汰率 30%～50%，需预留返工轮次（§9 的 `r`）。
- 全部否决的组合 → `combo.status='failed'` + `fail_reason='all_rejected'`，前台自动不可见；**不允许"凑合上线"**。

**⑤ 音轨合成（避免踩坑的关键步骤）**

- 一律**丢弃上游音轨**，用舞蹈模板自带音轨覆盖：`-map 0:v -map 1:a`，视频不重编码（`-c:v copy`），音频转 AAC。
- 时长对齐：以视频时长为准，音频不足则补静音/循环，超长则 `-t {video_duration}` 截断；最终硬约束 3～5 秒。
- 首尾各做 20～50ms 淡入淡出，**防爆音**（用户第一条反馈往往就是"开头啪一声"）。
- 响度归一 `loudnorm I=-16 LUFS`（手机外放场景，避免忽大忽小）。
- 校验：`ffprobe` 必须读到 1 条音频流，`has_audio=true`。

**⑥ 统一转码**

| 参数 | 取值 | 理由 |
|---|---|---|
| 分辨率 | 1080×1920（9:16） | 主档；网络差可另出 720×1280 低档（首版可只出主档） |
| 编码 | H.264 High Profile, yuv420p | 全端兼容（含微信内置浏览器、iOS） |
| 码率 | CRF 21～23（实测 2.5～3.5 Mbps） | 4 秒约 1.5～2.2MB，画质与流量平衡 |
| 音频 | AAC-LC 128kbps / 44.1kHz / 立体声 | |
| 封装 | mp4 + `-movflags +faststart` | **必须**，否则需下载完才起播（直接毁掉"秒开"） |
| 帧率 | 24 或 30fps，全库统一 | 避免不同模板观感跳变 |
| 封面 | 首帧转 JPG（q=85，约 60～100KB） | 列表与分享图 |

**⑦ 上传**

- 私有 Bucket，路径 `videos/{combo_key}/v{version}.mp4`、`posters/{combo_key}/v{version}.jpg`。
- 上传后用 OSS 返回的 ETag/本地 sha256 校验一致性；设置 `Content-Type: video/mp4`、`Accept-Ranges`（OSS 默认支持）。
- 首版**不做 CDN 预热脚本**，但上线前手动刷新 18 个 URL（`preload` 一次即可），保证首个用户也命中边缘。

**⑧ 入库（事务）**

单个事务内：`insert video_asset(status='verified')` → `update combo set status='ready', current_asset_id=?, ready_at=now()` → 旧 asset 置 `superseded`（无旧则跳过）→ 写 `audit_log`。**任何一步失败整体回滚，前台看不到半成品。**

**⑨ 校验与验收**

自动校验（脚本，逐条必过）：

| 检查 | 判定 |
|---|---|
| 时长 | 3000ms ≤ duration ≤ 5000ms |
| 分辨率/比例 | 1080×1920，宽高比误差 <1% |
| 音轨存在 | `has_audio=true` |
| 文件大小 | 0.8MB ～ 4MB（异常大/小视为转码问题） |
| 可访问 | 签名 URL GET 返回 200，HEAD 返回 `Accept-Ranges: bytes` |
| Range 可用 | `Range: bytes=0-1023` 返回 206 |
| 首帧非纯黑 | 封面平均亮度 > 阈值（防上游黑帧） |
| 库内一致 | combo.status=ready 且 current_asset 的 combo_id 匹配 |

人工抽检：上线前 **18 条全量在真机（iOS Safari + 微信 + Android Chrome）逐条播放**，重点验：能否起播、有无声音、进度条能否拖、下载是否正常。

### 5.3 失败处理矩阵

| 失败位置 | 表现 | 处理 | 前台影响 |
|---|---|---|---|
| 试穿失败（look） | 5 个 look 里某个 `failed` | 重跑 `version+1`；仍失败则该服装不可选，其余 4 套照常 | 该服装整列置灰（不只一条） |
| 试穿图不合格 | A3 确认否决 | 换 seed/换参考图重跑；计入返工 | 同上（确认前不对外） |
| 上游超时/5xx | 该 attempt 无产物 | 退避重试 ≤2 次；仍失败记 error，继续下一条 | 无（该组合暂不可选） |
| 上游出片质量差 | 挑片否决 | 换 seed/prompt 变体重跑，计入返工 | 无 |
| 某组合全部否决 | combo=failed | 该组合不上线；覆盖率报告标红 | 该 look×舞蹈 置灰 |
| 音轨合成失败 | ffmpeg 报错 | 不进入下一步，记 failed，人工查素材 | 无 |
| 转码后时长越界 | 校验不过 | 以模板时长重切；仍不过则回退挑片 | 无 |
| 上传中断 | sha256 不匹配 | 重传（幂等覆盖同一 key） | 无 |
| 入库失败 | 事务回滚 | 重跑入库步骤（asset 已存在则更新） | 无 |
| 上线后文件损坏/误删 | 播放 404 | 巡检告警 → 从 `archive/` 备用或重跑该条 → 新版本生效；期间该组合自动置 `offline` | 该 look×舞蹈 置灰，其余不受影响 |

**核心原则：任何单条失败都只影响"这一个组合"（或这一个 look 的全部舞蹈），绝不影响整批与整体上线。** 这是预生成模式相对实时生成的最大优势，必须用覆盖率灰度机制把它用足。

### 5.4 追加素材的增量成本

| 追加动作 | 新增 look | 新增视频 | 说明 |
|---|---|---|---|
| 加 1 套服装（已有模特） | **+1** | **+3** | 先试穿 1 张，再跑 3 支舞蹈 |
| 加 1 支舞蹈 | 0 | **+6** | 6 个 look × 1 |
| 加 1 个模特 | **+5** | **+18** | 5 套服装都要试穿一遍，再跑 18 条 |
| 换掉 1 套服装的图（视觉变了） | +1（重跑） | +3 | 旧 look 下线、旧视频下线并重跑 |
| 只改舞蹈音轨 | 0 | 0 条重生成，**6 条重合成** | 仅换音轨：按该舞蹈涉及的 look 数重新合成转码（便宜） |
| 只重跑某个 look（脸/衣服不满意） | +0（`version+1`） | **+3** | 该 look 的 3 条视频必须全部重跑（首帧变了） |

通用公式（单模特、f 套服装、d 支舞蹈）：

```
looks        = f                      // 原装不建 look
videos       = (1 + f) × d
Δ加服装      = 1 个 look + d 条视频
Δ加舞蹈      = (1 + f) 条视频
Δ加模特      = f 个 look + (1 + f) × d 条视频
```

**结论：素材扩张是乘积增长，而且 look 是"乘数前面的固定成本"。** 5 套服装 + 3 支舞蹈 = 5 look + 18 视频；若扩到 10 套 + 5 支舞 = 10 look + 55 视频（约 3 倍）。所以：

- 首版**锁死素材**；
- 每次扩张前用 §9 公式算一遍钱和人工（试穿确认 2～3 分钟/张，挑片 3～5 分钟/条，都是硬成本）；
- **改一个 look 的代价是 3 条视频重跑**，这条约束要在产品上明确：试穿确认必须一次做对，不能"先上线以后慢慢调脸"；
- 当"视频数 > 40"或"每周都要上新"时，就是 §5.6 实时化的触发条件之一。

### 5.5 生产期的一次性检查清单（上线前）

- [ ] catalog.yaml 与 DB 一致（`sync-catalog --check` 无 diff）
- [ ] **5 个 look 全部 `approved`，且 `approved_at` 有值**（原装 look 为虚拟，不在此列）
- [ ] 18 条 `combo.status='ready'`，且 `current_asset.status='active'`
- [ ] 每条视频的 `look_version` 与当前 `look.version` 一致（防止用旧首帧出的片子挂在已更新的 look 下）
- [ ] 每条 `has_audio=true`、时长 3～5s、`faststart` 生效（HEAD 请求验证）
- [ ] 18 条签名 URL 全部 200 + Range 206
- [ ] 18 条真机播放通过（桌面 Chrome + iOS/微信/Android 各一遍）
- [ ] 封面 18 张齐备且非黑屏
- [ ] 备用片已归档 `archive/`
- [ ] 两级覆盖率报告归档（look 5/5、视频 18/18），`production_batch` 台账完整
- [ ] 素材/音轨/模特肖像授权凭证归档（§10.2）

### 5.6 将来改实时生成的改造点与触发条件

**触发条件（满足任一即启动评估）**

| 信号 | 阈值 | 含义 |
|---|---|---|
| 组合数膨胀 | > 40 条，或单次上新 > 15 条 | 预生成人工挑片不可持续 |
| 上新频率 | 每周 ≥ 1 次 | 生产流程成为瓶颈 |
| 需求出现 | 用户要"上传自己的照片""换背景""自定义时长" | 组合空间从有限变无限，预生成物理上不可能 |
| 质量要求 | 需要逐用户个性化（同模特不同脸/不同身材） | 同上 |

**改造点**

数据模型、接口契约、状态机、队列形态、扣费与重试、SSE 的完整定义**已在 §6.7、§6.8 定稿**（任务表、状态机、回调回收、退次与超时、v1.0→v2.0 切换清单），本节不重复。这里只保留业务侧需要额外准备的三件事：

1. **素材体系降级为缓存池**：`combo` 从"枚举实体"变为"缓存键"，命中预生成资产就直接返回、未命中才走实时生成。预生成不推翻，反而成为**热点缓存**——这是成本最优的演进路径。
2. **成本风控**：实时生成单价是预生成的数百倍，必须配日限额、单用户退次上限、黑名单与月度预算告警（`UPSTREAM_MONTHLY_BUDGET`，超预算自动降级为"仅缓存命中可用"）。
3. **可观测**：补齐四个指标——排队时长 P95、任务成功率、单条成本、生成耗时 P95。缺这四个，单人无法判断"是上游变慢了还是我们坏了"。

> 迁移建议：**保留 combo 表与预生成链路**，实时生成作为"未命中组合"的兜底，灰度放量。这样任何时候都能一键回退到纯查表模式（`GENERATION_MODE=catalog_hit`）。

---

## 6. 运行时接口

### 6.1 鉴权

- 登录（准入方式待定的抽象）：`POST /api/v1/auth/login`
  - 入参：`invite_code`（必填）+ `phone` + `sms_code`（可选，由配置 `AUTH_PHONE_REQUIRED` 控制）
  - 出参：`token`（JWT，HS256，7 天）、`expires_at`、`user{id,nickname,quota_remaining}`、`is_new_user`
  - 首次登录自动建 user + 额度账户 + 发放新人额度（`SIGNUP_GRANT`，默认 20 次）+ 写 ledger。
- 鉴权方式：`Authorization: Bearer <token>`。服务端用**本地密钥验签**（无 DB 查询、无外部调用）；`app_user.status='disabled'` 通过 token 内的 `uid` + 内存缓存的封禁名单（60s 刷新）拦截，避免每请求查库。
- 邀请码校验：存在、未过期、`used_count < max_uses`、状态 active；注册成功后 `used_count+1`（并发下用条件更新保证不超发）。
- 登录接口限流：同 IP 10 次/分钟，同手机号 1 次/60s（验证码）。

### 6.2 目录查询

`GET /api/v1/catalog`

- 出参见 §4.3：只返回 `status='active'` 的模特/服装/舞蹈、`approved` 的 look，以及 `ready` 的组合集合。
- 缓存：服务端进程内 60s；响应带 `ETag`，客户端 `If-None-Match` 命中返回 304（省流量、省解析）。
- **无需鉴权**（页面首屏即可拉，登录后再拉一次带额度信息）。若担心被爬，可要求 token（首版不必）。

### 6.3 生成（两阶段：试穿 → 视频）

> 产品流程是 **选模特 → 选服装 → 选舞蹈 → 点生成 → 先出试穿图 → 用户确认 → 再出视频**。接口按这个顺序拆成两组，**都沿用异步任务契约**（提交拿 id + 状态），v1.0 因为成品已预生成，两个阶段都"命中即完成"；v2.0 试穿秒级异步、视频分钟级异步，前端不改（见 §6.7、§6.8）。

**阶段一：试穿（look）**

`POST /api/v1/looks`

```json
{
  "model_id": 1,
  "outfit_id": 3,
  "request_id": "b7c1...e9"
}
```

- 返回 `look_id` + `status`（`approved` 直接复用 / `ready` 待确认 / `generating` 生成中）+ `image_url`（签名，TTL 2h）。
- **不扣视频额度**：试穿是"看效果"，用户可能换好几件衣服再决定；扣费只发生在视频阶段（见下）。
- 幂等：`(model_id, outfit_id)` 表级唯一——已有 `approved` 的 look 直接返回（`reused: true`）；`request_id` 只用于并发重复提交去重。

`GET /api/v1/looks/{id}`：查状态与图（`generating` 时前端每 1.5s 轮询一次，最长 30s）。

`POST /api/v1/looks/{id}/confirm`：用户确认试穿图 → `status='approved'` + `approved_at`。**确认是视频生成的前置条件**（`look_id` 未 approved 时 `POST /videos` 返回 409 `LOOK_NOT_APPROVED`）。返回 `look` 快照 + 当前额度。

> v1.0 的 5 个 look 已在离线阶段 `approved`，所以"点生成 → 出图"是查表；用户点确认只是把这次选择的 `look_id` 记到前端状态里，`confirm` 接口幂等返回即可。**用户如果换了一件衣服，就换一个 look_id 重新走一遍**。

**阶段二：视频**

`POST /api/v1/videos`

```json
{
  "look_id": 12,
  "dance_id": 2,
  "request_id": "c1f0e2a4-8b31-4c6d-9f2a-0d7e6b5c4a19"
}
```

- `look_id`：必须是 `approved`；原装 look 传 `null`（或 `"M01-O00"` 形式的 `look_key`，二选一，推荐 `look_id: null` + `model_id`）。
- `dance_id`：必填。
- `request_id`：幂等键，客户端每次"点击生成视频"生成一个 UUID（重试复用）。v1.0 不传也可，服务端按 `(user_id, look_id, dance_id)` 派生；v2.0 必须传。
- 服务端据此得到 `combo_key = {look_key}-{dance.code}`，查 combo 表。

成功（**统一 200**，用响应体 `status` 表达进度，不让前端按 HTTP 码分支）：

```json
{
  "task_id": "01JQ8Z3K7M9P2R5T8V0X1Y4B6C",
  "status": "succeeded",
  "progress": 100,
  "reused": false,
  "generation_id": "g_7Hq2mZk9Lp",
  "combo_key": "M01-O03-D02",
  "video": {
    "play_url": "https://media.example.com/videos/M01-O03-D02/v1.mp4?auth_key=...",
    "poster_url": "https://media.example.com/posters/M01-O03-D02/v1.jpg",
    "duration_ms": 4200,
    "width": 1080,
    "height": 1920,
    "expires_at": "2026-12-21T20:00:00+08:00"
  },
  "quota": { "remaining": 18, "cost": 1 },
  "created_at": "2026-12-21T18:00:00+08:00"
}
```

> - `task_id` 是任务标识（ULID），`generation_id` 是作品标识（`generation.public_id`）。两者都有、都稳定：任务表示"这一次请求"，作品表示"这一份资产"。
> - **`video` 为 `null` 是合法状态**（v2.0 未完成时），前端必须按 `status` 判断，不能假设 `video` 一定存在。
> - `reused=true` 表示命中"同用户同组合"的已有作品或同 `request_id` 的重复提交，**未重复扣额度**。

v1.0 处理顺序（一个事务 + 一次签名）：

1. 验 token（本地）
2. 幂等检查：`(user_id, request_id)` 命中 → 直接返回该任务快照（不扣额度）
3. 校验 look：`look_id` 必须 `approved`（原装为 `null`，直接放行）→ 否则 `409 LOOK_NOT_APPROVED`
4. 用 `(look_key, dance_code)` 得到 `combo_key`，查 combo（唯一索引）→ 不存在 `404 COMBO_NOT_FOUND`；`status!='ready'` → `409 COMBO_NOT_READY`
5. 查该用户是否已有该 combo 的作品（`UNIQUE(user_id, combo_id)`）→ 有则返回原任务（`reused: true`，不扣额度）
6. 无 → 条件扣额度（原子，**扣 1 次视频额度**）→ 插 `generation_task`（`status='succeeded'`, `executor='catalog_hit'`, `quota_state='committed'`）→ 插 `generation`（含 `look_id` / `look_version` 快照）→ 写 ledger → 提交
7. 签发播放 URL（TTL 2h）+ 下载 URL（TTL 10min）→ 返回

> **额度口径**：试穿不扣费（可能反复换衣服看效果），**只有视频生成扣 1 次**；同一 look × 同一舞蹈重复请求视为同一作品，不重复扣。若产品希望"每次确认试穿也计 1 次"，只需把扣减动作前移到 `POST /looks/{id}/confirm`，接口与表结构都不用改。
>
> 关键：**签名不落库、不存 URL**。URL 是"每次现签"的派生数据，存了就会过期、就会不一致。

`GET /api/v1/tasks/{task_id}`：任务状态快照（v1.0 用于"我的"恢复、v2.0 用于轮询）。返回 `status`/`progress`/`video`/`error`/`quota`，字段与提交接口一致（子集）。视频任务与试穿任务共用该端点（试穿任务的 `task_id` 即 `look_id` 的映射，见 §6.7）。

`GET /api/v1/tasks/{task_id}/events`：SSE 事件流（`text/event-stream`），事件 `state`（状态变更）、`progress`、`done`、`error`，15s 心跳。**v1.0 不实现也不阻塞**：任务在提交时已终态，前端发起一次 `GET /tasks/{id}` 即可；接口先占位，v2.0 直接可用（见 §6.7.6）。

`GET /api/v1/generations/{public_id}`：查单条作品（"我的"点进详情用），同样实时签发新 URL，便于长时间停留后重播。

`POST /api/v1/generations/{public_id}/play-url`：仅重新签发播放地址（视频看一半链接过期时调用），不做任何写操作，可高并发。

`GET /api/v1/generations/{public_id}/download`：**302 重定向**到带 `response-content-disposition=attachment; filename="舞搭_M01-O03-D02.mp4"` 的签名地址。文件名用中文需 URL 编码。

`GET /api/v1/me/works?cursor=&limit=20`：按 `created_at DESC` 游标分页（不用 offset，避免翻页漂移），返回简要字段 + 封面 + 新签的 play_url。

`GET /api/v1/me/quota`：`{total_granted, used, remaining}`。

`POST /api/v1/events`：轻量埋点（`play`/`download`/`share`），异步写日志，失败不影响主流程。

### 6.4 错误码表（前端按 code 分支，不解析 message）

| HTTP | code | 含义 | 前端行为 |
|---|---|---|---|
| 401 | `UNAUTHORIZED` | 无/过期 token | 跳登录 |
| 403 | `INVITE_INVALID` | 邀请码无效/用尽/过期 | 提示联系内测负责人 |
| 403 | `ACCOUNT_DISABLED` | 账号被封 | 提示联系客服 |
| 402 | `QUOTA_EXHAUSTED` | 额度不足 | 展示"额度用完"页，不重试 |
| 404 | `COMBO_NOT_FOUND` | 组合不存在（前端传错） | 刷新 catalog |
| 404 | `TASK_NOT_FOUND` | 任务不存在/已过期清理 | 回首页刷新作品列表 |
| 403 | `TASK_FORBIDDEN` | 任务不属于当前用户 | 不重试，上报 |
| 409 | `COMBO_NOT_READY` | 组合维护中/未 ready | 刷新 catalog + 置灰提示，**不扣额度** |
| 409 | `LOOK_NOT_APPROVED` | 试穿图尚未确认，不能生成视频 | 回到试穿确认步骤，**不扣额度** |
| 404 | `LOOK_NOT_FOUND` | look 不存在/已下线 | 重新选服装 |
| 409 | `LOOK_GENERATING` | 试穿图生成中（v2.0） | 停留等待，前端轮询 `/looks/{id}` |
| 503 | `TRYON_UNAVAILABLE` | 试穿能力不可用（上游熔断） | 提示"该服装暂不可试穿"，其余服装不受影响 |
| 409 | `IDEMPOTENCY_CONFLICT` | 同一 `request_id` 被用于不同组合 | 换 `request_id` 重试（正常不会出现） |
| 409 | `TASK_NOT_CANCELABLE` | 任务已进入生成阶段，不可取消 | 隐藏取消按钮，转为"稍后到我的查看" |
| 429 | `RATE_LIMITED` | 触发限流 | 提示"慢一点"，1s 后重试 |
| 500 | `INTERNAL` | 未预期错误 | 通用错误 + 上报 |
| 503 | `MAINTENANCE` | 维护开关打开 | 维护页 |

### 6.5 接口清单汇总

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| POST | `/api/v1/auth/login` | 否 | 邀请码 +（可选）手机验证码 |
| POST | `/api/v1/auth/refresh` | 是 | 换新 token |
| GET | `/api/v1/catalog` | 否 | 模特 + 服装库 + 舞蹈 + **可用 look + 可用组合** |
| POST | `/api/v1/looks` | 是 | **生成试穿图**（不扣额度，幂等返回已有 approved look） |
| GET | `/api/v1/looks/{id}` | 是 | 试穿状态与图（v2.0 轮询用） |
| POST | `/api/v1/looks/{id}/confirm` | 是 | **确认试穿图**（视频生成的前置条件） |
| POST | `/api/v1/videos` | 是 | **提交视频任务**（`look_id` + `dance_id`；v1.0 命中即完成） |
| GET | `/api/v1/tasks/{id}` | 是 | 任务状态快照（v2.0 轮询用，v1.0 用于恢复现场） |
| GET | `/api/v1/tasks/{id}/events` | 是 | SSE 任务事件流（v1.0 占位，v2.0 启用） |
| GET | `/api/v1/generations/{id}` | 是 | 作品详情 |
| POST | `/api/v1/generations/{id}/play-url` | 是 | 重签播放地址 |
| GET | `/api/v1/generations/{id}/download` | 是 | 302 → 下载 |
| GET | `/api/v1/me/works` | 是 | 我的作品（游标分页） |
| GET | `/api/v1/me/quota` | 是 | 额度 |
| POST | `/api/v1/events` | 是 | 埋点（可批量） |
| GET | `/healthz` | 否 | 存活探针（含 DB ping） |

### 6.6 并发、幂等与额度一致性

**规则 1：同一用户 + 同一组合 = 一条作品，只扣一次。**

- 依据：18 条成品是固定的，同一用户重复生成同一组合拿到的视频**逐字节相同**，再生成毫无意义，只会污染"我的"并浪费额度。
- 实现：`UNIQUE(user_id, combo_id)`；请求先查，命中直接返回（`reused: true`），不扣额度。
- 取舍：牺牲了"重新生成"这个动作（预生成下本就不存在）；v2.0 实时生成时必须去掉该约束，只保留 `(user_id, request_id)` 幂等。
- 收益：**天然幂等**——用户狂点、网络重试、双端并发，结果都只有一条记录、一次扣费。

**规则 2：额度扣减必须单语句原子。**

- 用条件更新（`used = used + 1 WHERE user_id = ? AND used < total_granted`），受影响行数为 0 即视为额度不足，回滚整个事务返回 402。
- **禁止**"先 SELECT remaining 再 UPDATE"（并发下必超扣）。
- 扣减、插 `generation_task`、插 generation、写 ledger 在**同一事务**内；任何一步失败全部回滚，不会出现"扣了没作品"。
- `remaining` 用生成列，杜绝三处维护不一致。
- v2.0 的异步场景改为"冻结 → 成功确认 / 失败释放"，同样是单语句条件更新，见 §6.7.5。

**规则 3：网络失败不等于没生成。**

- 接口幂等，客户端超时（建议 5s）后可用**相同 `request_id`** 重试，一定会拿到同一任务与同一作品。
- 即使用户彻底断网，记录已入库，重新进入"我的"就能看到作品——**额度不会白扣**：v1.0 靠"提交即完成"的单事务保证；v2.0 靠 `quota_state` 的冻结/退款保证（§6.7.5）。

**规则 4：限流与防刷。**

- 单用户：生成 1 次/2s、20 次/小时（Nginx `limit_req` + 应用层双保险）。
- 单 IP：120 次/分钟。
- 新增设备/异地登录不阻断（内测期），仅记日志。

**规则 5：容量与压测口径。**

- 生成接口一次请求 = 1 次幂等唯一索引查询 + 1 次条件更新 + 2 次插入（任务 + 作品）+ 1 次 HMAC，无外呼，单实例（2C）实测目标 ≥ 300 QPS。
- 内测 50～200 人、峰值并发 10 以内，余量极大；**不需要缓存层、不需要读写分离**。
- 视频流量 100% 由 CDN 承担，不影响 API。

### 6.7 异步任务模型（正式架构组成）

> 这一节不是"未来改造点"，而是**已经定稿的架构**。v1.0 只是它的一个特例：任务在受理事务里直接到达终态，worker 不部署。
>
> **作用域**：本节只覆盖**视频任务**（`generation_task`）。**试穿不走任务表**——它是秒级任务，状态直接挂在 `look.status`（`generating → ready → approved / failed`，见 §3.3），没有排队、租约、退次。视频仍走完整的任务状态机，两者共用同一套"提交 → 查状态 → SSE"的前端订阅方式。

#### 6.7.1 为什么 v1.0 就要把异步模型定下来

| 如果 v1.0 只做"纯同步契约" | 如果 v1.0 就按异步契约实现（本方案） |
|---|---|
| v2.0 要改接口返回结构、改前端状态机、改判重规则、改额度逻辑 | v2.0 只换执行器与部署形态，**前端零改动** |
| v1.0 的作品与 v2.0 的作品语义不一致（一个没有任务记录） | 所有作品都有对应任务，历史上可追溯、可解释 |
| "生成中/排队/失败重试"这些概念无处安放，到时候临时加表 | 状态枚举与表结构一次到位，v2.0 无 migration 加列 |

**代价**：v1.0 多写一张表、多一层状态归一化，约 **0.5 人日**。这是全文档性价比最高的一笔投入。

#### 6.7.2 状态机与推进规则

| 当前状态 | 事件 | 目标状态 | 触发者 | 守卫条件 |
|---|---|---|---|---|
| `queued` | worker 领取 | `generating` | worker | 拿到 lease，`attempt+1` |
| `queued` | 超过 `expires_at`（10 分钟） | `expired` | 巡检器 | 释放额度 |
| `queued` | 用户主动取消 | `canceled` | API | 仅排队中可取消 |
| `generating` | 上游产物就绪（回调或轮询） | `mixing` | worker | 产物可下载、时长合规 |
| `generating` | 上游失败且**可重试**，`attempt < max_attempts` | `queued` | worker | 退避 5s / 30s |
| `generating` | 失败且不可重试，或退次用尽 | `failed` | worker | 退额度 |
| `mixing` | 合音轨 + 转码 + 上传 + 校验通过 | `succeeded`（启用审核则先 `reviewing`） | worker | asset `verified` |
| `mixing` | 合成/转码/上传/校验失败 | `failed` | worker | 退额度 |
| `reviewing` | 审核通过 / 拒绝 | `succeeded` / `failed` | worker 或人工 | 拒绝退额度 |
| 任意非终态 | 运维终止 | `failed` | 运维脚本 | 写审计 + 退额度 |

**推进方式：CAS 条件更新。** 每次状态迁移都写成 `UPDATE generation_task SET status = :next, ... WHERE id = :id AND status = :expected`，受影响行数为 0 即表示已被其他进程推进，当前进程直接放弃。这样回调与轮询同时到达、worker 重复消费、巡检器与 worker 撞车，都不会造成状态跳跃或双写。

- **终态**：`succeeded` / `failed` / `canceled` / `expired`，不可再变（幂等返回）。
- **禁止状态回退**：`mixing` 不会退回 `generating`；重试表现为 `generating → queued → generating` 并 `attempt+1`，`attempt` 只是计数器，不是新任务。
- **前端只认 4 个归一态**：`pending` / `running` / `succeeded` / `failed`（映射见 §6.7.6）。

#### 6.7.3 结果回收：回调为主，轮询兜底

```
上游完成 ──(webhook)──→ POST /internal/upstream/callback  ──┐
        └─(轮询兜底)──→ worker 定时 GET 上游 job ───────────┴─→ 标记产物就绪
                                                              ↓
        下载原始产物 → 合音轨(mixing) → 转码 → 上传 OSS → 校验 → 落库
                                                              ↓
                                    task = succeeded + generation 入库 + 签名地址
```

- **必须同时实现两者**。国内第三方视频生成 API 的回调普遍不可靠（丢包、延迟、重复、字段变更），只有轮询能保证不丢单；只有回调又会把延迟拉长。回调负责"快"，轮询负责"不漏"。
- 回调端点安全：HMAC-SHA256 校验签名 + 时间戳窗口 ±5 分钟 + 用 `upstream_job_id` 做幂等去重。**回调只做"登记产物就绪"并立刻返回 200**，不在回调里做转码（否则上游会因超时重推，形成雪崩）。
- 轮询节奏：5s 起，指数退避到 30s；连续 20 次无状态变化 → 记 `UPSTREAM_TIMEOUT` 并告警。
- **回收后的处理链直接复用离线流水线的函数**（§5.2 的 ⑤⑥⑦⑨：音轨合成、转码、上传、自动校验）。这是"离线脚本与在线 worker 同仓同语言"的直接收益：**一套质量校验标准，不做第二套**。

#### 6.7.4 任务表即队列（不引入 Redis / MQ）

- v1.0：**不部署 worker**。API 进程只写 `executor='catalog_hit'` 的终态任务，不存在 `queued` 行。
- v2.0：新增 `worker` 容器（同一镜像、不同启动命令），从 **PostgreSQL 表**取任务：

```
选取任务：status='queued' AND (lease_expires_at IS NULL OR lease_expires_at < now())
          ORDER BY queued_at LIMIT 1
          FOR UPDATE SKIP LOCKED
```

- 全局并发由 `WORKER_CONCURRENCY` 控制（默认 3，必须 ≤ 上游并发配额），**不用动态扩缩容**。
- 心跳：worker 每 20s 把 `lease_expires_at` 续到 now()+60s；进程崩溃后租约自然过期，巡检器把任务改回 `queued`（`attempt` 已计，避免无限重试）。
- 为什么不上 Redis/BullMQ：单人维护、日均任务量在百级，PG 的行锁队列完全够用，且**不新增一个会挂的组件**；等真的到千级/日再换，届时只换 worker 的取任务实现，不动表结构和接口。

#### 6.7.5 幂等、重试、退次、超时、退款

**幂等（防重复扣费）**

- 唯一键 `UNIQUE(user_id, request_id)`：同一次点击的重复提交（用户狂点、弱网重试、双端并发）只产生一个任务。
- `request_id` 由客户端"点击一次生成一个 UUID"；重试复用同一个，**换请求等于换任务**。
- 上游侧幂等：`upstream_job_id` 部分唯一索引 + 回调 CAS，重复回调不会产生第二个产物。

**扣费（v1.0 与 v2.0 语义一致：失败必退）**

| 阶段 | v1.0 | v2.0 |
|---|---|---|
| 提交 | 直接扣（`quota_state='committed'`） | **冻结**（`quota_state='held'`） |
| 成功 | 已是 committed | `held → committed` |
| 失败/超时/取消 | 不会发生 | `held → refunded`，写一条 `quota_ledger(reason='generate_refund')` |

> v2.0 需要一次**只加列**的 migration：`quota_account` 增加 `held`，`remaining` 生成列改为 `total_granted - used - held`。这是 v1.0 → v2.0 唯一的数据结构变更，且向前兼容（v1.0 的 `held` 恒为 0）。

**重试与退次**

| 错误类型 | 是否重试 | 说明 |
|---|---|---|
| 上游 5xx / 网络超时 / 限流 | ✅ 重试 | 退避 5s、30s；`max_attempts=3`（含首次） |
| 上游内容审核拒绝 | ❌ 不重试 | `UPSTREAM_REJECTED`，直接 failed + 退款，避免无效烧钱 |
| 参数非法 / 组合不存在 | ❌ 不重试 | 客户端错误 |
| 额度不足 | ❌ 不重试 | 提交阶段即拦 |
| 合成/转码/上传失败 | ✅ 重试 1 次 | 第 2 次仍失败 → `TRANSCODE_FAILED`，退款 |

- 退次数固定为 3（含首次），**不按用户等级变化**，避免"高端用户无限重试"把成本打爆。
- 同一任务内重试**不重复扣费**（`quota_state` 只在首次提交时置位），因此重试次数是纯成本项，必须设上限。

**超时（三层，缺一层就会挂死）**

| 层级 | 阈值 | 处理 |
|---|---|---|
| 排队超时 | 10 分钟 | `queued → expired`，退款，前端提示"当前排队较多，次数已退回" |
| 单次生成超时 | 180 秒 | 记一次失败，可重试则回 `queued` |
| 任务总超时 | 15 分钟 | 强制 `failed`，退款，告警 |
| worker 租约 | 60 秒不续 | 任务回收为 `queued`（`attempt` 已计） |
| 客户端订阅 | SSE 10 分钟 / 轮询 15 分钟 | 断开不是失败：任务继续跑，提示"稍后到「我的」查看" |

**失败的用户可见文案**：只给中性提示 + 内部 `error_code` 用于排查，**不暴露上游名字与原始报错**（既不专业，也会泄露供应链）。

#### 6.7.6 前端订阅：轮询与 SSE 读同一个接口

| 方案 | 何时用 | 实现要点 |
|---|---|---|
| 轮询 `GET /tasks/{id}` | **默认**，v1.0 只走这一条 | 1.5s 起，逐步退避到 5s；页面隐藏时暂停；终态即停 |
| SSE `GET /tasks/{id}/events` | v2.0 增强（长任务体验） | `text/event-stream`、事件 `state`/`progress`/`done`/`error`、15s 心跳、`Last-Event-ID` 断线重放、最长 10 分钟后转轮询 |
| 降级 | 微信/代理可能缓冲 SSE | 前端 3s 内未收到任何事件 → 自动切轮询（**必须有这条兜底**） |

**状态到文案的映射（前后端共用一张表，避免各写一套）**

| 归一态 | 内部状态 | 文案 | 进度 |
|---|---|---|---|
| pending | queued | 排队中，前面还有 N 位 | 0～10% |
| running | generating | 正在生成… | 10～70% |
| running | mixing | 正在合成音轨… | 70～90% |
| running | reviewing | 审核中… | 90～98% |
| succeeded | succeeded | 出片啦 | 100% |
| failed | failed / canceled / expired | 生成失败，次数已退回 | — |

#### 6.7.7 v1.0 与 v2.0 的差异只有一处：执行器

| 维度 | v1.0（自测版） | v2.0（实时生成版） | 前端是否改动 |
|---|---|---|---|
| 提交返回 `status` | `succeeded` | `queued` | ❌ 不改（按状态渲染） |
| `video` | 一定有值 | 未完成时为 `null` | ❌ 不改（已按可空处理） |
| `executor` | `catalog_hit` | `upstream` | ❌ 不改（内部字段，不下发） |
| worker | 不部署 | 部署（独立容器） | ❌ 不改 |
| 队列 | 无 | PG 表 + lease | ❌ 不改 |
| 扣费 | 立即扣 | 冻结 → 确认/退款 | ❌ 不改（`quota.remaining` 语义不变） |
| 作品唯一约束 | `(user_id, combo_id)` | 仅 `(user_id, request_id)` | ❌ 不改 |
| SSE | 占位 | 启用 | ❌ 不改（可选增强） |

### 6.8 v1.0 如何复用同一张任务表（命中即完成）

**一句话：v1.0 把"任务"在受理事务里直接写成终态，之后的读路径与 v2.0 完全一致。**

v1.0 一次视频提交的完整动作（与 §6.3 第 6 步对应）：

```
BEGIN
  1) SELECT ... FROM generation_task WHERE user_id=? AND request_id=?   -- 幂等命中则直接返回
  2) SELECT ... FROM look WHERE id=?                                    -- 必须 approved（原装为 NULL 跳过）
  3) SELECT ... FROM combo WHERE combo_key=?                            -- 必须 ready
  4) SELECT ... FROM generation WHERE user_id=? AND combo_id=?           -- 已有作品则返回
  5) UPDATE quota_account SET used=used+1 WHERE user_id=? AND used<total_granted  -- 0 行 → 402
  6) INSERT generation_task(status='succeeded', executor='catalog_hit',
                            quota_state='committed', attempt=0,
                            result_asset_id=?, queued_at=now(), finished_at=now())
  7) INSERT generation(task_id=..., video_asset_id=..., look_id=?, look_version=?, status='ready')
  8) INSERT quota_ledger(delta=-1, reason='generate', ref_id=task.id)
COMMIT
→ 用 task.result_asset_id 现签播放/下载 URL → 返回
```

**为什么这不算"两套架构"**

- 表相同、状态枚举相同、接口响应结构相同、错误码相同、幂等键相同。
- 唯一的差别是 `status` 直接是 `succeeded`，**前端拿到的就是一个"已完成的任务"**，走的是同一条"按状态渲染"的分支。
- `worker` 在 v1.0 只是"不启动的容器"，不是"不存在的能力"。

**契约冻结的三条硬约束（评审必查）**

1. **响应字段只增不改**：提交与查询必须返回 `task_id`、`status`、`progress`、`video?`、`error?`、`quota`，v1.0 不得省略"看起来没用"的字段。
2. **`video` 一律按可空设计**：v1.0 中它必有值，但前端与 TS 类型必须写成 `video?: Video`，否则 v2.0 第一次返回 `null` 就白屏。
3. **状态一律归一化后渲染**：前端不得出现对细分状态（`queued`/`generating`/`mixing`/`reviewing`）的判断，只允许判断 4 个归一态；新增状态只改映射表。

**v1.0 → v2.0 的切换清单（只动后端，不动前端）**

| # | 动作 | 影响面 |
|---|---|---|
| 1 | 配置 `GENERATION_MODE=catalog_hit` → `async` | 一处开关 |
| 2 | 提交逻辑分支：`async` 时写 `queued` + 冻结额度 + 返回（不再同步签名） | 一个函数 |
| 3 | 部署 worker 容器（`WORKER_CONCURRENCY` 按上游配额设） | 部署配置 |
| 4 | 打开上游适配层 + 回调端点 + 轮询器 | 新增模块 |
| 5 | migration：`quota_account.held`（只加列） | 向前兼容 |
| 6 | 去掉 `generation` 的 `(user_id, combo_id)` 唯一约束（改为只按 `request_id` 幂等） | 一条 DDL |
| 7 | 打开 SSE（可选） | 前端开关 |

> 迁移策略建议：**保留 combo 表与预生成链路**，作为"命中优先、未命中才实时生成"的缓存池。这样 v2.0 上线后，热门组合仍然毫秒级返回，冷门组合走异步——**最平滑、成本最优**，且随时可以一键回退到纯查表模式。

### 6.9 上游模型适配层与切换机制

> **定位**：这是"唯一允许出现第三方厂商字段"的隔离层。v1.0 只在离线生产脚本里使用；v2.0 由 worker 使用。接口先定义、实现只做一家，**上线前不接实时 API**（与 §2.2、附录 C 一致）。

#### 6.9.1 为什么要这一层

国内视频生成 API 的差异不是"参数名不同"，而是**能力模型不同**：有的只出 5s/10s 固定档、有的支持尾帧控制、有的没有回调、有的按秒计费、有的并发只有个位数。如果业务代码直接调厂商 SDK，换一家就要改提交逻辑、轮询逻辑、错误处理、时长裁剪、成本核算——单人维护撑不住第二次迁移。

**目标：换厂商 = 改一行配置 + 补一个实现文件，业务层与前端零改动。**

#### 6.9.2 统一 Provider 接口（5 个方法，缺一不可）

| 方法 | 入参 | 出参 | 职责与约束 |
|---|---|---|---|
| `capabilities()` | — | 能力描述（见下表） | 启动时探测一次并缓存；用于参数降级，**不让业务层猜** |
| `createTask(spec)` | 统一 `JobSpec` | `{ providerJobId, rawStatus }` | 提交即返回，禁止阻塞等待成片 |
| `getTask(providerJobId)` | 任务 ID | `{ status, progress, videoUrl?, errorCode?, raw }` | 轮询兜底的唯一入口 |
| `cancelTask(providerJobId)` | 任务 ID | `{ canceled }` | 不支持取消的厂商直接返回 `canceled:false`，**不抛错** |
| `parseCallback(headers, rawBody)` | 原始请求 | `{ providerJobId, status, eventId, videoUrl?, errorCode? }` | 自行完成验签、字段归一、幂等键提取；验签失败抛统一错误 |

**统一输入 `JobSpec`**（业务层只填这些，全部是"组合参数"）：

| 字段 | 说明 |
|---|---|
| `taskKind` | `tryon`（试穿，出静态图）/ `video`（出视频）。**同一个 `createTask` 方法承载两类任务，不新增方法** |
| `comboKey` | 视频任务为 `M01-O03-D02`，试穿任务为 `M01-O03`（仅用于日志与产物命名，不下发给厂商） |
| `subjectImage` | 模特参考图：由适配层从 `model_asset` 取（`full_body` 定身材姿态、`half_body` 定脸与上半身、`headshot` 做身份锚点），按 `capabilities` 选一张或组合，业务层不指定类型 |
| `outfitSources` | **试穿任务专用**：`outfit.source_image_urls`（多张"别人穿这件衣服"的图），由适配层按厂商要求挑 1～4 张并转成可访问 URL |
| `lookImage` | **视频任务专用**：该 look 的试穿图，作为首帧 / 角色锚点；默认 look 用模特封面 |
| `danceRef` | 舞蹈参考（视频或动作序列），含时长与帧率元信息 |
| `durationMs` / `aspect` / `seed` / `prompt` | 目标时长 3000～5000 / 固定 `9:16` / 可复现种子（不支持则忽略）/ 已模板化提示词（版本号随任务落库） |

> **试穿与视频的输入差异，全部在适配层消化**：业务层传"模特 + 服装"，适配层决定用哪几张图、按什么顺序喂给厂商；业务层传"look + 舞蹈"，适配层决定首帧怎么传。**上层永远不出现厂商的图参数字段名。**

**统一 `capabilities` 字段**：`maxDurationMs`、`durations`（支持的档位）、`resolutions`、`aspectRatios`、`supportsCallback`、`supportsCancel`、`concurrency`、`dailyQuota`、`billingUnit`（`per_call`/`per_second`/`per_clip`）。

> 约束：**接口方法数固定为 5**。新增厂商只能实现这 5 个，不允许为某家加"专属方法"——一旦开口子，隔离层就破了。

#### 6.9.3 统一状态与错误码映射

厂商原始状态千奇百怪（`submitted`/`processing`/`succeed`/`FAILED`/`queue_full`…），适配层必须映射到**我们已有的任务状态**（§6.7.2），业务层永远只看到我们的枚举。

| 统一状态 | 适配层判定 | 说明 |
|---|---|---|
| `queued` | 厂商排队中/未开始 | 计入排队超时（10 分钟） |
| `generating` | 厂商已开始生成 | 计入单次生成超时（180s） |
| `succeeded` | 有可下载产物 **且** 时长/分辨率合规 | 只认"能下载"，不认厂商的"完成"字样 |
| `failed` | 明确失败 | 必须带统一错误码 |
| `timeout` | 查询超时/无变化超过阈值 | 由适配层合成，厂商通常没有这个状态 |
| `canceled` | 取消成功 | 不支持取消的厂商不会返回 |

> `timeout` 是**适配层内部语义**，落到任务表时按场景拆分：生成阶段超时 → `failed` + `UPSTREAM_TIMEOUT`；排队阶段超时 → `expired`（见 §6.7.2）。这样任务状态机仍然只有一套枚举。

**统一错误码**（写入 `generation_task.error_code`）：

| 统一错误码 | 触发 | 可重试 | 是否跨厂商重试 |
|---|---|---|---|
| `UPSTREAM_TIMEOUT` | 查询超时、无进展 | ✅ | ✅ |
| `UPSTREAM_RATE_LIMITED` | 厂商限流/配额不足 | ✅ | ✅（换家） |
| `UPSTREAM_INTERNAL` | 厂商 5xx、未知错误 | ✅ | ✅ |
| `UPSTREAM_AUTH` | 凭证失效、签名错误 | ❌ | ✅（换家，且报警） |
| `UPSTREAM_INVALID_INPUT` | 参数不被接受（如时长档位） | ❌ | ❌（先修正适配层参数映射） |
| `UPSTREAM_CONTENT_BLOCKED` | 内容审核拒绝 | ❌ | ❌（换家也可能被拒，且重复计费） |
| `UPSTREAM_CANCELED` | 用户取消 | ❌ | ❌ |

**未知状态/未知错误一律映射到 `UPSTREAM_INTERNAL` + `generating`**，靠超时兜底，**绝不把"看不懂"当成"失败"**——否则一次字段变更就会把全量任务判死并批量退款。

#### 6.9.4 配置化、灰度与回滚

| 配置 | 作用 | 示例 |
|---|---|---|
| `GENERATION_PROVIDER` | 主厂商 | `kling` |
| `GENERATION_PROVIDER_FALLBACK` | 备厂商（可空） | `jimeng` |
| `PROVIDER_GRAY_RATIO` | 备厂商灰度比例 0～100 | `0`（v1.0）/ `10` / `50` |
| `PROVIDER_DISABLED` | 紧急禁用列表 | `kling` |

- **灰度分桶**：`bucket = hash(user_id + combo_key) % 100`，`bucket < ratio` 走备厂商。用**稳定哈希**，保证同一用户同一组合不会来回换厂商（换厂会带来画质跳变，用户会当成 bug）。
- **任务表落 `provider`**（`generation_task.upstream_provider` 已有）：每条任务可追溯到具体厂商与模型版本，成本与质量统计都靠它。
- **快速回滚**：`PROVIDER_GRAY_RATIO=0` 或把 `GENERATION_PROVIDER` 改回，**10 秒内生效**（配置热读，不发版、不重启）。已在途任务**按原厂商跑完、不迁移**——迁移等于重复计费。
- **v1.0 的用法**：同一套配置由离线生产脚本读取，`produce --provider=kling` 覆盖；批次记录写入 `production_item`，与在线共用一份成本口径。

#### 6.9.5 选型顺序与依据

| 顺序 | 厂商 | 定位 | 优先理由（需小样实测确认） |
|---|---|---|---|
| 1 | **可灵（Kling）** | 默认主厂商 | 人体/舞蹈动作连贯性与肢体完整性口碑最好；9:16 竖屏直出；国内合规主体清晰；API 文档与配额相对成熟 |
| 2 | **即梦（火山引擎）** | 备厂商 | 接入链路短、有火山既有账号体系、价格与配额弹性较好；作为可灵不可用时的第一替换 |
| 3 | **Vidu / 海螺（MiniMax）** | 第三备份 | 二者能力接近，**按小样实测结果二选一**：谁在"舞蹈动作还原度 + 人物一致性"上更好就选谁 |

**实测打分表（每家 3 条小样，同 prompt / 同 seed / 同参考素材）**

| 维度 | 权重 | 说明 |
|---|---|---|
| 动作还原度 | 30% | 与舞蹈模板的动作是否对得上 |
| 人物一致性 | 25% | 是否换脸、崩脸 |
| 服装还原 | 20% | 颜色/版型/图案是否走样 |
| 畸变率 | 15% | 手部、关节、穿模 |
| 时长/分辨率合规 | 5% | 能否稳定出 9:16 且 3～5s |
| 单条成本 | 5% | 折成"每条成品成本" |
| 平均耗时与失败率 | 0%（记录用） | 决定生产排期与超时阈值 |

> 结论：**v1.0 用可灵跑完 18 条**。若某条反复失败，允许**人工**用即梦跑这一条兜底（能拿到片就行，不要求当期就写出第二家实现）；但"可切换"的验收标准是 §6.9.9 的 mock + 接口，而不是"已经有两家实现在跑"。

#### 6.9.6 差异归一：业务层只传组合参数

| 差异维度 | 各家表现 | 适配层处理 |
|---|---|---|
| 素材输入格式 | URL / base64 / 需先上传到厂商 | 统一转成**时效足够长的签名 URL**；要求上传的由适配层先传后引用 |
| 参考视频规格 | 帧率、时长上限、编码、体积、是否允许带音轨 | 预转码成统一 profile（H.264、≤5s、≤10MB、24fps、**去音轨**） |
| 时长 | 固定 5s / 10s 档位，或仅支持指定区间 | 取**不小于目标时长的最近档位**生成，再裁到 `duration_ms`（与音轨对齐） |
| 分辨率/比例 | 720p、1080p、是否支持竖屏 | 统一出 1080×1920；不支持则取最接近档位裁切，**不做超源上采样** |
| 首帧/尾帧控制 | 部分支持 `image_tail` | 由 `capabilities` 声明，不支持时**静默忽略参数**，不报错 |
| 并发与配额 | QPS、并发任务数、日限额各不相同 | 适配层内置令牌桶 + 并发上限，超限**排队等待**，不向业务抛错 |
| 回调 | 有的没有、字段不同、签名算法不同 | `parseCallback` 归一；`supportsCallback=false` 时**强制轮询** |
| 计费单位 | 按次 / 按秒 / 按时长档 | 由 `capabilities.billingUnit` + 实际用量折算成"单条成本"，写入 attempt 台账 |
| 内容合规 | 部分厂商要求素材先过审 | 适配层预检，失败映射为 `UPSTREAM_CONTENT_BLOCKED` |
| 生成内容标识 | 国内要求 AI 生成内容标识 | 统一在转码阶段写入显式标识（见 §10.2 同类合规要求），不依赖厂商 |

**硬性规范**：厂商字段名（如 `model_name`、`image_tail`、`task_status`）**只允许出现在 `providers/` 目录内**。业务层、API 响应、前端、`catalog.yaml` 中出现即视为违规。

#### 6.9.7 主备切换与降级

**触发条件（满足任一即切备厂商或熔断）**

| 条件 | 阈值 | 动作 |
|---|---|---|
| 连续失败 | 5 分钟内 ≥3 次 `UPSTREAM_INTERNAL`/`UPSTREAM_TIMEOUT` | 熔断主厂商 5 分钟，期间全部走备 |
| 凭证/配额类错误 | 任意一次 `UPSTREAM_AUTH` / `UPSTREAM_RATE_LIMITED`（配额耗尽） | 立即切备 + 告警，不重试主厂商 |
| 耗时劣化 | P95 生成耗时 > 240s 持续 10 分钟 | 切备（体验优先） |
| 失败率 | 滚动 30 分钟失败率 > 20% 且样本 ≥20 | 告警，人工确认后切 |
| 全部不可用 | 主备均熔断 | 降级为"仅缓存命中"（v2.0）/ 直接返回 `503 UPSTREAM_UNAVAILABLE`（v1.0 不影响，离线生产暂停） |

**重试策略（与 §6.7.5 的退次规则合并计算，不叠加）**

1. 同一厂商内重试：退避 5s / 30s，占用 `attempt`。
2. 跨厂商重试：仅当错误属于"上游不可用"（`TIMEOUT`/`INTERNAL`/`RATE_LIMITED`/`AUTH`）且当前厂商退次用尽，切备厂商**最多 1 次**。
3. **总尝试次数上限仍为 3（含首次）**，跨厂商不额外加次数——否则一次故障可能产生 6 次计费。
4. `CONTENT_BLOCKED` / `INVALID_INPUT` **不跨厂商**。

**必备记录（attempt 级，缺了就没法做决策）**

| 字段 | 用途 |
|---|---|
| `provider` / `provider_model_version` | 归因到具体厂商与版本 |
| `attempt` / `started_at` / `finished_at` | 耗时 P50/P95 |
| `cost_note`（金额 + 计费单位） | 单条成本、按月预算（`UPSTREAM_MONTHLY_BUDGET`） |
| `result`（`ok`/`rejected`/`error`）+ `error_code` | 失败率与"哪家更稳" |
| `review_score`（离线挑片） | 质量对比，选型依据 |

> 这些字段在离线侧落在 `production_item`（已有），v2.0 在线侧复用同结构（命名 `task_attempt`），**口径完全一致**：一条成品的真实成本 = 该组合所有 attempt 成本之和 ÷ 通过挑片条数。

#### 6.9.8 接入清单（每家必填，接入前逐项确认）

| 项 | 可灵 | 即梦 | 第三家（Vidu / 海螺） |
|---|---|---|---|
| 主体与资质 | 企业实名、内容安全承诺 | 同左 | 同左 |
| 凭证类型 | AK/SK 或 API Key（[待填]） | [待填] | [待填] |
| 签名方式 | [待填]（HMAC / Bearer） | [待填] | [待填] |
| 创建/查询/取消端点 | [待填] | [待填] | [待填] |
| 回调支持 | [待填]（是否支持、URL、验签算法、重推策略） | [待填] | [待填] |
| 沙箱/免费额度 | [待填] | [待填] | [待填] |
| 初始并发/日配额 | [待填]（决定 `WORKER_CONCURRENCY`） | [待填] | [待填] |
| 计费与结算 | [待填]（单价、按次/按秒、发票） | [待填] | [待填] |
| 能力限制 | [待填]（时长档位、分辨率、参考视频规格、水印） | [待填] | [待填] |
| 合规要求 | AI 生成内容标识、素材审核、留存期限 | 同左 | 同左 |

> 这张表是**接入前的准入检查**：任何一项填不出来，就不具备"可切换"资格——没验签方案的回调等于没有回调，没配额数字的并发等于随时被打回。

#### 6.9.9 v1.0 与 v2.0 的落地边界

| 项 | v1.0（自测版） | v2.0（实时生成版） |
|---|---|---|
| 接口定义 | ✅ **完整定义**（5 方法 + JobSpec + capabilities + 错误码） | 不变 |
| 实现数量 | **1 家（可灵）+ 1 个 mock** | 可灵 + 即梦 + 第三家 |
| 使用位置 | 仅离线生产脚本（`produce --provider`） | worker（在线实时） |
| 凭证下发 | **只存在于生产机**，API 容器不加载 | worker 容器持有（API 仍不持有） |
| 回调端点 | ❌ 不实现 | ✅ `/internal/upstream/callback` |
| 灰度/熔断 | ❌ 不启用（`PROVIDER_GRAY_RATIO=0`） | ✅ 启用 |
| 实时 API 调用 | ❌ **明确不接**（运行时零上游，见 §1.3 C2） | ✅ |

**v1.0 必须交付的两样东西**：

1. `providers/kling` 的真实实现（离线跑 18 条要用）。
2. **`providers/mock`**：按接口契约返回一条本地测试视频，可配置延迟/失败/超时。它的价值是把 v2.0 的完整链路（提交 → queued → generating → mixing → succeeded / failed → 退款）**在没有上游的情况下先跑通**，这样 v2.0 上线时只剩"换实现"。

> 一句话：**v1.0 不接实时 API，但把"接"的插槽焊好、并用 mock 验证过插槽是通的。** 这是"不接"与"没准备"的区别。

---

## 7. 技术选型建议与对比

**第一优先级：单人维护成本**（部署复杂度 > 生态熟悉度 > 性能 > 时髦度）。性能在这个量级完全不是瓶颈，任何主流选型都过剩。

### 7.1 前端

**定位：PC 优先（桌面浏览器为主），同一套代码响应式兼容手机。** 理由：这个产品的核心动作是"选三步 + 反复回看预览 + 下载"，桌面的大画布与多栏信息密度更合适；手机端保留完整可用性，但不作为首版主要场景。

| 方案 | 优点 | 缺点（单人视角） | 结论 |
|---|---|---|---|
| **Vue 3 + Vite + Element Plus（桌面优先 + 响应式）** | 桌面组件与 24 栅格成熟、内置断点变量、表单/弹窗/抽屉心智负担低；中文文档最全；纯静态产物可直接托管 CDN；同一套 DOM 用 CSS Grid 重排即可覆盖手机 | C 端视觉需少量主题定制（覆盖 CSS 变量）；移动端组件比 Vant 粗 | ✅ **推荐** |
| Vue 3 + Vant（移动优先） | 手机组件最贴合 | 桌面端双栏/三栏要大量自定义布局，反而更费工 | 备选：若将来重心回到手机 |
| React + Ant Design | 桌面组件生态强、设计语言接近 | 与本项目"TS 全栈共享类型"的收益不如 Vue 顺手；SSR 无收益 | 备选 |
| 原生 HTML/JS | 依赖最少 | 三步联动状态、主题、断点重排都要手写，维护更累 | 不建议 |
| Taro / uni-app（Vue3） | 将来可一套代码出小程序 | 首版多一层编译与兼容坑 | 备选：仅当 3 个月内必须上小程序再评估 |

推荐理由补充：三步选择的本质是"一个受控状态机 + 一个可用集合的联动禁用"，Vue 的响应式写这个最省代码；Element Plus 的栅格与断点变量直接驱动布局，**不需要为桌面和手机写两套页面**。

**断点策略（一套 DOM + CSS 重排，禁止双份页面）**

| 断点 | 布局 | 说明 |
|---|---|---|
| ≥1440px（xl） | **三栏** | 左：模特 + 服装；中：9:16 播放器；右：舞蹈列表 + 生成按钮 + 剩余次数 |
| 1024–1439px（lg） | **双栏** | 左：选择区（模特 / 服装 / 舞蹈 分组纵向排布）；右：粘性预览 + 生成 CTA |
| 768–1023px（md） | 单栏两段式 | 预览吸顶小窗 + 下方选择区，卡片两列 |
| <768px（sm / xs） | **手机堆叠** | 步骤条 + 单列卡片，预览进入独立结果页（全屏 9:16） |

实现约定：

- 断点只在**一处**定义（CSS 变量 + `@media`，与 Element Plus 的 `sm/md/lg/xl` 对齐），组件内不散落魔法数字。
- 布局差异**只体现在容器与栅格**：选择卡片、播放器、作品项都是同一个组件；禁止 `if (isMobile) return <MobilePage/>` 这类双份实现。
- 服务端不感知断点：**接口完全不变**，不做 SSR、不做 UA 分流、不做服务端渲染适配。
- 桌面优先 ≠ 只支持桌面：<768 必须可用，且功能不裁剪（只是布局堆叠）。

**桌面端布局对本产品三处功能的影响（仅前端，接口不变）**

| 功能 | 桌面（≥1024） | 手机（<768） | 接口影响 |
|---|---|---|---|
| 播放器 | 9:16 竖屏画框，`max-height: calc(100vh - 160px)`，居中 + 深色背景，`aspect-ratio: 9/16` + `object-fit: contain`（**不拉伸**）；右侧栏 `position: sticky`；支持空格播放/暂停、`Esc` 退出全屏；`preload="metadata"` + `poster` 首帧 | 全屏结果页，封面 + 播放大按钮，用户手势起播 | 无（同一条 mp4 + 签名 URL） |
| 下载 | 原生 `<a download>` 直接保存，文件名带 combo_key；**不需要**任何引导文案；可另提供"复制链接" | 微信内不支持 `<a download>`，保留"长按保存 / 在浏览器打开"引导 | 无（仍是 302 → 签名 URL） |
| 作品网格 | 4～5 列 `grid-template-columns: repeat(auto-fill, minmax(200px, 1fr))`，hover 显示播放/下载角标，滚动加载（沿用游标分页） | 2 列，点进详情页操作 | 无（`/me/works` 游标分页） |
| **试穿确认** | 预览区先呈现**试穿图**（竖版静图）+ 底部"换一套 / 就这样，生成视频"双按钮；生成视频后同一区域原地切换为播放器（不跳页） | 试穿图与按钮占满结果页，确认后进入视频等待/播放 | 无（`POST /looks` → `/confirm` → `/videos`） |
| 其他 | 键盘可达（Tab 顺序、焦点环）、hover/focus 态、鼠标滚轮浏览；不做右键菜单 | 触摸目标 ≥44px，不依赖 hover | — |

> 一个容易忽略的点：桌面大屏会把 9:16 视频放得很大，**不要为了"填满"而上采样**——源片就是 1080×1920，容器自适应即可，否则用户会误判"画质差"。

**渲染与播放注意**（比框架更重要）：

- 视频用原生 `<video playsinline webkit-playsinline x5-playsinline>`，**不要**引第三方播放器库。
- 桌面 Chrome/Edge 与移动端**都**默认拦截带声音的自动播放：结果页先显示封面 + 播放大按钮，用户点击后在手势内 `play()`，避免"黑屏 = 生成失败"的误判。
- 下载：桌面 `<a download>` 可用；微信内置浏览器不支持，保留"右上角 → 在浏览器打开 / 长按保存"引导——这是平台限制，要写进产品文案。

**前端验收矩阵**：桌面 Chrome/Edge（1280、1440、1920）+ Safari（≥1024）；手机 iOS Safari、Android Chrome（375、390）；平板 768。每个断点验：三步联动可用、预览可播、下载可用、作品网格不溢出。

### 7.2 后端语言 / 框架

| 方案 | 优点 | 缺点 | 结论 |
|---|---|---|---|
| **TypeScript + Fastify** | 与前端同语言、类型可共享（combo_key、错误码、DTO 一份定义）；启动快、内存低；生态足够 | 需要自己定分层（无强约定） | ✅ **推荐** |
| NestJS | 结构规范、DI、装饰器 | 对 10 个接口的 MVP 偏重，模板代码多 | 备选（团队变大再用） |
| Python + FastAPI | 生产脚本（ffmpeg、图像处理）顺手；自动文档 | 前后端双语言，DTO 要写两遍，最容易出"字段名不一致"的低级问题 | 备选（若你更熟 Python，可全栈 Python，代价是多一份类型同步） |
| Go | 性能与部署极简（单二进制） | 开发效率低于 TS/Py，单人写业务偏慢 | 不必要 |

**关键论据**：这个项目的"重活"是离线脚本（枚举、调上游、ffmpeg、上传、入库），"轻活"是在线查表。用 TS 可以让**在线接口和离线脚本共用一套数据访问层与类型定义**，18 个组合的枚举逻辑只写一次。这是单人维护最大的省力点。

### 7.3 数据库

| 方案 | 优点 | 缺点 | 结论 |
|---|---|---|---|
| **PostgreSQL 15（云 RDS）** | 生成列、部分唯一索引、`jsonb`（审计 before/after）、CHECK 约束、事务强 | 国内云 MySQL 优惠活动更多 | ✅ **推荐** |
| MySQL 8 | 国内最普及、便宜、运维资料多 | 部分唯一索引缺失（需用触发器/应用层兜）、JSON 能力稍弱 | 完全可接受，属并列备选 |

本项目用到的两个"非它不可"的特性：`remaining` 生成列 + `UNIQUE(combo_id) WHERE status='active'` 部分唯一索引。MySQL 需绕路实现，PG 直接写。数据量：18 组合、内测数百用户、数千生成记录——**单实例、无分区、无读写分离**。

### 7.4 缓存 / 队列

| 组件 | 首版 | 理由 | 何时引入 |
|---|---|---|---|
| Redis | ❌ 不引入 | 唯一需求是额度原子扣减，PG 条件更新已解决；目录缓存放进程内 60s 足够；多一个组件就多一个故障点与一份运维 | 需要**跨实例共享缓存**或分布式限流时才引入；v2.0 的任务队列用 PG 表 + `SKIP LOCKED`，**仍不需要 Redis** |
| 消息队列（MQ） | ❌ 不引入 | v1.0 是"命中即完成"；v2.0 的队列直接用 `generation_task` 表（见 §6.7.4），日均百级任务用不上 MQ | 任务量到**千级/日**或需要多消费者分区时才评估 |

### 7.5 对象存储 / CDN

| 方案 | 优点 | 结论 |
|---|---|---|
| **阿里云 OSS + CDN** | 文档最全、CDN URL 鉴权（Type A）成熟稳定、与备案/短信/日志同生态、控制台一站管理 | ✅ **推荐** |
| 腾讯云 COS + CDN | 能力对等，微信生态更近 | 并列备选，按已有账号/优惠选 |
| 七牛 / 又拍 | 便宜、配置简单 | 备选；生态整合弱一些 |

配置要点：
- Bucket **私有**；播放/下载一律走签名。CDN 开启 **URL 鉴权 Type A**（`auth_key = md5(path-timestamp-rand-uid-key)`），TTL 2h；同时在 CDN 上配置**过滤参数（忽略 `auth_key`/`timestamp` 等鉴权参数）**，让边缘按**路径**缓存——不做这一步，每次新签名的 URL 都是新的缓存键，命中率归零、延迟与回源流量双炸，这是实操中最容易踩的坑。
- **不要用 OSS 原生签名参数直连 CDN**（签名参与缓存键，同样击穿缓存），统一由 CDN 鉴权、以私有回源。
- 防盗链：Referer 白名单（自己的域名 + 空 Referer 允许，兼顾微信）；不追求绝对防下载（3 秒视频的 DRM 成本远超收益）。
- 回源流量与 CDN 流量分开计费，命中率高时回源几乎为 0。
- 首版总量 18×~2MB ≈ 36MB，存储费可忽略（§9）。

### 7.6 任务脚本与上游

| 项 | 推荐 | 理由 |
|---|---|---|
| 脚本语言 | Node + `tsx` 直接跑 TS，复用后端的 DB 层与类型 | 一套语言、一套模型 |
| 并发控制 | `p-limit`（并发 2～3）+ 手写指数退避 | 不需要 BullMQ/Celery |
| 断点续跑 | JSONL 追加日志 + 启动时读取跳过 | 最简单可靠，断电也不丢进度 |
| 媒体处理 | **ffmpeg / ffprobe**（系统包，脚本调用） | 行业标准，无替代必要 |
| 上游供应商 | 可灵优先、即梦次之、Vidu/海螺备选（**接口定义与切换机制见 §6.9**） | 首版不锁死厂商：适配层统一 5 个方法，换厂商只改配置 + 一个实现文件 |
| 调度 | 手动执行（`pnpm produce --batch=2026w52`），配 `screen`/`nohup` | 单人、低频，不需要 Airflow/cron 集群 |

> 上游选型评估维度（试跑时打分）：出片质量稳定性、单条价格、是否支持 9:16 直出、是否支持指定动作/舞蹈参考、并发配额、失败是否退费、是否带水印、国内访问速度与合规资质。

### 7.7 推荐组合（最终）

```
前端：Vue 3 + Vite + Element Plus + TypeScript   PC 优先 + 响应式，静态产物 → CDN
后端：Node 22 + TypeScript + Fastify + Prisma    Docker 单容器 → ECS
数据库：PostgreSQL 15（云 RDS 基础版）            每日 pg_dump 到 OSS
存储：阿里云 OSS（私有）+ CDN（URL 鉴权 Type A）
脚本：同仓库 scripts/ 目录，tsx + ffmpeg + p-limit
部署：1 台 ECS 2C4G + Docker Compose（nginx + api）
监控：云监控 + SLS 日志 + 1 分钟拨测 + 钉钉告警
仓库：单仓（apps/web、apps/api、scripts、catalog.yaml、docs）
```

**为什么"单仓"很重要**：`catalog.yaml`、类型定义、组合 key 规则、脚本、接口同处一仓，单人改素材时不需要在多个项目间跳转，也不会出现前后端字段漂移。

---

## 8. 部署与上线

### 8.1 云与环境

| 环境 | 用途 | 构成 | 数据 |
|---|---|---|---|
| `local` | 开发 | 本地 Node + Docker 起 PG，OSS 用测试 Bucket | 假数据 + 少量真片 |
| `prod` | 内测/对外 | ECS（nginx + api 容器）+ RDS + OSS + CDN | 真实数据 |

单人 MVP **只需 2 套环境**。只有在"上线前想完整演练一遍"时，才在**同一台 ECS** 上加第二个容器 + 独立数据库（`staging`），复用机器，不额外花钱；**不做独立预发集群**。

地域选择：华东1（杭州）或华北2（北京），与备案主体所在地无关，选离主要用户近、CDN 覆盖好的即可。

### 8.2 域名、备案与 HTTPS（关键路径，第一天启动）

**备案是唯一不能压缩时间的环节，必须最先动手。**

| 步骤 | 内容 | 周期 | 备注 |
|---|---|---|---|
| 1 | 域名注册 + 实名认证 | 1～2 天 | `.com`/`.cn` 均可；实名未通过不能备案 |
| 2 | 购买内地云服务器（≥3 个月，备案需要） | 即时 | 备案要求服务器在对应云厂商 |
| 3 | 主体备案（企业或个人） | **7～20 个工作日** | 企业需营业执照；个人备案部分省份限制"视频类"网站，**强烈建议用企业主体**，否则可能被驳回 |
| 4 | 网站备案（域名 + 网站名称 + 服务内容） | 含在 3 内 | 服务内容填"其他/工具类"，**避免选"视频/直播/文化"**，会触发前置审批（网络文化经营许可证），个人根本办不下来 |
| 5 | 公安联网备案 | 上线后 30 日内 | 备案通过后补办 |
| 6 | CDN 加速域名备案 | 复用主域备案 | `media.` 子域同样需备案 |
| 7 | HTTPS 证书 | 即时 | 免费 DV 证书（云厂商或 Let's Encrypt），`acme.sh` 定时续期；CDN 侧证书单独配置 |

**备案期的风险与备选**：
- 不能用"未备案域名 + 内地 CDN/ECS 80/443"对外，会被拦截或断服。
- 临时方案：香港/新加坡节点 + 未备案域名，**能跑但有明显代价**（国内访问慢、微信内可能提示风险域名、随时可能被限制）。只建议作为"研发自测"，不用于真实内测用户。
- 因此**第 1 天就提交备案**，研发与之并行，是最省总时长的安排。

**HTTPS 配置要点**：Nginx 443 + TLS1.2/1.3、`HSTS`（上线稳定后再开，先短 `max-age`）、HTTP 强制跳转、`X-Content-Type-Options`、`Referrer-Policy`；CDN 侧同样强制 HTTPS（回源也可选 HTTPS）。

### 8.3 配置管理

| 类别 | 做法 |
|---|---|
| 应用配置 | `.env`（本地）/ 云"参数管理/凭据管家"注入环境变量（生产）。**不入 Git，不进镜像** |
| 密钥 | JWT 密钥、OSS AK/SK、CDN 鉴权 Key、短信 Key、DB 密码；生产用 RAM 子账号最小权限（仅 `oss:PutObject/GetObject`） |
| 素材清单 | `catalog.yaml` 在仓库、随代码评审；DB 为运行时权威 |
| 运营参数 | 新人额度、限流阈值、维护开关、`AUTH_PHONE_REQUIRED` 走配置表或环境变量，**改参数不发版** |
| 镜像 | 构建产物打 `git-sha` 标签，保留最近 3 个版本用于回滚 |

### 8.4 基础安全与权限

| 面 | 措施（首版够用即可） |
|---|---|
| 网络 | 安全组只开 80/443；SSH 22 仅限固定 IP 或走云助手；RDS 只允许 ECS 内网访问，不开公网 |
| 应用 | JWT 本地验签；所有查询走 ORM/参数化；入参 schema 校验（combo_key 白名单正则）；CORS 仅允许自己域名；接口限流 |
| 数据 | 手机号脱敏展示（`138****1234`）；日志禁止打印 token/手机号全文；备份桶私有 |
| 媒体 | 私有 Bucket + CDN 鉴权 URL（TTL 2h）；Referer 白名单；不提供永久直链 |
| 运维 | 容器非 root；镜像基础版精简；依赖每月 `audit` 一次；关闭 ECS 上无关端口与服务 |
| 账号 | 云账号开 MFA；RAM 子账号按职责划分；生产数据库账号不使用超级用户 |

> 不做：WAF 企业版、堡垒机、等保测评（内测阶段成本不匹配，但要清楚这是"暂时不做"而非"不需要"）。

### 8.5 备份与回滚

| 对象 | 备份 | 频率/保留 | 恢复 |
|---|---|---|---|
| 数据库 | RDS 自动备份 + 每日 `pg_dump` 到 OSS `backups/` | 自动 7 天 / 逻辑备份 30 天 | 恢复到新实例（15 分钟内）；**每季度演练一次** |
| 成品视频 | OSS 开版本控制；`archive/` 存备用片 | 保留最近 2 个版本 | `combo.current_asset_id` 指回旧 asset 即可回滚（秒级） |
| 原始素材 | 本地生产机 + OSS `archive/raw/`（低频存储） | 长期 | 重跑流水线的唯一依据，**不能只存一份** |
| 代码/配置 | Git 远端 + 镜像仓库 | 永久 | 重新部署 |
| 证书 | `acme.sh` 自动续期 | — | 手动重签 |

**三类回滚预案**

1. **代码回滚**：切回上一个镜像 tag，`docker compose up -d`（1 分钟）。前提：数据库 migration 必须**向后兼容**（只加字段/加表，不删不改类型），否则回滚会炸。
2. **数据回滚**：误操作（如批量下线组合、错发额度）→ 用审计日志定位 → 按 `audit_log.before` 反向修；额度错误用 `admin_refund` 流水冲正（不改历史数字）。
3. **业务回滚（最重要）**：某条片子有问题 → `combo.status='offline'` 一条 SQL（脚本化），前台立即隐藏该 look×舞蹈，**其余 17 条不受影响**；若坏在试穿图上，则把该 `look` 置 `failed`，它下面 3 条视频一起置灰（其余 look 照常）。这是预生成模式最优雅的地方：**故障域被限制在单个组合（或单个 look）内**。

### 8.6 上线步骤（一次跑完的清单）

1. 域名解析就绪（`www` → ECS，`static`/`media` → CDN），证书生效
2. 备案通过、页面底部放备案号并链接工信部
3. RDS 建库、跑 migration、导入 catalog、创建邀请码
4. 5 个 look 已 `approved`、18 条成品已 ready（§5.5 清单全绿）
5. 部署 api + nginx，`/healthz` 200
6. 静态页上传 CDN，首页可打开
7. 用测试账号走完：登录 → 选三步 → 生成 → 播放 → 下载 → 我的 → 额度变化
8. 回归：桌面 Chrome/Edge（1280/1440/1920）+ Safari（≥1024）；手机 iOS Safari / Android Chrome（375/390）
9. 开监控告警（5xx、拨测、覆盖率巡检、备份成功）
10. 发 5～10 个邀请码灰度，观察 24h 无异常后放量

---

## 9. 成本结构

> 所有云单价均为**量级参考**，以官网当期价格为准；上游单价标注 **[待填]**，由试跑后填入。

### 9.1 一次性生产成本（18 条）

**公式**

```
C_once = N_calls × P_upstream  +  N_tryon × P_tryon  +  C_labor  +  C_storage_once

N_calls      = Σ_combos (1 + r) = 18 × (1 + r)          // 视频调用
N_tryon      = Σ_looks (1 + r_t) = 5 × (1 + r_t)         // 试穿调用（r_t ≈ 0.5）
P_upstream   = 上游单条视频单价 [待填]
P_tryon      = 上游单张试穿图单价 [待填]（通常远低于视频）
r            = 失败重跑率（返工率），首轮按 0.3～0.6 估，取 0.5
C_labor      = 试穿确认人工 + 挑片人工 + 返工人工（按人时折算，内部成本）
C_storage_once ≈ (36MB 视频 + ~1MB 试穿图) × 存储单价 ≈ 可忽略
```

**代入（r=0.5）**

| 项 | 数量 | 单价 | 小计 |
|---|---|---|---|
| 上游视频调用 | 18 × 1.5 = **27 次** | **[待填]** | 27 × [待填] |
| 上游试穿调用 | 5 × 1.5 ≈ **8 次** | **[待填]**（通常 < 视频单价的 1/3） | 8 × [待填] |
| 人工确认试穿图 | 5 张 × 2～3 分钟 ≈ **0.25 人时/轮** | 内部折算 | — |
| 人工挑片 | 18 条 × 3～5 分钟 ≈ **1.2 人时/轮**，按 1.5 轮 ≈ 2 人时 | 内部折算 | — |
| 音轨合成 + 转码 | 脚本自动，本地机器 18 × ~10s ≈ 3 分钟 | 0 | 0 |
| 存储（首个完整版本） | 37MB | 约 0.12 元/GB/月 | **< 0.01 元/月** |

> 若上游按"秒"计费（如 0.5～2 元/秒），单条 4 秒即 2～8 元，27 次约 **54～216 元**；若按次计费（如 1～5 元/次），27 次约 **27～135 元**。试穿图通常按张计费（[待填]），8 次约几十元。**量级不变：百元以内到数百元，一次性，可忽略**。真正的成本是"人工挑片 + 返工等待"，不是钱。

### 9.2 边际成本（播放 / 下载）

**公式**

```
C_play   = size_GB × P_cdn_traffic  +  back_to_origin_prob × size_GB × P_origin_traffic
C_download = 同上（下载同样走 CDN）
size_GB   ≈ 2MB / 1024 ≈ 0.00195 GB（4 秒 / CRF22 / 1080×1920）
P_cdn_traffic ≈ 0.2 元/GB（内地，阶梯，以官网为准）
back_to_origin_prob ≈ 0（36 个对象，边缘必然全缓存）
```

| 场景 | 流量 | 成本 |
|---|---|---|
| 单次完整播放 | 0.00195 GB | **≈ 0.0004 元（0.04 分）** |
| 1000 次播放 | ≈ 1.95 GB | ≈ 0.39 元 |
| 1 万次播放 | ≈ 19.5 GB | ≈ 3.9 元 |
| 500 内测用户 × 人均播放 10 次 | ≈ 9.8 GB | **≈ 2 元** |

**结论：播放与下载的边际成本可以按"忽略不计"处理。** 18 个文件总共 36MB，CDN 边缘命中率接近 100%，回源流量近似为 0；即使内测期总播放 10 万次，流量费也在几十元量级。**成本结构与实时生成完全不同——这是预生成最大的商业优势：边际成本随使用量线性增长但极其平缓，且没有上游按次计费的风险敞口。**

### 9.3 固定运营成本（月度，量级参考）

| 项 | 规格 | 月成本量级 |
|---|---|---|
| ECS | 2C4G，包年 | 100～250 元 |
| RDS PostgreSQL | 2C4G 基础版 | 150～400 元 |
| OSS 存储 | 36MB + 备份 | < 5 元 |
| CDN 流量 | 内测期 10～100GB | 5～25 元 |
| 短信 | 0.04～0.05 元/条，内测 200 条 | 10 元 |
| 域名 + 证书 | 域名 50～80 元/年，证书免费 | < 10 元 |
| 日志/监控 | 基础版 | 0～30 元 |
| **合计** | | **约 300～700 元/月** |

> 若改用"函数计算 + Serverless 数据库"可再降，但会增加调试成本，**不推荐给单人维护的首版**。省 200 元/月换来的不确定性不划算。

### 9.4 成本曲线与决策含义

| 用户量 | 上游成本 | 播放成本 | 结论 |
|---|---|---|---|
| 50 人内测 | 0（已预生成） | < 0.5 元 | 近乎零边际 |
| 1 万人 | 0 | 约 39 元/月（人均 10 次 = 10 万次播放） | 仍近乎零 |
| 10 万人 | 0 | 约 390 元/月（100 万次播放） | 仍可忽略，**但素材会被玩腻** |
| 素材扩到 55 条 | 一次性约 3 倍 | 存储仍 < 0.1 元 | 瓶颈是**人工挑片**与**上游返工**，不是钱 |

**因此成本决策的重点不在"省钱"，而在"要不要为新鲜感持续投上游生产"**——这直接引出 §5.6 的实时化触发条件。

---

## 10. 风险与备选

### 10.1 上游模型不稳定

| 风险 | 影响 | 概率 | 应对 |
|---|---|---|---|
| 上游出片质量波动（同一参数不同批次差异大） | 挑片淘汰率升高，返工成本翻倍 | 高 | 参数快照 + 每组合多跑 2～3 个变体（seed/prompt 微调）；挑片标准固定；保留备用片 |
| 上游服务不可用/长时间排队 | 生产卡住，上线延期 | 中 | **关键：不影响已上线内容**（预生成天然隔离）；脚本可中断续跑；上线前预留 3～5 天缓冲 |
| 上游涨价/停服/合规变更 | 追加素材成本不可控 | 中 | 脚本做 **provider 适配层**，保留 2 家备选；素材与参数快照入库，可迁移重跑 |
| 上游封禁账号/内容审核不通过 | 某类舞蹈跑不出来 | 低 | 备用厂商；必要时调整动作幅度/服装 |

**核心缓解措施**：**已上线的 18 条与上游彻底解耦**——上游明天倒闭，产品明天照常跑。这是预生成架构最重要的风险隔离。

### 10.2 音轨授权（法务风险，优先级高于技术）

| 风险 | 后果 | 应对 |
|---|---|---|
| 舞蹈模板自带音轨为未授权商业音乐 | 侵权投诉、平台下架、微信域名拦截 | **首版只用**：自录/自制、已购买商用授权、明确 CC0/免版税曲库。`dance.audio_rights` 字段强制填写依据，凭证归档 |
| 音乐在短视频平台被识别为版权内容 | 用户下载后二次发布被限流/下架 | 产品文案提示"仅供个人娱乐"；优先选无版权识别风险的曲目 |
| 将来用户要求"换 BGM" | 触发新需求与版权面扩大 | 明确不做（已定边界）；若要做，只接已授权曲库 |

**硬性要求**：上线前必须有一份"音轨来源与授权说明"清单（谁授权、期限、范围），否则不予发布。这是唯一可能让整个产品下架的风险，不能靠技术解决。

### 10.3 素材追加

| 风险 | 应对 |
|---|---|
| 组合数乘积膨胀（5 衣 3 舞 = 18；10 衣 5 舞 = 55） | 扩张前用 §5.4 公式算 Δ 与人工；设"单次上新 ≤ 15 条"的软上限 |
| 追加期间新旧素材并存，前台出现"半新半旧" | 用 `status` 控制：新组合 ready 才 `active`；服装/舞蹈先 `draft`，整批就绪后一次性 `active`（**原子发布**） |
| 换图/换片导致旧链接失效 | `video_asset` 版本化 + 旧版保留 2 版；`combo.current_asset_id` 切换 |
| 已分享的作品突然不可用 | 已生成的 `generation` 快照了 `video_asset_id`，即使 combo 下线，历史作品仍可播放（**除非主动清理资产**） |

### 10.4 存储成本

| 风险 | 现实 | 应对 |
|---|---|---|
| 视频越存越多 | 18 条 = 36MB；即使 200 条 + 2 版本 = 800MB，月成本 < 0.1 元 | 无需优化 |
| 备份无限增长 | `pg_dump` 30 天，每月几十 MB | 生命周期规则自动转低频/删除 |
| 冷数据 | 原始素材占用最大 | `archive/` 转低频存储，3 个月后转归档 |

**结论：存储成本在首版完全不构成风险，不必为它做任何架构设计。**

### 10.5 其他风险（简要）

| 风险 | 应对 |
|---|---|
| 微信内域名被拦（未备案/被举报/诱导分享） | 备案合规、不做诱导分享文案、准备备用域名 |
| iOS 无法下载视频 | 产品文案引导"长按保存"；技术上不做强行破解 |
| 用户觉得"只有 18 种"太少 | 首版定位内测验证；用文案管理预期（"首批素材"） |
| 单人 bus factor | 文档化（本文 + README + 运维手册）、一键部署脚本、密钥托管在云上并有恢复流程 |
| 额度被刷 | 邀请制 + 单用户幂等（同组合只扣一次）+ 限流，实际"刷"的收益极低（18 条固定的） |

---

## 11. 里程碑与工作量估算

### 11.1 排期（单人，含缓冲）

| 阶段 | 内容 | 人日 | 周次 | 依赖 |
|---|---|---|---|---|
| M0 立项准备 | 域名注册、**提交备案**、云资源开通 | 0.5 | W1 | — |
| M1 素材与上游验证 | `catalog.yaml` 定稿；上游选型 + **3 条小样试跑** + 挑片标准定稿 | 2 | W1 | 设计师给素材 |
| M2 数据与脚本底座 | 建库、migration、种子、`sync-catalog`、组合枚举 + 差集 | 2 | W1～W2 | M1 |
| M3 核心接口 | 鉴权/邀请码/额度、catalog、**试穿接口（looks）**、**视频任务受理与状态机（v1.0 命中即完成）**、详情、下载、我的、错误码 | 4.5 | W2 | M2 |
| M4 前端单页 | 三步选择联动、**试穿图确认态**、结果页/播放器、下载引导、我的、空态/额度不足 | 4.5 | W2～W3 | M3（可用 mock 先行 1 天） |
| M5 生产流水线 | 试穿跑批与确认、视频批量调上游、断点续跑、挑片表、音轨合成、转码、上传、入库、校验、两级覆盖率报告 | 3 | W3～W4 | M2 |
| M6 全量生产 | **5 个 look 先跑 + 人工确认**，再跑 18 条视频 + 挑片 + 返工（含等待上游） | 2.5 | W4 | M5 |
| M7 部署上线 | ECS/Docker/Nginx/CDN/证书、监控告警、备份、拨测 | 2 | W4～W5 | M3、M4 |
| M8 验收灰度 | 真机全量验收、5～10 人灰度、修复 | 2 | W5 | 全部 |
| 合计 | | **约 22.5 人日** | **约 4.5 周（含 2～3 天缓冲 ≈ 5 周）** | |

> 按每周 5 人日计算，22.5 人日 ≈ 4.5 周；实际排期按 5 周留缓冲，因为 M6/M7 会被上游等待和真机验收的不确定性拉长。其中约 0.5 人日是 v1.0 就按异步契约实现任务表与状态归一化的成本（见 §6.7.1），另约 1 人日是试穿阶段（表、接口、确认态）的成本。

### 11.2 关键路径

```
备案（7～20 工作日）  ───────────────────────────────┐
                                                     ├── 上线（取最晚完成者）
研发（22.5 人日 ≈ 4.5 周）────────────────────────┤
上游试穿确认 + 出片 + 挑片返工（不可控，预留 3～5 天）┘
```

- **备案与研发并行**，任何一方拖后腿都会顺延上线。
- **不可压缩的三件事**：备案（政策）、上游出片质量（运气）、人工挑片（体力）。
- **可压缩的**：前端（先出简版）、监控（只保留 5xx + 拨测）、备份（先用 RDS 自动备份）。

### 11.3 里程碑验收标准（Go/No-Go）

| 里程碑 | 通过标准 |
|---|---|
| M1 结束 | 3 条小样里有 ≥2 条达到"可直接上线"质量；单条成本与耗时已知；`catalog.yaml` 评审通过 |
| M3 结束 | 用 mock 数据可完成"登录→选→生成→播放"全链路；P95 延迟实测 <300ms |
| M5 结束 | 单条命令可完成"1 个 look 试穿 + 1 条视频"的全流程（调上游→确认→合成→转码→上传→入库→校验） |
| M6 结束 | look 5/5 `approved`，视频覆盖率报告 = 100%（或 ≥90% 且剩余组合明确置灰） |
| M7 结束 | HTTPS 全绿、拨测正常、备份成功、`/healthz` 稳定 |
| M8 结束 | 10 名内测用户 48 小时无 P0/P1 问题；生成成功率 100%（因为不依赖上游） |

### 11.4 首版明确不做（防止范围蔓延）

支付/套餐、后台管理界面、微信小程序、用户上传换脸、背景替换、批量生成、字幕、智能配乐、分享裂变、排行榜、评论、AI 客服、多语言、App 客户端、DRM、多可用区高可用。

---

## 附录 A：配置项清单（键名，值不入库）

| 键 | 说明 | 示例 |
|---|---|---|
| `DATABASE_URL` | PG 连接串 | `postgres://...` |
| `JWT_SECRET` / `JWT_TTL` | 签名密钥 / 有效期 | `7d` |
| `AUTH_PHONE_REQUIRED` | 是否强制手机号验证码 | `false`（内测首周可关） |
| `SIGNUP_GRANT` | 新人赠送次数 | `20` |
| `OSS_BUCKET` / `OSS_REGION` | 私有桶 | — |
| `CDN_AUTH_KEY` / `CDN_AUTH_TTL` | CDN URL 鉴权密钥 / TTL | `7200` 秒 |
| `PLAY_URL_TTL` / `DOWNLOAD_URL_TTL` | 播放/下载签名有效期 | `7200` / `600` 秒 |
| `RATE_LIMIT_GENERATE` | 生成限流 | `1/2s, 20/h` |
| `MAINTENANCE_MODE` | 维护开关 | `false` |
| `GENERATION_MODE` | **生成执行模式**：`catalog_hit`（v1.0）/ `async`（v2.0） | `catalog_hit` |
| `WORKER_CONCURRENCY` | worker 全局并发（≤ 上游配额） | `3`（v1.0 不生效） |
| `TASK_MAX_ATTEMPTS` / `TASK_QUEUE_TIMEOUT` / `TASK_TOTAL_TIMEOUT` | 退次上限 / 排队超时 / 总超时 | `3` / `600s` / `900s` |
| `TASK_POLL_INTERVAL` | 前端轮询起始间隔（前端常量，与后端契约同源） | `1500ms` |
| `GENERATION_PROVIDER` | **主厂商**（见 §6.9.4）：`kling` / `jimeng` / `mock` | `kling` |
| `GENERATION_PROVIDER_FALLBACK` | 备厂商，可空 | `jimeng`（v2.0） |
| `PROVIDER_GRAY_RATIO` / `PROVIDER_DISABLED` | 备厂商灰度比例 0～100 / 紧急禁用列表 | `0` / 空（v1.0） |
| `PROVIDER_API_KEY` / `PROVIDER_API_SECRET` | 上游凭证（**仅生产机与 worker 持有，API 容器不加载**） | — |
| `UPSTREAM_CALLBACK_SECRET` | 上游回调 HMAC 密钥（仅 worker/回调入口） | — |
| `UPSTREAM_MONTHLY_BUDGET` | 月度上游预算上限，超限自动降级为"仅缓存命中" | `[待填]` |

## 附录 B：待确认事项（需产品原型师/业务决策）

| # | 问题 | 影响 | 建议默认值 |
|---|---|---|---|
| B1 | 准入方式：邀请码直换 token，还是邀请码 + 手机验证码？ | 决定是否接短信、`app_user.phone` 是否必填 | 内测首周先"邀请码直换"，第二周加手机号 |
| B2 | 新用户送多少次？用完怎么办？ | `SIGNUP_GRANT`、额度不足页文案 | 20 次；用完提示"联系内测负责人" |
| B3 | 同一用户重复选同一 look×舞蹈，是否允许产生第二条作品？ | `generation` 唯一约束 | 不允许（复用同一条，不重复扣费） |
| B4 | 舞蹈时长各自多少（3/4/5 秒）？ | 转码参数、`duration_ms` | 统一 4 秒 |
| B5 | "原装"是否作为一个独立的 look 展示？ | 组合维度、18 的构成 | 是，默认选中、排第一；**不建 look 行，图用模特封面** |
| B11 | 试穿图确认是否强制？（能否"不确认直接出视频"） | 流程步数、视频返工率 | **强制**；确认前不扣视频额度，避免用户为不满意的试穿付费 |
| B12 | 试穿是否允许用户换图重跑（同 look 多次）？ | `look.version`、上游成本 | v1.0 不允许（运营侧重跑）；v2.0 允许，每次重跑 `version+1` 且不额外扣视频额度 |
| B6 | 下载后的视频是否要带产品水印/尾帧？ | 转码步骤 + 品牌 | 首版不带（水印会被用户反感），只在文件名体现 |
| B7 | 音轨来源与授权凭证由谁提供、谁担责？ | 法务风险（§10.2） | 必须在 M1 前给出书面说明 |
| B8 | 内测规模（人数 × 人均次数）？ | 容量、成本、背压 | 50 人 × 20 次 |
| B9 | v1.0 是否要做 SSE？ | 前端工作量（约 0.5 人日）与联调成本 | **不做**，只保留接口占位；v1.0 一次查询即终态 |
| B10 | v2.0 是否启用"审核中"环节？ | 状态机是否走 `reviewing`、上线时效 | 默认关闭（`REVIEW_ENABLED=false`），需要时再开 |

## 附录 C：与全栈工程师的架构约定（评审 checklist）

**硬性约束（违反即打回）**

- [ ] 运行时链路（API 容器）**不得**包含任何上游模型调用、不得持有上游密钥
- [ ] 生成接口**不写视频文件、不做转码**，只查表 + 签名 + 记账
- [ ] 签名 URL **不落库、不缓存为字符串**，每次按需签发；TTL 从配置读
- [ ] 额度扣减为**单语句条件更新**，与 generation 插入、ledger 写入在同一事务
- [ ] `combo_key`、`model.code`、`outfit.code`、`dance.code` **不可变更**（改名只改 name）
- [ ] `catalog.yaml` 是素材唯一事实源，禁止在 DB 与 YAML 双向手改；脚本单向同步并写审计
- [ ] 所有脚本的写操作（上下线、发额度、切版本）必须写 `audit_log`
- [ ] 视频必须 `faststart` + 有音轨 + 3～5 秒，且通过 §5.2⑨ 自动校验才可 `ready`
- [ ] 前台选项由 `/catalog.available` 驱动，**不得硬编码 5 套服装/3 支舞蹈**
- [ ] 删除任何素材/资产前，确认没有 `generation` 引用（历史作品必须可播）
- [ ] **视频任务的输入必须是 look 的试穿图**（首帧），不得直接用 `outfit.source_image_urls`（图里是别人，会污染身份）
- [ ] **look 必须 `approved` 才能建/产视频组合**；未确认的 look 不得出现在 `/catalog` 可用集合里
- [ ] 试穿不扣视频额度；扣费只发生在 `POST /videos`（口径见 §6.3）
- [ ] `outfit` 不得出现 `model_id` / `on_model_url`：服装库是全局的，人衣绑定只存在于 `look`

**任务契约（v1.0 就要按 v2.0 的形态写）**

- [ ] 提交生成**必须**返回 `task_id` 与 `status`，即使 v1.0 恒为 `succeeded`
- [ ] `video` 字段在前端类型里必须是**可空**（`video?: Video`），不得假设一定存在
- [ ] 前端只按 4 个归一态渲染，新增状态只改映射表（§6.7.6），不散落 `if`
- [ ] 幂等键为 `(user_id, request_id)`，且 `request_id` 由客户端每次点击生成、重试复用
- [ ] 状态迁移一律 CAS 条件更新（`WHERE status = :expected`），受影响 0 行即放弃
- [ ] v1.0 不部署 worker；worker 与 API 同镜像不同启动命令，`GENERATION_MODE` 单一开关
- [ ] 素材表带 `source`/`owner_user_id`，v1.0 用 CHECK 约束禁止写入 `user`（§3.4）

**上游隔离（§6.9）**

- [ ] 厂商字段名、厂商状态值**只出现在 `providers/` 目录**，业务层/接口/前端零出现
- [ ] Provider 接口固定 5 个方法，不得为某家新增专属方法
- [ ] 任务落 `upstream_provider`，成本与耗时按 attempt 记录（`production_item` 同结构）
- [ ] 未知状态/未知错误映射为 `UPSTREAM_INTERNAL` + 继续等待，**禁止**直接判失败
- [ ] 跨厂商重试不增加总尝试次数（上限仍为 3），`CONTENT_BLOCKED` 不跨厂商
- [ ] v1.0 API 容器内**不得**出现 provider 凭证与 SDK 依赖（只有生产机/worker 有）

**性能与体验**

- [ ] 生成接口 P95 <300ms（本地压测 100 并发）
- [ ] 响应体 <2KB，开 gzip；catalog 带 ETag
- [ ] 视频 URL 支持 Range（206），可拖动进度
- [ ] 桌面与移动端均不假设自动播放带声音视频，先封面后手势起播
- [ ] **PC 优先 + 响应式**：断点只在一处定义，≥1024 双栏/三栏、<768 堆叠；布局差异仅通过容器与栅格，**不得写两套页面**（§7.1）
- [ ] 播放器按 9:16 约束（`aspect-ratio` + `object-fit: contain`），桌面大屏不拉伸、不上采样
- [ ] 前端验收覆盖桌面 1280/1440/1920 与手机 375/390 四档（§7.1 验收矩阵）
- [ ] 错误码按 §6.4 实现，前端只认 `code`

**可运维性**

- [ ] `/healthz` 含 DB ping；日志为 JSON 且不含 token/手机号明文
- [ ] 覆盖率巡检脚本可独立运行并输出可读报告（供每日 cron 调用）
- [ ] migration 只做向前兼容变更（可回滚）
- [ ] `README` 包含：本地起服务、生产部署、追加 1 支舞蹈的完整操作步骤

## 附录 D：术语

| 术语 | 含义 |
|---|---|
| 组合 / combo | look × 舞蹈 的一个确定二元组，是"可生成的最小单位"；key 形如 `M01-O03-D01` |
| look / 试穿 | "某模特穿某件衣服"的试穿图（`model × outfit`），是视频的首帧与角色锚点；原装 look 不建行，用模特封面 |
| 原装 | 模特自带的默认服装状态（`O00`，虚拟 look），不是"没有服装" |
| 服装库 / outfit | 全局共享的衣服集合，每件衣服带多张"别人穿它"的 source 图；**不绑定模特** |
| 预生成 | 成品在上线前离线批量生产并入库，运行时只查表（含 look 与视频两段） |
| 覆盖率 | 两级：approved look / 期望 look；`ready` 组合 / 期望组合 |
| 签名地址 | 带时效鉴权参数、由服务端实时生成的 CDN URL |
| 挑片 | 人工从上游多个产出中选出可上线的一条（look 叫"确认"，视频叫"挑片"） |
| 任务 / task | 一次生成请求的执行实体（`generation_task`），有状态机、可失败、可重试；作品是它成功后的产物 |
| 执行器 / executor | 完成任务的方式：`catalog_hit`（命中库存，v1.0）/ `upstream`（实时调模型，v2.0） |
| 幂等键 / request_id | 客户端每次点击生成的一个 UUID，与服务端 `(user_id, request_id)` 唯一约束共同保证"一次点击只扣一次" |
| 额度冻结 / held | v2.0 提交时先占住额度、成功才确认、失败自动释放，避免"扣了没出片" |
| 归一态 | 前端消费的 4 个粗粒度状态（pending/running/succeeded/failed），屏蔽后端细分状态 |
| Provider / 适配层 | 隔离第三方厂商差异的模块（§6.9），固定 5 个方法：创建/查询/取消/解析回调/能力探测；厂商字段与状态只允许出现在这一层 |



