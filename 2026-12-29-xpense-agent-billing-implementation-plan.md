# Xpense Agent 月租与 Token 额度管理详细实施计划

> **执行说明**　按下文 P01～P32 逐项实施，完成一项勾选一项。默认在已建立的独立 worktree 中顺序执行。若采用多 Agent 分工，由同一负责人协调共享接口、数据库迁移、路由树与最终集成。开发 Agent 沿用当前会话模型与推理配置。

**目标**　按组织登记线下月租与月度额度，让成员查看本人消耗、组织管理额度、平台核对收退款和逐轮模型成本。

**架构**　在现有 NestJS 服务增加 `ai-billing` 模块。订阅单确定服务期限及月度约定，回复确定承担方和账期，模型调用记录实际用量与成本。应用层复用认证、RBAC、数据库事务和审计。Web 复用现有聊天线程、权限路由与后台组件。

**技术栈**　pnpm、Turborepo、TypeScript、NestJS、Drizzle、PostgreSQL、Zod、React、TanStack Router / Query / Form、shadcn/ui、Vitest。沿用仓库已锁定的版本。

**配套依据**　2026 年 12 月 29 日。先读同一 Xpense 文件夹内的 [2026-12-29-xpense-agent-billing-requirements.md](https://chatgpt.com/library?file_id=libfile_3db97699c2cc819198e996405356ce37&account_id=personal) 与 [2026-12-29-xpense-agent-billing-architecture.md](https://chatgpt.com/library?file_id=libfile_84f3c6a28bec81919415cd6ddffe1d11&account_id=personal)。原稿包含 63 个题号，含已取消的第 9 问。本文 Q 表示需求题号，P 表示实施任务，T 表示原稿验收场景。此稿供开发评审，全部任务尚未开始。

## 执行前先读

**基线与范围**

- 分支 `feature/agent-billing` 基于 [feature/agent 的 dc091fe](https://github.com/lgp2345/Xpense/commit/dc091fef80bf21a76a163f02e815757d11b38cd9)。当前工作树为稀疏检出，目录 `/workspace/scratch/3180080f73a0/Xpense/.worktrees/agent-billing`。本文核对了该提交的目录树、工作树和按需读取的源文件。实际开发需在同一基线的完整工作树中复核依赖和最新迁移，稀疏目录内缺文件不能视为源码缺失。
- 先做 P01，证明普通流和工具流能区分可信总量、输入输出、缓存缺失与真实零。若实际适配层保留不了原值，按缺失状态处理。禁止用调试日志、估算字数或模拟数据代替真实消耗。
- 默认现有和新组织均未开通。已有会话和业务数据保留。上线前先核对需连续使用的组织并登记真实订阅。未决定额度用完后的策略，不据剩余为零新增停用、自动续费、超额收费或无限放行承诺。
- 本期不做个人免费额度、预充值钱包、线上收付款、节假日与调休、导出或独立站内通知。普通用户沿用有效组织登录流程。产品侧用量和成本规则与开发 Agent 的推理配置独立。
- 资金、额度和可见性由后端决定。草稿、生成与停止仍由聊天模块管理。原服务条款、操作人、业务日期、收退款更正、结案凭据和历史汇总可追溯。不要在计量表、测试或日志里落入真实聊天内容、密钥或连接串。

**建议采用的四个边界**沿用架构稿，属于实施假设。需要变更时，应先改对应样例和接口约定。

| 场景 | 计划采用的口径 | 固定用例 |
| --- | --- | --- |
| 超级管理员没有当前组织，在个人页发消息 | 归平台自用。普通用户无此通道 | P07、P15 |
| 旧订阅上做立即或下期调额 | 旧单调整止于新约边界。新单用新约定，避免提前切换 | P06、P08 |
| 跨时区的服务日收入 | 组织当地服务日的起始时刻映射到对应北京日，日期不重算历史 | P04、P21 |
| 一条消息产生多轮或重新生成 | 有真实模型调用的服务端回复 ID 计一次消息，新生成使用新 ID，每轮另计调用 | P14、P15 |

### 最需要评审的五个风险

| 风险 | 必须能证明的行为 | 负责任务 |
| --- | --- | --- |
| 将组织侧的个人会话当成平台自用 | 从认证身份和已授权空间取承担方，切组织不改旧账，旧请求结果不能闪现在新组织 | P07、P15、P22 |
| 断流、重复快照或重新生成导致重复计量 | 同一凭据只影响一次汇总。新模型调用据实记，未知量留空 | P01、P14、P15 |
| 权限树自动补齐父级读取权 | 只授批改仍能进入操作页，无法读取整表或单改。角色预览和直接访问一致 | P03、P09、P20、P26 |
| 提前续费、退款更正和并发退款覆盖旧账 | 旧单不被重定价，净退款不越界，已结束期按实际退款规则保留 | P04、P06、P10 |
| 补算、结案、清理同时发生 | 一次有效状态转换，一份处理凭据。未知成本永不写零，汇总未完成不能删 | P17～P19 |

## 交付路线

| 阶段 | 任务 | 可演示或可验证的结果 |
| --- | --- | --- |
| 1　取数与授权 | P01～P03 | 用量字段契约可验证，五个组织权限能独立保存。平台接口拒绝组织越权。 |
| 2　订阅与资金 | P04～P10 | 独立开通、续期、调整及退款更正可对账，并发下不会重复开通或超退。 |
| 3　计价和聊天 | P11～P16 | 同一消息跨期、跨价、多轮、断线仍能追踪。暂停前已确认的任务可继续。 |
| 4　异常与查询 | P17～P21 | 补数、结案、删除、清理后仍可核对用量和经营报表。 |
| 5　聊天和组织端 | P22～P26 | Prompt Input 圆环、本人侧栏、组织汇总及成员调额按权限可验收。 |
| 6　平台端 | P27～P31 | 超级管理员完成从订阅、收费、价格和异常处理到毛利查看的全流程。 |
| 7　上线演练 | P32 | 两条迁移路径、并发、异常和桌面移动端验收逐项留证。 |

默认按编号推进。具备完整依赖时，P01、P02、P04 相互独立。P08～P09 与 P10 可分别开发规则，涉及相同控制器和模块注册时串行合并。P03、P05、P11、P13 的迁移按此顺序生成。P25～P31 的路由树、平台侧栏及共用请求定义由同一人汇总。单个任务可独立核验，阶段间的临时状态不作为生产发布版本。

### 需求反查表

按原题号查主责任务。每项任务标题下另列协作需求与业务验收编号。

| 需求 | 主责 | 需求 | 主责 | 需求 | 主责 |
| --- | --- | --- | --- | --- | --- |
| Q01 开通日与月末 | P04 | Q22 本人侧栏 | P23 | Q43 明细保留期 | P19 |
| Q02 独立月租与总额 | P06 | Q23 趋势与会话 | P23 | Q44 永久汇总 | P19 |
| Q03 按月发放 | P06 | Q24 已删除会话 | P18 | Q45 查询不导出 | P25 |
| Q04 不结转 | P04 | Q25 组织管理 | P25 | Q46 关键管理审计 | P06 |
| Q05 调额生效方式 | P08 | Q26 平台六入口 | P31 | Q47 可调整本人 | P08 |
| Q06 平台个人上限 | P08 | Q27 暂停与恢复 | P07 | Q48 上限恢复 | P08 |
| Q07 长期与临时 | P08 | Q28 待确认任务 | P16 | Q49 超比例显示 | P08 |
| Q08 费用归属 | P07 | Q29 在途回复 | P15 | Q50 预览与跳过 | P09 |
| Q09 取消，沿用登录 | P07 | Q30 跨期归属 | P15 | Q51 保留临时值 | P09 |
| Q10 未开通与到期 | P07 | Q31 实收和收入 | P06 | Q52 仅勾当前页 | P26 |
| Q11 提前和逾期续费 | P06 | Q32 跨月分摊 | P04 | Q53 成员停用 | P07 |
| Q12 线下实收 | P06 | Q33 异常成本提示 | P21 | Q54 组织停用 | P07 |
| Q13 实际轮次 | P14 | Q34 收款更正 | P10 | Q55 人民币 | P10 |
| Q14 断流与重放 | P15 | Q35 登记退款 | P10 | Q56 三种时区 | P04 |
| Q15 价格版本 | P11 | Q36 累计净退约束 | P10 | Q57 金额精度 | P12 |
| Q16 分时窗口 | P11 | Q37 退款冲减顺序 | P10 | Q58 缓存缺失 | P12 |
| Q17 不做节假日 | P11 | Q38 退款更正 | P10 | Q59 预估毛利 | P21 |
| Q18 缺价补算 | P17 | Q39 提前七天 | P27 | Q60 仅有总量 | P12 |
| Q19 组织明细范围 | P20 | Q40 聊天分级提醒 | P24 | Q61 独立 RBAC | P03 |
| Q20 底部圆环 | P24 | Q41 存量与新组织 | P07 | Q62 续约变价时点 | P06 |
| Q21 圆环分母 | P24 | Q42 平台自用 | P21 | Q63 人工结案 | P17 |

### 文件与依赖边界

下文路径均以仓库根目录为基准，采用以下前缀缩写。任务内“新增”明确拟建位置，“接入”表示已有文件或先前任务新增的文件，复核后只修改确有需要的部分。测试以同名目录为准，验证命令写出包内实际相对路径。

| 前缀 | 目录 | 职责 |
| --- | --- | --- |
| K | `packages/shared/src` | 权限、菜单路径、跨端 DTO 与枚举 |
| S、D | `apps/server/src`、`apps/server/src/db` | 模块装配、表结构、迁移及数据库约束测试 |
| I、C | `apps/server/src/modules/iam`、`apps/server/src/modules/ai-chat` | 身份、菜单、生成、任务及会话所有权 |
| B | `apps/server/src/modules/ai-billing` | 拟建计费模块，只向聊天模块导出够用的准入和计量能力 |
| W、V | `apps/web/src`、`apps/web/src/services` | 布局、路由生成、API、会话注入和查询键 |
| H、F | `apps/web/src/features/ai-chat`、`apps/web/src/features/ai-billing` | 聊天组件及拟建管理页面 |
| R、L | `apps/web/src/routes`、`apps/web/src/routes/_session/_shell/platform/ai` | 组织注册路由、平台专属路由 |

数据库迁移目录内的中文花括号表示本次生成的唯一目录，仅用于定位，不能手建猜测的时间戳。表结构变化同时交付 `migration.sql` 和匹配的 `snapshot.json`。数据增量迁移按仓库已有约定维护生成记录。共享类型从 `K/index.ts` 导出，每次共享类型变更后重建 `@xpense/shared` 才能让消费端读取 `dist`。

## 协作接口和数据约定

### 后端入口

下表为拟新增契约，省略公共 `/api` 前缀。平台一栏均需认证及超级管理员身份。组织范围由服务端取，客户端不能指定收费主体。请求写入使用 POST，成功返回 200，ID 在请求体。列表沿用 `page`、`pageSize`、`items` 和 `total`。逗号分隔的动作接在相应前缀之后。

| 范围与鉴权 | 接口 | 关键约束 |
| --- | --- | --- |
| 本人已认证 | `GET /ai-usage/me`、`GET /ai-usage/me/periods/list`、`GET /ai-usage/me/conversations/list` | 只接收空间、可访问期及分页。当前身份确定用户。返回必要的共享池概览，不含同事记录。 |
| `ai_usage:read` | `GET /ai-usage/list` | 本组织按成员、日期及会话类型汇总 |
| `ai_usage:details` | `GET /ai-usage/details/list` | 仅计量字段。无问答、工具输入输出、平台费用和可反查正文的调试信息 |
| `ai_quotas:read` | `GET /ai-quotas/list` | 本组织成员配置及有效值 |
| `ai_quotas:update` | `POST /ai-quotas/update` | 单改本人或同组织其他成员。按平台上限验证 |
| `ai_quotas:batch_update` | `POST /ai-quotas/batch-preview`、`POST /ai-quotas/batch-update` | 预览与确认同权，只处理明确选择的成员 |
| 对应额度写权限 | `GET /ai-quotas/targets/list` | 按单改或批改动作验权，仅供选择本组织目标，按需返回必要标识，不附带整表额度。 |
| 平台订阅 | `/platform/ai-subscriptions` 下 GET `list`、`detail`，POST `create`、`renew`、`pause`、`resume`、`adjust-quota`、`member-cap` | 批量查询列表状态，单笔订单独立保存合同约定 |
| 平台资金 | `/platform/ai-payments` 下 GET `list`、`detail`，POST `correct-receipt`、`refund`、`correct-refund` | 初次实收与开通或续费同事务写入。不另建第二个收费入口。 |
| 平台计价 | `/platform/ai-prices` 下 GET `list`，POST `create` | 同模型允许历史缺口和未来版本，保留已核算快照 |
| 平台调用 | `/platform/ai-calls` 下 GET `list`，POST `recalculate`、`close` | 单条与多条共用指令，按 ID、版本、实证数据或原因逐项核对 |
| 平台保留 | `GET /platform/ai-retention/detail`、`POST /platform/ai-retention/update` | 默认 12 个月。更改期限不等于立即删除 |
| 运营统计 | `GET /platform/ai-reports/overview`、`GET /platform/ai-reports/usage/list` | 现金、分摊、成本及毛利从独立汇总读取 |

沿用 `POST /ai-chat/messages/send` 和现有任务接口，不要求客户端上报费用。平台使用 `SessionAuthGuard` 再检查超级管理员。组织使用 `AuthGuard`、`RbacGuard` 与相应权限。本人接口只允许本人访问。组织和平台必须在服务端定义独立的返回结构，不能先返回所有字段交前端隐藏。服务端写入用严格 Zod schema 绑定 DTO，拒绝客户端派生金额或权限字段。认证缺失、无权限、不可访问对象、版本冲突、参数错误分别对照仓库 401、403、404、409、400 处理。

### 共享字段和计算口径

| 类别 | 约定 |
| --- | --- |
| 服务和范围 | `AiServiceStatus` 取 `unopened / active / paused / expired`。`AiUsageScope` 区分 `organization` 与 `platform`。组织、成员和用户的启停独立于订阅。 |
| 开通与续费 | `PurchaseDto` 含组织、模式、服务日期、月数、月租分、月额度、实收分、收款日和备注。起止按服务端规则复算。订阅与服务账期都保留时区及原始锚点。 |
| 写入 | 管理操作含 `requestId`，变更现有资源带 `expectedVersion`。同主体、作用域、动作和请求号下，内容相同返回原结果，不同返回 409。先重验权限。业务记录及 `AuditService.appendRequired(input, tx)` 同事务完成。 |
| 额度 | `QuotaInput` 含组织额度与已用、平台个人上限、组织长期值、当期临时值、个人已用。个人上限取平台和当前组织配置中有效的较小值。剩余下限 0，真实比例可超过 100%。不预占共享池。 |
| 计量 | `RunSnapshot` 取服务端回复 ID、主体、用户、组织、期 ID、当地统计日、会话引用及类型。`CallKey` 为回复 ID、轮次、尝试号。`UsageEvidence` 的确认数值为非负整数。`null` 表示未知，`0` 必须有依据。 |
| 成本 | `AiCostStatus` 取 `calculated / estimated / pending / unavailable`。`cost8` 是内部以 10⁻⁸ 元为单位的整数，数据库用 8 位定点金额，API 用十进制字符串。单价按元/百万 Token。收退款用整数分，显示两位。 |
| 时间 | UTC 保存时刻，账期和成员按组织时区，分时价按模型时区，平台按北京时间。服务和价格区间均含起不含止。分摊使用日历日。 |
| 前端路由 | `AiUsage` 对应 `/ai-usage`，`AiQuotas` 对应 `/ai-usage/quotas`，`AiUsageDetails` 对应 `/ai-usage/details`。平台前缀 `/platform/ai` 下有 `overview`、`subscriptions`、`usage`、`calls`、`payments`、`prices`。本人用量打开 Sheet，不新建路由。 |

**可复算的核心公式**。输入已包含缓存命中，按命中与未命中拆分后计价，不能叠加额外 Token。计算过程使用整数或十进制定点，以下为非负金额的 TypeScript 参考式。

```ts
const raw = hit * hitPrice8 + (input - hit) * missPrice8 + output * outputPrice8
const cost8 = (raw + 500_000n) / 1_000_000n
const nextConfirmed = confirmedNow ?? confirmedBefore
const tokenDelta = (nextConfirmed ?? 0n) - (confirmedBefore ?? 0n)
```

上式差额中的零只代表汇总的无贡献项。缺失字段不写回零。若迟到证据比原记录更少或互相矛盾，先保留原确认值并标记核对，不能直接套用负差额。所有外部请求必须在数据库事务外执行。调用、汇总和审计各按职责写入，聊天日志开启与否不影响入账。

## 每项任务的执行规则

1. 先看适用目录的 `AGENTS.md` 和 `ARCHITECTURE.md`，Web 另读 `DESIGN.md`。首先核对 `git status --short --branch` 和 `git rev-parse HEAD`，检查完整检出及已安装的工作区依赖。项目的 `db:prepare` 会同时迁移并执行角色种子，不能把它作为本计划的验证命令。
2. 每项列出的断言是 Vitest 核心断言，变量由该项给出的场景准备，测试名称用粗体场景句。先让对应断言暴露缺口，再实现并重复相同命令。缺依赖、错误目录、缺数据库和跳过用例不能作为有效失败或通过。服务、控制器、仓储分别覆盖规则、权限、参数、异常与查询范围。
3. 数据库用现有 `withRentalPostgres` 与 `rentalTestDatabaseUrl`。仅使用明确指向隔离测试库的 `RENTAL_MIGRATION_TEST_DATABASE_URL`，核对隔离 DDL 许可 `RENTAL_FINANCE_TEST_DDL_APPROVED=isolated-schema`。该工具存在 `DATABASE_URL` 回退，禁止误连业务库。审批和环境缺失时记录未执行，先验证其他可独立完成的部分。
4. 表结构任务运行 `pnpm --filter @xpense/server db:generate` 生成迁移，审核实际 SQL 与快照。迁移生成、隔离验证与向业务库执行迁移是三个操作。Web 路由变化通过项目 Vite 路由插件生成 `routeTree.gen.ts`，避免手工拼接。界面优先复用公共业务组件，再用项目 shadcn/ui，沿用表单校验、日期、分页及语义色。
5. 每项通过后检查本次涉及的文件。仅对本次修改且受支持的文件运行 `pnpm exec biome check --write` 并附实际文件列表。执行 `git diff --check`。有 Git 写入授权时仅暂存本项文件，核对 `git diff --cached --check` 及暂存差异，按建议中文消息提交。没有授权时只记录拟提交范围和未提交状态。本计划不执行任何业务写入、安装、迁移、提交或推送。

## 第一阶段　取数与授权

### P01　用脱敏响应验证普通流与工具流的计量字段

**可独立开始**　｜　Q13、Q14、Q58、Q60　｜　T04、T05

- 新增　`C/model-usage.ts`
- 接入　`C/chat-model.ts`、`C/chat-model-tools.ts`
- 主测　`C/model-usage.test.ts`、`C/chat-model.test.ts`、`C/chat-model-tools.test.ts`

**接口与交付**　读取当前 ChatOpenAI 的流片段。导出 `normalizeUsage(raw: unknown): UsageEvidence`，字段 input、output、total、cacheHit 为 bigint 或 null，附缺失和冲突原因。`collectUsage(previous: UsageEvidence, next: UsageEvidence): UsageEvidence` 合并同一轮累计快照。

- [ ] **缺失和真实零值**　沿用 chat-model.test.ts 的 fetch 模拟，分别发普通流和工具流，插入两次相同的总量 12000，再分别给未返回缓存、命中为 0、仅空结束片段。

```ts
expect([onlyTotal.total, onlyTotal.input, missing.cacheHit, zero.cacheHit]).toEqual([12000n, null, null, 0n])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-chat/model-usage.test.ts src/modules/ai-chat/chat-model.test.ts src/modules/ai-chat/chat-model-tools.test.ts
```

- [ ] 检查从模拟响应到实际适配器输出的字段。记录原始字段与归一化字段对应关系。若 SDK 省略值或自动补 0，在项目已有请求适配边界读取经验证的计量字段并保留存在性，禁止仅靠日志推断。
- [ ] 完整输入输出优先合计，缺分项可用可信总量。缓存属于输入。重复累计帧不能叠加，结束空片段不能抹去前值。冲突、负数和命中超过输入标异常。普通流与工具流都断言回复文本不变且用量对象无正文。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 统一模型流用量字段并保留缺失状态`

### P02　划清本人、组织与平台的接口权限

**可独立开始**　｜　Q19、Q46、Q61　｜　T13

- 新增　`K/ai-billing.ts`、`B/ai-billing.module.ts`、`B/platform-ai.guard.ts`、`B/dto/ai-command.dto.ts`
- 接入　`K/rbac.ts`、`K/index.ts`、`S/app.module.ts`
- 主测　`B/platform-ai.guard.test.ts`、`B/dto/ai-command.dto.test.ts`

**接口与交付**　使用 SessionAuthContext、现有 SessionAuthGuard。导出 `PlatformAiGuard.canActivate(context: ExecutionContext): boolean` 和共享 AiServiceStatus、AiCostStatus、AiUsageScope。定义写入请求号及版本 schema。

- [ ] **组织全权不能进入平台**　取普通成员、持全部五项的组织管理员和超级管理员，分别请求测试控制器。伪造 isSuperAdmin、userId 或附加金额字段。

```ts
expect([member.statusCode, owner.statusCode, root.statusCode, forged.statusCode]).toEqual([403, 403, 200, 400])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/platform-ai.guard.test.ts src/modules/ai-billing/dto/ai-command.dto.test.ts
```

- [ ] 在共享权限集合加入授权表中的五个精确键和返回类型，先构建共享包。新建计费模块，复用 IAM、审计和数据库模块，平台守卫读取已认证身份。沿用既有权限元数据和严格 DTO，保留错误码 VALIDATION_FAILED。
- [ ] 用测试控制器加 app.inject 检查拒绝未认证请求。组织接口组合现有组织身份与 RBAC 守卫，本人接口只取登录者。禁止创建默认有平台授权的组织角色。测试所有写接口时复用此矩阵。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 定义 AI 计费契约并隔离平台访问权限`

### P03　增量授权并确保五项权限能独立使用

**前置 P02**　｜　Q25、Q47、Q61　｜　T13

- 新增　`I/ai-menu-template.ts`、`D/migrations/{权限增量}/migration.sql`
- 接入　`K/menu.ts`、`I/menu-template.ts`、`I/menu-tree.ts`、`I/menu.service.ts`、`I/permission-tree.ts`、`D/seed-rbac.ts`、`W/features/roles/permission-tree-state.ts`
- 主测　`I/menu-tree.test.ts`、`I/permission-tree.test.ts`、`I/role-menus.e2e.test.ts`、`D/ai-permission-migration.integration.test.ts`、`W/features/roles/permission-tree-state.test.ts`

**接口与交付**　使用 P02 五项键。新增 `canOpenAiQuotaMenu(keys: readonly PermissionKey[]): boolean`。注册 AiUsage、AiQuotas、AiUsageDetails 三个 routeKey，路径按路由表。权限树与角色预览只评估目标角色。

- [ ] **批量权不会带出读取权**　仅授权批量，保存后重读。同一迁移逻辑执行两次。另测仅明细、仅单改、自定义同名角色及旧菜单自定义排序。

```ts
expect(savedKeys).toEqual(["ai_quotas:batch_update"])
expect([canOpen, canReadAll, canEditOne]).toEqual([true,false,false])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/iam/menu-tree.test.ts src/modules/iam/permission-tree.test.ts src/modules/iam/role-menus.e2e.test.ts src/db/ai-permission-migration.integration.test.ts
pnpm --filter @xpense/web test src/features/roles/permission-tree-state.test.ts
```

- [ ] 新组织复用菜单复制流程。存量按权限键、系统角色和组织菜单逐项补缺，系统角色限定 isSystem 且 organizationId 为空且 key 为 owner 或 admin。已有自定义角色、授权和菜单不覆盖。保留种子原行为并用测试锁定默认集合。
- [ ] AI 用量管理目录下三项菜单各绑一项读权，两个写权在权限树中作为无读权祖先的独立同级权限显示。只对标准 AiQuotas 入口复用任一额度权限的判断，同步菜单树、路径解析和角色预览，逐接口仍分别授权。验证其他模块祖先权限规则不变。 Web 选择状态同时验证独立勾选保存。菜单元数据按需增补，优先避免改动通用树算法。现有 listRoleMenus 已使用目标角色权限，保持 isSuperAdmin 为 false。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 增量配置组织 AI 菜单与独立角色授权`

## 第二阶段　订阅与资金

### P04　按开通日划分账期并精确分摊实收

**可独立开始**　｜　Q01、Q03、Q04、Q11、Q31、Q32、Q55、Q56、Q62　｜　T01、T02、T14

- 新增　`B/period.rules.ts`、`B/allocation.rules.ts`
- 主测　`B/period.rules.test.ts`、`B/allocation.rules.test.ts`

**接口与交付**　输入原始锚点、当地起始日、IANA 时区和月数。输出 `buildPeriods(terms: TermInput): PeriodWindow[]` 与 `allocateReceipt(paidFen: bigint, periods: PeriodWindow[]): DailyShare[]`。每行带期序号、当地服务日、北京统计日、金额分。TermInput 取 anchorDay、startLocalDate、timezone、months。PeriodWindow 取 ordinal、startAt、endAt、localStart、localEnd。

- [ ] **短月不漂移**　2027-01-31 开通三个月，另测 2028 闰年和夏令时日。北京 4 月 15 日至 5 月 14 日分摊 9000 分，分别统计两个月。再分摊 27001 分到三期。

```ts
expect(ends).toEqual(["2027-02-28","2027-03-31","2027-04-30"])
expect(monthFen).toEqual([4800n,4200n])
expect(periodFen).toEqual([9000n,9000n,9001n])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/period.rules.test.ts src/modules/ai-billing/allocation.rules.test.ts
```

- [ ] 从锚点独立计算各月边界，连续提前续费继承原锚点，逾期从实际续费日重建。当地日历日转换为 UTC 时刻，区间含起不含止。按年月日计数，避免用毫秒差除以 24 小时。
- [ ] 用整数分按期等分，余数归最后一期。每期按实际天数分到日，尾差归最后一天。为各服务日保存组织当地日及北京日期，按建议口径验证跨时区只归一次。所有分摊合计精确等于实收。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 实现组织订阅账期与月租收入分摊`

### P05　落地订阅、成员额度和资金记录约束

**前置 P03、P04**　｜　Q02、Q05、Q06、Q07、Q12、Q34、Q35、Q36、Q41、Q46　｜　T01、T10

- 新增　`D/schema/ai-subscription.ts`、`D/schema/ai-quota.ts`、`D/schema/ai-payment.ts`、`D/migrations/{订阅与款项}/migration.sql`
- 接入　`D/schema.ts`
- 主测　`D/ai-subscription.integration.test.ts`

**接口与交付**　复用现有组织和用户标识。导出 aiSubscriptions、aiPeriods、aiServiceEvents、aiQuotaRules、aiQuotaBatches、aiQuotaChanges、aiPaymentEvents、aiRevenueDays、aiCommands。合约和日分摊来自 P04。

- [ ] **首次开通不能重复**　空库及含旧组织的库各跑迁移。测试重复期序、跨组织引用、负额度、重复指令，以及用户停用后旧凭证是否仍在。

```ts
expect([legacySubscriptions, invalidWritesRejected, retainedEvents]).toEqual([0,4,1])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/db/ai-subscription.integration.test.ts
```

- [ ] 定义订阅原约定与有效终点、期序唯一、期间边界和组织复合约束。额度按组织、用户、层级、长期或期 ID 区分，长期的空期键要有单独唯一约束。临时变动、暂停和批次明细保留版本及操作者。
- [ ] 收付款追加写，分摊携带来源与有效版本。为请求建操作人、作用域、动作、请求号唯一键，空平台组织不能造成去重失效。生成并检查迁移，验证不会给旧组织自动建单、改聊天或租赁账单。平台采购、价格、资金和成本的审计不得经组织审计接口泄露金额、定价和原因。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 建立 AI 订阅额度与收退款数据结构`

### P06　原子开通、提前续费和登记实收

**前置 P04、P05**　｜　Q02、Q03、Q04、Q11、Q12、Q31、Q32、Q41、Q46、Q55、Q62　｜　T01、T02、T14

- 新增　`B/command.repository.ts`、`B/subscription.service.ts`、`B/subscription.repository.ts`、`B/subscription.controller.ts`、`B/dto/subscription.dto.ts`、`B/payment.repository.ts`
- 接入　`B/ai-billing.module.ts`
- 主测　`B/subscription.service.test.ts`、`B/subscription.integration.test.ts`、`B/subscription.controller.test.ts`

**接口与交付**　使用 buildPeriods、allocateReceipt、aiCommands 和 appendRequired。提供 `SubscriptionService.purchase(auth: SessionAuthContext, dto: PurchaseDto): Promise<SubscriptionView>`，mode 为 open 或 renew。返回单号、服务范围、当期状态、应收、实收和优惠。

- [ ] **4 月收款，6 月才换约**　3 月 15 日开通每月 9900 分、500 万，实收 27000 分。4 月 20 日续 3 个月，每月 19900 分、1200 万。重复发送同一请求，再模拟审计写入失败。

```ts
expect([aprilPaidEvents,may.limit,june.limit,june.rentFen]).toEqual([1,"5000000","12000000","19900"])
expect(afterAuditFailure).toEqual(before)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/subscription.service.test.ts src/modules/ai-billing/subscription.integration.test.ts src/modules/ai-billing/subscription.controller.test.ts
```

- [ ] 在事务中先锁组织，核对权限和请求号、内容、版本。锁内重新读最后连续服务终点，拒绝重叠及失效预览。每笔订单独立保存时区、月租、月额度和期限。新期使用自己的额度，不改当前已用量。
- [ ] 同事务登记线下实收、业务收款日、备注、经办人、应收优惠、日分摊和审计。接通开通、续费、列表和详情。双连接并发开通只成功一次，连续续费不覆盖前单。服务端重算金额，不接受客户端推导金额。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 支持组织开通续费与线下实收登记`

### P07　计算服务状态与当前计费主体

**前置 P06**　｜　Q08、Q09、Q10、Q27、Q29、Q30、Q39、Q41、Q53、Q54　｜　T03、T07、T13

- 新增　`B/entitlement.service.ts`、`B/entitlement.repository.ts`、`B/payer.rules.ts`
- 接入　`B/subscription.service.ts`、`B/subscription.controller.ts`、`B/ai-billing.module.ts`
- 主测　`B/payer.rules.test.ts`、`B/entitlement.service.test.ts`、`B/subscription.controller.test.ts`

**接口与交付**　使用认证身份、已验证 ChatSpace、组织启停和 P06 账期。提供 `resolvePayer(auth: SessionAuthContext, space: ChatSpace): AiUsageScope` 及 `EntitlementService.resolve(tx: AppDbTransaction, auth: SessionAuthContext, space: ChatSpace, at: Date): Promise<Entitlement>`。含服务状态、期 ID、到期日、剩余天数与准入原因。

- [ ] **组织身份下的个人聊天由组织承担**　模拟超级管理员无成员关系进入组织、普通成员伪造平台空间、停用再恢复、暂停到期、提前续费更新提醒。

```ts
expect([personal.organizationId,adminInOrg.organizationId,platform.kind]).toEqual([orgA,orgA,"platform"])
expect([resumedOrg.status,atEnd.status]).toEqual(["paused","expired"])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/payer.rules.test.ts src/modules/ai-billing/entitlement.service.test.ts src/modules/ai-billing/subscription.controller.test.ts
```

- [ ] 以认证上下文和会话访问校验决定主体。沿用普通用户选择有效组织的既有流程，不增加未选组织模式。平台空间仅超级管理员，个人空间有组织时归组织。区分普通成员停用与超级管理员无普通成员关系。普通成员停用后即时失去组织内 Agent 入口，恢复时保留当前期消耗和仍有效的额度。
- [ ] 服务按未开通、有效、暂停、到期计算，暂停不顺延，组织启用不清除暂停。实现暂停和恢复指令、必填暂停原因与审计。返回剩余当地日数，按连续续期后到期时间计算。服务判断不依赖 Token 剩余量。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 统一 Agent 服务状态与计费归属判断`

### P08　组织调额、平台上限和成员单独设置

**前置 P07**　｜　Q05、Q06、Q07、Q47、Q48、Q49、Q51、Q53　｜　T06、T09、T14

- 新增　`B/quota.rules.ts`、`B/quota.repository.ts`、`B/quota.service.ts`、`B/quota.controller.ts`、`B/dto/quota.dto.ts`
- 接入　`B/subscription.controller.ts`、`B/ai-billing.module.ts`
- 主测　`B/quota.rules.test.ts`、`B/quota.service.test.ts`、`B/quota.controller.test.ts`

**接口与交付**　读取 P07 当前期及配置。`effectiveQuota(input: QuotaInput): QuotaView` 输出 effective、personalRemaining、orgRemaining、basis。`QuotaService.update(auth: AuthContext, dto: QuotaUpdateDto): Promise<QuotaView>` 只处理组织成员设置，平台另走平台控制器。

- [ ] **平台降额保留组织原值**　成员长期 80 万、临时 100 万、平台上限 50 万、已用 80 万。分别模拟当期恢复上限、跨期恢复、个人显式零、组织下调低于已用量。

```ts
expect([now.effective,now.personalRemaining,restored.effective,next.effective]).toEqual([500000n,0n,1000000n,800000n])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/quota.rules.test.ts src/modules/ai-billing/quota.service.test.ts src/modules/ai-billing/quota.controller.test.ts
```

- [ ] 组织总额支持立即、下期、仅本期，事件限定有效区间和所属订阅。先选成员临时或长期值，再与平台上限取较小者。空值表示未设，0 表示已设为零。保留已用，剩余最低为零。组织不预留个人额度。
- [ ] 平台接口独立维护组织总额和个人上限。组织单改校验本组织、权限、平台上限和版本，可改本人和其他管理员。长期调整默认留临时值，可取消。返回原值、目标和有效值，写入操作人、时间、生效方式和备注。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 支持组织额度调整和成员有效上限`

### P09　预览并逐人确认批量调额

**前置 P08**　｜　Q50、Q51、Q52、Q61　｜　T09、T13

- 新增　`B/quota-batch.service.ts`
- 接入　`B/quota.repository.ts`、`B/quota.controller.ts`、`B/dto/quota.dto.ts`、`B/ai-billing.module.ts`
- 主测　`B/quota-batch.service.test.ts`、`B/quota-batch.integration.test.ts`、`B/quota.controller.test.ts`

**接口与交付**　使用 P08 同一套计算和写入规则。`preview(auth: AuthContext, dto: BatchSelectionDto): Promise<BatchPreview>`，`apply(auth: AuthContext, dto: ApplyQuotaBatchDto): Promise<BatchOutcome>`。回传期 ID、各行版本、原值、目标、有效值、允许数及跳过原因。

- [ ] **预览后平台降低某人上限**　三人均设 50 万，甲上限 30 万，乙保留临时 60 万，丙预览后版本变化。重复相同请求，再单独构造跨组织 ID 请求。

```ts
expect([preview.allowed,done.updated,done.skipped,second.batchId]).toEqual([2,1,2,done.batchId])
expect(afterB.effective).toBe("600000")
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/quota-batch.service.test.ts src/modules/ai-billing/quota-batch.integration.test.ts src/modules/ai-billing/quota.controller.test.ts
```

- [ ] 只接受显式选择的成员 ID，去重并执行本组织过滤。两个端点都验批量权限。预览不写额度，确认绑定预览的期、成员、选项和版本。跨组织对象不泄露存在性，整批权限失效直接拒绝。
- [ ] 按固定顺序锁成员规则，逐人复验。可预见业务冲突按行跳过，数据库或审计异常整笔回滚。批次保存每人结果，返回成功与跳过原因。相同请求不重放写入。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 增加成员额度批量预览与确认`

### P10　退款、退款更正及收款更正

**前置 P06、P07**　｜　Q34、Q35、Q36、Q37、Q38、Q46、Q55　｜　T10

- 新增　`B/refund.rules.ts`、`B/payment.service.ts`、`B/payment.controller.ts`、`B/dto/payment.dto.ts`
- 接入　`B/payment.repository.ts`、`B/subscription.repository.ts`、`B/ai-billing.module.ts`
- 主测　`B/refund.rules.test.ts`、`B/payment.integration.test.ts`、`B/payment.controller.test.ts`

**接口与交付**　使用 P04 原始分摊和 P06 原收款。`rebuildRevenue(receipt: Receipt, events: readonly PaymentEvent[]): RevenueProjection` 计算有效实收、退款净额、分摊和可退额。`PaymentService.record(auth: SessionAuthContext, dto: PaymentChangeDto): Promise<PaymentView>`。

- [ ] **先写用例**　实收 27000 分，1～3 月各 9000 分，2 月退 12000 分，随后更正为 10000 分。另测退款 20000 分、收款更正低于净退款、两笔并发退款及更正截止日与后续订单冲突。

```ts
expect(old.periodFen).toEqual([9000n,6000n,0n])
expect(fixed.periodFen).toEqual([9000n,8000n,0n])
expect(fixed.refundableFen).toBe(17000n)
expect(over.adjustmentFen).toBe(-2000n)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/refund.rules.test.ts src/modules/ai-billing/payment.integration.test.ts src/modules/ai-billing/payment.controller.test.ts
```

- [ ] 锁组织和原订单，校验更正引用及退款余额。收款更正重算历史收入，不改服务期限和用量。真实退款保留已结束期收入，先冲未来再冲当前，剩余记退款当期负调整。单独保留实际收退款日期，不发起资金划转。
- [ ] 更正按原事件替代后的有效序列重算，追加原值、原因、操作者和版本。按服务截止日更新有效区间，历史用量及成本不删。冲突不覆盖其他订单。列表返回净退款、可退额及未退、部分、全额状态。验证审计失败回滚。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 记录订阅退款并重算更正后的收入`

## 第三阶段　计价和聊天

### P11　按模型和实际调用时间匹配价格版本

**前置 P05、P02**　｜　Q15、Q16、Q17、Q18、Q55、Q56　｜　T03、T04

- 新增　`D/schema/ai-price.ts`、`D/migrations/{模型价格}/migration.sql`、`B/price.rules.ts`、`B/price.repository.ts`、`B/price.service.ts`、`B/price.controller.ts`、`B/dto/price.dto.ts`
- 接入　`D/schema.ts`、`B/ai-billing.module.ts`
- 主测　`B/price.rules.test.ts`、`B/price.controller.test.ts`、`D/ai-price.integration.test.ts`

**接口与交付**　输入厂商、模型、实际请求 UTC 时刻。`PriceService.match(tx: AppDbTransaction, model: ModelKey, at: Date): Promise<MatchedPrice | null>`。返回价格版本、对应分时规则和每百万命中、未命中、输出三种十进制单价。

- [ ] **周日 23 点到周一 1 点的跨午夜时段，另配周一午间**　测边界、未来版本、缺价、重叠冲突和不同时区同一时刻。使用模拟价格。

```ts
expect([sun2300.rule,mon0059.rule,mon0100.rule,beforeFirst]).toEqual(["peak","peak","base",null])
expect(atVersion.versionId).toBe(v2)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/price.rules.test.ts src/modules/ai-billing/price.controller.test.ts src/db/ai-price.integration.test.ts
```

- [ ] 定义厂商、模型、生效时刻唯一和非负价格约束，持久化时区、默认单价及可选星期窗口。写入只追加版本。先选不晚于调用时刻的最近版本，再按该版本时区匹配含起不含止的时间段。模型身份取自服务端请求配置和适配器的稳定厂商标识，保存实际模型名。不能靠客户端输入或任意 URL 猜测。
- [ ] 跨午夜规则拆到相邻星期后检查重叠，跨周也检查。统一价格走默认时段。平台端支持列表、历史和未来生效，补历史缺口复用新增版本。缺价返回空，禁止级联改动已结算成本。不接节假日或调休。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 管理模型价格版本和分时窗口`

### P12　统一四种成本状态和整数精度算法

**前置 P01、P11**　｜　Q13、Q18、Q55、Q57、Q58、Q59、Q60、Q63　｜　T04、T05、T11

- 新增　`B/cost.rules.ts`、`B/usage-delta.rules.ts`
- 主测　`B/cost.rules.test.ts`、`B/usage-delta.rules.test.ts`

**接口与交付**　使用 P01 UsageEvidence、P11 MatchedPrice。`assessUsage(e: UsageEvidence, price: MatchedPrice | null): Assessment` 返回 confirmed、state、cost8、reason。`diffAssessment(old: Assessment | null, next: Assessment): UsageDelta` 返回已确认差额、成本差额及状态笔数变动。

- [ ] **先写用例**　以 10000 输入、2000 输出、4000 命中，单价 0.50、2、8 计算，再测命中缺失、真实零、同价、仅总量、未返回任何用量及超过安全整数的总量。

```ts
expect([known.cost8,missing.cost8,zero.cost8]).toEqual([3000000n,3600000n,3600000n])
expect([missing.state,zero.state,onlyTotal.cost8]).toEqual(["estimated","calculated",null])
expect(delta.tokens).toBe(0n)
expect(zero.state).toBe("calculated")
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/cost.rules.test.ts src/modules/ai-billing/usage-delta.rules.test.ts
```

- [ ] 完整时按命中、未命中、输出计价。命中缺失且价差存在才按全未命中估算。总量可信即可入账，分项不足或缺价保留 pending。缺用量不猜。unavailable 只由 P17 人工结案产生。
- [ ] 成本用元的亿分之一作计算单位，单价转相同精度的整数后按百万分母统一四舍五入。明确真实 0 与空值。计算增量时对比同一调用前后贡献，不能把新累计量当本次增加量。报表聚合后再显示两位。 单价若超出拟定精度，保存前提示并拒绝静默截断。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 精确计算逐轮用量与模型成本差额`

### P13　持久化调用、汇总和结案凭据

**前置 P11、P12**　｜　Q13、Q14、Q24、Q30、Q42、Q43、Q44、Q46、Q63　｜　T04、T08、T12、T16

- 新增　`D/schema/ai-usage.ts`、`D/schema/ai-usage-summary.ts`、`D/schema/ai-cost-action.ts`、`D/migrations/{用量账本}/migration.sql`
- 接入　`D/schema.ts`
- 主测　`D/ai-usage.integration.test.ts`

**接口与交付**　使用 P05 服务账期和 P11 价格版本。导出 aiUsageRuns、aiModelCalls、aiUsageDays、aiConversationUsage、aiModelCostDays、aiCostActions、aiRetentionSettings、aiPurgeBatches。回复 ID 唯一，调用键为回复、轮次、实际尝试号。

- [ ] **先写用例**　两个连接写同一调用键，测试平台空组织、组织错期、单笔成本为空与真零、聊天删除、重复日汇总和结案后清理。

```ts
expect([calls,orgRows,platformRows,closureReceipts]).toEqual([1,1,1,1])
expect(pending.cost).toBeNull()
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/db/ai-usage.integration.test.ts
```

- [ ] 约束组织调用必须匹配该组织账期，平台明确标记且不占组织额度。执行状态与成本状态分列。存可空 Token、已入账量、版本、已汇总版本、调用时间和价格引用。保留真实 0，约束 pending 和 unavailable 的成本为 NULL。
- [ ] 汇总按主体、用户、期、当地日和会话类型，以及会话引用、北京日和模型维度建键。空主体和缺价分组需显式防重复。增加组织时间、用户账期和状态时间索引。保留最小去重标识和独立处理凭据，不对聊天建级联删除。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 建立逐轮用量账本与永久汇总`

### P14　实现同一轮调用的幂等入账和汇总

**前置 P07、P12、P13**　｜　Q13、Q14、Q18、Q30、Q42、Q44、Q58、Q59、Q60　｜　T03、T04、T05

- 新增　`B/metering.service.ts`、`B/usage.repository.ts`、`B/rollup.repository.ts`
- 接入　`B/ai-billing.module.ts`
- 主测　`B/metering.service.test.ts`、`B/metering.integration.test.ts`

**接口与交付**　使用 P07 账期、P12 差额和 P13 账本。`MeteringService.bindRun(tx: AppDbTransaction, run: RunSnapshot): Promise<void>`、`begin(key: CallKey, model: ModelKey, startedAt: Date): Promise<CallRef>`、`settle(ref: CallRef, evidence: UsageEvidence, outcome: CallOutcome): Promise<Assessment>`。内部 `applyAssessment(tx: AppDbTransaction, change: CallChange): Promise<void>` 供 P17 复用。

- [ ] **先写用例**　同一回复先记 3200、5800、未知三轮，再对第三轮并发补入 1000 两次。另一回复从仅总量 12000 补到输入 10000、输出 2000。

```ts
expect([before.tokens,after.tokens,after.messages,after.calls]).toEqual([9000n,10000n,1,3])
expect(onlyTotalAfter.tokens).toBe(12000n)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/metering.service.test.ts src/modules/ai-billing/metering.integration.test.ts
```

- [ ] 外部请求前登记稳定调用键，重复申请不得再次发出同一外部请求。收到已确认用量即按原记录、版本和原始调用时刻归集。锁定调用，计算差额，同一短事务更新调用、日汇总、会话、成本分组并标记已汇总版本。金额和笔数从旧分组移到新分组。
- [ ] 第一笔真实调用以回复级条件更新增加一次消息数，后续轮次仅增加调用数。对同一日并发发起两条回复，验证累加不覆盖。组织与成员从同一事实统计。部分写入失败事务回滚，可用原凭据重试。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 实现逐轮计量和差额汇总`

### P15　接通发送、工具循环和断流恢复

**前置 P01、P07、P14**　｜　Q08、Q10、Q13、Q14、Q18、Q29、Q30、Q41、Q53、Q54　｜　T03、T04、T05、T07

- 新增　`C/metered-stream.ts`、`B/call-recovery.service.ts`
- 接入　`C/ai-chat.module.ts`、`C/chat-generation.service.ts`、`C/chat-generation.repository.ts`、`C/chat-model.ts`、`C/chat-model-tools.ts`、`B/ai-billing.module.ts`
- 主测　`C/chat-generation.service.test.ts`、`C/ai-chat-stream.integration.test.ts`、`C/chat-disconnect.integration.test.ts`、`C/chat-model-tools.test.ts`、`B/call-recovery.service.test.ts`

**接口与交付**　使用 P07 resolve 与 P14 bindRun、begin、settle。新建 `meteredStream(source: () => AsyncIterable<ModelChunk>, context: MeterContext): AsyncIterable<ModelChunk>`，将回复 ID 及轮次显式传给普通流和工具流。恢复入口 `recoverStaleCalls(now: Date): Promise<number>`。

- [ ] **23:59 在组织 A 发起，两轮跨期并跨价，途中切组织 B、服务暂停**　分别运行相同请求重放、重新生成、本地提示、断线、停止及最后用量已到但回复落库失败。

```ts
expect([orgA.tokens,orgB.tokens,oldPeriod.tokens,newPeriod.tokens]).toEqual([9000n,0n,9000n,0n])
expect(priceIds).toEqual([v1,v2])
expect(replayNewCalls).toBe(0)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-chat/chat-generation.service.test.ts src/modules/ai-chat/ai-chat-stream.integration.test.ts src/modules/ai-chat/chat-disconnect.integration.test.ts src/modules/ai-chat/chat-model-tools.test.ts src/modules/ai-billing/call-recovery.service.test.ts
```

- [ ] 在 reserve 同一事务内区分已存在回复和新预留。只对新请求检查有效服务，记录受理快照。拒绝时回滚消息且在首个 NDJSON start 前返回中文业务错误。已有回放仍校验原权限。run.replay 的重新生成与真正重试按新调用处理。读服务状态与暂停、退款操作遵循同一锁顺序，受理时刻取锁后校验通过的服务器时间。
- [ ] 在实际模型流边界包裹两条路径。逐轮保留工具授权，不因订阅到期中止获准回复。本地提示、工具操作本身不记账。停止信号不能取消已知凭据的独立收尾。遗留调用按租约和凭据恢复，无法证实的保留待核对，禁止重发模型请求。应用启动和受控周期检查共用恢复逻辑，关闭时释放计时器。 明确未发出的预登记不计轮次。若调用前无法持久登记，阻止未跟踪的外部请求并安全结束本次回复。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 接入聊天准入与流式模型用量采集`

### P16　区分用户新确认和已确认批次继续执行

**前置 P07、P15**　｜　Q27、Q28、Q29、Q53、Q54　｜　T07

- 接入　`C/chat-confirmation.service.ts`、`C/chat-batch.service.ts`、`C/chat-task.repository.ts`、`C/chat-task.service.ts`
- 主测　`C/chat-confirmation.e2e.test.ts`、`C/chat-batch-entitlement.integration.test.ts`、`C/chat-task.service.test.ts`

**接口与交付**　使用 P07 准入和现有 confirm、enqueue、runItem。保留公开确认 DTO。新增内部 `confirmQueued(tx: AppDbTransaction, auth: SessionAuthContext, item: VerifiedBatchItem): Promise<ExecutionReceipt>`，凭据由服务端按已锁定批次、任务和版本构造。

- [ ] **暂停前保留一个待确认任务、一个已确认在执行批次**　暂停后发起直接确认和新入队，再恢复后改业务版本并重试。模拟伪造已确认标志和权限撤回。

```ts
expect([direct.statusCode,enqueue.statusCode,completedCount,pendingCount]).toEqual([403,403,1,1])
expect(changed.statusCode).toBe(409)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-chat/chat-confirmation.e2e.test.ts src/modules/ai-chat/chat-batch-entitlement.integration.test.ts src/modules/ai-chat/chat-task.service.test.ts
```

- [ ] 用户确认与批量入队在业务写入前、同一事务里重新校验服务和任务归属。已完成回执先校验所有权再重放。暂停不删除预览，恢复按时效、修订号、身份、业务数据和权限重查。涉及个人待确认任务也按已认证作用域校验，不能因任务组织字段为空绕过检查。
- [ ] 后台仅凭已确认批次及当前项继续，校验租约、任务和组织。不能仅根据 parent 事务存在跳过准入。旧批次继续执行仍受用户、组织启停和权限约束，不可重复执行业务写入。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 在任务确认和批量入队时校验 AI 服务`

## 第四阶段　异常与查询

### P17　补数补价、批量重算与人工结案

**前置 P14、P15**　｜　Q18、Q33、Q46、Q58、Q59、Q60、Q63　｜　T04、T05、T15、T16

- 新增　`B/cost-action.service.ts`、`B/cost-action.repository.ts`、`B/call.controller.ts`、`B/dto/cost-action.dto.ts`
- 接入　`B/ai-billing.module.ts`
- 主测　`B/cost-action.service.test.ts`、`B/cost-action.integration.test.ts`、`B/call.controller.test.ts`

**接口与交付**　使用 P11 match、P14 applyAssessment、P02 平台权限。`CostActionService.recalculate(auth: SessionAuthContext, dto: RecalculateDto): Promise<ActionBatch>`、`close(auth: SessionAuthContext, dto: CloseDto): Promise<ActionBatch>`。结果包含逐项成功、跳过、原因和处理版本。

- [ ] **先写用例**　只有总量 12000 的记录先由组织管理员结案，再平台空理由、有效理由和重复请求。另测补价与结案并发，批次混入已完成行和本轮仍执行中的行。

```ts
expect([denied.statusCode,blank.statusCode]).toEqual([403,400])
expect([call.state,call.cost,call.tokens,receipts]).toEqual(["unavailable",null,12000n,1])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/cost-action.service.test.ts src/modules/ai-billing/cost-action.integration.test.ts src/modules/ai-billing/call.controller.test.ts
```

- [ ] 补价以原始请求时间匹配历史价格版本。补数仅接收可核对的实际凭据和来源，保持总量一致。冲突保留原记录并返回原因。用版本条件更新和 P14 差额入账，补同样凭据不重复增加用量。
- [ ] 只允许超级管理员将已结束且仍待核算的调用结案。trim 后原因必填。按稳定顺序锁行并复验，处理结果落到每一笔，保留前后状态、确认用量、原因、时间、批次、结案人和审计。并发只有一个转换成功。保留空成本，禁止自动结案或清理。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 支持模型成本补算与人工批量结案`

### P18　删除会话后保留分组织用量

**前置 P14、P15**　｜　Q23、Q24、Q44　｜　T08

- 新增　`B/conversation-usage.service.ts`
- 接入　`C/chat-retention.service.ts`、`B/rollup.repository.ts`、`B/ai-billing.module.ts`
- 主测　`C/chat-lifecycle.e2e.test.ts`、`B/conversation-usage.integration.test.ts`

**接口与交付**　依赖 P14 会话汇总。`ConversationUsageService.markDeleted(tx: AppDbTransaction, userId: string, conversationId: string): Promise<void>`。按用户、承担组织、账期合并，原聊天访问规则仍由聊天侧提供。

- [ ] **同一可跨组织的个人会话在 A、B 各一条，A 另有一个已删除会话**　删除后补入一轮迟到用量，再模拟会话删除事务失败。

```ts
expect([deletedA.count,deletedB.count,deletedA.tokens]).toEqual([2,1,10000n])
expect(JSON.stringify(deletedA)).not.toContain(originalTitle)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-chat/chat-lifecycle.e2e.test.ts src/modules/ai-billing/conversation-usage.integration.test.ts
```

- [ ] 在原删除事务内、清除会话和消息前标记相关汇总，按原始承担方各自处理。只读本人拥有的引用，不将会话改绑到当前组织。保留正在生成时禁止删除的既有规则。
- [ ] 按去重会话数展示“已删除会话（N 个）”。迟到补算只改数值，不复活标题或增加会话数。仍存在但无读取权的会话不泄露名称、不冒充已删除。同步检查聊天和计量两边的回滚。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 删除聊天后保留隔离的会话用量汇总`

### P19　配置并执行有保留条件的明细清理

**前置 P17、P18**　｜　Q43、Q44、Q46、Q63　｜　T12、T16

- 新增　`B/retention.service.ts`、`B/retention.repository.ts`、`B/retention.controller.ts`
- 接入　`B/usage.repository.ts`、`B/ai-billing.module.ts`
- 主测　`B/retention.integration.test.ts`、`B/retention.service.test.ts`、`B/retention.controller.test.ts`

**接口与交付**　依赖 P13 保留设置、P14 汇总版本及 P17 成本处理凭据。`RetentionService.purgeDue(now: Date, batchSize: number): Promise<PurgeSummary>`，平台单独读取或修改保留月数，默认 12。

- [ ] **先写用例**　同一批放入到期已核算、到期已结案且已汇总、仍待核算、未汇总、未到期、执行中的调用。清理与补算交错执行，再让旧回执迟到。

```ts
expect(deletedIds.sort()).toEqual([calculatedId,closedId].sort())
expect(afterTotals).toEqual(beforeTotals)
expect(closureFound).toBe(true)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/retention.integration.test.ts src/modules/ai-billing/retention.service.test.ts src/modules/ai-billing/retention.controller.test.ts
```

- [ ] 以调用开始时间和月数计算保留截止，按批锁定后重查已结束、状态可清、汇总版本相等及凭据完整。到期且已汇总的估算成本也遵循常规策略。任何待核算和仍待核对行都跳过，结案操作绝不直接删除。
- [ ] 用独立维护任务执行，计时器可关闭，多实例不会重复领取。保留去重标识、永久汇总、订阅、资金记录、价格、结案凭据及批次审计。删除前后核对各状态计数、用量与金额，不一致回滚。重复回执不得重建明细。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 按保留期安全清理已汇总的模型调用明细`

### P20　提供个人统计、组织汇总及计量明细

**前置 P03、P08、P14、P18、P19**　｜　Q19、Q21、Q23、Q24、Q25、Q39、Q40、Q44、Q45、Q61　｜　T06、T08、T12、T13

- 新增　`B/usage-query.service.ts`、`B/usage-query.repository.ts`、`B/usage.controller.ts`、`B/dto/usage-query.dto.ts`、`C/my-usage.controller.ts`
- 接入　`B/quota.controller.ts`、`B/ai-billing.module.ts`、`C/ai-chat.repository.ts`、`C/ai-chat.module.ts`、`K/ai-billing.ts`
- 主测　`B/usage-query.integration.test.ts`、`C/my-usage.e2e.test.ts`、`B/usage.controller.test.ts`

**接口与交付**　使用 P07、P08 和 P18。`UsageQueryService.mine(auth: SessionAuthContext, query: MyUsageQuery): Promise<MyUsage>`，`org(auth: AuthContext, query: OrgUsageQuery): Promise<PageResult<MemberUsage>>`。会话名由聊天侧 `visibleTitles(owner: ChatOwner, ids: string[]): Promise<Map<string`, string>> 批量读取。

- [ ] **同一用户属于 A、B，两地有不同账期**　普通成员查自己、伪造他人 ID、请求 B 的账期。组织角色分别仅有概览或明细。删除后、明细过保留期后重查。

```ts
expect([mine.userId,foreignPeriod.statusCode,detailOnlySummary.statusCode]).toEqual([viewerId,404,403])
expect(forbiddenFields).toEqual([])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/usage-query.integration.test.ts src/modules/ai-chat/my-usage.e2e.test.ts src/modules/ai-billing/usage.controller.test.ts
```

- [ ] 按接口表实现本人、组织与额度读取。本人仅按登录者和承担组织查，按期返回趋势与会话汇总，最近使用时间倒序加稳定次序。标题由聊天模块在本人查询中复用 owned 和 visibleTitle 读取。计量模块只交付已授权的会话引用，不能反向依赖聊天模块。
- [ ] 组织汇总与调用明细分别校验权限和输出白名单，支持成员、日期和会话类型分页筛选。成员额度读接口限定 ai_quotas:read。为仅有写权的操作提供最小目标选择和所选行预览，不能获取整表。过期明细返回保留边界提示，汇总仍可读。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 提供个人与组织分权的 AI 用量查询`

### P21　平台运营报表与异常成本统计

**前置 P10、P17、P19、P20**　｜　Q26、Q31、Q32、Q33、Q42、Q45、Q55、Q56、Q57、Q59、Q63　｜　T10、T11、T12、T15

- 新增　`B/report.rules.ts`、`B/report.repository.ts`、`B/report.service.ts`、`B/report.controller.ts`
- 接入　`B/call.controller.ts`、`B/ai-billing.module.ts`、`K/ai-billing.ts`
- 主测　`B/report.rules.test.ts`、`B/report.integration.test.ts`、`B/report.controller.test.ts`

**接口与交付**　分别使用 P10 有效收入、P14 用量与成本汇总、P17 异常笔数。`ReportService.overview(auth: SessionAuthContext, query: ReportQuery): Promise<PlatformOverview>`。同一筛选条件支持汇总和有界分页列表。

- [ ] **先写用例**　收入 100 元、已核算 12、估算 3、平台自用 2，再加待核算和无法核算各 1 笔。另测零收入、仅有未知成本、重复收款关联三轮调用和清理后历史报表。

```ts
expect([org.margin,all.margin,all.pendingCount,all.unavailableCount]).toEqual(["85.00","83.00",1,1])
expect(zeroIncome.marginRate).toBeNull()
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/report.rules.test.ts src/modules/ai-billing/report.integration.test.ts src/modules/ai-billing/report.controller.test.ts
```

- [ ] 按北京时间对收款、退款、分摊、模型成本分别预聚合再拼接。毛利用冲减后的收入减已核算和估算，平台整体另减自用一次。收入为零时毛利率为空。已知金额和两种未知笔数分列，全部未知不可显示成已核算零元。
- [ ] 实现平台概览、用量和调用明细查询。全部、平台、所有组织与指定组织四种范围分别验证。按模型、时间、缺失原因及状态查明细。任何过滤不能把平台自用摊给组织，报表聚合后四舍五入到分。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 统计 AI 分摊收入与平台预估毛利`

## 第五阶段　聊天和组织端

### P22　建立前端 API 与跨组织缓存隔离

**前置 P09、P20、P21**　｜　Q08、Q19、Q23、Q26、Q30、Q39、Q61　｜　T03、T08、T13

- 新增　`V/ai-billing-api.ts`、`V/ai-billing-query.ts`
- 接入　`V/web-session.ts`、`K/ai-billing.ts`
- 主测　`V/ai-billing-api.test.ts`、`V/ai-billing-query.test.ts`、`V/web-session.test.ts`

**接口与交付**　使用接口表和 P02 共享 DTO。`createAiBillingApi(client: ApiClient): AiBillingApi`，`billingKey(scope: BillingQueryScope, resource: string, filters: object): readonly unknown[]`。挂入 WebSessionDependency.aiBillingApi。

- [ ] **A 的慢请求晚于 B 返回**　用同一用户、相同分页和筛选切换组织，再测试权限降低、退出、重新登录，以及平台和个人页查询同时在途。

```ts
expect(keyA).not.toEqual(keyB)
expect(screenAfterSwitch).not.toContain(orgAName)
expect(oldSignal.aborted).toBe(true)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/services/ai-billing-api.test.ts src/services/ai-billing-query.test.ts src/services/web-session.test.ts
```

- [ ] 复用 ApiClient 和会话注入，统一 GET 的 AbortSignal、分页和稳定查询键。键至少包含登录身份、组织或平台、资源、账期和已提交筛选。权限或身份切换时取消并清除旧缓存，禁止将平台成本存到成员展示模型。
- [ ] 金额与 Token 以十进制字符串传输。写请求保存一次操作的 requestId，分清网络重发和用户新动作。订阅、调额、退款、补算和结案成功后仅刷新相关数据，历史选择与当前状态键分离。更新受影响的会话测试工厂。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 接入 AI 计费请求并隔离组织查询缓存`

### P23　实现我的 AI 用量侧栏

**前置 P22**　｜　Q22、Q23、Q24、Q39、Q40　｜　T06、T08、T12

- 新增　`H/my-usage-sheet.tsx`、`H/usage-trend.tsx`、`H/usage-format.ts`
- 主测　`H/my-usage-sheet.test.tsx`、`H/usage-format.test.ts`

**接口与交付**　使用 P22 本人查询。MyUsageSheet(props: MyUsageSheetProps) 接收 open、onOpenChange、scope、api 和当前期摘要。只在展开时加载所选期每日数据及会话分页。提供 `usagePercent(used: string, limit: string | null): string | null`。

- [ ] **切换历史账期，展示两条已删除会话合并结果，断网后重试**　验证总量 80 万、上限 50 万及零分母。移动端打开后按 Esc 返回。

```ts
expect(usagePercent("800000","500000")).toBe("160%")
expect(usagePercent("1","0")).toBeNull()
expect(screen.getByText("已删除会话（2 个）")).toBeVisible()
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-chat/my-usage-sheet.test.tsx src/features/ai-chat/usage-format.test.ts
```

- [ ] 复用现有 Sheet、日期或账期选择、分页以及在用图表库。标题“我的 AI 用量”，桌面从右侧打开，移动端全屏。按期展示概览、个人和组织剩余、真实比例、每日趋势、会话名称、消息次数、Token 和最后使用时间。
- [ ] 禁止逐轮展开和渲染他人标题。真实 0、未知和无上限分开显示，保留空态、失败重试和加载态。切换所选账期不影响输入区的当前期摘要。关闭交给触发按钮恢复焦点。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 增加个人 AI 用量侧栏与每日趋势`

### P24　将圆环、到期提示和服务状态接入聊天

**前置 P15、P16、P23**　｜　Q10、Q20、Q21、Q22、Q27、Q28、Q29、Q39、Q40、Q49　｜　T06、T07、T08

- 新增　`H/usage-trigger.tsx`、`H/use-chat-entitlement.ts`
- 接入　`H/chat-launcher.tsx`、`H/chat-panel.tsx`、`H/chat-thread.tsx`、`H/chat-composer.tsx`、`H/operation-preview.tsx`、`H/batch-panel.tsx`、`H/task-center.tsx`、`H/conversation-tasks.tsx`、`W/components/layout/authenticated-layout.tsx`
- 主测　`H/usage-trigger.test.tsx`、`H/chat-panel.test.tsx`、`H/operation-preview.test.tsx`、`H/task-center.test.tsx`

**接口与交付**　使用 P22 当前摘要和 P23 Sheet。UsageTrigger(props: UsageTriggerProps) 接收 summary、onOpen。useChatEntitlement(scope: BillingQueryScope, api: AiBillingApi) 输出准入原因、提醒级别和刷新动作。沿现有会话传递。

- [ ] **输入草稿后在生成中点击圆环**　验证不触发表单、草稿和正在运行的流仍在。测试 8、7、4、3、1、0 天、暂停、未开通和续费，包含 Enter、重试、重新生成及预览确认。

```ts
expect([ringPercent,detailPercent,submitCount]).toEqual([100,"160%",0])
expect(composer).toHaveValue(draft)
expect(stopButton).toBeEnabled()
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-chat/usage-trigger.test.tsx src/features/ai-chat/chat-panel.test.tsx src/features/ai-chat/operation-preview.test.tsx src/features/ai-chat/task-center.test.tsx
```

- [ ] 在 ChatComposer 的 InputGroupAddon 底部、发送或停止旁，使用 type=button 的项目按钮、可读标签和 Tooltip。个人有限额按个人比例，否则按组织比例，封顶 100%。无分母只展示状态。点击打开侧栏，保留路由、草稿、流和 PC 换行说明。 没有组织账期的平台自用场景不展示虚构组织比例。
- [ ] 4～7 天在 Tooltip 和侧栏提醒，1～3 天增加橙色提示，已到期红色。暂停或未开通保留浮标、历史和停止按钮，限制所有新发送和新确认入口。在结束、停止、异常、切组织、重新聚焦及到达账期边界时刷新。额度为零不得单独触发服务拦截。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 在聊天输入区展示用量圆环和服务提醒`

### P25　组织用量概览和使用明细

**前置 P03、P22**　｜　Q19、Q25、Q39、Q45、Q61　｜　T08、T13

- 新增　`R/_authenticated/(ai)/ai-usage/index.tsx`、`R/_authenticated/(ai)/ai-usage/details.tsx`、`F/usage-page.tsx`、`F/usage-details-page.tsx`、`F/usage-filters.tsx`
- 接入　`W/routeTree.gen.ts`
- 主测　`F/usage-page.test.tsx`、`F/usage-details-page.test.tsx`、`R/-shared/route-contract.test.ts`

**接口与交付**　使用 P03 routeKey 与 P22 组织 API。UsagePage、UsageDetailsPage 使用现有 registeredPage 和 WebSessionDependency，查询分别调用组织汇总和明细接口。

- [ ] **仅有明细权限的角色从直链进入，不请求概览**　筛选成员、跨月日期、会话类型，翻页后重新筛选。撤权时清除缓存，验证 DOM 和响应快照。

```ts
expect([summaryCalls,detailsCalls,currentPage]).toEqual([0,1,1])
expect(renderedSensitiveFields).toEqual([])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/usage-page.test.tsx src/features/ai-billing/usage-details-page.test.tsx src/routes/-shared/route-contract.test.ts
```

- [ ] 沿 members 路由的 requireRegisteredRouteAccess、defineRegisteredPage 和 RegisteredRouteLeaf 接入，使用现有生成流程更新路由树。组织菜单、路径、选中和页面缓存按组织隔离。概览显示总额、已用、剩余、趋势和到期提示。
- [ ] 复用 FilterPanel、useListSearch、DateRangePicker、表格和分页，提交筛选后按 queryKey 更新。明细仅显示计量字段，过保留期显示说明。无平台金额、其他成员正文和导出入口。补齐空、加载、错误与重试。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 增加组织 AI 用量概览与使用明细`

### P26　成员额度页和成员管理快捷入口

**前置 P08、P09、P22、P25**　｜　Q06、Q07、Q25、Q47、Q48、Q49、Q50、Q51、Q52、Q61　｜　T06、T09、T13

- 新增　`R/_authenticated/(ai)/ai-usage/quotas.tsx`、`F/quotas-page.tsx`、`F/quota-form.tsx`、`F/quota-preview-dialog.tsx`
- 接入　`W/features/members/member-actions.tsx`、`W/features/members/member-columns.tsx`、`W/features/members/members-page.tsx`、`W/routeTree.gen.ts`
- 主测　`F/quotas-page.test.tsx`、`F/quota-form.test.tsx`、`W/features/members/member-ai-quota.test.tsx`

**接口与交付**　使用 P08 单改、P09 预览与确认。QuotaForm(props: QuotaFormProps) 同时用于当前页与成员快捷入口。QuotaPreviewDialog 只提交当前选择、预览版本及临时额度选项。

- [ ] **仅单改、仅批改、只读和全权角色各测一次**　选中两人后切页、改 pageSize、改筛选与提交。预览期间平台降额，确认后显示跳过原因。测试管理员改本人。

```ts
expect(selectedAfterChanges).toEqual([0,0,0,0])
expect(keepTemporary.checked).toBe(true)
expect(done).toMatchObject({updated:1,skipped:1})
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/quotas-page.test.tsx src/features/ai-billing/quota-form.test.tsx src/features/members/member-ai-quota.test.tsx
```

- [ ] 长期和仅本期可选，默认保留本期临时设置。展示平台约束、组织配置、实际生效、已用和剩余，不把低于已用量当校验失败。只写角色从受限的目标选择进入，禁止请求全量读取接口。
- [ ] 仅当前页选择，预览列出原值、目标值、有效值、允许或跳过及原因。二次确认后展示逐人结果，重查当期及相关成员摘要。成员管理快捷入口复用相同表单和权限检查。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 复用成员额度表单并提供批量调整`

## 第六阶段　平台端

### P27　平台订阅管理与组织列表入口

**前置 P06、P07、P08、P22**　｜　Q02、Q03、Q05、Q06、Q11、Q12、Q26、Q27、Q39、Q41、Q54、Q62　｜　T01、T02、T14

- 新增　`L/subscriptions.tsx`、`F/platform/subscriptions-page.tsx`、`F/platform/subscription-form.tsx`、`F/platform/service-actions.tsx`
- 接入　`W/components/layout/app-sidebar.tsx`、`W/features/organizations/organization-list-page.tsx`、`W/features/organizations/organization-columns.tsx`、`W/routeTree.gen.ts`
- 主测　`F/platform/subscriptions-page.test.tsx`、`W/components/layout/layout-navigation.test.tsx`、`W/features/organizations/organization-ai-actions.test.tsx`

**接口与交付**　依赖 P22 平台 API。ServiceActions(props: ServiceActionsProps) 由平台订阅列表和组织列表共用。SubscriptionForm 为 open、renew 分别提交显式服务期限、月租、月额度和实收。

- [ ] **超级管理员查看未开通、正常、暂停、已到期组织**　4 月 20 日提前续费，查看 5 月和 6 月两种配置。组织管理员直接访问平台路由。

```ts
expect([preview.start,preview.monthTokens,active.monthTokens]).toEqual(["2027-06-15","12000000","5000000"])
expect(orgApiCallsToPlatform).toBe(0)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/platform/subscriptions-page.test.tsx src/components/layout/layout-navigation.test.tsx src/features/organizations/organization-ai-actions.test.tsx
```

- [ ] 使用 requirePlatformRouteAccess 和现有平台侧栏模式建立 AI 服务管理。仅注册已有页面。组织列表批量读取状态，不为每行发请求。开通、续费、立即调额、下期调额、仅本期、暂停恢复及平台个人上限按权限和状态提供。
- [ ] 表单展示应收、实收、优惠、收款日、当前合同与新服务生效日。暂停填写原因，敏感操作二次确认。显示 7 天提醒。成功刷新平台及组织摘要。查看用量链接随 P31 的目标页一起开放。同时核对组织状态筛选与按权限呈现的服务操作。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 提供平台订阅管理与组织服务操作`

### P28　平台收费记录和退款更正界面

**前置 P10、P27**　｜　Q12、Q26、Q34、Q35、Q36、Q37、Q38、Q45、Q55　｜　T10

- 新增　`L/payments.tsx`、`F/platform/payments-page.tsx`、`F/platform/payment-change-form.tsx`
- 接入　`W/components/layout/app-sidebar.tsx`、`W/routeTree.gen.ts`
- 主测　`F/platform/payments-page.test.tsx`、`F/platform/payment-change-form.test.tsx`

**接口与交付**　使用 P10 PaymentView 和事件历史。PaymentChangeForm(props: PaymentChangeFormProps) 分别提交收款更正、实际退款、退款更正，按原记录 ID 关联。

- [ ] **270 元实收先退 120 再更正为 100**　两名操作人同时打开，第二次提交时余额已变。确认失败后重新获取有效余额。金额精度超过两位应报错。

```ts
expect([net,remaining,historyCount]).toEqual(["100.00","170.00",3])
expect(secondSubmitOnConflict).toBe(false)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/platform/payments-page.test.tsx src/features/ai-billing/platform/payment-change-form.test.tsx
```

- [ ] 展示订阅、应收实收、收款日、优惠、退款状态、累计净退、可退金额、截止日和更正链。收款更正不出现服务修改字段。退款与退款更正展示服务截止和影响范围、原因、日期。
- [ ] 明确线下登记含义，使用二次确认。保留失败录入值，重复点击不双写，版本冲突要求刷新核对。提交后失效订阅、收费、平台报表与组织服务状态缓存。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 增加 AI 收费记录和退款更正界面`

### P29　平台模型价格与历史版本

**前置 P11、P12、P27**　｜　Q15、Q16、Q17、Q18、Q26、Q55、Q56、Q57　｜　T03、T04

- 新增　`L/prices.tsx`、`F/platform/prices-page.tsx`、`F/platform/price-version-form.tsx`
- 接入　`W/components/layout/app-sidebar.tsx`、`W/routeTree.gen.ts`
- 主测　`F/platform/price-version-form.test.tsx`、`F/platform/prices-page.test.tsx`

**接口与交付**　使用 P11 价格接口。PriceVersionForm(props: PriceVersionFormProps) 输出厂商、模型、时区、生效时刻、三种元/百万 Token 单价与每周时段。展示历史快照。

- [ ] **创建统一价格、一周多个高峰和未来版本**　跨午夜区间与第二天冲突。确认 0 与空值区别、历史价格不可覆盖。模拟后端时间校验失败。

```ts
expect([saved.rateHit,overlapSubmitCount,editHistorical]).toEqual(["0",0,false])
expect(hasHolidayControl).toBe(false)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/platform/price-version-form.test.tsx src/features/ai-billing/platform/prices-page.test.tsx
```

- [ ] 展示当前、未来、历史版本。统一和分时分别校验，单价使用十进制字符串，星期、时区、生效时刻明确。历史缺口通过补录版本处理。保留原核算记录不变。
- [ ] 提供保存前核对、失败提示与成功刷新。价格变动不自动修改已核算成本。待核算筛选入口与 P30 一起接通。不增加节假日日历、调休字段或在线价格同步。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 提供模型价格和分时版本管理`

### P30　平台调用明细、异常处理与保留设置

**前置 P17、P19、P27、P29**　｜　Q18、Q26、Q42、Q43、Q46、Q57、Q58、Q59、Q60、Q63　｜　T04、T12、T15、T16

- 新增　`L/calls.tsx`、`F/platform/calls-page.tsx`、`F/platform/cost-action-dialog.tsx`、`F/platform/retention-form.tsx`
- 接入　`F/platform/prices-page.tsx`、`W/components/layout/app-sidebar.tsx`、`W/routeTree.gen.ts`
- 主测　`F/platform/calls-page.test.tsx`、`F/platform/cost-action-dialog.test.tsx`

**接口与交付**　使用 P17 ActionBatch 和 P19 保留策略。CostActionDialog(props: CostActionDialogProps) 支持单条或批量补算与结案。RetentionForm 只修改保留月数。

- [ ] **筛选平台自用和组织调用，选中已核算及待核算两条**　空白原因不能提交，提交前另一条已被补算，结果显示跳过原因。核对真实 0、未知金额与估算标签。

```ts
expect([pendingText,knownZero,reasonBlankSubmits,retentionMonths]).toEqual(["—","0",0,12])
expect(autoDeleted).toBe(false)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/platform/calls-page.test.tsx src/features/ai-billing/platform/cost-action-dialog.test.tsx
```

- [ ] 展示四种状态、确认 Token、成本至多 8 位、调用时刻、模型、价格版本和缺失原因。按范围、组织、时间、模型和状态筛选。补数仅接收可信凭据字段，不提供推测输入输出占比的操作。
- [ ] 单条与批量共用确认弹窗，明显展示结案后保留用量、成本留空及不会即时清理。原因必填，成功和跳过逐笔展示。修改保留期限提示影响范围，独立确认，刷新报表和明细。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 提供调用补算与人工结案操作`

### P31　完成平台六个入口和经营报表

**前置 P21、P27、P28、P30**　｜　Q26、Q31、Q32、Q33、Q39、Q42、Q45、Q55、Q56、Q57、Q59、Q63　｜　T11、T12、T15

- 新增　`L/overview.tsx`、`L/usage.tsx`、`F/platform/overview-page.tsx`、`F/platform/usage-page.tsx`
- 接入　`F/platform/service-actions.tsx`、`W/components/layout/app-sidebar.tsx`、`W/routeTree.gen.ts`
- 主测　`F/platform/overview-page.test.tsx`、`F/platform/usage-page.test.tsx`、`W/components/layout/layout-navigation.test.tsx`

**接口与交付**　使用 P21 PlatformOverview 和 P22 范围查询键。OverviewPage 展示经营汇总，PlatformUsagePage 支持指定组织筛选和平台自用范围。

- [ ] **用 100、12、3、2 元的成本样例跨日期筛选**　分别核对已核算、估算、待核算、无法核算，验证分摊收入为空或为零时的比率和补算后的刷新。

```ts
expect([orgText,platformText,zeroRate]).toEqual(["85.00","83.00","—"])
expect(platformAiLinks).toHaveLength(6)
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/web test src/features/ai-billing/platform/overview-page.test.tsx src/features/ai-billing/platform/usage-page.test.tsx src/components/layout/layout-navigation.test.tsx
```

- [ ] 按北京时间展示实际收款、退款、分摊收入、两类已知成本、预估毛利及毛利率。并列待核算与无法核算次数，有未知项提示不完整。平台自用单列，不出现虚拟组织。
- [ ] 接通组织列表查看用量，校验 URL 指定组织与权限。侧栏顺序为运营概览、订阅管理、用量管理、调用明细、收费记录、模型价格。平台和组织切换、分页及明细跳转保留筛选，覆盖移动端。
- [ ] **复验**　重跑本项命令，确认新旧用例通过并检查差异。
- [ ] **中文提交**　`feat: 完成平台 AI 运营概览与用量分析`

## 第七阶段　上线演练

### P32　验证完整业务链和存量升级

**前置 P03、P10、P15、P16、P17、P18、P19、P20、P21、P24、P25、P26、P31**　｜　Q08、Q14、Q24、Q28、Q30、Q41、Q44、Q46、Q61、Q62、Q63　｜　T01～T16

- 新增　`B/ai-billing.e2e.test.ts`、`D/ai-billing-upgrade.integration.test.ts`、`F/ai-billing-workflow.test.tsx`
- 主测　`B/ai-billing.e2e.test.ts`、`D/ai-billing-upgrade.integration.test.ts`、`F/ai-billing-workflow.test.tsx`

**接口与交付**　组合 P01～P31 交付的真实控制器、服务、数据库和 Web API。用项目 createTestApp、app.inject、withRentalPostgres 和现有前端测试工具。外部模型只用脱敏固定流。

- [ ] **空库与旧库各开两组织，成员、只读、自定义批改、超级管理员分别操作**　提前续费、跨期生成、断线补算、删会话、退款更正、结案清理依次执行。关闭日志后重复。

```ts
expect(afterCleanup.summary).toEqual(beforeCleanup.summary)
expect(duplicateCharges).toBe(0)
expect(crossTenantRows).toEqual([])
expect(auditGaps).toEqual([])
```

- [ ] **运行目标测试**　确认新断言能发现缺口。

```bash
pnpm --filter @xpense/server test src/modules/ai-billing/ai-billing.e2e.test.ts src/db/ai-billing-upgrade.integration.test.ts
pnpm --filter @xpense/web test src/features/ai-billing/ai-billing-workflow.test.tsx
```

- [ ] 使用重复请求、过期版本或写库失败验证负向分支，再恢复正常输入。使用独立连接制造并发，以数据库事实、接口和前端三方比对。检查旧会话可读、旧款项无变化、新旧组织均没有自动订阅。以实际接口返回和持久化结果作为比较依据，避免用同一计算函数同时生成实际值和预期值。
- [ ] 执行文末完整检查与人工验收表，核对差异、锁文件、生成文件和无敏感内容。将每个场景的实际结果、跳过项与阻塞项写到交付记录。只提交本任务新增的回归用例，缺陷由责任任务单独修复并复验。
- [ ] **复验**　重复本项命令，新增断言和涉及的回归用例全部通过。先执行文末完整检查和 T01～T16，再记录实测结果。
- [ ] **中文提交**　`test: 覆盖 AI 月租计量全流程与存量升级`

## 集成验收和交付

### 完整验证命令

从仓库根目录执行。先确认专用测试库和隔离许可，再运行包含数据库的测试。先验证单任务，再执行以下集成检查。Web 的 build 会调用当前项目 Vite 路由生成插件，核对生成文件只含本次路由变化。

```bash
pnpm --filter @xpense/shared build
pnpm --filter @xpense/shared check
pnpm --filter @xpense/shared test
pnpm --filter @xpense/server check
pnpm --filter @xpense/server test
pnpm --filter @xpense/server build
pnpm --filter @xpense/web build
pnpm --filter @xpense/web check
pnpm --filter @xpense/web test
pnpm --filter @xpense/web check:ui
pnpm --filter @xpense/shared lint
pnpm --filter @xpense/server lint
pnpm --filter @xpense/web lint
git diff --check
git status --short --branch
```

每条命令分别记录退出码、相关失败及跳过数量。Vitest 退出码为 0 仍需确认实际执行了数据库、权限、普通流与工具流用例。UI 按 `DESIGN.md` 第 6、10 节人工复核控件来源、禁用原因、焦点、键盘和触屏行为。已有失败与本次变更新增失败分开记录，不能删除断言换取通过。

### 16 个业务场景

表内保留原稿场景编号。每项均由 P32 复验，责任列列出最直接的任务。建议采用同一组模拟数据，在数据库、接口与界面之间对数。初始状态均为待验证。

| 编号 | 输入与操作 | 通过标准 | 主要任务 |
| --- | --- | --- | --- |
| T01 | 2027-01-31 开通 3 个月并重试 | 边界为 1/31、2/28、3/31、4/30，仅 3 期且无重复发放 | P04、P05、P06 |
| T02 | 3/15 到期，分别在 3/10 和 3/20 续一个月 | 提前续至 4/15，旧用量不变。逾期自 3/20 重开，到 4/20 | P04、P06 |
| T03 | 同一回复跨期、切组织、切价格、重放 | 两轮归原组织原期，按各轮开始时刻定价，重复回放新增 0 次 | P07、P11、P14、P15 |
| T04 | 仅总量 12000，随后补 10000 输入和 2000 输出 | 首次用量计一次，成本待核算。多次补算后总量仍为 12000 | P01、P12、P14、P17 |
| T05 | 已知 3200、5800，第三轮断流后补 1000 | 先 9000 后 10000。错误收尾和重发凭据不重复入账 | P14、P15、P17 |
| T06 | 上限 50 万，使用 80 万 | 余量 0，详情 160%，圆环 100%。此例不规定下一次发送策略 | P08、P23、P24 |
| T07 | 回复中到期，另有待确认预览和已确认执行任务 | 原回复和已确认执行继续，新发送、重试、重新生成、新确认受限。续费后重新验预览 | P15、P16、P24 |
| T08 | 一个个人会话由两组织分别承担再删除 | 按主体和期分别合并，金额、Token 不退。无权访问者看不到正文与原名 | P18、P20、P23 |
| T09 | 批设 50 万，含平台上限 30 万及临时额度成员 | 超上限者跳过，其他逐人反馈。可保留临时额度，翻页选择清空 | P08、P09、P26 |
| T10 | 实收 270 元，退 120 元，更正为退 100 元 | 净退 100 元，剩余可退 170 元，无重复冲减，更正能追溯 | P10、P28 |
| T11 | 分摊 100 元、已核算 12 元、估算 3 元、自用 2 元 | 组织毛利 85 元，整体 83 元。未知成本两类分别计数，零分母为“—” | P12、P21、P31 |
| T12 | 清理已到期已核算调用，另留一笔待核算 | 已汇总的合格明细可清，待核算保留。金额、用量、笔数、审计可核对 | P19、P20、P21 |
| T13 | owner、admin、自定义、普通用户及跨组织访问 | 默认五权、细粒度授权、本人专属数据、直接 API 和菜单逐项一致，平台限超级管理员 | P02、P03、P20、P25、P26 |
| T14 | 4/20 预付，6/15 原约到期 | 5/15 仍按 99 元与 500 万。6/15 才变成 199 元与 1200 万 | P04、P06、P27 |
| T15 | 仅总量 12000，越权、空原因、有效和重复结案 | 有效一次，耗量不变，成本空，待核算减一、无法核算加一，保留原因及经办信息 | P17、P30 |
| T16 | 批次含已补算和待核算，交错执行清理 | 仅待核算可转无法核算，只有到期已汇总才允许正常清理，结案凭证永久可核 | P17、P19、P30 |

### 发布与回退演练

- [ ] **准备**　在隔离库对空库和升级库分别重放迁移。升级样本应含已有组织、自定义菜单与角色、未结束会话和已确认任务。对比迁移前后行数、菜单顺序、有效权限与聊天可见性。保留恢复点。
- [ ] **先部署可兼容的数据和管理能力**　确认当前部署支持按阶段切换。若无法分阶段，安排受控切换窗口。先核对模型字段及价格、待续用组织的实际订单、服务起止与额度。不可按角色种子批量重置组织授权，不得凭空给所有组织开通服务。
- [ ] **切换**　核对在途回复和执行中批次，让旧实例完成已受理请求。避免新旧实例同时写同一调用。抽查一个未开通组织、一个已开通组织和平台自用，验证其可用性、归属与隐私。历史日志不回填为新消耗。
- [ ] **观察**　比对模型请求数、账本调用数、未知用量、待核算笔数、无法核算笔数、费用汇总差异、重复写入、已知总量补算差额和异常响应。清理任务先核对候选与总量，确认后按正常保留策略运行。
- [ ] **停止扩大与恢复**　出现跨组织数据、重复扣量、资金差异或已授权用户大面积被拒时暂停切换及清理。保留账本和凭证，按受影响能力暂停写入或使用兼容版本，防止旧服务绕过准入或造成漏记。禁止清空表、重放模型请求补账或发起实际退款。核对差异后从原始凭据幂等恢复。
- [ ] **交付记录**　逐项记录任务号、实际变更文件、中文提交号或未提交状态、测试命令及结果、数据库跳过项、T01～T16 证据、UI 复用检查和剩余风险。若决定调整四项假设，连同验收预期一起更新。

**完成判定**　功能符合已确认的业务范围，所有必要场景有实测证据，账本、报表、权限和会话清理没有不可解释的差异。仅有计划、编译通过或界面截图均不足以宣告业务上线完成。
