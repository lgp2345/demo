# 个人私有记账 A 阶段实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans or superpowers:subagent-driven-development to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. 项目规范与用户授权优先；默认顺序执行，不自动派发、暂存、提交、推送或运行数据库迁移。

**Goal:** 为已登录用户提供与组织、租赁业务独立的个人收支录入、流水管理和月度统计。

**Architecture:** 新增用户级 `personal-bookkeeping` 业务模块，以已验证会话的 `userId` 限定全部数据访问。沿用服务端 controller/service/repository 分层，Web 通过现有服务层和 TanStack Query 访问接口；个人页面使用既有 session 路由，不加入组织菜单权限或租赁账本模型。

**Tech Stack:** 现有 pnpm / Turborepo、NestJS 12 / Fastify、Drizzle ORM / PostgreSQL、Zod 4、React 19 / Vite、TanStack Router / Form / Query、shadcn/ui / Base UI、Tailwind CSS、Vitest / Testing Library；不新增依赖。

**Spec:** 本文“已确认需求”记录本次对话确认的需求，作为本计划的内嵌需求基线；“建议默认值”是待随计划审阅的设计选择。旧 `2026-08-23-bookkeeping-core-design.md` 与旧实施计划均不适用于本功能。

**状态：** 计划待审阅，未实施。开始编写：2026-11-04；完成自检：2026-11-05；源码核对基线：`7009ed2d6e05`。执行前重新检查工作区和基线，不假定其他工作已停止。

## 1. 已确认需求

- 每个用户拥有自己的私有收支记录，与组织及租赁数据独立；切换组织不改变个人账本归属。
- 首期 A：收入／支出、金额、分类、日期、备注；新增、编辑、删除；日期、类型、分类筛选；月度收入、支出、结余和支出分类占比。
- 不提供资金账户、账户余额、转账、预算、家庭共享、导入、自动分类、AI 分析或租赁数据同步。
- 后续 B：在启用日期建立资金账户及期初余额。A 阶段历史流水继续参与收支统计，不自动归属资金账户，也不自动回算账户余额。
- 本次请求只编写计划文档，不实施产品代码、执行迁移或进行 Git 写操作。

## 2. 建议默认值及明确边界

这些选择用于形成可执行计划，审阅时可调整；不能将它们表述为用户此前逐项确认的要求。

| 事项 | 首期建议 |
| --- | --- |
| 交付终端 | 现有 Web，适配桌面及手机浏览器；仓库当前没有 `apps/mobile` 实现，不新建原生 App |
| 币种 | 固定 `CNY`，独立于组织币种；每条记录保存币种快照，不提供币种设置或换汇 |
| 日期 | 业务日期为 `YYYY-MM-DD`，默认今天按 `Asia/Shanghai` 计算；写入后不随浏览器或组织时区漂移 |
| 分类 | 固定收支分类，稳定 key 与中文名分离；本期不做分类增删改界面或分类数据库表 |
| 收入分类 | `salary` 工资、`bonus` 奖金、`other-income` 其他收入 |
| 支出分类 | `food` 餐饮、`transport` 交通、`shopping` 购物、`housing` 居住、`health` 医疗、`education` 学习、`entertainment` 娱乐、`other-expense` 其他支出 |
| 金额 | 正整数分，`1..Number.MAX_SAFE_INTEGER`；类型决定收支方向；录入最多两位小数，不做隐式四舍五入 |
| 备注 | 可空，去除首尾空白后最多 500 字符；空字符串统一保存为 `null` |
| 删除 | 软删除；确认后从列表、统计中排除，不提供恢复或回收站 |
| 编辑 | 可修改全部业务字段；本期为最后成功写入生效，不新增版本冲突管理功能；已删除记录不能被编辑恢复 |
| 重复提交 | 提交期间禁用按钮；写入请求不做网络错误自动重试。金额、日期、分类相同的两条流水允许合法并存 |
| 月度结余 | 当月收入减当月支出，允许负数；明确不是钱包余额或累计资产 |
| 退款 | 不新增退款业务类型，也不推断与原交易的关联；需更正原消费时使用编辑操作 |

### 登录资格与私有访问的区别

复用 `SessionAuthGuard`，数据操作仅使用会话中的 `userId`，不使用组织权限决定本人记账能力。当前普通用户登录仍依赖有效组织成员身份，平台无组织会话仅支持超级管理员。本期不修改注册、登录、成员停用或组织停用规则，也不承诺普通用户离开所有组织后仍能登录。个人数据不因切换组织而迁移；未来若要求独立注册和脱离组织登录，需另行设计认证范围。

组织管理员、超级管理员使用个人接口时也只能操作自己的记录，不能以管理员身份绕过所有权。这里的私有性是应用访问控制，不声称数据库管理员无法读取明文数据。

## 3. 全局约束

- 遵守根目录、`apps/server`、`apps/web` 下的 `AGENTS.md` 与 `ARCHITECTURE.md`；界面遵守 `apps/web/DESIGN.md`。
- 业务文件原则上不超过 300 行；按业务职责拆分，测试、schema、生成文件依规范例外。
- 实施 NestJS 和 React 代码时使用项目指定的相应最佳实践技能；第三方当前用法通过 ctx7 核对，不借技能扩大授权。
- 数据库结构放在 `apps/server/src/db`；共享包只放跨端类型、常量和纯规则，不能依赖数据库或服务端模块。
- 写接口使用动作式 POST，成功 HTTP 200；所有请求绑定手写 Zod schema，遵循统一响应、分页、错误结构。
- 金额沿用整数最小单位策略：数据库 `bigint`、接口安全整数 `number`；中间运算用 `bigint`，输出前检查安全范围。
- 只新增个人表，不复活旧 `ledgers/accounts/categories/transactions/account_movements`，不修改历史迁移、旧删除断言或租赁关联。
- 请求、查询和客户端缓存以当前用户隔离，不允许客户端指定数据所有者；不将财务记录写入组织审计、菜单配置、localStorage 或持久化 Zustand。
- 不新增依赖、环境配置、lockfile、通用账本引擎、同步机制或全站重构。不要为了本任务重写现有认证和组织菜单。
- 生成 migration 与执行 migration 分开；连接隔离库执行 DDL 也须明确授权。禁止用 `pnpm dev` 验证本任务，其前置流程会准备数据库。
- 暂存、提交、推送、PR、部署、文件删除或移动均按项目授权规则另行处理；本计划不要求逐任务自动提交。
- `docs/*` 当前被 `.gitignore` 忽略，本文默认只保存在本地；不修改忽略规则、不强制暂存文档。

## 4. 源码依据与需要复用的接入点

| 已核对文件 | 对本计划的约束 |
| --- | --- |
| `apps/server/src/db/bookkeeping-retirement.test.ts`、`docs/bookkeeping-removal.md` | 旧记账已退役，保留历史迁移及租赁解耦断言 |
| `apps/server/src/common/auth/session-auth-context.ts`、`modules/user/user.controller.ts` | 使用 `CurrentSessionContext` / `SessionAuthGuard`，不从请求读取用户归属 |
| `apps/server/src/modules/iam/access.service.ts` | 保留当前登录资格；不能将“用户级数据”误写为已经支持无组织普通用户登录 |
| `apps/server/src/db/schema/rental-cash.ts` | 参考 `snakeCase.table`、整数分、`date({ mode: 'string' })`、数据库 CHECK 的现有写法，不引用租赁业务对象 |
| `packages/shared/src/currencies.ts`、`pagination.ts` | 复用 `formatMinorMoney` 与 `PageResult<T>` |
| `apps/web/src/routes/_session/_shell.tsx`、`account/password.tsx` | 已有不要求组织菜单初始化的个人页面入口；直接渲染页面，不伪造组织 `RouteKey` |
| `apps/web/src/services/organizations-api.ts`、`organizations-query.ts` | 参考 API 工厂、查询参数编码、用户级 query key 模式 |
| `apps/web/src/services/web-session.ts`、`router.tsx` | 注入个人 API，接入用户变化／退出时的缓存清理 |
| `apps/server/src/test/create-test-app.ts` | 现有 Fastify `app.inject` 集成测试入口及 repository fake 注入方式 |
| `apps/server/src/test/rental-postgres-harness.ts`、`rental-postgres-corpus.ts` | 可复用隔离 PostgreSQL 生命周期；保留授权门槛、迁移哈希校验与安全清理 |

已通过 ctx7 查询 Drizzle 官方文档确认 bigint 的 number/bigint 模式和 date 的 string 模式；具体 RC 版本生成结果仍以仓库依赖和本地生成产物为准。参考：[PostgreSQL 类型文档](https://orm.drizzle.team/docs/column-types/pg)。

## 5. 数据与接口契约

### 5.1 单表模型

新建 `personal_entries`，导出名 `personalEntries`：

| 字段 | 约束与用途 |
| --- | --- |
| `id` | UUID 主键，由服务端／数据库生成 |
| `userId` | 非空，引用 `users.id`；不得关联组织或成员 ID，不级联删除用户财务数据 |
| `kind` | `income` / `expense`，数据库 CHECK |
| `amountMinor` | bigint number 模式，CHECK 为 `1..9007199254740991` |
| `currencyCode` | 非空，固定 `CNY`，数据库 CHECK |
| `categoryKey` | 非空；CHECK 限定合法的 kind/category 组合 |
| `occurredOn` | date string 模式，严格有效公历日期；本期允许 `0001-01-01..9999-12-31` 的历史／未来日期 |
| `note` | 可空 text，长度最多 500 |
| `createdAt` / `updatedAt` | 带时区时间戳；每次编辑显式更新 `updatedAt` |
| `deletedAt` | 可空时间戳，软删除标记 |

活跃记录索引：`(userId, occurredOn, id) WHERE deletedAt IS NULL`，以及 `(userId, kind, categoryKey, occurredOn) WHERE deletedAt IS NULL`。金额、类型及分类同时由输入 schema 和数据库约束保护。

不提前增加 `accountId`、`ledgerId`、期初余额或账户流水表。未来 B 新增模型及迁移，不改写 A 阶段记录的业务含义。

### 5.2 共享类型

新增 `packages/shared/src/personal-bookkeeping.ts` 和 `personal-bookkeeping-rules.ts`，并由 `index.ts` 导出。以下为任务间约定，不是本轮代码实现：

```ts
type PersonalEntryKind = 'income' | 'expense';
// PersonalCategoryKey 从固定分类常量推导。
type PersonalEntryInput = {
  kind: PersonalEntryKind;
  amountMinor: number;
  categoryKey: PersonalCategoryKey;
  occurredOn: string;
  note?: string | null;
};
type PersonalEntry = PersonalEntryInput & {
  id: string;
  currencyCode: 'CNY';
  note: string | null;
  createdAt: string;
  updatedAt: string;
};
type UpdatePersonalEntryInput = PersonalEntryInput & { id: string };
type DeletePersonalEntryInput = { id: string };
type PersonalEntryListQuery = {
  dateFrom?: string;
  dateTo?: string;
  kind?: PersonalEntryKind;
  categoryKey?: PersonalCategoryKey;
  page?: number;
  pageSize?: number;
};
type PersonalMonthlySummary = {
  month: string;
  currencyCode: 'CNY';
  incomeMinor: number;
  expenseMinor: number;
  netMinor: number;
  expenseByCategory: Array<{ categoryKey: PersonalCategoryKey; amountMinor: number }>;
};
```

补充导出 `PersonalMonthQuery = { month: string }`，`PersonalEntryListResponse = PageResult<PersonalEntry>`。DTO 使用 `z.output` 表达默认分页和空备注转换，不把客户端可选字段与校验后的必填字段混淆。

纯规则接口：`parsePersonalAmount(text: string): number`（元文本转整数分）；`isPersonalCalendarDate(value: string): boolean`；`personalMonthBounds(month: string): { dateFrom: string; dateTo: string }`（闭区间）；`personalToday(now: Date): string`（上海日期）；`isPersonalCategoryForKind(kind, categoryKey): boolean`。非法金额／月份抛 `RangeError`，DTO／表单转换为对应校验错误。

### 5.3 API

表中路径包含全局 `/api` 前缀；controller 声明时不得重复添加该前缀。

| 方法／路径 | 入参 | 成功数据 |
| --- | --- | --- |
| `GET /api/personal-entries/list` | `PersonalEntryListQuery` | `PersonalEntryListResponse` |
| `POST /api/personal-entries/create` | `PersonalEntryInput` | `PersonalEntry` |
| `POST /api/personal-entries/update` | `UpdatePersonalEntryInput`，全量替换业务字段 | `PersonalEntry` |
| `POST /api/personal-entries/delete` | `DeletePersonalEntryInput` | `{ id: string }` |
| `GET /api/personal-statistics/monthly` | 必填 `month=YYYY-MM` | `PersonalMonthlySummary` |

- 所有 body/query 使用 strict schema；拒绝伪造 `userId`、`organizationId`、`currencyCode` 以及未知字段。
- 列表默认 `page=1,pageSize=20`，`pageSize<=100`；按 `occurredOn DESC, createdAt DESC, id DESC` 确定性排序；日期过滤含两端，双端提供时 `dateFrom<=dateTo`；缺少某端表示该端不限，不在 API 内偷偷添加当前月。
- 列表 `total` 对应完整过滤条件，不能等于当前页长度。用同一一致性快照读取 rows/count；月报按当前用户、自然月、未删除记录聚合，不依赖分页或前端缓存。
- 月报不受流水类型、分类、日期子筛选影响；UI 标注“整月统计”。统计使用单次聚合查询保证各项同一快照；先精确读取 sum，再通过 `BigInt` 计算和校验后转 number。
- `netMinor=incomeMinor-expenseMinor`；支出分类分母为整月总支出。无数据返回三个零和空分类数组，不显示 NaN 或虚构比例。
- 聚合超出安全整数时返回 HTTP 400 / `VALIDATION_FAILED`，中文“统计金额超出支持范围”；不返回四舍五入金额或部分总计。与现有 API 类型保持一致，本期不切换整个项目的金额协议。
- 未认证或失效会话为 401；无效参数为 400 / `VALIDATION_FAILED` / “参数校验失败”；不存在、已删除、他人 ID 的修改／删除统一 404 / `NOT_FOUND` / “记录不存在”，不泄露归属。
- repository 的 list/update/delete/summary 都必须包含 `userId`；更新、删除使用单条带归属及 `deletedAt IS NULL` 条件的写语句，不能“先检查再无条件按 ID 修改”。
- 本期不新增通用审计需求；错误遵循现有结构化日志，不能把金额、日期、分类、备注、请求体或完整记录附加到日志或组织审计。

## 6. Review Focus

1. 管理员与普通用户交叉访问 ID、同一用户切换组织：始终限本人，组织变化不改变数据。Task 3、4、5。
2. 0.01 元、两位以上小数、金额最大值、累计溢出：不发生浮点舍入或不安全 number 转换。Task 1、2、3、6。
3. 闰年、跨年、浏览器时区不同、历史记录改月份：自然日不漂移，两个受影响月份统计都刷新。Task 1、3、4、6。
4. 删除最后一行／最后一页、筛选为空、接口失败：分页回退、空态、重试和表单内容保留符合用户预期。Task 3、6。
5. 退出登录后的迟到响应、切换用户时的编辑弹窗与缓存：旧用户数据不出现在新会话，也不会用旧草稿提交到新账号。Task 4、5、6。

## 7. 文件职责及执行顺序

按 Task 1 → 7 顺序执行，共享接口和会话接入不并行修改。以下路径均相对仓库根目录，新增测试与实现同目录；仅为现有调用方修复必要类型依赖，不顺手重构。

### Task 1：共享契约、分类、金额与日期规则

**文件：** 新增 `packages/shared/src/personal-bookkeeping.ts`、`personal-bookkeeping-rules.ts`、`personal-bookkeeping.test.ts`、`personal-bookkeeping-rules.test.ts`；修改 `packages/shared/src/index.ts`。

**输入：** 第 2、5 节的固定分类、整数分和日历约定。**输出：** 第 5.2 节全部类型、常量及纯函数；后续任务只能消费这一组命名。

- [ ] 写失败测试：`parsePersonalAmount('0.01')===1`、`('12.30')===1230`、`('90071992547409.91')===Number.MAX_SAFE_INTEGER`；`0`、负值、`1.001`、`1e3`、空值及超过上限均拒绝。金额转换按字符串分解后使用 BigInt，不用 `parseFloat(value)*100`。
- [ ] 写日期／分类测试：2028-02-29 有效、2026-02-29 无效；2026-12 月边界为 12-01 至 12-31；固定时刻 `2026-11-04T16:30:00Z` 的默认日期为 2026-11-05；支出不能使用 `salary`。
- [ ] 运行 `pnpm exec turbo run test --filter=@xpense/shared -- personal-bookkeeping`，记录失败原因；最小实现后重跑，所有新增断言通过。
- [ ] 运行 `pnpm exec turbo run check --filter=@xpense/shared`，核对共享包不导入 server/web 或运行时有副作用的对象。

### Task 2：个人记录表、迁移与存储层

**文件：** 新增 `apps/server/src/db/schema/personal-bookkeeping.ts`、`apps/server/src/db/schema.personal-bookkeeping.test.ts`、`apps/server/src/db/personal-bookkeeping.integration.test.ts`；修改 `apps/server/src/db/schema.ts`。新增 `apps/server/src/modules/personal-bookkeeping/personal-entries.repository.ts` 及 `.test.ts`、`personal-statistics.repository.ts` 及 `.test.ts`。生成 `apps/server/src/db/migrations/<生成时间戳>_personal_bookkeeping_phase_a/` 的 SQL 与 snapshot，时间戳由工具生成，不手写猜测。

**接口：** `PersonalEntriesRepository.list(userId: string, query: PersonalEntryListQuery & {page: number; pageSize: number}): Promise<PersonalEntryListResponse>`、`create(userId: string, input: PersonalEntryInput): Promise<PersonalEntry>`、`update(userId: string, input: UpdatePersonalEntryInput): Promise<PersonalEntry | null>`、`softDelete(userId: string, id: string): Promise<{id: string} | null>`；`PersonalStatisticsRepository.monthly(userId: string, month: string): Promise<PersonalMonthlySummary>`。仅消费 Task 1 的共享类型；Task 3 的校验输出满足这些接口，不让存储层依赖 HTTP DTO。

- [ ] 先写 schema 和 repository 失败测试：所有者约束、合法金额／分类、软删除过滤、稳定排序、跨页总数、日期两端、他人 update/delete 返回 null，月报完整聚合。
- [ ] 按第 5 节实现单表与两个 repository。list 用一个参数化 SQL 语句，基于同一过滤 CTE 分别取得总数和分页行，再组合结果；即使页码超出范围也返回正确 total 和空 items，不能只依赖每行的窗口 count。monthly 使用单次数据库聚合，不把全量流水载入内存。单表写入使用原子 SQL，本期不增加无必要的事务抽象。
- [ ] 运行 `pnpm exec turbo run db:generate --filter=@xpense/server -- --name=personal_bookkeeping_phase_a`，只生成迁移；检查产物只新增个人表、索引和约束，不删除／修改旧表。记录实际生成路径。
- [ ] 写隔离 PostgreSQL 测试：全历史链新建库；从新增迁移前的完整链升级并保留既有租赁数据；金额／类型 CHECK 拒绝非法值；真实 repository 跨用户过滤、编辑、软删除与月报；并发修改不产生 rows/count 不一致快照。
- [ ] 复用既有 PostgreSQL harness。`apps/server/src/test/rental-postgres-corpus.ts` 当前固定迁移数为 25、末尾为 `20261026055429_remove_bookkeeping`：审阅新增 SQL 后，同步更新数量、末尾名称及新增哈希；适配其对应测试，禁止改写旧哈希或绕过安全校验。不重构／重命名测试基础设施。
- [ ] 运行 `pnpm exec turbo run test --filter=@xpense/server -- personal-bookkeeping personal-entries.repository personal-statistics.repository bookkeeping-retirement`。数据库测试仅在明确授权的本地隔离库运行；未授权则保持 skip 并记录“数据库升级与 SQL 执行尚未验证”，不得视为全部通过。

### Task 3：用户私有 API 与统计规则

**文件：** 在 `apps/server/src/modules/personal-bookkeeping/` 新增 `personal-bookkeeping.module.ts`、`personal-entries.controller.ts`、`personal-entries.service.ts`、`personal-statistics.controller.ts`、`personal-statistics.service.ts`；新增 `dto/personal-entry.dto.ts`、`dto/personal-entry-query.dto.ts`、`dto/personal-entry.dto.test.ts`、`personal-entries.service.test.ts`、`personal-statistics.service.test.ts`、`personal-bookkeeping.e2e.test.ts`。修改 `apps/server/src/app.module.ts`、`apps/server/src/test/create-test-app.ts`；新增 `apps/server/src/test/personal-bookkeeping-fixtures.ts`，只在现有 harness 接入必要 fake，不继续堆叠大段 fixture。

**接口：** service 对外 `list/create/update/delete(context: SessionAuthContext, input)` 和 `monthly(context, {month})`，返回第 5 节对应类型；repository 只接收服务端取得的 userId。`personal-entry.dto.ts` 导出 create/update/delete 对应 schema 及 `CreatePersonalEntryDto`、`UpdatePersonalEntryDto`、`DeletePersonalEntryDto`；`personal-entry-query.dto.ts` 导出 list/monthly 对应 schema 及 `ListPersonalEntriesDto`、`PersonalMonthDto`，均用 `z.output` 推导。service 不自行执行 SQL。

- [ ] 先写 DTO、service、HTTP 失败测试：五个接口成功路径、严格入参、非法日期及分类、金额非安全整数、过长备注、无效 UUID、401、404、数据库异常映射；controller 测试通过真实 Fastify `app.inject` 验证。
- [ ] 增加两名普通用户、组织 owner 和超级管理员用例：各自只看到本人记录；猜测他人 ID 修改／删除为 404；管理员不能读取他人统计；同一用户切换两个有效组织后查询结果相同。
- [ ] 建立模块并注册到 AppModule；复用 UserModule 的 AuthModule / IamModule 导入方式使用 `SessionAuthGuard` 与 `CurrentSessionContext`。本模块不声明组织 `RequirePermission`、不修改全局 RBAC bypass、不增加公共权限 key。
- [ ] 所有 DTO 写中文 JSDoc，绑定现有 StandardSchemaValidationPipe；成功响应经统一 interceptor，POST 明确 HTTP 200；可识别的统计溢出映射为第 5 节错误，不暴露内部异常。
- [ ] 月报用例：收入 100000 分、餐饮 3000 分、交通 2000 分 ⇒ 收入 100000、支出 5000、结余 95000、分类 3000/2000；删除交通后支出 3000；将餐饮移到下月后两个月均正确；空月全零；仅支出允许负结余；`MAX_SAFE_INTEGER+1` 汇总拒绝。
- [ ] 测试软删除后不能更新、重复删除统一 404；数据库失败时无假成功；日志不含备注、金额或完整 payload。新功能不写组织审计。
- [ ] 运行 `pnpm exec turbo run test --filter=@xpense/server -- personal-bookkeeping personal-entries.service personal-statistics.service personal-entry.dto platform-session account-password`，再运行 server/shared 的 check。检查 module 在真实测试应用中可解析依赖，不以只 mock controller 掩盖 DI 问题。

### Task 4：Web API、查询缓存与会话隔离

**文件：** 新增 `apps/web/src/services/personal-bookkeeping-api.ts`、`personal-bookkeeping-api.test.ts`、`personal-bookkeeping-query.ts`、`personal-bookkeeping-query.test.ts`；修改 `services/web-session.ts`、`services/web-session.test.ts`、`apps/web/src/router.tsx`、`router.test.tsx` 及受影响的必要会话测试 fixture。

**接口：** `createPersonalBookkeepingApi(client): PersonalBookkeepingApi`，方法 `list(query: PersonalEntryListQuery, signal?: AbortSignal)`、`monthly(query: PersonalMonthQuery, signal?: AbortSignal)` 和 `create/update/delete(input)` 对齐第 5 节；`WebSessionDependency.personalBookkeepingApi` 为必需字段。查询函数 `personalEntryListOptions(api,userId,query)`、`personalMonthlySummaryOptions(api,userId,month)`；失效函数 `invalidatePersonalBookkeeping(client,userId): Promise<void>`；清理函数 `clearPersonalBookkeepingQueries(client): void`。

- [ ] 写 API 失败测试：路径／POST body／URL 参数正确、解析统一响应、错误透传；写操作无网络故障自动重试，鉴权刷新只沿用现有 API client 策略。
- [ ] 查询 key 为 `['personal-bookkeeping',userId,'entries',normalizedQuery]`、`['personal-bookkeeping',userId,'monthly',month]`，不包含 organizationId。归一化默认分页，等价查询不生成无意义重复 key；无当前用户时不启用查询。
- [ ] 修改成功后失效当前用户全部个人查询，包括旧月份和新月份，等待活跃查询刷新；不能只更新当前页或当前月份。首期不做乐观金额更新。
- [ ] 在 router 的初始化、用户 ID 变化和退出认证状态时取消并移除个人查询；同一用户只切组织不改变个人缓存归属。API GET 接收并传递 Query 的 AbortSignal，迟到请求不能重新污染缓存。
- [ ] 增加测试：用户 A 的迟到响应、退出后重登录 B、组织切换、跨月编辑、写入失败不伪造成功结果；补全新增 session 字段导致的所有必要调用方类型。
- [ ] 运行 `pnpm exec turbo run test --filter=@xpense/web -- src/services/personal-bookkeeping-api.test.ts src/services/personal-bookkeeping-query.test.ts src/services/web-session.test.ts src/router.test.tsx`，再运行 Web check。

### Task 5：个人页面入口及查询视图

**文件：** 新增 `apps/web/src/routes/_session/_shell/personal/bookkeeping.tsx`、`apps/web/src/routes/-shared/personal-bookkeeping-route.test.tsx`；新增 `apps/web/src/features/personal-bookkeeping/personal-bookkeeping-page.tsx`、`personal-bookkeeping-search.ts`、`personal-bookkeeping-search.test.ts`、`personal-entry-filters.tsx`、`personal-entry-table.tsx`、`personal-bookkeeping-page.test.tsx`；修改 `components/layout/app-sidebar.tsx`、`layout-navigation.test.tsx`。`routeTree.gen.ts` 仅由现有路由插件生成。

**接口：** `PersonalBookkeepingPage({session,search,onSearchChange})`；`normalizePersonalBookkeepingSearch(input, now): PersonalBookkeepingSearch`。search 包含 `summaryMonth` 和第 5 节列表字段；使用现有路由跳转 API 更新，刷新和浏览器前进后退保留筛选。

- [ ] 写路由失败测试：未登录跳转登录；普通用户、组织 owner、平台超级管理员都能进入 `/personal/bookkeeping`；组织菜单为空或加载失败不阻止个人页面；不调用组织菜单 resolve。
- [ ] 在侧边栏添加固定“个人”分组与“个人记账”入口，使用真实 typed Link 和当前路径高亮。入口不写菜单表、seed、组织权限列表或旧记账 RouteKey。
- [ ] 沿用 `_session/_shell` 已有 `requiresMenuBootstrap=false` 布局，避免修改 PageCacheHost 或创建新布局。个人页面显式使用 CNY，不读取 OrganizationCurrencyProvider；不注册到组织保活页签。
- [ ] 默认统计月为上海当前月，默认列表起止日期为该月首尾；选择统计月时重置列表到该月及第一页。之后独立修改列表日期／类型／分类只影响流水，月报始终标明“YYYY-MM 整月统计”。
- [ ] 列表支持跨月日期范围、分页；改变筛选回第一页；切换收入／支出时清除不兼容分类。非法 URL 参数归一化到默认值，不产生请求循环；API 仍严格拒绝非法请求。
- [ ] 表格展示日期、收支、分类、金额、备注和操作；覆盖加载、空数据、筛选无结果、请求失败与重试。手机端不隐藏核心信息，长备注可换行，不撑破页面。
- [ ] 页面组件以当前 userId 为身份边界重置局部状态；用户变化时关闭编辑／删除弹窗和草稿，切组织但用户不变时不混入组织数据。
- [ ] 运行 `pnpm exec turbo run build --filter=@xpense/web` 生成路由树，再运行 `pnpm exec turbo run test --filter=@xpense/web -- personal-bookkeeping-route personal-bookkeeping-search personal-bookkeeping-page layout-navigation` 和 Web check。

### Task 6：收支录入、编辑删除与月报展示

**文件：** 新增 `apps/web/src/features/personal-bookkeeping/personal-entry-form-schema.ts`、`personal-entry-form-schema.test.ts`、`personal-entry-form-dialog.tsx`、`personal-entry-delete-dialog.tsx`、`personal-monthly-summary.tsx`、`personal-bookkeeping-workflow.test.tsx`、`personal-monthly-summary.test.tsx`；完善 Task 5 页面及 Task 4 查询失效调用。

**接口：** `PersonalEntryFormDialog({entry,open,onOpenChange,api,onSaved})`，`entry:null` 表示新增；`PersonalEntryDeleteDialog({entry,open,onOpenChange,api,onDeleted})`；`PersonalMonthlySummary({summary})`。`onSaved/onDeleted` 使用当前身份校验后触发 Task 4 的查询失效，不让旧 mutation 影响新用户界面。

- [ ] 先写交互失败测试：成功新增／编辑、服务端校验失败、网络失败保留填写内容、取消不提交、提交中禁用按钮、切换类型后分类合法、空备注归一化、删除必须二次确认。
- [ ] 表单使用现有 TanStack Form + Zod + Field/Input/Dialog；复用 Task 1 金额文本转换和日历校验，不用租赁模块专属 helper，不向用户展示“分”等内部存储单位。
- [ ] 新增默认支出、当天日期、金额和分类待填。编辑展示原始全部字段；修改类型后清空不匹配分类。失败保留输入，成功关闭并刷新列表与月报。
- [ ] 提交时捕获 userId，成功回调前核对当前会话仍为同一用户；用户切换已发出的请求由既有认证上下文归属，不能用旧草稿向新用户发起后续操作。
- [ ] 删除成功后若当前页已无记录且不是第一页，回到前一页重新查询；失败保持确认状态和错误提示，已被删除的 404 提示“记录不存在”并允许刷新。
- [ ] 月报显示收入／支出／结余与分类金额、占比条形图／列表，使用现有组件及 Token。比例按整数分计算，金额始终来自 API；无支出时显示“本月暂无支出”，避免除零；四舍五入后的比例不强行修改金额凑 100%。
- [ ] 用 100000/5000/95000 的样例、负结余、空月、0.01 元、长中文备注、跨月编辑、删除后的分类变化验证整条用户流程。覆盖错误状态可恢复与键盘焦点。
- [ ] 运行 `pnpm exec turbo run test --filter=@xpense/web -- personal-entry-form-schema personal-bookkeeping-workflow personal-monthly-summary personal-bookkeeping-page`，再运行 Web/shared check。

### Task 7：跨模块回归、发布准备及验收

**文件：** 必要时补充 `apps/server/src/db/personal-bookkeeping.integration.test.ts`、`apps/server/src/modules/personal-bookkeeping/personal-bookkeeping.e2e.test.ts`、`apps/web/src/features/personal-bookkeeping/personal-bookkeeping-workflow.test.tsx`；实施结果记录在本文末尾，不自动修改公共规范。

- [ ] 对照第 1 节逐项验收功能，重新运行旧 `bookkeeping-retirement`、认证、组织菜单与租赁关键测试，证明没有复活旧权限或给房产添加伴生账本。
- [ ] 授权隔离库中完成迁移与真实 SQL 测试；保留现有租赁数据 fixture，确认个人操作不会改变租赁账单、收退款、结算和组织统计。数据库测试跳过时保持该验收项未完成。
- [ ] 先执行前述目标测试，再运行 `pnpm exec turbo run test check build --filter=@xpense/shared --filter=@xpense/server --filter=@xpense/web`。对本次修改的 Biome 支持文件逐项运行 `pnpm exec biome check --write <实际文件列表>`，然后 `git diff --check`；涉及的格式修改影响逻辑时重跑目标测试。
- [ ] 验证桌面 1440px 和手机 390px 下的筛选、录入、编辑、删除、长备注、空态、失败重试和键盘可达性。不要为了启动页面未经授权运行会准备数据库的根目录 dev 命令。
- [ ] 在已有已授权运行环境验收；否则分别启动不自动迁移的应用脚本也须先确认使用的数据库已准备就绪。不能以截图或 mock 页面替代真实权限验证。
- [ ] 部署前先在获准环境应用新增迁移，再启用新代码；本计划不授权执行。新版本回退优先回退代码并保留新增表数据，不自动 DROP 表或恢复旧记账迁移。
- [ ] 输出实际改动清单、通过／失败／跳过数量、未执行原因、数据库演练状态和剩余风险。不要把编写计划、编译通过或 mock 测试通过表述为功能已上线。

## 8. 完成标准与 B 阶段衔接

- [ ] 普通用户可记录、查询、编辑和删除本人收支，并看到准确月报。
- [ ] 同一用户跨组织数据一致；任意角色均不能通过个人 API 访问他人的记录。
- [ ] 0.01 元、闰日、负结余、跨月编辑、删除和跨页筛选统计有自动化覆盖。
- [ ] 新增表迁移只影响个人模块；旧记账退役及租赁业务回归保持有效。
- [ ] Web 刷新恢复筛选，退出／换用户清除私人查询和草稿；手机主要操作可用。
- [ ] 本期不出现“账户余额”“转账”“预算”等未交付功能入口或占位实现。

B 阶段另行制定账户及启用日期方案：A 历史流水保留原 ID、日期、分类和收支统计；新账户从启用当天的期初余额开始计算；不猜测历史支付渠道、不把 A 阶段收入减支出当作期初余额、不自动回填旧流水。A 阶段不为这些未来能力增加空字段或抽象层。

## 9. 计划自检与执行记录

计划自检：已将确认范围映射到 Task 1–7；默认币种、固定分类、日期口径和登录资格限制已显式列出；所有权校验、金额精度、日期边界、分页／统计分离、跨用户缓存均有任务和测试；迁移、安装依赖和 Git 写操作没有获得隐含授权。

本轮只编写本文。产品测试、构建、数据库迁移、页面验收和部署均未执行。实施时在此记录各 Task 的实际验证结果及真实生成迁移路径；只有对应代码与验收完成后才能勾选。
