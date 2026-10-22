# 组织管理与组织设置实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. 执行方式由用户选择；项目角色和授权规则优先，不自动派发子 Agent。

**Goal:** 实现组织创建与资料维护、多人负责人、平台非成员访问、默认组织恢复、所有新增用户初始密码提醒及人民币/美元展示。

**Architecture:** 保留统一账号和组织成员模型，新增平台会话边界，组织业务仍使用必含组织 ID 的认证上下文。组织初始化、负责人变更、改密和默认组织更新由服务层编排事务；客户端通过服务层 API 消费共享契约，沿用现有后台布局与主题。

**Tech Stack:** pnpm / Turborepo；NestJS 12、PostgreSQL、Drizzle；React 19 / Vite、TanStack Router / Form / Query、Zod、Zustand、shadcn New York / Base UI、Tailwind 4、lucide-react、现有 Sonner。

**Spec:** [组织管理设计文档](../specs/2026-10-22-organization-management-design.md)。以该文档最新的“邮箱选填、无 Logo、非强制 Toast、恢复上次组织”版本为准。

## 全局约束

- 组织名称全系统唯一，输入去除首尾空白后按精确文本比较；名称、基础币种、时区创建后不可修改，超级管理员也不例外。
- 币种只允许 `CNY` / `USD`；选择项为“人民币 · CNY · ¥”“美元 · USD · $”；两位小数，继续使用整数最小货币单位及既有单价 decimal 规则。
- 时区默认 `Asia/Shanghai`；联系人、联系电话、地址选填；邮箱可空，非空邮箱仍唯一；不提供 Logo 字段、上传或存储能力。
- 一个账号可加入多个组织；多人 `owner` 平权，始终保留至少一位有效负责人；平台进入不产生虚假成员关系。
- 新账号初始密码默认 `888888`，允许创建时调整；所有新增用户标记初始密码状态，每次成功凭据登录 Toast 提醒，正常业务不受阻断。
- 已有手机号需显式确认关联，保留原密码、邮箱、提醒状态及其他组织身份；密码只存哈希，日志及响应不包含凭据。
- 普通用户下次登录优先上次有效组织，失效时按 `joinedAt DESC, organizationId ASC` 回退；超级管理员新登录进入平台。
- 遵守根目录及目标子目录 `AGENTS.md`、`ARCHITECTURE.md`；Web 外观以 `apps/web/DESIGN.md` 为准；实现 React/NestJS 时分别使用项目要求的对应技能。
- 无新增依赖或 lockfile 改动。生成 migration 与执行 migration 分开；真实测试库 DDL、数据修复和部署需有明确授权。禁止自动运行 `pnpm dev`，其前置流程会执行数据库准备。
- 本轮仅写计划。后续实施按用户要求，每个 Task 完成必须有独立中文 Commit；不推送、不创建 PR，不把忽略的文档强制加入 Git。

## Review Focus

1. 账号预检显示“新建”，提交前被其他请求注册：返回冲突并重新确认，不能静默关联。Task 7 覆盖。
2. 自定义角色拥有全部普通权限但不是 `owner`：不能管理负责人；双负责人并发相互降级不能归零。Task 6 覆盖。
3. 多设备切换、令牌刷新与密码修改交错：偏好不覆盖既有会话，旧密码会话不能在撤销后复活。Task 4、5、13 覆盖。
4. 登录初始化重试、StrictMode 重渲染、自动刷新：一次凭据登录只提示一次，下次凭据登录仍提示；失败登录不提示。Task 11 覆盖。
5. 邮箱为空、历史账单币种与当前组织币种不同、超长中文组织名：账号展示不报错，账单不被重新解释，移动端不溢出。Task 2、9、12、13 覆盖。

## 实施顺序与任务边界

按 Task 1 → 13 顺序实施；共享契约、认证和菜单存在依赖，不并行争用这些文件。每个 Task 是可单独审阅的交付单元，内部按失败测试、实现、验证、提交推进；整项功能在 Task 13 验收前不部署中间提交。

| Task | 独立交付物 | 主要依赖 |
| --- | --- | --- |
| 1 | 币种、组织请求响应与校验契约 | 无 |
| 2 | 数据迁移、邮箱兼容、账号新增状态 | 1 |
| 3 | 平台与组织认证边界、用户上下文 | 2 |
| 4 | 默认组织、切换及平台进入/退出 | 3 |
| 5 | 自主改密 API 与会话撤销 | 3 |
| 6 | 负责人身份和最后负责人保护 | 3 |
| 7 | 组织创建、列表、详情和资料 API | 1、2、6 |
| 8 | 平台导航、组织列表与详情 | 3、4、7 |
| 9 | 创建组织表单与多人负责人开户 | 8 |
| 10 | 组织设置、成员负责人操作 | 6、7、8 |
| 11 | 登录 Toast 与自主改密界面 | 4、5、8 |
| 12 | 全业务金额与标签的币种一致性 | 1、3、10 |
| 13 | 跨模块回归、并发与视觉验收 | 全部 |

### 公共验证与提交规程 V

每个 Task 的最后两个步骤都执行本规程，不以其他 Task 的测试结果代替。

1. 运行该 Task 指定的目标测试，确认从业务断言失败变成通过；新增测试不能因模块缺失或测试配置错误而伪造 RED。
2. 按实际影响运行 `pnpm exec turbo run check --filter=@xpense/shared --filter=@xpense/server --filter=@xpense/web` 中涉及的子项目；共享响应变更须覆盖全部三个。Turbo 会按仓库配置构建上游依赖。
3. 对本 Task 改动且 Biome 支持的文件，逐项传入 `pnpm exec biome check --write`；再运行 `git diff --check`。格式修复影响逻辑时重跑目标测试。
4. 检查 `git status --short`、本 Task diff、敏感信息及是否有用户既有改动。仅逐项暂存本 Task 的明确文件，禁止 `git add .` / `git add -A`。migration SQL 与对应 snapshot 必须一起暂存。
5. 用 `git diff --cached --check` 和 `git diff --cached --stat` 核对暂存内容，执行本 Task 给定的 `git commit -m`。前缀使用项目约定，说明文字必须中文。
6. 用 `git log -1 --format='%h %s'` 核对提交，并在本地计划勾选 Task、记录提交 SHA、测试结果及剩余风险。失败任务不标完成；不得用空提交冒充交付，也不得擅自合并多个 Task 的提交。

文档被 `.gitignore` 的 `docs/*` 忽略，默认仅本地保存任务记录。用户要求的逐 Task Commit 针对后续代码交付，本轮不执行提交，也不更改忽略规则。

真实数据库测试必须使用经用户授权的本地隔离 schema。可复用现有 `rental-postgres-harness.ts` 的隔离生命周期，但不能未经授权设置 `RENTAL_FINANCE_TEST_DDL_APPROVED` 或读取生产连接。数据库关键断言因环境缺失而 skipped 时，Task 2、6、7、10、13 不可声称验证完成；先完成不依赖数据库的工作，再报告缺口。

## 界面设计基线：taste + 当前项目

执行相关 UI Task 前读取 `/Users/liuguoping/.agents/skills/design-taste-frontend/SKILL.md`，采用其审视现状、保留设计语言与交互完整性的方法。该技能明确不主导复杂后台设计，不套用营销页、RSC、换字体、换图标库和大动效建议。

**Design Read：** 这是面向组织管理员的高频操作后台，延续现有 New York / Slate 设计系统，优先信息密度、清晰状态和键盘操作。参数取 `DESIGN_VARIANCE=2`、`MOTION_INTENSITY=2`、`VISUAL_DENSITY=7`，不改变全站主题。

参考源码：`features/members/members-page.tsx` 的页头及表格、`features/members/member-form-dialog.tsx` 的 Field/Form、`features/roles/role-editor-dialog.tsx` 的复杂表单、`components/layout/authenticated-layout.tsx` 的框架、`styles/theme.css` 的 Token、`components/ui/sonner.tsx` 的提示样式（以上均位于 `apps/web/src/`）。

| 页面 | 具体设计 |
| --- | --- |
| 平台组织列表 | 标题、创建按钮、名称/状态筛选、紧凑表格及分页；负责人以摘要展示，不堆满标签 |
| 创建组织 | 独立页面，基础信息、多人负责人、联系资料三段；桌面两列表单，移动单列；底部取消/创建 |
| 组织详情与设置 | 名称/币种/时区用清晰只读信息展示，附锁定原因；联系资料在独立可编辑表单中保存 |
| 负责人管理 | 沿用成员表格操作，角色文案“组织负责人”；不可用操作提供可聚焦 Tooltip 与原因 |
| 平台进入组织 | 顶部明确显示目标组织和平台身份，提供“返回平台”；不伪装为 `owner` |
| 修改密码 | 用户菜单与 Toast 共用入口，当前密码/新密码/确认密码，字段错误就近展示 |

继续使用 Inter/Manrope Token、lucide-react、`p-4 sm:p-6 lg:p-8`、`gap-4`、`text-2xl` 页面标题、`text-sm` 正文、`tabular-nums` 金额和现有半径。主题覆盖 light/dark/system，移动输入使用 16px；不加入 Logo、渐变装饰、hero、无行为按钮或额外 UI 依赖。

## 共享接口约定

以下名称由对应 Task 实现；后续 Task 直接引用，不能各自改名或复制定义。

- `CurrencyCode = 'CNY' | 'USD'`；`CURRENCIES` 包含 `code/name/symbol/minorUnitDigits: 2`；`formatMinorMoney(amountMinor: number | bigint, currencyCode: string): string` 保留未知历史代码作为前缀，不隐式降级为人民币。
- `OrganizationSummary = { id, name, status, baseCurrency: string, timezone: string }`；`OrganizationProfile` 增加 `contactName/contactPhone/address: string | null`；`OrganizationDetail` 再增加 `owners: OrganizationOwner[]`，负责人摘要不包含密码。
- `OwnerInput` 是区分新建/关联的联合：新建 `{ kind:'new', phone, email?:string|null, initialPassword?:string }`；关联 `{ kind:'existing', phone, userId, confirmed:true }`。创建时现状必须与分支匹配。
- `CreateOrganizationInput = { name, baseCurrency:CurrencyCode, timezone, owners:OwnerInput[], contactName?, contactPhone?, address? }`；`UpdateOrganizationProfileInput` 只允许后三个资料字段，不接受名称、币种、时区或负责人字段。
- `OrganizationListQuery = { page:number, pageSize:number, name?:string, status?:'active'|'disabled' }`，默认 `page=1/pageSize=20`，`pageSize` 最大 100；返回 `{ items:OrganizationDetail[], total, page, pageSize }`。
- Task 3 将 `CurrentUserResponse` 定义为 `accessScope:'platform'|'organization'` 判别联合：平台 `organization:null/role:null`；组织上下文有 `OrganizationSummary`，非成员超管 `role:null`。公共 user 增加 `phone:string|null`、`email:string|null`、`initialPasswordUnchanged:boolean`。
- 服务端保留现有业务 `AuthContext.organizationId:string`，新增 `SessionAuthContext` 联合用于平台和账号操作；`CurrentSessionContext` / `SessionAuthGuard` 负责账号会话，现有 `CurrentAuthContext` / `AuthGuard` 继续保证组织上下文。

### API 清单

| 接口 | 范围及返回 |
| --- | --- |
| `GET /organizations/list` | 仅超管；分页组织列表 |
| `GET /organizations/detail?id=...` | 仅超管；`OrganizationDetail` |
| `GET /organizations/owner-candidates/list?phone=...` | 仅超管、精确手机号查找；返回空或单一可关联摘要，停用状态明确可见，不泄露无关资料 |
| `POST /organizations/create` | 仅超管；`CreateOrganizationInput → OrganizationDetail` |
| `GET /organizations/settings/detail` | 当前组织负责人或超管；`OrganizationProfile` |
| `POST /organizations/settings/update` | 同上；仅更新选填资料 |
| `GET /user/organizations` | 保留“我的有效成员组织”含义，平台组织列表不复用它 |
| `POST /user/current-organization` | 保留路径；普通成员切换或超管进入有效组织，返回访问令牌 |
| `POST /auth/platform` | 仅超管退出至平台，返回访问令牌；认证范围接口与现有认证路径归为同类 |
| `POST /auth/password/update` | 已登录用户改自己的密码；`{currentPassword,newPassword} → AuthTokensResponse` |
| `POST /members/create`、`POST /members/update` | 保留路径，负责人增设/降级/停用统一经过 Task 6 规则；平台先进入目标组织再管理 |

平台能力采用明确超管校验，不放入 `owner` 的自动全权限集合。组织设置增加 `organization_settings:read/update`，仅默认授予 `owner`；服务端再核实负责人身份，不将其自动授予 `admin` 或自定义角色。

---

### Task 1：共享币种、组织契约及输入规则

**Files:** 新建 `packages/shared/src/currencies.ts`、`currencies.test.ts`、`organizations.ts`、`organizations.test.ts`；修改 `packages/shared/src/index.ts`；新建 `apps/server/src/modules/organizations/dto/create-organization.dto.ts`、`update-organization-profile.dto.ts`、`list-organizations.dto.ts`、`organization-input.test.ts`。

**Interfaces:** 产出本计划共享接口表的币种、组织类型；服务端产出 `createOrganizationSchema`、`updateOrganizationProfileSchema`、`listOrganizationsSchema`，业务输入使用各 schema 的 `z.output`。此 Task 不改变现有认证响应。

- [ ] **1. 失败测试：** `formatMinorMoney(12345,'CNY') === '¥123.45'`、`formatMinorMoney(-1,'USD') === '-$0.01'`、零与 bigint 大额不丢分；未知历史代码保留原代码。创建 schema 拒绝其他币种、无负责人、重复手机号、关联未确认及无效时区；资料更新拒绝不可变字段，即使传入原值。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/shared`；`pnpm exec turbo run test --filter=@xpense/server -- src/modules/organizations/dto/organization-input.test.ts`。断言因缺少新规则失败。
- [ ] **3. 实现：** 金额用整数/bigint 分解，不转浮点；手机号复用现有校验；名称 `.trim()` 后不能为空，时区校验沿用现有账务时区能力。资料空白转 `null`，创建时邮箱选填且非空校验格式；新建账号初始密码沿用项目策略，无专门策略时与 Task 5 一致使用 6–128 字符，缺省值为 `888888`；负责人数组不改变关联账号密码语义。
- [ ] **4. 验证 GREEN：** 重跑上述命令，执行规程 V；无组织运行时依赖进入共享包。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 定义组织配置契约与货币展示规则"`，记录 SHA 后才勾选完成。

### Task 2：组织与账号数据约束、邮箱兼容及迁移

**Files:** 修改 `apps/server/src/db/schema/identity.ts`、`schema.test.ts`、`seed-rbac.ts`、`seed-rbac.test.ts`；新建 `apps/server/src/db/organization-preflight.ts`、`organization-preflight.test.ts`、`organization-migration.integration.test.ts`；生成 `apps/server/src/db/migrations/` 下带 `organization_management` 业务名的新 migration 及 snapshot。同步 `packages/shared/src/auth.ts`、服务端 `modules/user/user.repository.ts`、`modules/iam/iam.types.ts`、`iam.repository.select-fields.ts`、Web `services/iam-api.ts`、`features/members/member-columns.tsx`、`members-page.tsx`、`components/layout/nav-user.tsx` 及其测试。

**Interfaces:** `users.email:string|null`、`initialPasswordUnchanged:boolean`、`lastOrganizationId:string|null`；组织增加三个可空联系字段。`inspectOrganizationPreflight(rows): PreflightIssue[]` 为纯检查函数，报告重名、未规范名称、非法币种/时区和缺少有效负责人，不修改数据。

- [ ] **1. 失败测试：** 两个 `null` 邮箱可创建，同一个非空邮箱冲突；历史账号提醒状态为 false，新插入账号默认 true；名称重名失败，状态 disabled 仍占用名称；种子重跑不重设已有账号密码或提醒状态。无邮箱用户头像/成员搜索使用手机号，不能 `.slice()` 空值或显示“未登录”。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/server -- src/db/schema.test.ts src/db/seed-rbac.test.ts src/db/organization-preflight.test.ts src/db/organization-migration.integration.test.ts`；Web 运行成员工作流和新增 `nav-user.test.tsx`。
- [ ] **3. 实现：** 迁移先给历史行写入 `initialPasswordUnchanged=false`，再将新行默认改为 true；保留非空邮箱唯一性，不使用 `NULLS NOT DISTINCT`。lastOrganizationId 可空且不代表授权。新增名称唯一索引；迁移前对重名及未规范名称明确失败，不偷偷重命名。schema 与 migration 一致，不改写旧 migration。
- [ ] **4. 验证 GREEN：** 在获准的隔离 schema 上证明迁移保留历史密码、邮箱、币种及账单快照；运行三子项目 check、相关 UI 测试及规程 V。需要更新测试 migration 白名单时只追加新迁移，不放宽既有哈希/隔离检查。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 增加组织约束并支持邮箱选填和账号偏好"`。

### Task 3：平台会话与组织业务认证分离

**Files:** 修改 `packages/shared/src/auth.ts`；新建 `apps/server/src/common/auth/session-auth-context.ts`、`current-session-context.decorator.ts`、`modules/iam/guards/session-auth.guard.ts`；修改 `modules/auth/{token.service,auth.repository,auth.service,auth.controller,optional-auth.guard,auth.module}.ts`、`modules/iam/{access.service,access.repository,iam.module}.ts`、`modules/iam/guards/auth.guard.ts`、`modules/user/{user.controller,user.service,user.repository}.ts` 及对应测试。同步 Web `stores/auth-store.ts`、`services/web-session.ts`、`services/auth-api.ts`、`routes/-shared/access.ts`、`components/layout/authenticated-layout.tsx`、`components/layout/nav-user.tsx` 及所有认证 fixture。

**Interfaces:** `AccessService.resolveSessionContext(payload): Promise<SessionAuthContext>`；现有 `resolveAuthContext` 仍只返回组织上下文。令牌允许 `organizationId:null` 表示平台；数据库会话目标匹配时显式处理 null。`CurrentUserResponse` 使用共享接口表的判别联合，不用空字符串组织 ID 或虚假角色。

- [ ] **1. 失败测试：** 没有成员关系的超管能登录、刷新、读取 `/user` 和注销；普通用户不能持有平台上下文；组织业务拒绝平台空组织令牌。已进入组织的超管不需要 membership，但普通用户仍需要。撤销超管资格后平台会话不能继续刷新或访问。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/server -- src/modules/auth src/modules/iam/access.service.test.ts src/modules/user src/common/auth`。新增 null 会话匹配测试，避免将 SQL `= NULL` 误当作正确过滤。
- [ ] **3. 实现：** SessionAuthGuard 验证账号会话，AuthGuard 复用验证结果并要求组织目标；服务端保留现有业务 AuthContext 的非空组织类型。账号级接口迁移到会话上下文；普通成员的会话读写权限继续沿用原规则，不能无意向所有角色开放。平台刷新不选任意组织；每次请求检查实时账号/组织状态。
- [ ] **4. 适配消费者：** 用户查询不再强制成员联表才能返回平台用户；Web store 保存 accessScope，平台不启动组织菜单加载、页面缓存或业务请求。既有组件显式处理 nullable organization/role。新 guard 在所属模块导出后复用，不新增 `forwardRef`，不顺手治理既有重复 provider。
- [ ] **5. 验证 GREEN：** 上述服务端测试及 `pnpm exec turbo run test --filter=@xpense/web -- src/services/web-session.test.ts src/stores/auth-store.test.ts src/routes/-shared/access.test.ts`；规程 V 覆盖全部项目。完整平台导航在 Task 8 交付，中间提交不部署。
- [ ] **6. 中文 Commit：** `git commit -m "feat: 分离平台会话与组织业务认证上下文"`。

### Task 4：默认组织恢复与进入、退出组织

**Files:** 新建 `apps/server/src/modules/auth/default-organization.rules.ts`、`default-organization.rules.test.ts`；修改 `modules/auth/{auth.repository,auth.service,auth.controller}.ts`、`modules/organizations/{organizations.controller,organizations.service,organizations.repository}.ts`、`modules/organizations/dto/switch-organization.dto.ts`；更新对应测试及 `apps/server/src/test/create-test-app.ts`。

**Interfaces:** `selectDefaultOrganization(lastOrganizationId: string|null, memberships: ActiveOrganizationCandidate[]): string|null`；candidate 包含 `organizationId/joinedAt`，只传入已过滤的有效资格。`switchCurrentOrganization(SessionAuthContext,id)` 与 `returnToPlatform(SessionAuthContext)` 返回访问令牌。

- [ ] **1. 失败测试：** 上次甲、最近加入乙时返回甲；甲失效返回乙；同 joinedAt 按组织 ID 升序；无组织返回 null。跨设备最后一次成功切换更新偏好，既有设备会话仍是原目标；切换失败不更新；超管每次新登录平台。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/server -- src/modules/auth/default-organization.rules.test.ts src/modules/auth/auth.service.test.ts src/modules/organizations/organizations.service.test.ts`。
- [ ] **3. 实现：** 普通登录与切换在事务中一致写入会话及偏好，锁定用户行后更新当前会话；刷新/后台请求/注销不修改偏好。超管进入只更新当前会话目标，不写普通成员偏好；退出平台将目标置空。无有效组织的普通用户在凭据验证后返回明确错误，不能偷偷赋予平台身份。
- [ ] **4. 验证 GREEN：** 加 HTTP 用例覆盖旧目标令牌失效、进入停用组织失败、普通用户伪造 organizationId、平台返回；事务审计记录真实 actor 和目标。执行规程 V。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 记住默认组织并支持平台进入退出组织"`。

### Task 5：初始密码状态与自主改密 API

**Files:** 新建 `apps/server/src/modules/auth/dto/change-password.dto.ts`、`account-password.service.ts`、`account-password.repository.ts` 及对应测试、`account-password.e2e.test.ts`；修改 `modules/auth/{auth.controller,auth.module,auth.repository,auth.service}.ts`、`modules/user/user.repository.ts`、共享 auth 请求类型。

**Interfaces:** `AccountPasswordService.changePassword(ctx:SessionAuthContext,input:ChangePasswordInput):Promise<AuthTokensResponse>`；使用现有 PasswordService 验证/哈希；请求只包含当前/新密码，确认密码只存在 UI。Cookie 客户端响应不返回 refreshToken，复用既有 Cookie 策略。

- [ ] **1. 失败测试：** 错误当前密码及相同新密码不改变哈希/提醒状态；真实成功修改清除状态并撤销其他会话；改密后的新会话保持原有效 scope。两个并发改密只有基于仍有效旧凭据的请求能成功，旧 refresh 不能复活会话。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/server -- src/modules/auth/account-password.service.test.ts src/modules/auth/account-password.e2e.test.ts`。
- [ ] **3. 实现：** 用户行与会话写入遵循用户→会话的锁顺序；先验当前密码再写新哈希、清除初始状态、撤销会话并建立新会话，审计处于同一事务。任何失败回滚全部步骤；哈希生成可在事务前准备，但当前密码与版本在事务内确认。新密码沿用项目策略；若没有专门策略，使用 6–128 字符并拒绝与当前相同，不扩大为复杂密码政策。
- [ ] **4. 验证 GREEN：** 覆盖无组织超管改密、已失去目标资格时不生成无效组织会话、401/400/错误映射、响应和日志无密码。初始状态只作为提示信息，不增加任何业务拦截。执行规程 V。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 支持用户自主改密与初始密码状态更新"`。

### Task 6：多人负责人及最后负责人并发保护

**Files:** 新建 `apps/server/src/modules/iam/organization-owner-policy.service.ts`、`organization-owner.repository.ts`、对应单元测试及 `apps/server/src/db/organization-owner-concurrency.integration.test.ts`；修改 `modules/iam/{iam.service,iam.repository,iam.types,iam.module}.ts`、`iam.service.test.ts`、`iam.e2e.test.ts`。

**Interfaces:** `OrganizationOwnerPolicyService.assertMemberMutation(ctx:AuthContext,target:LockedMember|null,next:{roleId?:string;status?:MembershipStatus},tx):Promise<void>`。调用方持有组织行锁，传入同一 tx；根据数据库实时 actor/target 角色和用户状态判断，不以权限集合代替 owner 身份。

- [ ] **1. 失败测试：** admin 或同权限自定义角色不能新增 owner、降级/停用 owner，也不能改自己的角色成为 owner；owner 和超管可管理但不能取消最后一位。普通非 owner 成员的既有角色修改仍工作。新增、启用、降级和停用入口全部覆盖。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/server -- src/modules/iam/organization-owner-policy.service.test.ts src/modules/iam/iam.service.test.ts src/modules/iam/iam.e2e.test.ts src/db/organization-owner-concurrency.integration.test.ts`。
- [ ] **3. 实现：** 所有涉及成员角色/状态的变更先锁组织行，再读取 actor、目标成员和有效 owner 数量；检查、写入、撤销目标组织成员会话与审计同事务。添加自定义角色权限不能绕过此策略。平台非成员访问不会计入 owner 数。
- [ ] **4. 验证 GREEN：** 两个真实连接并发取消两位负责人，最多一个请求成功，数据库始终保留一位；用同步屏障控制交错，不用 sleep 猜测。负责人失去身份后发出的旧请求重新核实资格。数据库测试不得 skipped 后宣称通过；执行规程 V。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 保护组织负责人身份与最后一位负责人"`。

### Task 7：组织创建、查询和资料服务

**Files:** 新建 `apps/server/src/modules/organizations/organization-management.controller.ts`、`organization-management.service.ts`、`organization-management.repository.ts`、`organization-settings.controller.ts`、`organization-settings.service.ts`、`organization-initializer.ts` 及对应单元/HTTP 测试；修改 `organizations.module.ts`、`packages/shared/src/rbac.ts`、`apps/server/src/db/seed-rbac.ts` 及对应测试；新建 `apps/server/src/db/organization-creation-concurrency.integration.test.ts`。设置菜单模板及增量 migration 与 Web 路由一起在 Task 10 交付。

**Interfaces:** `OrganizationManagementService.list/detail/resolveOwner/create` 与 API 表对应；`OrganizationSettingsService.get/update(ctx:AuthContext,input)`；`initializeOrganization(tx,organizationId,actorUserId)` 复用现有 `initializeBookkeepingDefaults`、`createBookkeepingDefaultsExecutor` 和菜单模板复制能力，初始化器不自建事务。

- [ ] **1. 失败测试：** 普通用户/owner 创建组织 403；超管混合新增与关联多人成功；重复手机号、名称冲突、停用账号、缺少关联确认失败。预检 new 后账号被并发创建必须冲突，不重新设置密码或静默关联。资料更新拒绝不可变字段，空白资料保存 null。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/server -- src/modules/organizations src/db/organization-creation-concurrency.integration.test.ts src/db/seed-rbac.test.ts`。
- [ ] **3. 实现：** 严格 DTO 后在事务中完成新账号、组织、memberships、默认记账数据、菜单和必要审计；唯一约束错误转可理解的冲突。提供已有账号精确查找且限超管，查询日志不泄露手机号。组织列表用分页及批量负责人摘要查询，避免逐组织 N+1。
- [ ] **4. 接入设置权限：** owner 默认拥有 `organization_settings:read/update`，admin 不自动获得；设置服务核实实时 owner 或超管，权限种子测试覆盖默认分配。此时组织创建复用现有完整菜单模板；设置路由、模板和已有组织权限/菜单增量迁移统一留到 Task 10，避免模板引用尚未注册的 routeKey。平台能力不进入 permissionKeys 的 owner 全量集合。
- [ ] **5. 验证 GREEN：** 注入初始化或审计失败后无组织/新账号残留；真实并发同名创建仅一成功。复用现有账本账户分类初始化器，禁止复制种子脚本实现。运行实际数据库用例、三项目 check 和规程 V。
- [ ] **6. 中文 Commit：** `git commit -m "feat: 实现组织创建查询与资料维护接口"`。

### Task 8：平台组织列表、详情及进入组织

**Files:** 新建 `apps/web/src/services/organizations-api.ts`、`organizations-query.ts`、对应测试；新建 `features/organizations/organization-list-page.tsx`、`organization-detail-page.tsx`、`organization-columns.tsx`、`organizations-workflow.test.tsx`；新建路由 `routes/_session/_shell/platform/organizations/index.tsx`、`$organizationId.tsx`；修改 `services/web-session.ts`、`services/auth-api.ts`、`routes/login.tsx`、`components/layout/{app-sidebar,header,authenticated-layout}.tsx`、`router.tsx` 及测试。

**既有平台入口兼容：** 新建 `apps/server/src/modules/iam/menu-platform.controller.ts`；修改同目录 `menu.controller.ts`、`menu.service.ts`、`iam.module.ts` 及菜单 HTTP 测试；修改 `apps/web/src/features/menus/menu-reset-page.tsx` 及对应测试，保留 `/system/menu-reset` 页面路径。

**Interfaces:** `createOrganizationsApi(client)` 消费 Task 7；平台 query key 使用 `['platform-organizations', userId, ...]`，组织业务 query key继续按组织隔离。`returnWebSessionToPlatform(session):Promise<void>` 复用切换协调器，使菜单、用户上下文、页面工作区和令牌按同一操作身份更新。

- [ ] **1. 失败测试：** 无成员超管登录落到 `/platform/organizations`，不请求组织业务数据；普通用户直达拒绝。列表筛选/分页可从 URL 恢复；进入组织后目标资料正确、role 可空；返回平台不残留旧组织页或表单。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/web -- src/services/organizations-api.test.ts src/services/organizations-query.test.ts src/features/organizations/organizations-workflow.test.tsx src/router.test.tsx`。
- [ ] **3. 实现 API/状态：** 网络逻辑只在 services；平台列表不塞进 Zustand；会话切换复用现有防交错逻辑，已授权业务路由不得从平台空上下文直接请求。平台页面不依赖可编辑组织菜单授权，使用明确超管路由守卫。保留登录安全 redirect 校验，超管新登录仍先平台、普通账号只能使用所选组织的目标。
- [ ] **4. 实现 UI 与既有平台入口：** 使用 taste 技能及本计划样式基线，列表“组织名称/币种/状态/负责人/操作”，详情只读锁定信息及联系方式。创建入口到 Task 9 才启用。将 `POST /organizations/menus/reset` 从组织级 MenuController 移至独立平台控制器，使用 SessionAuthGuard 和明确超管校验；服务方法接收 SessionAuthContext，保留原 URL，不能注册重复 handler。菜单恢复页面改查分页平台组织 API，不再依赖只返回成员组织的 `/user/organizations`。
- [ ] **5. 验证 GREEN：** 平台查询错误、空列表、二次进入、进入期间注销、延迟旧响应、权限刷新、移动导航均覆盖。新增 HTTP 断言：无组织超管可恢复指定组织菜单，普通用户不能调用，重复 handler 不存在。运行相关路由、会话及服务端菜单测试和规程 V；路由树通过生成器更新，禁止手改生成文件。
- [ ] **6. 中文 Commit：** `git commit -m "feat: 增加平台组织列表详情与进入组织入口"`。

### Task 9：创建组织页面与多人负责人表单

**Files:** 新建 `apps/web/src/features/organizations/organization-create-page.tsx`、`organization-create-schema.ts`、`organization-owner-fields.tsx`、`organization-create-page.test.tsx`；新建 `routes/_session/_shell/platform/organizations/new.tsx`；修改 Task 8 的列表入口与 services 测试。

**Interfaces:** 表单提交 `CreateOrganizationInput`；`OrganizationOwnerFields` 输出 OwnerInput[]，联系人字段独立于负责人手机号；服务端查找结果只决定候选分支，不能代替提交时再次验证。

- [ ] **1. 失败测试：** 可以添加两位负责人；重复手机号就近报错；已有账号须勾选“关联已有账号”且不显示密码输入；新账号邮箱为空可提交，初始密码默认值可编辑；任何手机号变更清除旧确认状态。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/web -- src/features/organizations/organization-create-page.test.tsx src/features/organizations/organizations-workflow.test.tsx`。
- [ ] **3. 实现：** TanStack Form + Zod，基础信息、负责人、联系资料三段；币种选项含中文、代码、符号，时区默认值明确。提交前确认名称、币种、时区锁定及关联账号；密码不进入 URL、持久化 store 或保活缓存。创建页关闭 keepAlive，返回已存在名称冲突时保留非敏感表单数据。
- [ ] **4. 视觉与行为验证：** 按 taste 基线检查字段对齐、负责人行增删、错误位置、移动单列；成功跳转组织详情并刷新平台列表，失败不重复开户。任务内没有 Logo 上传、装饰图片或外部资源依赖。执行规程 V。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 增加组织创建与多人负责人开户表单"`。

### Task 10：组织设置和负责人管理界面

**Files:** 新建 `apps/web/src/features/organizations/organization-settings-page.tsx`、`organization-settings-schema.ts`、`organization-settings-page.test.tsx`；新建 `routes/_authenticated/(iam)/organization-settings.tsx`；修改 `packages/shared/src/menu.ts`、Web `routes/_authenticated/(iam)/members.tsx`、`routes/-shared/route-contract.test.ts`、`features/members/{members-page,member-actions,member-columns,member-form-dialog}.tsx`、`members-workflow.test.tsx`、`services/iam-api.ts`、Task 8 query 服务及菜单测试。修改 `apps/server/src/modules/iam/menu-template.ts` 及测试；生成组织设置权限/菜单增量 migration 与 snapshot，新增对应迁移测试。

**Interfaces:** 在 `ROUTE_DEFINITIONS` 增加 OrganizationSettings，path 为 `/organization-settings`，其他必需元数据沿用现有条目结构；读取当前组织 Profile，更新只发 `UpdateOrganizationProfileInput`。成员路由适配器向页面传入当前真实 role 和 isSuperAdmin，结合后端有效负责人数量限制操作，不能用“有 members:update”替代负责人资格。

- [ ] **1. 失败测试：** owner/超管可保存资料并清空值；名称/币种/时区仅展示不可编辑且不出现在更新请求。admin 不可修改 owner，自定义全权限角色也不可；最后 owner 的停用/降级按钮不能执行且原因可键盘读取。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/web -- src/features/organizations/organization-settings-page.test.tsx src/features/members/members-workflow.test.tsx src/routes/-shared/route-contract.test.ts src/routes/_authenticated`；运行新增服务端模板/迁移测试，覆盖重复执行和保留自定义菜单顺序。
- [ ] **3. 实现：** 设置作为正常注册组织菜单，沿用 `defineRegisteredPage` 和 PageCacheHost descriptor；`registered-page.ts` 是辅助实现，无需为增加页面修改它。共享 routeKey、实际页面路由、菜单模板及增量 migration 在本 Task 一起交付；已有组织只补设置菜单和 owner 权限，不 reset 菜单或覆盖自定义顺序。资料保存后刷新相关组织信息；负责人仍在成员表格管理。平台详情提供“进入组织管理负责人”动作，使用同一后端成员政策。
- [ ] **4. 验证 GREEN：** 数据刷新后负责人资格变化立即反映；禁用 Tooltip 使用现有 Button/Tooltip，focus/Enter/Space 不触发操作；取消表单不提交。路由契约穷举测试及获准隔离 schema 上的迁移测试通过，确认旧/新组织菜单均可达。检查三主题与移动端，执行规程 V。
- [ ] **5. 中文 Commit：** `git commit -m "feat: 增加组织设置与负责人管理交互"`。

### Task 11：登录后密码提醒与自主改密页面

**Files:** 修改 `apps/web/src/lib/toast.ts`、`services/web-session.ts`、`services/auth-api.ts`、`components/layout/nav-user.tsx`；新建 `features/auth/initial-password-notice.ts`、`initial-password-notice.test.ts`、`change-password-page.tsx`、`change-password-schema.ts`、`change-password-page.test.tsx`；新建 `routes/_session/_shell/account/password.tsx`；更新 `features/auth/login-workflow.test.tsx`、`services/api-error-toast.test.tsx`。

**Interfaces:** `showInitialPasswordNotice(input:{sessionId:string;initialPasswordUnchanged:boolean;onChangePassword:()=>void}):void` 仅由成功凭据登录流程调用；Toast 从现有封装增加 warning/action 支持。`changeOwnPassword(session,input):Promise<void>` 在新令牌与 Cookie 生效后重新加载用户上下文，清除旧敏感表单状态。

- [ ] **1. 失败测试：** 初始状态每次成功凭据登录提醒一次；关闭后下次登录仍提醒；失败登录、启动恢复、refresh、组织切换不提醒。自定义初始密码的新用户也提示。点击“修改密码”进入同一账号页，用户菜单入口常驻可用。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/web -- src/features/auth src/services/api-error-toast.test.tsx src/services/web-session.test.ts`。
- [ ] **3. 实现：** Toast 文案“您尚未修改初始密码，请及时修改。”、action“修改密码”、closeButton，保留全局样式；同登录 sessionId 作为去重依据，不用 localStorage 永久已读。仅在登录和身份初始化成功且仍是当前登录操作后触发，路由层传导航回调，服务层不硬编码页面跳转。
- [ ] **4. 实现改密：** 账号页同时支持平台和组织上下文，三个密码输入不缓存，确认密码前端验证；服务器拒绝相同/错误密码时仍正常留在原会话。成功采用新会话、清除 Toast 和输入；旧请求不能覆盖新状态。
- [ ] **5. 验证 GREEN：** StrictMode 重渲染、重复初始化、注销交错及多设备状态读取；三主题 Toast 对比度和键盘动作；正常业务不会被初始状态阻挡。执行规程 V。
- [ ] **6. 中文 Commit：** `git commit -m "feat: 增加初始密码登录提醒与自主改密页面"`。

### Task 12：统一组织金额、账单快照与单价标签

**Files:** 修改 `apps/web/src/features/dashboard/{dashboard,overview-chart}.tsx`、`features/bookkeeping/accounts/accounts-page.tsx`、`features/bookkeeping/transactions/transaction-columns.tsx`、`features/rental/bills/bill-format.ts`；检查并更新 `features/rental/bills` 中所有金额展示/预览/收退款组件、`features/rental/charges/{contract-charge-fields,contract-charges-section}.tsx`、`features/rental/contracts/{contract-table,contract-detail-sections,contract-cards}.tsx`、`features/rental/contracts/steps/contract-local-review-step.tsx`、`features/rental/settlements`、`features/rental/property-billing/{property-billing-tree,property-billing-rows}.tsx`。新增 `features/organizations/currency-display-workflow.test.tsx`，更新各功能已有测试。

**Interfaces:** 所有金额使用 Task 1 `formatMinorMoney`；已生成 bill/cash 使用 `bill.currencyCode`，没有历史快照的新业务使用当前组织 baseCurrency。`formatBillAmount` 如保留，其实现委托共享函数；调用方显式给币种或明确仅显示数值的场景，不能默认写死 CNY。

- [ ] **1. 失败测试：** 同一用户在人民币与美元组织切换，账户、交易、租赁预览和单价标签同步变化；人民币历史账单在美元上下文仍显示 ¥；负额、零和 bigint 合计精确。批量结果不同币种分别汇总。
- [ ] **2. 验证 RED：** `pnpm exec turbo run test --filter=@xpense/web -- src/features/organizations/currency-display-workflow.test.tsx src/features/rental/bills/bill-format.test.ts src/features/dashboard src/features/bookkeeping`。
- [ ] **3. 实现：** 将 `CNY`、`¥` 和“元/天、元/度”等业务硬编码替换为真实币种标签；水电单价 decimal 字符串只拼接符号，不转浮点或改变计算。账单快照始终优先，统计取响应币种；不要替换无关文案、fixture 或登录展示素材。
- [ ] **4. 检查数据边界：** 若现有预览不带币种，使用已验证当前组织上下文传递，不人为推断；若某跨账单接口已经混合币种合计，须在该接口所属测试中拆分合计后再展示，不能仅加一个符号掩盖。相关必要共享响应/服务端调用方列入本 Task 文件清单后统一修改。
- [ ] **5. 验证 GREEN：** 运行共享币种测试、Web 金额相关全部目录测试及发生变动的服务端目标测试；用定向 `rg` 检查残留并逐处判断；三主题数字对齐与移动金额不溢出。执行规程 V。
- [ ] **6. 中文 Commit：** `git commit -m "feat: 统一人民币美元金额展示与币种标签"`。

### Task 13：全链路回归、并发与视觉验收

**Files:** 新建 `apps/server/src/modules/organizations/organizations.e2e.test.ts`、`apps/server/src/db/organization-session-concurrency.integration.test.ts`、`apps/web/src/features/organizations/organization-lifecycle.test.tsx`；补充受影响的 auth、IAM、菜单、路由和货币测试。仅修复本计划引入的问题；验证记录写回本地计划，不另建无意义实现抽象。

**Interfaces:** 使用前 12 个 Task 的公开 API 和页面动作；真实数据库测试不模拟事务成功来代替锁验证，Web 测试通过用户行为驱动。

- [ ] **1. 写完整回归场景：** 无组织超管登录→创建 CNY/USD 组织→混合新建和关联多负责人→负责人登录并忽略 Toast 正常业务→改密→多组织切换→重新登录恢复上次组织→目标资格撤销后回退→平台非成员进入与退出→不可变字段及最后 owner 拒绝。通过两个真实连接补齐切换/刷新/改密并发断言。
- [ ] **2. 运行目标测试并修复：** `pnpm exec turbo run test --filter=@xpense/server -- src/modules/organizations src/modules/auth src/modules/iam src/db/organization-session-concurrency.integration.test.ts`；`pnpm exec turbo run test --filter=@xpense/web -- src/features/organizations src/features/auth src/router.test.tsx`。发生失败先核对根因，不弱化断言。
- [ ] **3. 全量验证：** `pnpm exec turbo run test check build --filter=@xpense/shared --filter=@xpense/server --filter=@xpense/web`，另运行经授权的组织 migration/负责人/创建并发测试。明确区分真实执行、skipped 和既有失败；不为过关顺手修改其他模块。
- [ ] **4. taste 视觉验收：** 启动不触发 migration 的 Web 开发命令，使用已准备且获准的本地服务；在 1440px、768px、390px 检查平台列表、创建、设置、成员、改密、Toast，覆盖 light/dark/system、加载/空/错误/成功/确认、键盘焦点和移动表格。逐项对照现有成员/角色页，截图作为本地验收证据，不以组件测试代替视觉检查。
- [ ] **5. 最终差异检查：** 对本 Task 文件执行规程 V，并复核所有任务提交都为中文说明、没有密码/连接串、没有业务文件无意义拆分、没有 Logo/强制改密遗留；登记需后续治理的既有热点，不在本次扩范围修复。
- [ ] **6. 中文 Commit：** `git commit -m "test: 补齐组织管理全链路与并发验收"`。验收修复代码与其测试一起提交，不创建空的“验收完成”提交。

## 规格覆盖与执行记录

| 设计文档要求 | 实施 Task |
| --- | --- |
| 字段锁定、名称唯一、币种范围及符号 | 1、2、7、9、10、12 |
| 邮箱可空、所有新增用户提醒状态 | 2、5、7、11 |
| 多组织账号与多人 owner | 6、7、9、10 |
| 平台非成员访问、无组织登录、审计 | 3、4、7、8、13 |
| 默认组织、失效回退、多设备会话隔离 | 4、8、13 |
| Toast 非强制、主动改密、旧会话撤销 | 5、11、13 |
| 组织初始化事务及历史数据兼容 | 2、7、13 |
| 现有项目样式、可访问性和响应式 | 8、9、10、11、12、13 |
| 每个 Task 独立中文 Commit | 全部 Task 的最后一步与规程 V |

执行时每完成一项，在对应 Task 下记录实际 SHA、目标测试命令及结果；未满足条件不勾选。不得通过重写设计文档来隐藏范围变化。

## 文档查询与已知限制

- 已通过 Context7 查询 Drizzle 的 nullable unique 语义，参考官方 [索引与约束文档](https://orm.drizzle.team/docs/indexes-constraints)：空邮箱允许多个 null，不启用 `NULLS NOT DISTINCT`。
- 已通过 Context7 查询 Sonner 的 id/action/closeButton，参考 [Sonner 文档](https://sonner.emilkowal.ski/toast)：id 用于单次提示去重，登录级触发仍由业务工作流负责。
- TanStack Router 的 Context7 解析请求本轮遇到网络错误；路由规划依据仓库现有实现。执行 Task 8–11 涉及当前库用法时须重新查询 ctx7，再按已安装版本核对，不能凭计划片段套用其他版本 API。
- 本计划没有执行产品测试、迁移、依赖安装或 Git 提交。现有大文件及 Auth/IAM 的历史依赖问题只做必要接入，不把本功能变成全库重构。

## 执行方式选择

建议主线程顺序实施：任务之间共享认证、角色、菜单和会话契约较多，连续上下文便于保持一致；完成后再进行独立评审。也可选择按 Task 委派 Executor、由 Reviewer 审阅，主线程负责跨模块接口、集成和最终验证。

实际开始前由用户审阅计划并选择执行方式。若指定项目角色未加载，由主线程继续且说明限制，不用通用子 Agent 冒充；不因本计划扩大数据库、依赖、部署或远程 Git 操作授权。