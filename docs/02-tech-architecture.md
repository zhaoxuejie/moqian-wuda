# 舞搭 MVP 技术实现方案

> **文档版本：v1.1（按需生成架构）** ｜ 对应产品版本：v1.0（自测版） ｜ 作者：架构师 ｜ 日期：2026-12-21
> 适用产品：按需生成的 AI 跳舞短视频工具（**PC 优先的响应式 Web 应用**，同一套代码兼容手机）
> 首版范围：1 模特 × 5 套服装（+ 原装）× 3 支舞蹈；**按需试穿 + 按需生成视频，不预生成任何组合**
> 阅读对象：产品原型师（确认业务字段）、全栈工程师（按此实现）、业务负责人（确认边界与节奏）
> 状态：待评审。本文只给方案，不含代码与界面原型。
>
> **本次修订要点**：产品架构由"全量预生成 + 查表直出"改为"**按需生成 + 异步任务队列 + 状态轮询/SSE**"。预生成退化为**自测手段**（18 条自测矩阵 + 可选演示缓存），不作为产品资产，也不作为上线前提。

---

## 版本说明

**当前版本：v1.0（自测版）** —— 本文所有"首版""MVP"字样均指 v1.0。

| 版本 | 定位 | 生成方式 | 范围 | 准入 | 切换条件 |
|---|---|---|---|---|---|
| **v1.0 自测版**（本文） | 团队内部自测，验证"选三步 → 试穿确认 → 出片"整条链路与延迟体感 | **按需异步**：试穿与视频都实时调上游；为演示稳定，可预跑 18 条样片作为**演示缓存**（非产品资产、可随时丢弃） | 1 模特 ×（原装 + 5 套服装）× 3 支舞蹈；邀请码进入；**送次数、无支付**；无后台界面；无上传/换脸/背景/字幕/配乐 | 人工发邀请码 | — |
| **v1.1 内测版** | 小范围内测（50～200 人），验证留存与成本 | 全按需 + 缓存复用 | 增加：素材扩充、额度与预算护栏、队列监控、失败退款对账；仍无支付 | 邀请码 +（可选）手机号 | v1.0 稳定 2 周、无 P0；单条成本与延迟达标 |
| **v2.0 规模化版** | 规模化与个性化 | 按需 + 多 worker + 缓存池 + 成本风控 | 用户上传照片/服装、多模特、可选背景；可能需要支付/套餐 | 待定 | 并发与日单量超出单 worker 容量，或成本模型需要计费 |

**三个版本的关系**

1. **v1.0 与 v2.0 共用同一套接口契约、同一张任务表、同一套状态枚举**（见 §6.7、§6.8）。v2.0 只扩 worker 与缓存，**前端不改**。
2. v1.1 是 v1.0 的**运维与成本增强**，不改架构、不改契约。
3. **预生成不是产品能力**：它只出现在两处——① 自测矩阵（验证质量/延迟/成本基线）；② 可选的"演示缓存"（保证演示环境不被上游抖动影响）。任何时刻关掉它，产品仍然可用，只是每次生成都要等。
4. 版本切换由配置开关（`CACHE_ENABLED`、`WORKER_CONCURRENCY`、`DEMO_CACHE_ENABLED`）控制，不靠散落的 `if (version)` 分支。

---

## 0. 结论先行（TL;DR）

| # | 结论 | 一句话依据 |
|---|---|---|
| 1 | **产品架构是"按需生成 + 异步任务"，不是预生成查表** | 用户每次点击都真实调用上游：先出试穿图，确认后再出视频；没有"库存视频"这回事 |
| 2 | **必须异步，且必须让用户能离开页面** | 试穿 5～15s、视频 60～180s，任何同步 HTTP 都撑不住；提交返回 `task_id`，前端轮询/SSE 拿状态 |
| 3 | **18 条只是自测矩阵，不是产品资产** | 它用来验证质量、延迟、成本基线；不构成"能不能选"的前提，也不入库为对外资产 |
| 4 | 单人维护的最优解仍是「一个单体 + 一个 worker + 一套脚本」 | 队列直接建在 PostgreSQL 上（`SKIP LOCKED`），不引 Redis/MQ；故障面小、可调试 |
| 5 | **缓存是可选优化，不是架构** | look 按 `(model, outfit)` 复用、video 按 `(look, dance)` 复用；命中要校验版本、失效要能级联；关掉缓存系统照样跑 |
| 6 | 风险重心从"上线前生产"变成"上游稳定性与排队时长" | 没有预生成兜底，上游抖一下用户就等；必须靠重试、熔断、退款、进度可见来兜 |
| 7 | 成本从"一次性"变成"按次"，必须做护栏 | 每条视频 [待填] 元、每张试穿图 [待填] 元；没有额度上限和月度预算，一次故障就能烧掉预算 |
| 8 | 接口契约按"提交 → 查询 → 完成/失败"定义，v1.0 与 v2.0 完全一致 | 差别只在 worker 并发与缓存开关，前端零改动（见 §6.7、§6.8） |

**给业务的一句话**：技术上这条路是通的，但**"点完立刻看到片子"这个承诺要改**——用户点完先看到试穿图（约 10 秒），确认后再等 1～3 分钟出片。产品体验的重心从"秒出"变成"等待可感知、可离开、失败能退"。这是按需生成的必然代价，也是能做个性化的前提。

---

## 1. 延迟预期与成立条件

### 1.1 两段任务的延迟预期（替代"同步直出"）

| 阶段 | 典型耗时 | P95 目标 | 用户看到什么 | 谁决定 |
|---|---|---|---|---|
| 试穿（try-on，1 张图） | **5～15s** | **≤30s** | "正在换装…"进度卡，出图后可确认/换一套 | 上游模型 |
| 排队（并发已满） | 0～60s | ≤120s | "前面还有 N 位"（可离开） | 我们的 worker 并发 |
| 视频（4s / 9:16，含音轨） | **60～180s** | **≤240s** | 进度条 + 阶段文案；可离开页面，回来继续看 | 上游模型 |
| 我方后处理（合音轨+转码+上传） | 3～8s | ≤15s | 并入"生成中"的最后阶段 | 我们的机器 |

> **可承诺的 SLO**：试穿成功率 ≥95%、视频成功率 ≥90%（含 1 次重试）、失败 100% 退额度、试穿 P95 ≤30s、视频 P95 ≤4min。
>
> **不可承诺**：几秒出片。当前视频模型在 4 秒 9:16 的输出上就是分钟级；任何"10 秒出片"的产品承诺都不是靠架构能解决的。

### 1.2 为什么必须异步（三个硬理由）

1. **时长**：视频 1～4 分钟，超过大多数网关/浏览器的合理请求时长；微信内置浏览器切后台会中断请求。
2. **不可靠**：上游会排队、限流、超时、静默失败；同步请求一旦断，用户既不知道结果也无法重试。
3. **可恢复**：异步任务可在用户关掉页面后继续跑，回来在"我的"里看到结果——这是按需生成体验的底线。

**结论**：`POST` 返回 `202 + task_id`（或 `look_id`），前端轮询 `GET /tasks/{id}`，支持 SSE 作为增强；页面可离开，任务不丢。

### 1.3 按需异步成立必须同时满足的 8 个条件

| # | 条件 | 不满足的后果 | 保障手段 |
|---|---|---|---|
| C1 | 任务**持久化**（PG 表），进程重启不丢 | 用户白等、重复扣费 | `generation_task` + lease + 巡检回收（§6.7） |
| C2 | worker 与 API **分进程**，上游密钥只在 worker | 上游抖动拖垮接口层 | 两个容器、同一镜像、不同启动命令 |
| C3 | **幂等**：`(user_id, request_id)` 唯一 | 重复点击扣两次 | 唯一索引 + CAS 状态迁移（§6.6） |
| C4 | **失败必退款**，额度先冻结后确认 | 用户付了钱没拿到片子 | `quota_state: held → committed/refunded` |
| C5 | 超时三层（排队/单次/总时长） | 任务永远"生成中" | §6.7.5 |
| C6 | 进度与阶段**对用户可见** | 用户以为卡死、反复重试 | 归一态 + 阶段文案 + SSE/轮询 |
| C7 | 缓存命中必须**校验版本** | 换脸/换衣后仍返回旧片 | look/video 缓存带 `version`，级联失效（§4.3） |
| C8 | 单用户并发与日限额 + 月度预算 | 一个用户或一次故障烧穿成本 | `RATE_LIMIT_*`、`DAILY_QUOTA`、`UPSTREAM_MONTHLY_BUDGET` |

### 1.4 什么情况下该重新评估方案

- 要求"10 秒内出 4 秒视频" → 当前模型能力达不到，只能靠缓存命中（老组合秒出），新组合必然分钟级。
- 要求"零失败" → 不可能；只能把失败率压到 10% 以内并保证全额退款 + 明确文案。
- 要求"无限并发、无排队" → 单 worker + 上游配额做不到，需要多 worker + 提额 + 排队产品化。
- 素材要"每天上新十几套" → 单条成本 × 次数会迅速超预算，必须先做成本模型与套餐，再谈扩张。

---

## 2. 系统架构

### 2.1 设计原则（按优先级）

1. **在线只做"受理、查询、签名"，重活全部在 worker。** API 不调上游、不做 ffmpeg。
2. **一套语言、两个进程、一个库。** api 与 worker 同镜像不同入口，减少上下文切换。
3. **队列不引中间件。** 任务表就是队列（PG `FOR UPDATE SKIP LOCKED` + lease），单人可调试。
4. **缓存是优化，不是正确性来源。** 关掉缓存，功能完整、只是变慢。
5. **一切失败都可解释、可退款、可重试。** 用户不需要理解上游，只需要知道"还在跑 / 失败了、次数已退"。
6. **能买的不自建。** 存储、CDN、数据库、短信全用云托管。

### 2.2 分层

| 层 | 组成 | 职责 | 明确不做 |
|---|---|---|---|
| 客户端层 | Web 应用（Vue3 + Element Plus），桌面优先 + 响应式 | 三步选择、试穿确认、进度与结果页、我的、下载 | 不做 App、不做小程序（首版）、不做客户端 |
| 接入层 | CDN（静态页 + 媒体）+ Nginx（TLS/反代/限流/SSE 透传） | HTTPS、静态托管、媒体分发与鉴权、限流、SSE 长连接 | 不做 WAF 高级版、不做 API 网关 |
| 应用层（api） | 单体 API（Node + Fastify） | 鉴权、额度冻结/确认、目录、试穿与视频**任务受理**、任务查询、SSE、签名 URL、作品列表、审计 | 不调上游、不做 ffmpeg、不跑长任务 |
| 任务执行层（worker） | 独立容器（同镜像，`ENTRY=worker`） | 取任务、调上游（试穿/视频）、轮询或接收回调、合音轨、转码、上传、落库、推进状态机、重试与退款 | 不对外提供 HTTP（回调入口除外） |
| 队列 | **PostgreSQL 任务表**（`generation_task`）+ lease | 排队、并发控制、超时回收、退次计数 | 不引 Redis/MQ（千级/日以内） |
| 数据层 | PostgreSQL（云 RDS）+ 每日备份 | 素材、look、缓存索引、用户、额度、任务、作品、审计 | 不做分库分表 |
| 存储层 | OSS（私有）+ CDN | 试穿图、成品视频、封面、原始素材、备份 | 不做自建存储、不做 DRM |
| 上游适配层 | Provider 适配（5 方法） | 统一 input/状态/错误码/配额/计费，主备切换 | 不让厂商字段泄漏到业务层 |
| 观测层 | 云监控 + SLS 日志 + 拨测 + 任务指标 | 存活、5xx、队列积压、成功率、P95 耗时、单条成本 | 首版不上 APM |

### 2.3 架构图

```mermaid
flowchart TB
  subgraph CLIENT["客户端层"]
    U["用户浏览器（桌面优先）<br/>三步选择 · 试穿确认 · 进度 · 我的"]
  end

  subgraph EDGE["接入层"]
    CDN_S["CDN：静态页"]
    CDN_M["CDN：试穿图 / 视频<br/>URL 鉴权 · Range"]
    NGX["Nginx<br/>TLS · 限流 · SSE 透传"]
  end

  subgraph API["应用层（api 容器）"]
    A["鉴权 / 额度 / 目录<br/>任务受理 · 查询 · SSE · 签名"]
  end

  subgraph EXEC["任务执行层（worker 容器）"]
    W["取任务 → 调上游 → 轮询/回调<br/>合音轨 → 转码 → 上传 → 落库"]
    P["Provider 适配<br/>可灵 / 即梦 / 备份"]
  end

  subgraph QUEUE["队列"]
    T[("generation_task<br/>queued / generating / mixing ...<br/>lease · attempt · quota_state")]
  end

  subgraph DATA["数据层"]
    PG[("model · model_asset · outfit · look<br/>dance · combo(视频缓存) · video_asset<br/>app_user · quota · generation · audit_log")]
  end

  subgraph STORE["存储层"]
    OSS[("OSS（私有）<br/>looks/ videos/ posters/ archive/")]
  end

  subgraph OPS["观测"]
    M["监控 · 日志 · 拨测 · 成本台账"]
  end

  U -->|HTTPS| CDN_S
  U -->|HTTPS| CDN_M
  U -->|API / SSE| NGX
  CDN_S -.回源.-> NGX
  CDN_M -.回源鉴权.-> OSS
  NGX --> A
  A -->|写入任务| T
  A --> PG
  A -->|签发 URL| CDN_M
  W -->|领取任务 / CAS 推进| T
  W --> P
  P -->|创建/查询/回调| UP["上游视频/试穿 API"]
  W -->|上传产物| OSS
  W -->|写 look / asset / generation| PG
  A --> M
  W --> M
```

**关键点**
- **API 与上游之间没有连线**：上游只被 worker 通过适配层调用，密钥不下发到 api 容器。
- 队列与业务表在同一个 PG 实例里，任务状态迁移与业务落库可以放在同一事务，天然一致。
- 用户看的是"任务状态"，不是"视频文件"；缓存命中只是让任务瞬间完成，不改变链路。

### 2.4 部署拓扑（首版）

```
阿里云（单地域）
├── ECS 2C4G（1 台，可升 4C8G）   Docker Compose: nginx + api + worker
├── RDS PostgreSQL 2C4G          业务表 + 任务队列（同一实例，按 schema 区分）
├── OSS Bucket（私有）           looks/ videos/ posters/ archive/ backups/
├── CDN（2 个加速域名）           static（静态页）、media（试穿图/视频）
├── 短信服务                     登录验证码（可选）
└── 日志服务 SLS                 应用 JSON 日志（7 天）
```

- 单机 worker 并发由 `WORKER_CONCURRENCY` 控制（默认 2～3，必须 ≤ 上游配额）；CPU 压力来自 ffmpeg 转码，**转码是短任务、可串行**，2C 足够跑 3 并发。
- API 与 worker 抢同一台机器的 CPU 时，用 `docker compose` 的 `cpus` 限制 worker，避免转码把接口拖慢。
- 不做负载均衡、不做多可用区；故障恢复 = 重启容器 + 数据库备份恢复。

### 2.5 关键取舍

| 决策 | 选择 | 理由 | 替代方案与代价 |
|---|---|---|---|
| 生成模式 | **按需异步**（每次真实调上游） | 只有按需才能支持新服装/新模特/个性化；预生成无法覆盖组合爆炸 | 预生成：只能支持有限组合、素材一变就全量重跑；本方案已明确不作为产品架构 |
| 队列实现 | **PG 任务表 + `SKIP LOCKED`** | 不新增组件，任务与业务同库可事务一致；单人可 SQL 排查 | Redis/BullMQ：多一个故障点与一份运维；千级/日以内无收益 |
| 状态推送 | **轮询为主，SSE 增强** | 轮询最稳（微信/代理都可能缓冲 SSE）；SSE 提升长任务体验 | 纯 WebSocket：连接管理复杂、断线恢复要自己做 |
| 试穿是否独立阶段 | **是，独立异步任务 + 人工确认** | 先确认人和衣服，再花大成本出视频；避免"脸不对还跑 3 条视频" | 合并成一步：视频成本 ×3 且失败无法挽回 |
| 缓存 | **可选，版本化复用** | 热门组合（同 look 同舞）重复生成是纯浪费 | 不做缓存：每次都 1～4 分钟，成本和等待都翻倍 |
| 视频协议 | 直接 mp4（H.264/AAC） | 3～5 秒短片无需切片 | HLS：多一套切片与播放器 |
| 媒体分发 | 私有 OSS + CDN URL 鉴权 | 防盗链、可设 TTL、边缘可缓存 | 公开读：链接一泄到底 |
| 语义 | 一次点击 = 一次任务 = 一次扣费（失败退） | 简单、可对账 | 复杂计费（按秒/按时长）：首版不需要 |

---

## 3. 数据模型

### 3.1 实体关系（文字版）

```
model 1 ──< model_asset      （全身 / 半身 / 头像三张参考图）
model 1 ──< look >── 1 outfit （试穿结果：这个模特穿这件衣服；原装不建 look）
outfit 1 ──< look             （一件衣服可被多个模特试穿；服装库全局共享）
look 1 ──< generation_task    （试穿任务，kind='tryon'）
model 1 ──< generation_task   （视频任务，kind='video'，带 look_id + dance_id）
model 1 ──< combo >── 1 dance （combo = 视频缓存索引：look × 舞蹈，可复用）
           combo 1 ── 1 video_asset   （缓存命中的成品，版本化）
app_user 1 ── 1 quota_account
app_user 1 ──< generation >── 1 combo / 1 video_asset   （作品）
app_user 1 ──< generation_task
app_user 1 ──< quota_ledger
任意实体 ──< audit_log
self_test_batch 1 ──< self_test_item ── 1 combo   （自测矩阵台账）
```

model / outfit / dance / model_asset 四张素材表均带 `source`（`official` / `user`）与 `owner_user_id` 两个预留字段，v1.0 恒为 `official` + `NULL`（见 §3.5）。

设计取舍说明：
- **服装库是全局的**，服装图是"别人穿这件衣服"的参考图，不绑定模特。固定模特在**试穿**时才换上去——靠 `look` 建立"某模特穿某衣服"的绑定。
- **look 是一等公民**：视频的输入是 look（已确认的人+衣），不是服装库里的衣服。默认"原装"不建 look，直接用模特封面。
- **combo 不再是"可用组合"，而是"视频缓存索引"**：同一 `(look, dance)` 生成过一次就记一行，缓存命中直接复用；未命中就新建任务现场生成。**没有 combo 行不代表不能生成**，这是与旧版最大的区别。
- **任务与作品分表**：任务 = 一次请求的执行过程（可排队、可失败、可重试），作品 = 用户资产（成功后长期存在）。
- **试穿也走任务表**（`kind='tryon'`）：统一排队、租约、超时、退次、退款；`look.status` 只是任务状态的投影，方便查询与展示。

### 3.2 表定义

#### model（模特）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| code | varchar(16) | UNIQUE, NOT NULL | 稳定短码，如 `M01`，参与 key，**上线后不可改** |
| name | varchar(32) | NOT NULL | 前台展示名 |
| source / owner_user_id | varchar(16) / bigint | DEFAULT 'official' / NULL | 素材来源；v1.0 恒为 official |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | `draft` / `active` / `offline` |
| sort | int | NOT NULL, DEFAULT 0 | |
| created_at / updated_at | timestamptz | NOT NULL | |

> **model 只保留身份信息**，不存图片路径。封面取 `model_asset.is_cover=true` 的一张（部分唯一索引 `UNIQUE(model_id) WHERE is_cover`），接口 `cover` 为派生值。

#### model_asset（模特参考图）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| model_id | bigint | FK, NOT NULL | |
| type | varchar(16) | NOT NULL | `full_body` / `half_body` / `headshot` |
| file_url | text | NOT NULL | 私有读，签发访问 |
| width / height | int | NOT NULL | |
| source / owner_user_id | varchar(16) / bigint | DEFAULT 'official' / NULL | v1.0 恒为 official |
| license_note | varchar(256) | NULL | 授权凭证说明（官方素材必填） |
| is_cover | boolean | NOT NULL, DEFAULT false | 每模特有且仅有一张 |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | |
| created_at | timestamptz | NOT NULL | |
| **索引 / 唯一** | | `(model_id, type)`；`(model_id, type) WHERE status='active'` | 取图主路径 / 同类型只有一张在用 |

**三张图的分工**：`full_body` 定身材比例与姿态；`half_body` 定脸 + 上半身一致性；`headshot` 是脸部身份锚点（防中途换脸）。前台**只展示封面**，三张参考图不直接展示，由适配层按需取用。

#### outfit（服装库，全局共享）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| code | varchar(16) | UNIQUE, NOT NULL | `O01`…；**`O00` 保留给"原装"但不建行** |
| name | varchar(32) | NOT NULL | |
| cover_url | text | NOT NULL | 前台服装卡展示图 |
| source_image_urls | jsonb | NOT NULL | 3～8 张"不同的人穿这件衣服"的参考图，喂给试穿模型 |
| source_image_count | int | 生成列 | `jsonb_array_length(source_image_urls)` |
| source / owner_user_id | varchar(16) / bigint | DEFAULT 'official' / NULL | |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | |
| sort | int | NOT NULL, DEFAULT 0 | |
| created_at / updated_at | timestamptz | NOT NULL | |

> outfit **不绑定模特、不存"穿在模特身上的图"**。把衣服穿到固定模特身上，是 `look`（试穿）要做的事。

#### look（试穿结果：某模特 × 某服装）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| model_id | bigint | FK, NOT NULL | |
| outfit_id | bigint | FK, NOT NULL | 不含原装 |
| image_url | text | NULL | 试穿图；`ready/approved` 时必非空 |
| status | varchar(16) | NOT NULL | `generating` / `ready` / `failed` / `approved`（见 §3.4） |
| version | int | NOT NULL, DEFAULT 1 | 重跑 +1；**视频缓存靠它失效** |
| approved_at | timestamptz | NULL | 用户确认时间 |
| task_id | bigint | FK → generation_task, NULL | 最近一次试穿任务 |
| created_at / updated_at | timestamptz | NOT NULL | |
| **索引 / 唯一** | | `(model_id, outfit_id)`；`UNIQUE(model_id, outfit_id)` | 取 look 主路径 / 一对模特服装只有一行 |

`look_key` 为派生值 = `{model.code}-{outfit.code}`（如 `M01-O03`）；原装 look 为 `{model.code}-O00`，无对应行、图用模特封面。

#### dance（舞蹈模板）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| code | varchar(16) | UNIQUE, NOT NULL | `D01` |
| name | varchar(32) | NOT NULL | |
| cover_url | text | NOT NULL | 封面/动图 |
| duration_ms | int | NOT NULL | 3000～5000 |
| audio_key | text | NOT NULL | 音轨源文件 OSS key（合成用，不对外） |
| audio_rights | varchar(32) | NOT NULL | `self` / `licensed` / `royalty_free`（见 §10.2） |
| template_version | int | NOT NULL, DEFAULT 1 | **动作/音轨变更时 +1，用于视频缓存失效** |
| source / owner_user_id | varchar(16) / bigint | DEFAULT 'official' / NULL | |
| status | varchar(16) | NOT NULL, DEFAULT 'active' | |
| sort | int | NOT NULL, DEFAULT 0 | |

#### combo（视频缓存索引：look × 舞蹈）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| model_id / dance_id | bigint | FK, NOT NULL | |
| look_id | bigint | FK, **NULL** | NULL = 原装 look |
| outfit_id | bigint | FK, NULL | 冗余，便于统计 |
| look_version | int | NOT NULL | 缓存生成时的 look 版本（0 = 原装） |
| dance_version | int | NOT NULL | 缓存生成时的 `dance.template_version` |
| combo_key | varchar(48) | UNIQUE, NOT NULL | `M01-O03-D01`（见 §4.1） |
| status | varchar(16) | NOT NULL | `cached`（可复用）/ `stale`（版本已变，需重生成）/ `disabled`（人工下线） |
| current_asset_id | bigint | FK → video_asset, NULL | 缓存命中的成品 |
| hit_count | int | NOT NULL, DEFAULT 0 | 命中次数，用于热度与成本分析 |
| cached_at / last_hit_at | timestamptz | NULL | |
| invalid_reason | varchar(64) | NULL | `look_version_changed` / `dance_changed` / `manual` |
| created_at / updated_at | timestamptz | NOT NULL | |

> **语义**：combo 行存在 ≠ 用户能选。用户永远可以点任何 (look, 舞蹈)；`status='cached'` 且版本一致时**直接复用**（秒出），否则**新建任务现场生成**，完成后回写/新建缓存行。

#### video_asset（成品视频资产）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| combo_id | bigint | FK → combo, NOT NULL | |
| version | int | NOT NULL, UNIQUE(combo_id, version) | 换片 +1，旧版保留 |
| object_key / poster_key | text | UNIQUE, NOT NULL | `videos/M01-O03-D01/v2.mp4` |
| duration_ms / width / height / size_bytes | int | NOT NULL | 由 ffprobe 实测 |
| sha256 | char(64) | NOT NULL | 上传校验 |
| video_codec / audio_codec | varchar(16) | NOT NULL | `h264` / `aac` |
| has_audio | boolean | NOT NULL | 必须 true |
| status | varchar(16) | NOT NULL | `uploaded` / `verified` / `active` / `superseded` |
| source | varchar(16) | NOT NULL, DEFAULT 'ondemand' | `ondemand`（按需生成）/ `selftest`（自测矩阵产物，仅可作演示缓存） |
| upstream_ref | varchar(128) | NULL | 上游任务标识，便于追溯 |
| created_at | timestamptz | NOT NULL | |

#### generation_task（任务：试穿与视频共用）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| task_id | char(26) | UNIQUE, NOT NULL | 对外任务 ID（ULID） |
| kind | varchar(16) | NOT NULL | `tryon` / `video` |
| user_id | bigint | FK, NOT NULL | |
| model_id | bigint | FK, NOT NULL | |
| outfit_id / look_id / dance_id | bigint | FK, NULL | 按 kind 取值：tryon 需 outfit_id；video 需 dance_id（look_id 可空=原装） |
| combo_id | bigint | FK → combo, NULL | video 任务在拿到/新建缓存行后回填 |
| request_id | varchar(64) | NOT NULL | 幂等键，客户端每次点击一个 UUID |
| status | varchar(16) | NOT NULL, DEFAULT 'queued' | `queued` / `generating` / `mixing` / `succeeded` / `failed` / `canceled` / `expired` |
| progress | smallint | NOT NULL, DEFAULT 0 | 0～100，仅展示 |
| executor | varchar(16) | NOT NULL | `upstream`（默认）/ `cache_hit`（缓存命中，瞬时完成） |
| attempt / max_attempts | int | NOT NULL, DEFAULT 0 / 3 | 含首次 |
| upstream_provider / upstream_job_id | varchar(24) / varchar(128) | NULL | 上游定位与回调去重 |
| result_asset_id | bigint | FK → video_asset, NULL | 视频任务产物 |
| result_image_key | text | NULL | 试穿任务产物（OSS key） |
| generation_id | bigint | FK → generation, NULL | 视频任务成功后关联作品 |
| error_code / error_message | varchar(32) / varchar(256) | NULL | 见 §6.9.3 |
| quota_state | varchar(16) | NOT NULL | `none`（试穿）/ `held` / `committed` / `refunded` |
| lease_owner / lease_expires_at | varchar(64) / timestamptz | NULL | 防重复消费 |
| queued_at / started_at / finished_at | timestamptz | | |
| expires_at | timestamptz | NULL | 排队过期时刻 |
| created_at / updated_at | timestamptz | NOT NULL | |
| **UNIQUE** | | `(user_id, request_id)` | 幂等主键 |
| **索引** | | `(status, queued_at)`、`(user_id, created_at DESC)`、`(kind, status)` | worker 拉取 / 用户查 / 分类型统计 |

#### task_attempt（每次尝试的成本与耗时台账）

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigserial PK | |
| task_id | bigint FK, NOT NULL | 属于哪个任务 |
| attempt | int NOT NULL | 第几次（含首次） |
| provider / upstream_job_id | varchar | 哪家、上游任务号 |
| started_at / finished_at | timestamptz | |
| duration_ms | int | 单次耗时 |
| cost_note | numeric(10,4) | 该次调用的成本（按上游单价换算，允许手填） |
| result | varchar(16) | `ok` / `rejected`（挑片否决）/ `error` |
| error_code | varchar(32) | 归一后错误码（§6.9.3） |
| review_score / reviewer_note | int / varchar | 自测矩阵的挑片评分 |

> 一次成片可能对应多次 attempt（含被否决的）。**成本核算必须按 attempt 汇总，不能按任务条数**，否则会低估 30%～50%。

#### generation（作品）

| 字段 | 类型 | 约束 | 说明 |
|---|---|---|---|
| id | bigserial | PK | |
| public_id | char(22) | UNIQUE, NOT NULL | 对外 ID |
| user_id / combo_id / video_asset_id | bigint | FK, NOT NULL | 快照当时生效的资产 |
| task_id | bigint | FK → generation_task, NOT NULL | 产出该作品的任务 |
| look_id / look_version | bigint / int | NULL / 0 | 快照 |
| status | varchar(16) | NOT NULL, DEFAULT 'ready' | `ready` / `failed`（预留给取消/重试） |
| quota_cost | int | NOT NULL, DEFAULT 1 | |
| play_count / download_count | int | NOT NULL, DEFAULT 0 | |
| created_at | timestamptz | NOT NULL | 列表倒序 |
| **UNIQUE** | | `(user_id, combo_id)` | 同一用户同一 look×舞蹈只留一条作品（见 §6.6） |

#### app_user / invite_code / quota_account / quota_ledger

| 表 | 关键字段 | 说明 |
|---|---|---|
| app_user | id, phone(UNIQUE,NULL), invite_code, nickname, status, created_at, last_login_at | 邀请制；封禁即失效 token |
| invite_code | code(PK), max_uses, used_count, expires_at, status, note | 并发下发用条件更新防超发 |
| quota_account | user_id(PK), total_granted, used, held, remaining(生成列 `total-used-held`) | `held` 为冻结额度 |
| quota_ledger | id, user_id, delta, reason(`signup_grant`/`admin_grant`/`hold`/`commit`/`refund`), ref_type/ref_id, balance_after, created_at | `UNIQUE(user_id, reason, ref_type, ref_id)` 防重复入账 |

#### self_test_batch / self_test_item（自测矩阵台账，非产品资产）

| 表 | 关键字段 | 用途 |
|---|---|---|
| self_test_batch | id, name, started_at, finished_at, total, succeeded, failed, provider, cost_total | 一次 18 条自测的批次 |
| self_test_item | id, batch_id, combo_key, kind(`tryon`/`video`), attempt, result(`ok`/`rejected`/`error`), duration_ms, cost_note, review_score, reviewer_note | 质量/延迟/成本基线；决定 SLO 与告警阈值 |

#### audit_log（操作日志）

| 字段 | 类型 | 说明 |
|---|---|---|
| id | bigserial PK | |
| actor_type / actor_id | varchar | `admin_script` / `system` / `user` + 标识 |
| action | varchar(48) | `look.approve` / `cache.invalidate` / `quota.grant` / `user.disable` / `provider.disable` |
| target_type / target_id | varchar | |
| before / after | jsonb | 变更前后关键字段 |
| created_at | timestamptz | |

所有脚本与人工操作的写动作**必须**落审计。

### 3.3 状态机总览

**generation_task（试穿与视频共用）**

```
queued → generating → mixing（仅 video）→ succeeded
   │         │            │
   └─────────┴────────────┴──→ failed（任一非终态可失败）
   └──→ canceled（用户取消，仅 queued）/ expired（排队超时）
```

- `tryon` 任务的 `mixing` 阶段是"下载产物 + 校验 + 上传 OSS"，耗时 1～3s。
- `cache_hit` 执行器：任务**创建即 `succeeded`**（跳过 queued/generating），这是缓存复用的唯一捷径。
- CAS 迁移：`UPDATE ... SET status=:next WHERE id=:id AND status=:expected`，0 行即放弃（§6.7.2）。

**look**（任务状态的投影，便于展示与确认）

```
generating → ready → approved
     └─────→ failed ──(重跑 version+1)→ generating
```

**combo（缓存）**：`cached → stale（版本变化/人工失效）→ 重新生成后回 cached`；`disabled` 为人工下线（只影响复用，不禁止现场生成）。

**video_asset**：`uploaded → verified → active → superseded`。

**generation**：`ready`；预留 `failed`（v2.0 取消/重试场景）。

**app_user**：`active → disabled`。

### 3.4 状态与文案映射（前后端共用）

| 任务状态 | 前端归一态 | 文案 | 进度 |
|---|---|---|---|
| queued | pending | 排队中，前面还有 N 位 | 0～10% |
| generating（tryon） | running | 正在换装… | 10～80% |
| generating（video） | running | 正在生成… | 10～70% |
| mixing | running | 正在合成音轨… | 70～95% |
| succeeded | succeeded | 出片啦 / 试穿完成 | 100% |
| failed / canceled / expired | failed | 生成失败，次数已退回 | — |

### 3.5 素材来源扩展（official / user）

| 机制 | v1.0 | v2.0 | 是否改结构 |
|---|---|---|---|
| `source` / `owner_user_id` | 恒 `official` / NULL（CHECK 约束禁写 user） | `official` / `user` | 不改（字段已在） |
| code 命名空间 | `M01` / `O01` / `D01` | 用户素材用 `U` 前缀 | 不改（规则约束） |
| 可见性 | 全部公开 | 用户素材仅本人可见（查询加 `owner_user_id` 过滤） | 不改 |
| 审核 | 无 | 用户上传需审核（`status='rejected'`） | 枚举加值 |

> 现在加两个带默认值的列，成本近零；将来避免"用户 A 的衣服出现在用户 B 的选项里"这类越权 bug。

---

## 4. 组合 Key、可用性与缓存复用

### 4.1 Key 设计

```
look_key  = {model.code}-{outfit.code}      // 如 M01-O03；原装为 M01-O00（虚拟 look，不建行）
combo_key = {look_key}-{dance.code}         // 如 M01-O03-D02
例：M01-O00-D01   M01-O03-D02   M01-O05-D03
```

规则：
- 定长分段（`M`/`O`/`D` + 2 位数字），可读、可排序、可按前缀筛（`M01-O03-*` 该 look 全部舞蹈）。
- **第二段是 look，不是服装库里的衣服**：`O03` 表示"M01 穿 O03 的试穿结果"。
- 编码上线后**不可修改**（破坏 OSS 路径、已分享链接、埋点、缓存键）。
- 原装固定 `O00`（虚拟 look，图用模特封面）。
- `combo_key` 同时是**缓存键**：一行 combo 代表"这个 look × 这支舞已经生成过一版可用视频"。

### 4.2 可用性规则（替代"覆盖率闸门"）

按需生成下，**没有任何"必须提前准备好"的组合**。可用性只取决于三件事：

| 判断 | 规则 | 不满足时前台表现 |
|---|---|---|
| 素材可用 | 模特 `active` 且三张图齐备；服装 `active` 且 `source_image_urls` ≥3；舞蹈 `active` 且音轨可解码 | 该选项**不出现**（不是置灰） |
| 额度可用 | `remaining > 0` | 生成按钮置灰 + "次数用完"入口 |
| 系统可用 | worker 存活、上游未全局熔断、未超月度预算 | 顶部提示"生成服务维护中"，按钮禁用 |

**前端表现（关键变化）**

- `/catalog` 返回**素材清单**（模特/服装/舞蹈）+ **缓存提示**（`cached: true/false`），**不再返回"可用组合全集"**。
- 用户永远可以点"生成"：缓存命中则秒出，未命中则进任务队列。**不存在"该组合暂未开放"这种状态**（除非素材下线或系统维护）。
- 唯一需要置灰的是：额度不足、系统维护、该素材被下线（此时直接不展示）。

### 4.3 缓存复用与失效

缓存是**可选优化**，由 `CACHE_ENABLED` 控制；关掉它功能完整，只是每次都等分钟级。

| 缓存 | 键 | 命中条件 | 命中后行为 |
|---|---|---|---|
| look 复用 | `(model_id, outfit_id)` 唯一行 | `status='approved'`（用户已确认） | `POST /looks` 直接返回该 look（`reused: true`），不重新生成、不扣额度 |
| video 复用 | `combo_key`（= look × 舞蹈） | `status='cached'` **且** `look_version` = 当前 look.version **且** `dance_version` = 当前 `dance.template_version` **且** `current_asset.status='active'` | 任务创建即 `succeeded`（`executor='cache_hit'`），秒出 |

**必须做的版本校验（不做就会"换了脸还给旧片"）**

1. look 重跑（`version+1`，如用户不满意要求重试）→ 该 look 下**所有** combo 置 `stale`（`invalid_reason='look_version_changed'`）。
2. 舞蹈模板变更（动作或音轨，`template_version+1`）→ 该舞蹈下**所有** combo 置 `stale`。
3. 服装 source 图变更（视觉变了）→ 对应 look 重跑 → 级联第 1 条。
4. 人工下线（质量问题）→ `status='disabled'`，禁止复用但允许现场生成（或直接下线素材）。

**命中统计**：每次命中 `hit_count+1`、`last_hit_at=now()`。热度前 20 的组合天然形成"缓存池"，这就是 v2.0 扩容时的优先预热名单——**但预热永远是优化，不是可用性前提**。

**TTL**：默认不设硬过期（内容不变就一直有效），只靠版本级联失效；若担心存储，按 `last_hit_at` 超过 90 天且非热门则清理资产（保留 combo 行，下次命中自然重新生成）。

---

## 5. 自测矩阵与质量基线（非产品资产）

> 这一章回答"18 条到底是什么"。**它是验收与基线工具，不是上架资产，也不是上线前提。**

### 5.1 自测矩阵（6 × 3 = 18）

| look | 来源 | 舞蹈 D01 / D02 / D03 |
|---|---|---|
| `M01-O00` 原装 | 模特封面（不建 look，不跑试穿） | 3 条视频 |
| `M01-O01` | 试穿生成 | 3 条视频 |
| `M01-O02` | 试穿生成 | 3 条视频 |
| `M01-O03` | 试穿生成 | 3 条视频 |
| `M01-O04` | 试穿生成 | 3 条视频 |
| `M01-O05` | 试穿生成 | 3 条视频 |

合计：**5 次试穿 + 18 条视频**。这 18 条用于四件事：

1. **质量验收**：确认"人没换、衣服对、动作对、有音轨"。
2. **延迟基线**：得到试穿 P50/P95、视频 P50/P95，写进 SLO 与告警阈值。
3. **成本基线**：得到单条视频、单张试穿的真实成本，用于额度与预算配置。
4. **演示兜底（可选）**：作为 `selftest` 来源的演示缓存，供内部演示/灰度期使用。

### 5.2 执行步骤（与线上同一套代码）

```
① 素材登记（catalog.yaml → sync-catalog）
② 试穿 5 张（同一 worker 与 Provider，命令：produce --kind=tryon --all）
③ 人工确认质量（不合格则重跑，version+1）→ 记录耗时/成本
④ 跑 18 条视频（produce --kind=video --matrix，首帧=对应 look 图）
⑤ 人工挑片（每条选 1 主 + 1 备，评分入 self_test_item）
⑥ 汇总基线报告：成功率、P50/P95、单条成本、失败原因分布
⑦ （可选）把通过验收的产物标记为 source='selftest'，仅作演示缓存
```

- 命令与线上 worker 共用同一套 task 状态机与 Provider 适配层，**只是由 CLI 触发、不走 HTTP**。
- 断点续跑：`self_test_batch` + JSONL 进度，失败单条重跑不重头。
- 产物进 OSS 但**默认不进 `/catalog` 的"可复用"集合**；只有显式打开 `DEMO_CACHE_ENABLED` 时才允许命中（且命中要校验版本，与真实缓存同一套规则）。

### 5.3 质检标准

**试穿图（5 张）**

| 维度 | 通过标准 | 常见否决点 |
|---|---|---|
| 脸一致 | 与 `headshot` 同一人 | 换脸、五官漂移 |
| 衣服还原 | 颜色/版型/图案与 `source_image_urls` 一致 | 改款、换色、丢图案 |
| 体型 | 与 `full_body` 头身比、肩宽一致 | 拉长腿、瘦成纸片 |
| 可作首帧 | 人物完整、姿态中性、光线干净、可裁 9:16 | 裁头、扭曲、背景脏 |
| 干净度 | 无水印、无文字伪影 | 上游带 logo |

**视频（18 条）**

| 维度 | 通过标准 |
|---|---|
| 人物/服装一致性 | 与对应 look 图一致，不换脸、不换衣 |
| 动作与舞蹈 | 前 1 秒进入动作，与模板动作对得上 |
| 肢体合理性 | 无多指、融合、关节反折、穿模 |
| 画面 | 9:16、人物完整在安全区、首帧可作封面、尾帧不突切 |
| 音轨 | 有音轨，且是模板音轨（丢弃上游音轨） |
| 干净度 | 无水印、无字幕、无平台角标 |

**任一维度不通过 = 该条不合格**，重跑并记录淘汰率——这个淘汰率直接决定"按需生成"的真实成本（§9 的 `r`）。

### 5.4 基线产出（写进配置，不写死在代码）

| 基线项 | 用途 | 落点 |
|---|---|---|
| 试穿 P50/P95 | SLO、告警阈值、前端进度文案 | `SLO_TRYON_P95=30s` |
| 视频 P50/P95 | 同上 | `SLO_VIDEO_P95=240s` |
| 单张试穿成本 | 额度定价、预算 | `COST_TRYON=[待填]` |
| 单条视频成本 | 同上 | `COST_VIDEO=[待填]` |
| 失败率与错误分布 | 退次、熔断阈值、文案 | `RETRY_MAX=3`、熔断阈值 |
| 挑片淘汰率 `r` | 真实成本 = 单价 × (1+r) | 成本公式入参 |

### 5.5 增量成本（按需模式下的变化）

按需生成后，**"新增素材"不再等于"全量重跑"**：

| 动作 | 需要提前做的 | 增量成本 |
|---|---|---|
| 加 1 套服装 | 素材入库（source 图 ≥3）；首次被用户选到时生成 1 张试穿图 | 1 次试穿 + 该用户后续按需的视频 |
| 加 1 支舞蹈 | 音轨与动作模板入库 | 0（首次被选时才生成） |
| 加 1 个模特 | 三张 model_asset + 授权说明 | 0（首次试穿/生成时产生） |
| 改服装图（视觉变了） | look 重跑 + 级联失效 | 1 次试穿 + 受影响组合下次访问时重生 |
| 改舞蹈音轨/动作 | `template_version+1` + 级联失效 | 0 次上游调用，缓存自然失效 |

> 结论：**按需模式把"素材上新的固定成本"降到了接近 0，把成本变成了"随使用量线性增长"**。代价是每次都要等、且成本不可预测——所以额度和月度预算护栏是必须的（§9）。

---

## 6. 运行时接口

### 6.1 鉴权

- 登录：`POST /api/v1/auth/login` —— `invite_code`（必填）+ `phone` + `sms_code`（可选，`AUTH_PHONE_REQUIRED` 控制）。
  - 返回 `token`（JWT，HS256，7 天）、`expires_at`、`user{id,nickname,quota_remaining}`、`is_new_user`。
  - 首次登录建 user + 额度账户 + 发放新人额度（`SIGNUP_GRANT`，默认 20 次）+ 写 ledger。
- 鉴权：`Authorization: Bearer <token>`；**本地验签**，不查库；封禁名单内存缓存 60s。
- 邀请码：存在、未过期、`used_count < max_uses`、active；注册成功 `used_count+1`（条件更新防超发）。
- 限流：同 IP 10 次/分钟；同手机号 1 次/60s。

### 6.2 目录查询

`GET /api/v1/catalog` —— 只返回"素材清单 + 缓存提示"，**不返回可用组合全集**：

```json
{
  "models": [{ "code": "M01", "name": "...", "cover": "..." }],
  "outfits": [{ "code": "O01", "name": "白色连衣裙", "cover": "..." }],
  "dances": [{ "code": "D01", "name": "...", "duration_ms": 4200, "cover": "..." }],
  "looks": [{ "model_code": "M01", "outfit_code": "O01", "look_id": 12,
              "status": "approved", "image": "<试穿图>" }],
  "cache": [{ "combo_key": "M01-O01-D01", "cached": true }],
  "original_look": { "look_key": "M01-O00", "image": "<模特封面>" }
}
```

- `cache` 只用于"点了会更快"的提示（可选展示"已有缓存，秒出"），**不是可用性判据**。
- 缓存：进程内 60s + `ETag`；`looks` 变化频繁时可缩短到 15s，或由前端在确认后主动刷新。

### 6.3 生成：试穿与视频（两段异步任务）

> 两段都是 **`202 Accepted` + 任务 ID**，前端轮询/SSE 取状态。区别只在于耗时：试穿秒级、视频分钟级。**v1.0 与 v2.0 契约完全一致**。

**阶段一：试穿**

`POST /api/v1/looks`

```json
{ "model_id": 1, "outfit_id": 3, "request_id": "b7c1f0e2-..." }
```

响应（202）：

```json
{
  "look_id": 12,
  "task_id": "01JQ8Z3K7M9P2R5T8V0X1Y4B6C",
  "status": "generating",
  "reused": false,
  "poll_after_ms": 1500,
  "quota": { "remaining": 20, "held": 0 }
}
```

- **已有 `approved` 的 look** → 200 返回 `status="approved"` + `image_url`（`reused: true`），不建任务、不扣额度。
- **不扣视频额度**：试穿是"看效果"，用户可能换好几件；额度只在视频阶段冻结。
- 幂等：`(user_id, request_id)` 唯一；并发重复提交返回同一 `task_id`。

`GET /api/v1/looks/{id}` → `{ look_id, status, image_url?, task_id, error? }`（`generating` 时前端每 1.5s 轮询，最长 60s 后提示可稍后查看）。

`POST /api/v1/looks/{id}/confirm` → 用户确认试穿图：`status='approved'` + `approved_at`，返回 look 快照。**确认是视频生成的前置条件**；未确认时 `POST /videos` 返回 `409 LOOK_NOT_APPROVED`。确认接口幂等。

**阶段二：视频**

`POST /api/v1/videos`

```json
{ "look_id": 12, "dance_id": 2, "request_id": "c1f0e2a4-..." }
```

响应（202）：

```json
{
  "task_id": "01JQ9A...",
  "status": "queued",
  "progress": 0,
  "cached": false,
  "poll_after_ms": 3000,
  "quota": { "remaining": 19, "held": 1 }
}
```

- 原装 look 传 `look_id: null` + `model_id`（或 `look_key: "M01-O00"`）。
- **扣费采用"冻结 → 确认/退款"**：提交时 `held+1`，成功 `held-1 & used+1`，失败/超时/取消 `held-1` 并写 refund 流水。
- 幂等：`(user_id, request_id)` 唯一；同一 `(user_id, combo_key)` 已有成功作品时直接返回原作品（`reused: true`），不重复扣费。

`GET /api/v1/videos/{task_id}`：任务状态（同 `GET /tasks/{id}` 的视频视图）。

`GET /api/v1/tasks/{task_id}`：任务快照 `{ task_id, kind, status, progress, video?, look?, error?, quota }`。

`GET /api/v1/tasks/{task_id}/events`：SSE（`text/event-stream`），事件 `state` / `progress` / `done` / `error`，15s 心跳，支持 `Last-Event-ID` 续传；最长 10 分钟后转轮询。

### 6.4 作品与个人数据

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/v1/generations/{public_id}` | 作品详情（实时签新 URL） |
| POST | `/api/v1/generations/{public_id}/play-url` | 重签播放地址（链接过期时） |
| GET | `/api/v1/generations/{public_id}/download` | 302 → 带 `attachment` 的签名地址 |
| GET | `/api/v1/me/works?cursor=&limit=20` | 我的作品（游标分页） |
| GET | `/api/v1/me/quota` | `{total_granted, used, held, remaining}` |
| POST | `/api/v1/me/tasks?status=active` | 或 `GET /api/v1/me/tasks`：进行中的任务（刷新页面后恢复进度） |
| POST | `/api/v1/events` | 埋点（play/download/share），失败不影响主流程 |

> **关键**：用户离开页面再回来，靠 `GET /me/tasks` 找到未完成任务继续轮询——这是异步体验的必备能力。

### 6.5 错误码表（前端按 code 分支）

| HTTP | code | 含义 | 前端行为 |
|---|---|---|---|
| 401 | `UNAUTHORIZED` | 无/过期 token | 跳登录 |
| 403 | `INVITE_INVALID` | 邀请码无效/用尽/过期 | 提示联系内测负责人 |
| 403 | `ACCOUNT_DISABLED` | 账号被封 | 提示联系客服 |
| 402 | `QUOTA_EXHAUSTED` | 额度不足（`remaining<=0`） | 展示"额度用完"页 |
| 404 | `LOOK_NOT_FOUND` | look 不存在/已下线 | 回到选服装 |
| 409 | `LOOK_NOT_APPROVED` | 试穿未确认就想出视频 | 回到确认步骤，**不扣额度** |
| 409 | `LOOK_GENERATING` | 试穿还在生成 | 停留等待并轮询 |
| 404 | `DANCE_NOT_FOUND` | 舞蹈不存在/已下线 | 刷新 catalog |
| 404 | `TASK_NOT_FOUND` | 任务不存在/已清理 | 回首页刷新 |
| 403 | `TASK_FORBIDDEN` | 任务不属于当前用户 | 不重试，上报 |
| 409 | `TASK_NOT_CANCELABLE` | 已进入生成阶段，不可取消 | 隐藏取消按钮 |
| 409 | `IDEMPOTENCY_CONFLICT` | 同一 `request_id` 用于不同参数 | 换 `request_id` 重试 |
| 429 | `RATE_LIMITED` | 触发限流/单用户并发上限 | 提示稍后重试 |
| 503 | `UPSTREAM_UNAVAILABLE` | 上游全部熔断/超预算 | "生成服务维护中，次数未扣除" |
| 503 | `MAINTENANCE` | 维护开关 | 维护页 |
| 500 | `INTERNAL` | 未预期错误 | 通用错误 + 上报 |

> 失败一律**不扣额度**（冻结的会释放）；用户看到的文案只描述"发生了什么 + 次数已退回"，不暴露上游名称与原始报错。

### 6.6 并发、幂等与额度一致性

**规则 1：一次点击 = 一个任务 = 一次冻结。**

- 唯一键 `(user_id, request_id)`；客户端每次点击生成 UUID，重试复用。
- 同参重复提交返回同一 `task_id`，不产生第二个任务、不重复冻结。

**规则 2：额度必须"冻结 → 确认/释放"，禁止直接扣减。**

- 提交：`UPDATE quota_account SET held = held + 1 WHERE user_id=? AND total_granted - used - held > 0`，0 行 → `402`。
- 成功：`held-1, used+1`（同一事务内 + 写 ledger `commit`）。
- 失败/超时/取消：`held-1`（+ 写 ledger `refund`），**保证失败不扣费**。
- 试穿不冻结（`quota_state='none'`）。
- 单语句条件更新 + 同一事务，**禁止先 SELECT 再 UPDATE**。

**规则 3：单用户并发与日限额。**

| 限制 | 默认 | 说明 |
|---|---|---|
| 视频并发 | 1 | 同一用户同时只能有 1 个视频任务在跑（避免排队互相挤占） |
| 试穿并发 | 2 | 允许快速连看几件衣服 |
| 视频日限额 | 20 次/日 | 防刷；与赠送额度独立 |
| 提交频率 | 1 次/2s（试穿 1 次/1s） | Nginx + 应用双保险 |
| 单 IP | 120 次/分钟 | |

**规则 4：网络失败不等于没生成。**

- 提交超时（建议 5s）后用相同 `request_id` 重试，必然拿到同一任务。
- 用户彻底断网也没关系：任务在跑，回来在"我的/进行中"里能看到。

**规则 5：容量口径。**

- 提交接口 = 1 次幂等查询 + 1 次条件更新 + 2 次插入 + 1 次签名，单实例 ≥300 QPS，瓶颈在 worker 与上游配额，不在 API。
- 队列积压是**主要容量风险**：`queued` 行数 > 50 或最老 `queued_at` > 5 分钟 → 告警（§6.7.5）。

### 6.7 异步任务模型（正式架构）

> 这一节是产品的核心执行模型，不是"未来改造点"。试穿与视频共用同一张任务表、同一套状态机、同一套前端订阅方式。

#### 6.7.1 任务表即队列

```
领取任务：
SELECT id FROM generation_task
 WHERE status = 'queued'
   AND (lease_expires_at IS NULL OR lease_expires_at < now())
 ORDER BY queued_at
 LIMIT 1
 FOR UPDATE SKIP LOCKED;
```

- 领取后立即 `UPDATE ... SET status='generating', lease_owner=:worker, lease_expires_at=now()+60s, attempt=attempt+1`。
- 心跳：每 20s 续租到 `now()+60s`；进程崩溃 → 租约过期 → 巡检器把任务改回 `queued`（`attempt` 已计，防无限重试）。
- 全局并发：`WORKER_CONCURRENCY`（默认 3，必须 ≤ 上游配额）。**不做动态扩缩容**。
- 为什么不引 Redis/MQ：单人维护、日均百级任务，PG 行锁足够，且任务状态与业务数据同库可事务一致；到千级/日再换实现，不动表结构与接口。

#### 6.7.2 状态机与推进规则

| 当前 | 事件 | 目标 | 触发者 | 守卫 |
|---|---|---|---|---|
| queued | worker 领取 | generating | worker | lease 成功，attempt+1 |
| queued | 超过 `expires_at`（10 分钟） | expired | 巡检 | 释放冻结额度 |
| queued | 用户取消 | canceled | API | 仅排队中可取消 |
| generating | 上游产物就绪（回调/轮询） | mixing | worker | 产物可下载、规格合规 |
| generating | 可重试失败且 `attempt < max_attempts` | queued | worker | 退避 5s / 30s |
| generating | 不可重试失败 / 退次用尽 | failed | worker | 释放额度 |
| mixing | 合音轨+转码+上传+校验通过 | succeeded | worker | asset `verified`；tryon 落 look `ready` |
| mixing | 失败 | failed | worker | 释放额度 |
| 任意非终态 | 运维终止 | failed | 脚本 | 写审计 + 释放额度 |

- **CAS 推进**：`UPDATE generation_task SET status=:next WHERE id=:id AND status=:expected`；0 行即放弃。避免回调与轮询撞车、worker 重复消费、巡检与 worker 冲突。
- 终态：`succeeded` / `failed` / `canceled` / `expired`，不可再变。
- **缓存命中捷径**：`executor='cache_hit'` 的任务在创建事务里直接写 `succeeded`，跳过所有中间态（仍写任务行，保证作品可追溯）。

#### 6.7.3 结果回收：回调为主，轮询兜底

```
上游完成 ──(webhook)──→ POST /internal/upstream/callback ─┐
        └─(轮询兜底)──→ worker 定时 GET 上游 job ────────┴→ 标记产物就绪
                                                          ↓
  下载产物 → （video）合音轨 → 转码 → 上传 OSS → 校验 → 落库 → 推进状态
```

- **两者都要实现**：国内上游回调普遍不可靠（丢包、延迟、重复），只有轮询能保证不丢单；只有回调会把延迟拉长。
- 回调：HMAC-SHA256 验签 + 时间戳窗口 ±5 分钟 + `upstream_job_id` 幂等；**只登记产物就绪并立即 200**，不在回调里做转码。
- 轮询：5s 起，指数退避到 30s；连续 20 次无变化 → `UPSTREAM_TIMEOUT` + 告警。
- **后处理复用同一组函数**（§5.2 的合成/转码/校验），自测与线上同一套标准。

#### 6.7.4 幂等、重试、退次、超时、退款

**幂等**
- `UNIQUE(user_id, request_id)`；上游侧 `upstream_job_id` 部分唯一 + 回调 CAS。

**扣费（失败必退）**

| 阶段 | 行为 |
|---|---|
| 试穿提交 | 不冻结（`quota_state='none'`） |
| 视频提交 | `held+1` |
| 成功 | `held-1, used+1`，ledger `commit` |
| 失败/超时/取消 | `held-1`，ledger `refund` |

**重试与退次**

| 错误 | 重试 | 说明 |
|---|---|---|
| 上游 5xx / 超时 / 限流 | ✅ | 退避 5s、30s；`max_attempts=3`（含首次） |
| 内容审核拒绝 | ❌ | `UPSTREAM_CONTENT_BLOCKED`，直接 failed + 退款 |
| 参数非法 | ❌ | 修适配层映射，不重试 |
| 额度不足 | ❌ | 提交阶段拦 |
| 转码/上传失败 | ✅ 1 次 | 仍失败 → `TRANSCODE_FAILED` + 退款 |

- 同一任务内重试**不重复冻结**，因此退次是纯成本项，必须设上限。

**超时（三层，缺一层就挂死）**

| 层级 | 阈值 | 处理 |
|---|---|---|
| 排队超时 | 10 分钟 | `expired` + 退款，提示"当前排队较多，次数已退回" |
| tryon 单次 | 60 秒 | 可重试则回 `queued`，否则 `failed` |
| video 单次 | 240 秒 | 同上 |
| 任务总时长 | 15 分钟 | 强制 `failed` + 退款 + 告警 |
| worker 租约 | 60s 不续 | 回收为 `queued`（attempt 已计） |
| 客户端订阅 | SSE 10 分钟 / 轮询 15 分钟 | 断开不是失败，任务继续，提示"稍后到我的查看" |

**用户可见文案**：只给中性提示 + 内部 `error_code` 排查，**不暴露上游名称与原始报错**。

#### 6.7.5 容量与积压

| 指标 | 阈值 | 动作 |
|---|---|---|
| `queued` 行数 | > 50 | 告警；前端提示"排队较多" |
| 最老 `queued_at` | > 5 分钟 | 告警；考虑临时降 `WORKER_CONCURRENCY` 或提额 |
| 失败率（滚动 30 分钟） | > 20% 且样本 ≥20 | 熔断主厂商（§6.9.7） |
| 月度上游花费 | > `UPSTREAM_MONTHLY_BUDGET` 的 80% | 告警；超 100% 自动降级为"仅缓存命中可用" |

#### 6.7.6 前端订阅：轮询与 SSE

| 方案 | 何时用 | 要点 |
|---|---|---|
| 轮询 `GET /tasks/{id}` | **默认** | 1.5s 起，退避到 5s；页面隐藏暂停；终态即停 |
| SSE `/tasks/{id}/events` | 增强（视频分钟级体验） | `text/event-stream`、心跳 15s、`Last-Event-ID` 重放、10 分钟后转轮询 |
| 降级 | 微信/代理缓冲 SSE | 3s 无事件自动切轮询（**必须有**） |
| 恢复 | 刷新/重进页面 | `GET /me/tasks` 找回未完成任务，继续订阅 |

状态→文案映射见 §3.4；前端只判断 4 个归一态。

#### 6.7.7 v1.0 与 v2.0 的差异只有"容量与缓存策略"

| 维度 | v1.0（自测） | v2.0（规模化） | 前端是否改 |
|---|---|---|---|
| 任务模型 | 同一张表、同一套状态机 | 不变 | ❌ |
| worker | 单容器，并发 2～3 | 多 worker（同库 `SKIP LOCKED` 天然支持横向扩） | ❌ |
| 缓存 | 默认开（命中即秒出） | 更强预热、按热度分层 | ❌ |
| 额度 | 赠送次数 + 日限额 | 套餐/支付 | ❌（`quota.remaining` 语义不变） |
| 上游 | 可灵主 + 即梦备 | 多厂商 + 灰度比例 | ❌ |
| 上传 | 不支持 | 支持（`source='user'`） | 需新增页面，但接口是新增不是修改 |

### 6.8 缓存与演示缓存的实现口径

**三句话**：
1. **缓存是任务的一种"秒完成"路径**，不是另一套链路：`POST /videos` 先查 `combo`，命中则写一条 `executor='cache_hit'` 的 `succeeded` 任务 + 作品，返回同一个响应结构。
2. **演示缓存（可选）**：自测矩阵的 18 条产物可以标 `video_asset.source='selftest'`，在 `DEMO_CACHE_ENABLED=true` 时允许被命中；关掉后它们只是一堆不被引用的文件。
3. **版本是唯一的安全阀**：`look.version` / `dance.template_version` 一变，对应 combo 立即 `stale`；**任何缓存命中都必须比对版本，不允许"只比 key"**。

**缓存命中事务（视频）**

```
BEGIN
  1) 幂等：SELECT ... WHERE user_id=? AND request_id=?      -- 命中直接返回
  2) 校验 look：approved（原装跳过）
  3) SELECT ... FROM combo WHERE combo_key=? FOR UPDATE
     - status='cached' AND look_version=? AND dance_version=?
       AND current_asset.status='active'  → 命中
  4) 未命中 → 条件冻结额度 + INSERT task(status='queued') + 提交（worker 接管）
     命中   → 冻结额度 + INSERT task(status='succeeded', executor='cache_hit')
              + INSERT generation + ledger commit + hit_count+1
COMMIT
→ 签发 play_url / poster_url → 返回
```

> 缓存命中仍然是"扣 1 次额度"——用户得到了一条作品。若产品希望"缓存命中不扣费"，只改这一处判断，不影响其他逻辑。

---

### 6.9 上游模型适配层与切换机制

> **定位**：这是"唯一允许出现第三方厂商字段"的隔离层。**试穿与视频都由 worker 通过它调用上游**；自测矩阵跑批用的是同一套实现（只是由 CLI 触发，不走 HTTP）。接口 5 个方法固定，实现先做一家、备一家。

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
- **v1.0 的用法**：worker 按配置选厂商；自测矩阵跑批用同一套配置（`produce --provider=kling` 覆盖），批次记录写入 `self_test_batch`，与在线共用一份成本口径。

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

> 结论：**v1.0 默认用可灵**（试穿 + 视频都走它）。若某条反复失败，允许**人工**用即梦跑这一条兜底（能拿到片就行，不要求当期就写出第二家实现）；但"可切换"的验收标准是 §6.9.9 的 mock + 接口，而不是"已经有两家实现在跑"。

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
| 全部不可用 | 主备均熔断 | 降级为"仅缓存命中可用" + 新任务直接返回 `503 UPSTREAM_UNAVAILABLE` 并退款；同时打开维护提示 |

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
| `review_score`（自测矩阵挑片） | 质量对比，选型依据 |

> 这些字段落在 `task_attempt`（任务每次尝试一行：`task_id / attempt / provider / upstream_job_id / cost_note / duration_ms / result / error_code`），自测跑批与在线生成**共用同一张表**，口径完全一致：一次成片的真实成本 = 该任务所有 attempt 成本之和。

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

| 项 | v1.0（自测版） | v2.0（规模化版） |
|---|---|---|
| 接口定义 | ✅ **完整定义**（5 方法 + JobSpec + capabilities + 错误码） | 不变 |
| 实现数量 | **1 家（可灵）+ 1 个 mock** | 可灵 + 即梦 + 第三家 |
| 使用位置 | **worker 在线调用** + 自测矩阵跑批共用 | worker（多实例）+ 灰度 |
| 凭证下发 | **只存在于 worker 容器**，API 容器不加载 | worker 容器持有（API 仍不持有） |
| 回调端点 | ✅ `/internal/upstream/callback`（验签 + 幂等 + 只登记） | 不变，增加重推查询 |
| 灰度/熔断 | 灰度关闭（`PROVIDER_GRAY_RATIO=0`），**熔断开启**（失败率 >20% 切备） | ✅ 全开 |
| 实时 API 调用 | ✅ **必须**（按需生成的产品前提） | ✅ |

**v1.0 必须交付的两样东西**：

1. `providers/kling` 的真实实现（试穿 + 视频两类 `taskKind`）。
2. **`providers/mock`**：按接口契约返回本地测试产物，可配置延迟/失败/超时。它让本地开发、压测、退款演练**不花钱、不受上游抖动影响**；也是 CI 里唯一能跑通全链路的实现。

> 一句话：**v1.0 真的调上游，但把"换厂商"和"不花钱测"两条路都留好了。** 前者靠适配层，后者靠 mock。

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

**关键论据**：这个项目的"重活"在 worker（调上游、ffmpeg、上传、入库），"轻活"在 API（受理、查询、签名）。用 TS 可以让 **worker、API、自测脚本共用一套数据访问层与类型定义**，试穿/视频的枚举与状态映射只写一次。这是单人维护最大的省力点。

### 7.3 数据库

| 方案 | 优点 | 缺点 | 结论 |
|---|---|---|---|
| **PostgreSQL 15（云 RDS）** | 生成列、部分唯一索引、`jsonb`（审计 before/after）、CHECK 约束、事务强 | 国内云 MySQL 优惠活动更多 | ✅ **推荐** |
| MySQL 8 | 国内最普及、便宜、运维资料多 | 部分唯一索引缺失（需用触发器/应用层兜）、JSON 能力稍弱 | 完全可接受，属并列备选 |

本项目用到的两个"非它不可"的特性：`remaining` 生成列 + `UNIQUE(combo_id) WHERE status='active'` 部分唯一索引。MySQL 需绕路实现，PG 直接写。数据量：18 组合、内测数百用户、数千生成记录——**单实例、无分区、无读写分离**。

### 7.4 缓存 / 队列

| 组件 | 首版 | 理由 | 何时引入 |
|---|---|---|---|
| Redis | ❌ 不引入 | 额度原子性靠 PG 条件更新；目录缓存放进程内 60s；任务队列就是 `generation_task` 表 + `SKIP LOCKED`；多一个组件就多一个故障点与一份运维 | 需要**跨实例共享缓存**或分布式限流时才引入 |
| 消息队列（MQ） | ❌ 不引入 | 队列就是 `generation_task` 表（见 §6.7.1）：`SKIP LOCKED` + lease，任务与业务同库可事务一致；日均百级～千级足够 | 任务量到**万级/日**或需要跨库分区消费时才评估 |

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
| 调度（自测跑批） | 手动执行（`pnpm produce --matrix`），配 `screen`/`nohup` | 自测是低频人工动作，不需要 Airflow/cron 集群；线上调度由 worker 常驻进程完成 |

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

### 8.1 环境划分

| 环境 | 用途 | 域名 | 数据库 | 上游 |
|---|---|---|---|---|
| local | 开发自测 | localhost | Docker PG | **mock provider**（不花钱） |
| staging | 联调/验收 | `staging.example.com` | 独立 RDS（小规格） | 真实上游 + 日预算 50 元 |
| prod | 内测 | `example.com` | 生产 RDS | 真实上游 + 月度预算 |

- 三套独立的 OSS Bucket 与 CDN 配置；**staging 的产物不得出现在 prod**。
- 上游密钥只在 staging/prod 的 worker 环境变量里；**api 容器不注入密钥**（物理上防止误调上游）。

### 8.2 域名、备案、HTTPS（关键路径，第一天启动）

- 主体：**企业主体**（个人备案对"AI 生成内容"类目通过率低）；服务内容按实际选择，**避免勾选"视频/直播"等需要前置审批的类目**，否则会触发《网络文化经营许可证》等要求。
- 域名：主域 + `media.` 媒体域（两个都要备案；静态与媒体分域便于 CDN 策略与鉴权分离）。
- HTTPS：免费 DV 证书（阿里云/腾讯云），Nginx 终止 TLS；开启 HSTS、TLS1.2+；媒体域与 API 域都强制 HTTPS。
- 备案期间：用 staging 域名（香港/海外节点或 IP）做内部演示，**不要**在未备案域名上做公开推广。
- 时间：7～20 个工作日；**这是唯一不能靠加班压缩的环节**。

### 8.3 配置管理

- 12-Factor：全部走环境变量，代码里零硬编码；`.env.example` 入仓，真实值放服务器 `~/.env`（600 权限）。
- 必填校验：启动时检查关键变量（`DATABASE_URL` / `JWT_SECRET` / `UPSTREAM_KEY` / `OSS_*` / `CDN_SIGN_KEY`），缺失即启动失败（**不要等到第一次生成才报错**）。
- 开关化：`CACHE_ENABLED`、`DEMO_CACHE_ENABLED`、`WORKER_CONCURRENCY`、`MAINTENANCE`、`GENERATION_PROVIDER`、`PROVIDER_GRAY_RATIO`、`UPSTREAM_MONTHLY_BUDGET`。
- 变更流程：改 `.env` → 重启对应容器（`docker compose up -d api worker`）→ 验证 `/healthz` 与一条试穿。**不做热加载**（单人维护，重启更可控）。

### 8.4 基础安全与权限

| 面 | 措施 |
|---|---|
| 传输 | 全站 HTTPS；HSTS；媒体域签名走 HTTPS |
| 认证 | JWT 7 天；封禁名单 60s 缓存；邀请码一次性/限次 |
| 越权 | 所有查询强制 `user_id` 过滤（作品/任务）；任务查询校验归属，不匹配返回 403 |
| 媒体 | 私有 Bucket；CDN URL 鉴权（`auth_key` + 过期时间）；禁用目录列举；下载走 302 短 TTL |
| 输入 | 参数白名单 + 正则校验（`^M\d{2}-O\d{2}-D\d{2}$`）；禁止把上游错误原文透传 |
| 密钥 | 只存服务器环境变量；不入仓、不打日志；每季度轮换 |
| 数据库 | 不暴露公网；仅安全组内网访问；最小权限账号（应用账号无 DDL 权限） |
| 审计 | 所有人工/脚本写操作落 `audit_log`（谁、何时、改了什么） |
| 内容合规 | 生成内容含 AI 标识（§10.3）；上游审核拒绝的文案不暴露细节 |
| 依赖 | 锁定版本；上线前 `npm audit --omit=dev` 无高危 |

### 8.5 备份与恢复

| 对象 | 策略 | 恢复目标 |
|---|---|---|
| PostgreSQL | 每日自动备份（保留 7 天）+ 每日 `pg_dump` 到 OSS（保留 30 天） | RPO 24h / RTO 1h（首版可接受） |
| OSS 素材与产物 | 开启版本控制；`looks/`、`videos/` 不删除只标记 | 误删可回滚 |
| 配置 | `.env` 加密备份到密码管理器 | 手工恢复 10 分钟 |
| 恢复演练 | 上线前做一次：备份 → 新建实例 → 恢复 → 跑一条试穿 | 必须真做一次，不能只写文档 |

**回滚**：应用镜像打 tag（`v1.0.0`），回滚 = `docker compose` 切回上一 tag + 重启；数据库迁移只做加法（加列/加表），**不做破坏性变更**，因此回滚不需要回退数据。

### 8.6 上线步骤（v1.0 内测）

1. 备案通过，域名解析就绪，HTTPS 生效（两个域都验）
2. staging 跑通：登录 → 试穿 → 确认 → 视频 → 我的 → 下载（真实上游）
3. 自测矩阵 18 条跑完，基线报告归档（成功率/P95/单条成本/淘汰率）
4. prod 部署：Compose 起 nginx + api + worker；`/healthz` 200；worker 日志显示开始领任务
5. 邀请码生成 10 个；用**非测试账号**走一遍完整链路
6. 确认额度冻结/退款正确：故意让一条视频失败（用 mock 或错误参数），核对 `held` 归零、ledger 有 refund
7. 监控与告警生效：队列积压、失败率、月度预算三条必须验
8. 回归：桌面 Chrome/Edge（1280/1440/1920）+ Safari（≥1024）；手机 iOS Safari / Android Chrome（375/390）
9. 发码内测；每日看三张表：任务失败分布、P95 耗时、单条成本

### 8.7 最小监控（一张表讲完）

| 指标 | 阈值 | 告警方式 |
|---|---|---|
| 接口 5xx 率 | > 1%（5 分钟） | 短信 |
| 提交接口 P95 | > 500ms | 邮件 |
| 试穿 P95 / 成功率 | > 45s / < 90% | 短信 |
| 视频 P95 / 成功率 | > 5min / < 85% | 短信 |
| 队列积压 | > 50 或最老 > 5min | 短信 |
| 上游失败率 | > 20%（30 分钟，样本 ≥20） | 短信 → 触发熔断 |
| 月度上游花费 | > 80% 预算 | 邮件；>100% 自动降级 |
| 磁盘 / PG 连接数 | > 80% | 邮件 |

实现：云监控（ECS/RDS 基础指标）+ 应用 `/metrics` 轻量文本 + 日志服务关键事件（任务失败、熔断、退款异常）。**不上 Prometheus 全家桶**。

---

## 9. 成本结构

### 9.1 变动成本（按需生成的核心）

```
单次视频成本   C_video = P_video × (1 + r_v) + C_cdn
单次试穿成本   C_tryon = P_tryon × (1 + r_t) + C_cdn_small
一次完整出片   C_run   = C_tryon + C_video          // 用户走完"试穿→确认→视频"
月度变动成本   C_month = N_video × C_video + N_tryon × C_tryon

P_video  = 上游单条 4s/9:16 视频单价      [待填]
P_tryon  = 上游单张试穿图单价             [待填]（通常 < 视频 1/5）
r_v / r_t= 重试与淘汰率（自测基线，初期 0.2～0.5）
C_cdn    ≈ 36MB × CDN 流量单价 ≈ 0.007 元/次播放（0.2 元/GB 时）
```

**代入（r=0.3，量级示意）**

| 项 | 数量/单价 | 小计 |
|---|---|---|
| 单次试穿 | 1 × (1+0.3) = 1.3 次调用 × [待填] | 1.3 × P_tryon |
| 单次视频 | 1 × (1+0.3) = 1.3 次调用 × [待填] | 1.3 × P_video |
| 一次完整出片 | 试穿 + 视频 + 转码（0）+ CDN | 1.3 × (P_tryon + P_video) |
| 若 P_video = 2 元、P_tryon = 0.4 元 | — | **约 3.1 元/条**（量级：数元/条） |

> 上游单价必须实测填表（§6.9.8 接入清单里逐家确认计费单位：按次/按秒/按张）。**在单价未知前不要定价、不要承诺"免费无限次"**。

### 9.2 固定成本（月度，量级）

| 项 | 规格 | 月成本（量级） |
|---|---|---|
| ECS | 2C4G（api + worker + nginx） | 100～200 元 |
| RDS PostgreSQL | 2C4G + 50GB | 200～400 元 |
| OSS | 素材 + 产物（按量） | 首月 < 20 元 |
| CDN | 静态 + 媒体（按量） | 播放 1 万次 ≈ 4 元 |
| 短信 | 登录验证码 | 0.04 元/条 |
| 域名/证书 | 1 域名 + 免费证书 | < 10 元/月 |

**固定成本 ≈ 300～600 元/月**，与用量基本无关；真正随量增长的是**上游调用**。

### 9.3 额度与预算护栏（按需模式必须有）

| 护栏 | 默认 | 作用 |
|---|---|---|
| 新人赠送 | 20 次 | 内测体验 |
| 单用户日限额 | 20 次视频 | 防刷 |
| 单用户并发 | 视频 1 / 试穿 2 | 防挤占 |
| 全局月度预算 | `UPSTREAM_MONTHLY_BUDGET` | 到 80% 告警、100% 自动降级为"仅缓存命中" |
| 单任务最大尝试 | 3 | 防单条无限烧钱 |

**算一笔账（务必在发码前算）**：100 个内测用户 × 人均 20 次视频 = 2000 条 × 3.1 元 ≈ **6200 元**（含试穿与重试）。若预算只有 2000 元，就把人均次数降到 6 次或把赠送改为"每天 3 次"。

### 9.4 自测矩阵的一次性成本

18 条视频 + 5 张试穿，按 r=0.5 估算：18×1.5×P_video + 5×1.5×P_tryon ≈ **几十到几百元**。这笔钱买到的是**延迟基线、成本基线、质量基线**——比上线后被用户发现"3 分钟才出片"划算得多。

---

## 10. 风险与备选

### 10.1 上游不稳定（风险最高的一个）

没有预生成兜底，上游抖一下用户就在等。**必须四层防护**：

| 层 | 措施 |
|---|---|
| 重试 | 同厂商退避重试 ≤3 次（不重复扣费） |
| 熔断 | 滚动 30 分钟失败率 >20% → 熔断主厂商，切备厂商（§6.9.7） |
| 降级 | 全挂 → `MAINTENANCE`，前端只展示已有缓存/作品，新请求明确"暂停生成" |
| 退款 | 失败/超时/取消 100% 释放冻结额度，并在文案里明说 |

**备选**：主备双厂商常驻（成本 ×1 但可用性显著提升）；或对热门组合做"缓存池预热"（把不确定性转移回缓存）。

### 10.2 音轨授权

- 只用三类来源：自制、明确可商用授权、免版税（`dance.audio_rights` 必须填）。
- 授权凭证（合同/授权书/截图 + 期限）归档到私有 OSS，`license_note` 记索引。
- 舞蹈动作本身也可能涉及编舞版权：优先用自制/授权动作，避免直接复刻热门编舞。
- **下架预案**：单支舞蹈下架 = `dance.status='offline'` + 对应 combo 置 `disabled`；用户历史作品是否继续可播，按授权条款决定（若必须下架，需提前设计"作品失效提示"，这是产品决策）。

### 10.3 内容合规与 AI 标识

- 上游内容审核拒绝 → `UPSTREAM_CONTENT_BLOCKED`，全额退款，不重试。
- 生成内容需符合《生成式人工智能服务管理暂行办法》相关要求：显著标识 AI 生成（角标或元数据），保存日志不少于 6 个月。
- 模特肖像授权必须书面（`license_note`），否则一旦投诉，整个产品下架。

### 10.4 延迟与体验风险

- 视频 P95 可能到 4～6 分钟：靠"可离开 + 我的可见 + 完成提示"降低焦虑，不要靠动画掩饰。
- 排队积压：并发 3、日均 100 单尚可；日均 500 单必须加 worker 或提额。
- **演示风险**：内测演示时上游恰好慢 → 用 `DEMO_CACHE_ENABLED` 的演示缓存兜底，并明确告知这是缓存命中（诚实比假装快更重要）。

### 10.5 成本失控

- 单用户刷量、上游计费单位理解错误（按秒 vs 按次）、重试风暴是三个主要漏点。
- 护栏：日限额 + 并发 1 + 月度预算 + 单任务最大尝试；每周对账一次（上游账单 vs 任务数 × 单价）。

### 10.6 缓存脏数据

- 症状：用户换了脸/换了衣服，仍拿到旧片。
- 防护：`look_version` / `dance_version` 双版本校验 + 级联 `stale` + 缓存命中前校验 `current_asset.status='active'`。
- 排查：`combo` 行上有 `invalid_reason` 与 `cached_at`，一条 SQL 就能看出是否错配。

### 10.7 素材追加

- 按需模式下加素材几乎零固定成本，但**质量不可控**：新服装第一次试穿可能不合格 → 必须保留"运营预检"流程（上线前人工跑一次该服装的试穿，通过后再开放）。
- 建议：`outfit.status='active'` 前要求"至少有一张人工确认过的 look"，否则用户第一次点就可能拿到烂图。

### 10.8 存储成本

- 每条视频 3～5MB，1000 条 ≈ 4GB；按需模式增长比预生成慢（只有被生成过的才存）。
- 90 天未被命中且非热门的资产可归档到低频存储；**不要删用户作品引用的资产**。

---

## 11. 里程碑与工作量估算（单人）

> 按每周 5 人日计；人日为**编码+自测**，不含上游等待与备案等待。

| 里程碑 | 内容 | 人日 | 周次 | 依赖 |
|---|---|---|---|---|
| M0 准备 | 云资源、域名、备案提交、上游账号与资质、目录结构 | 1 | W1（与研发并行） | — |
| M1 数据与素材 | 建表、迁移、`catalog.yaml`、`sync-catalog`、素材上传与校验 | 2.5 | W1 | M0 |
| M2 任务骨架 | `generation_task` 表、状态机、CAS、队列领取、租约、巡检、额度冻结/退款 | 3.5 | W1～W2 | M1 |
| M3 Provider 适配层 | 5 方法接口、可灵实现、mock 实现、状态/错误码归一、回调验签、重试 | 3.5 | W2 | M2 |
| M4 worker（试穿） | 领任务 → 调上游 → 轮询/回调 → 下载校验 → 上传 → 落 look → 推进状态 | 2 | W2～W3 | M3 |
| M5 worker（视频） | 首帧取 look 图 → 调上游 → 合音轨 → 转码 → 上传 → 落 asset/generation → 退款 | 3 | W3 | M4 |
| M6 接口层 | 鉴权/邀请码/额度、catalog、`POST /looks`、confirm、`POST /videos`、tasks/SSE、我的、错误码 | 4 | W3 | M2 |
| M7 前端单页 | 三步选择、试穿确认态、进度（轮询+SSE 降级）、结果页、我的、空态/额度不足 | 4.5 | W3～W4 | M6 |
| M8 缓存与自测矩阵 | combo 缓存读写、版本级联失效、18 条自测跑批与基线报告 | 2.5 | W4 | M5 |
| M9 部署与观测 | Compose、Nginx、证书、监控告警、预算开关、备份恢复演练 | 2 | W4～W5 | M6 |
| M10 验收与内测 | 全链路回归、失败退款演练、10 人内测、问题修复 | 2.5 | W5 | 全部 |

**合计 ≈ 31 人日 ≈ 6～6.5 周**（含 2～3 天缓冲按 7 周排）。

**关键路径**：备案（7～20 工作日，与研发并行，不可压缩）→ M0 当天提交。**次关键路径**：M3 适配层（上游文档/沙箱拿到的时间决定 M4/M5 何时能真跑，建议第一天就申请）。

**可裁剪项（若时间不够）**：SSE（只留轮询，-0.5 人日）、缓存（-1.5 人日，但成本与等待翻倍）、我的作品分页（首版全量，-0.5）、邀请码后台（用 SQL 发码，-0.5）。

---

## 附录 A：配置项清单（环境变量）

```
# 基础
NODE_ENV=production
PORT=3000
DATABASE_URL=postgres://...
JWT_SECRET=[32+ 随机]
APP_BASE_URL=https://example.com

# 鉴权与额度
AUTH_PHONE_REQUIRED=true
INVITE_REQUIRED=true
SIGNUP_GRANT=20
DAILY_VIDEO_LIMIT=20
USER_VIDEO_CONCURRENCY=1
USER_TRYON_CONCURRENCY=2

# 任务与 worker
WORKER_CONCURRENCY=3
TASK_QUEUE_TIMEOUT_MS=600000
TASK_TRYON_TIMEOUT_MS=60000
TASK_VIDEO_TIMEOUT_MS=240000
TASK_MAX_TOTAL_MS=900000
TASK_MAX_ATTEMPTS=3
LEASE_TTL_MS=60000

# 缓存
CACHE_ENABLED=true
DEMO_CACHE_ENABLED=false
CACHE_STALE_DAYS=90

# 上游
GENERATION_PROVIDER=kling
GENERATION_PROVIDER_FALLBACK=jimeng
PROVIDER_GRAY_RATIO=0
PROVIDER_DISABLED=
UPSTREAM_KEY=[待填]
UPSTREAM_CALLBACK_SECRET=[待填]
UPSTREAM_MONTHLY_BUDGET=2000

# 存储与 CDN
OSS_ENDPOINT / OSS_BUCKET / OSS_ACCESS_KEY / OSS_SECRET_KEY
CDN_MEDIA_BASE=https://media.example.com
CDN_SIGN_KEY=[待填]
URL_TTL_PLAY=7200
URL_TTL_DOWNLOAD=600

# 开关
MAINTENANCE=false
SELFTEST_MODE=false
```

## 附录 B：待产品/业务确认项

| # | 问题 | 影响 | 默认建议 |
|---|---|---|---|
| B1 | 准入方式：邀请码 / 手机号白名单 / 两者 | 登录与注册链路 | 邀请码 + 手机号 |
| B2 | 赠送多少次数？人均预算多少？ | 额度、月度成本 | 20 次/人，预算 2000 元 |
| B3 | 试穿是否扣次数？ | 额度口径 | 不扣；只在视频扣 1 次 |
| B4 | 同一用户重复生成同 look×舞蹈，是否新作品？ | 唯一约束、成本 | 不新建，复用已有作品 |
| B5 | 用户不满意试穿图，能否自行重跑？ | 试穿并发、成本 | v1.0 不允许（运营侧重跑）；v1.1 允许，每日 3 次 |
| B6 | 各舞蹈时长（3/4/5 秒）？ | 转码参数、成本 | 统一 4 秒 |
| B7 | "原装"是否独立展示？ | 维度、流程 | 是，默认选中、排第一，图用模特封面 |
| B8 | 视频是否加水印/AI 标识？ | 合规、转码 | 必须加 AI 标识（角标或元数据） |
| B9 | 音轨授权责任人是谁？ | 合规风险 | 业务负责人，凭证归档 |
| B10 | 内测规模与时长？ | 预算、容量 | 10～50 人，2 周 |
| B11 | 缓存命中是否也扣次数？ | 计费口径 | 扣（用户得到一条作品）；若希望"回看不扣"，改为不扣 |
| B12 | 视频失败文案与补偿方式？ | 体验 | "次数已退回，可重试" |
| B13 | 用户能否取消排队中的任务？ | 接口、队列 | 允许（仅 queued 可取消） |

## 附录 C：给全栈工程师的评审清单

**数据与素材**
- [ ] `outfit` 不含 `model_id` / `on_model_url`；人衣绑定只在 `look`
- [ ] 每模特 `model_asset` 三类各一张、`is_cover` 唯一
- [ ] `look` 唯一 `(model_id, outfit_id)`；`version` 变更必须级联 combo 失效
- [ ] 原装 look 不建行（`look_id NULL`），key 为 `O00`
- [ ] `dance.template_version` 变更必须级联 combo 失效

**任务与队列**
- [ ] `generation_task` 有 `kind`、`lease_*`、`attempt`、`quota_state`、三层超时字段
- [ ] 领取任务用 `FOR UPDATE SKIP LOCKED` + 租约续期
- [ ] 所有状态迁移走 CAS（0 行即放弃）
- [ ] `(user_id, request_id)` 唯一；重试复用同一 `request_id`
- [ ] 失败/超时/取消 100% 释放 `held`，并写 refund 流水
- [ ] 试穿不冻结额度；视频冻结 1 次
- [ ] 回调验签 + 时间戳窗口 + `upstream_job_id` 幂等；回调不转码
- [ ] 轮询兜底存在，且与回调共用同一后处理函数

**缓存**
- [ ] 命中必须同时校验 `status='cached'` + `look_version` + `dance_version` + `asset.status='active'`
- [ ] 缓存命中仍写任务行（`executor='cache_hit'`），可追溯
- [ ] `DEMO_CACHE_ENABLED=false` 时 `selftest` 产物绝不被命中

**接口与前端**
- [ ] 提交返回 202 + `task_id`，不阻塞等结果
- [ ] `GET /tasks/{id}` 与 SSE 返回字段一致，前端只认 4 个归一态
- [ ] `GET /me/tasks` 支持刷新后恢复进行中任务
- [ ] 额度不足、维护中、素材下线三种状态的 UI 都覆盖
- [ ] 视频 9:16 不拉伸；桌面与移动端均先封面后手势起播
- [ ] 错误码按 §6.5 实现，前端只认 `code`

**上线**
- [ ] 上游密钥只在 worker；api 容器无密钥
- [ ] 月度预算到 100% 自动降级为"仅缓存可用"
- [ ] 队列积压、失败率、P95、预算四条告警已验
- [ ] 备份恢复演练真做过一次

## 附录 D：术语

| 术语 | 含义 |
|---|---|
| 按需生成 | 用户每次点击都真实调用上游，不依赖提前备好的成品 |
| 任务 / task | 一次生成请求的执行过程，有状态、可重试、可退款 |
| 试穿 / look | "某模特穿某件衣服"的图，是视频首帧与角色锚点；原装 look 用模特封面、不建行 |
| 服装库 / outfit | 全局共享的衣服集合，带多张"别人穿它"的 source 图，**不绑定模特** |
| 原装 | 模特自带服装状态（`O00`），不是"没有服装" |
| 缓存命中 | `(look, dance)` 已生成过且版本一致，任务瞬时完成 |
| 演示缓存 | 自测矩阵产物，可在演示环境被命中，可随时关闭 |
| 归一态 | 前端只认识的 4 个状态：pending / running / succeeded / failed |
| 冻结（held） | 提交时预占额度，成功后确认、失败后释放 |
| 淘汰率 r | 上游产物被人工否决的比例，进成本公式 |
| SLO | 本方案承诺：试穿 P95 ≤30s、视频 P95 ≤4min、失败必退 |
