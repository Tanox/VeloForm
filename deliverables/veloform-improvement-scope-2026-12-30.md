# VeloForm 完善工作说明书（Scope Charter）

**日期**：2026-12-30
**依据**：全仓审查报告 `deliverables/engineering-assurance/code-review-veloform-2026-12-30.md`（39 项发现：🔴5 / 🟠15 / 🟡11 / 🟢8）
**用途**：明确「完善什么、做到什么程度、怎么交付、怎么验收」

---

## 1. 项目当前状态

| 维度 | 现状 |
|---|---|
| 产品 | 自行车配置器 Web 应用（配置 / 对比 / 分享 / 云端同步 / 版本历史 / 多语言 zh-CN·en·ja） |
| 技术栈 | Next.js 14.2.35 App Router · React 18 · TypeScript strict · Zustand 4 · Supabase 2 · Tailwind 3（**预编译产物，已不在构建链**）· Vitest 3 |
| 规模 | 299 个源文件，约 15.3k 行 TS/TSX + 34 个 CSS 分片（5.1k 行） |
| 版本 | `package.json` / lock / `constants/app.ts` = **4.4.15**；23 份 .md 自称 **v4.4.16**；CHANGELOG 最新 4.4.15 |
| 测试 | 37 个测试文件 / 140 用例；组件 87 个但组件测试仅 7 个；覆盖率门槛 lines 80 / branches 75 / functions 85 / statements 80（口径仅 `src/lib` 且 `all:false`） |
| 门禁 | CI：lint + typecheck + format:check / test:coverage / build；pre-commit 仅 lint-staged；`check-lines.mjs` 未接入（实跑 5 个文件超 200 行） |
| 健康度 | 功能总体可用；1 个核心功能确定性缺陷（分享链接被 rehydrate 覆盖）；样式构建链断裂；产品数据 4 处重复；版本/CHANGELOG/ADR 与代码不一致 |

---

## 2. 待完善的功能模块

| 模块 | 现状问题 | 目标状态 | 关联条目 |
|---|---|---|---|
| 分享配置链路 | `useSharedConfig` effect 先于 `SyncProvider` rehydrate 执行，分享配置被旧 localStorage 覆盖 | rehydrate 完成后再消费 `?config=`，并有集成测试锁定 | R1 |
| 样式体系 | Tailwind 脱离构建，`bg-error`/`text-warning` 缺失，34 分片不可再生、双份 `--primary` | 单一可生成来源；语义色完整；无重复规则 | R2 |
| 产品数据 | 同一批组件在 defaults / details / alternatives / recommended 四处重复，id 不互通，specs 三套写法 | `catalog.ts` 唯一目录，按 id 引用，specs 类型单一 | R3 |
| 版本与发布记录 | 代码 4.4.15 vs 文档 4.4.16；CHANGELOG 缺 4.4.16 与 GA4/vercel 提交 | 单一来源一致，CHANGELOG 补齐并加校验脚本 | R4 |
| 架构决策记录 | ADR-001 标「已接受」却是 Angular Signals，引用不存在的 ADR | 001 标废弃 + 新增 Zustand / Supabase 两份 ADR | R5 |
| 认证与云端同步 | 回调内 await 查库有死锁风险；无请求超时；保存结果误判成功 | 回调延后执行；超时降级；保存返回明确结果 | H1/H3/H4 |
| 外部依赖面 | 商品图依赖第三方 AI 生图端点；`remotePatterns` 通配 Supabase；CSP 与缓存头重复/冲突 | 图片资产本地化；白名单精确；缓存策略单点 | H2/H5/H6/H7 |
| i18n | `t(key:string)` 无键校验、21 处 `as string`、whimsy 第二套字典、schema 四手维护、配置器硬编码中文 | 键类型安全、单一字典源、清硬编码 | H8 |
| 类型与状态 | `createdAt: Date` 与 JSON 持久化矛盾；死类型 `ConfigState`；派生 hook 重渲染；空壳 persist | 类型与运行时一致、死代码清除、派生稳定 | H9/H12 |
| UI 基元层 | 十余个 0 引用基元、自研无焦点陷阱 Modal、三套 toaster 入口、目录式基元碎片化 | 单一 toast/modal 出口、死代码清理 | H10 |
| 工程门禁与依赖 | `check-lines` 未接入；`sharp` 位置错、tailwind-merge 代际不符、`@types/node` 错位、CI 无 audit | 门禁闭环、依赖对齐、供应链检查 | H11/H13 |
| 测试体系 | 云端写路径/认证零覆盖、覆盖率口径失真、组件测试占位、store 测试不隔离 | 关键路径全覆盖、口径可信、组件行为测试 | 审查 §测试 |
| 文档与台账 | Firebase 残留示例、tasks.md 未归档、improvements 过期、MIGRATION 错位、PR 模板 v3.5.0、GA4 未入目录树 | 文档与代码一致、台账真实 | H14/H15/M9/M10 |
| 命名与词汇 | 拆分后缀三套、纯逻辑住 components、两套分类词表、同名两个 `generateShareableLink` | 命名统一、分类唯一、重复合并 | M1-M4 |

---

## 3. 具体需求（按类型）

### 3.1 Bug 修复（正确性）
- R1 分享链接被 rehydrate 覆盖（核心功能）。
- H1 `onAuthStateChange` 回调内 await 查库死锁风险。
- H3 保存失败误报「已保存/庆祝」。
- H4 无请求超时、`safeLocalStorage` 方法抛错、版本快照校验不足、生产错误文案泄露。
- M11 `local_${Date.now()}` 撞 id、伪 `anonymous` userId、云端保存后重复条目、persist 无 `version`/`migrate`、`handle_updated_at()` 未固定 `search_path`。

### 3.2 性能
- H12 `useComparingConfigs` 每次渲染新建数组 → `useShallow`/`useMemo`。
- H12 `config-ui-store` 去掉无意义 `persist`（每次交互写空对象）。
- M11 `Intl.NumberFormat` 缓存；scroll 监听 passive + rAF；首页静态区块 Server Component 化。

### 3.3 代码结构 / 重构
- R2 样式路线二选一（A 恢复源码式 Tailwind / B 锁定预编译产物）并清重复规则与双份 token。
- R3 抽 `catalog.ts` 统一产品目录与 specs 类型。
- H8 i18n 契约重构（`TranslationKey`、`t(): string`、删 schema/whimsy 平行字典）。
- H9 删死类型 `ConfigState`，统一日期类型，断言收敛并用 eslint 规则兜底。
- H10 清理 0 引用 UI 基元与 `ui/Modal.tsx`，统一 toast 出口，`components/ui` 豁免行数门禁。
- M1-M4 命名统一、分类唯一化、导航抽象统一、分享/剪贴板逻辑收敛。

### 3.4 安全
- H2 移除第三方生图域名（数据 + `remotePatterns` + CSP）。
- H5 CSP `'unsafe-inline'` + session localStorage 风险：nonce 化（可分阶段）。
- H6 缓存头只留 vercel.json，无哈希资源不用 immutable。
- H7 `remotePatterns` 精确 hostname，删未使用域名。
- H4 生产错误边界不回显原始 `error.message`。

### 3.5 测试
- P0：`config-service` 云端分支全套（成功/未登录降级/42501/PGRST301/通用异常/校验失败/并发锁/云端删除）；`auth.ts` 已配置分支并纳入 coverage include；`supabase-service` 分支补齐；`use-shared-config` hook 行为。
- P0：覆盖率口径改为 `all: true`（排除纯数据）+ 组件层分阶段纳入；清理旧 `coverage/`、`coverage-check/`。
- P1：`ShareModal`/`AuthModal`/`ComparePanel`/`Navbar`/`VersionHistory`/`component-selector-logic` 行为测试；重写 `SummaryPanel`/`BuildList`/`SyncProvider` 现有弱断言测试。
- P1：纯函数边界（NaN/Infinity/负值/空数组/三语回退/参数插值）、store 测试合并并 `getInitialState()` 重置。
- P2：`vitest.setup.ts` 全局清理；middleware 生产 HSTS/静态资源/白名单一致性；E2E 核心闭环 + axe（独立非阻塞 workflow）。

### 3.6 依赖与工具链
- H13：`sharp` → dependencies；`tailwind-merge` 降 `^2.5`（或整体升 TW4）；`@types/node` 降 `^20` + `engines`；CI 加 `permissions: contents: read` 与 `npm audit --omit=dev --audit-level=high`；ESLint 9 / Next 15 升级列入排期。
- H11：`check-lines.mjs` 接入 `npm run check`（先拆 5 个超限文件或写例外清单）。
- M8：删无效 css-loader webpack 补丁、tsconfig `angular-backup`、prototype 脚本残留。
- 版本校验脚本 `sync-version --check` 进 CI。

### 3.7 文档
- R4 版本对齐 + CHANGELOG `[4.4.16]`（GA4 / vercel / 文档审计）。
- R5 ADR 001 改废弃 + 新增 002/003 + 索引同步。
- H14 清 Firebase 残留示例，修正 i18n 文档「编译期键校验」夸大表述，加文档门禁。
- H15 tasks.md 已完成项归档、improvements 重写、补登任务。
- M9/M10 MIGRATION 标注、prototype 文档版本、PR 模板重写、README_EN 补 i18n 章、GA4 入目录树、记忆版本单一口径、coding-standards 头部补齐。

---

## 4. 期望的交付形式

- **代码改动**：按阶段拆分 PR（Conventional Commits，scope 中文），每项含对应测试；不动无关文件。
- **每阶段交付包**：
  1. 变更说明（修了哪些条目 ID、行为影响）；
  2. 测试结果（`npm run check`、`npm run test:coverage` 输出摘要）；
  3. 版本与 CHANGELOG 同步；
  4. 文档同步改动；
  5. 复检结论（阻塞项清零证据）。
- **验收文档**：阶段完成后更新 `docs/tasks.md` / `docs/tasks-done.md`，并在 `deliverables/` 留阶段报告。
- **不交付**：新功能（本次范围为缺陷修复 + 重构 + 测试 + 文档 + 依赖治理）。

---

## 5. 约束条件

| 类别 | 约束 |
|---|---|
| 技术栈 | 不引入新框架/状态库/测试框架；Next 14.2.x / React 18 / TS strict / Zustand 4 / Supabase 2 / Vitest 3 保持；大版本升级（Next 15、TW4、ESLint 9）只出评估不落地 |
| 兼容性 | Node 20（`.nvmrc` 与 CI）；目标 Vercel 部署；CSP 改动必须保证 App Router 正常水合；Supabase 迁移必须幂等、不得削弱既有 RLS |
| 依赖 | 不新增运行时依赖（除非替换已删依赖且经确认）；依赖调整不触碰 `package-lock` 之外的锁源 |
| 版本 | 每次改动至少 patch +1，同步展示位；CHANGELOG 按 Keep a Changelog |
| 目录规范 | 临时文件只放 `.tmp/`；产物进 `deliverables/`；`scripts/` 仅正式脚本 |
| 验证 | 本地无 `node_modules` 时以 CI 为准；涉及构建/测试的验收须有真实命令输出，不接受静态推断 |
| 并行会话 | 仓库存在并行会话改写文档，改文档前先 `git status` + `git log` 复核 |
| 时间范围（建议） | P0 约 1-2 周；P1 约 2-4 周；P2 持续迭代（6 周内完成 P0+P1）—— 需用户确认 |

---

## 6. 验收标准

### 总体 DoD
- `npm run check`（typecheck + lint + test）零错误；`npm run build` 成功；`test:coverage` 达阈值且口径为修正后口径。
- 新增/修改行为有对应测试；无新增 `any` / 无 `console` / 无 `debugger`。
- 版本单一来源一致（`grep` 无 4.4.15/4.4.16 混用）；CHANGELOG 已录。
- 文档同步位与 `docs/tasks.md` 状态一致。

### 分阶段验收
| 阶段 | 验收条件 |
|---|---|
| P0（阻塞项清零） | ① 带持久化状态打开 `?config=` 分享链接 → 载入分享配置（集成测试通过）；② `package.json`/lock/`constants/app.ts`/23 份文档版本一致且 CHANGELOG 有 `[4.4.16]`；③ 样式路线决策落地：`npm run build` 后 `bg-error`/`text-warning` 有对应规则，样式来源单一可生成；④ ADR 001 已标废弃 + 两份新 ADR 入库；⑤ `config-service` 云端分支 branches ≥85%、`auth.ts` 纳入 include 且 branches ≥80%；⑥ `onAuthStateChange` 延后执行、`saveConfiguration()` 返回结果对象且 SummaryPanel 按结果判定 |
| P1 | ① 产品目录唯一化（grep 四份重复价格/重量定义 0 命中）；② 第三方生图域名从数据/`remotePatterns`/CSP 全部移除；③ i18n `as string` 0 处、配置器主流程 0 硬编码中文；④ `vitest.config.ts` 改 `all:true` 且组件层纳入，清理旧 coverage；⑤ 组件行为测试 ≥ 5 个关键组件，useSharedConfig/SyncProvider 行为断言；⑥ 请求超时 + safeLocalStorage 逐方法保护 + 快照 zod 校验 + 生产错误文案收敛；⑦ `check-lines.mjs` 接入 check 且通过（或例外清单入文档）；⑧ 0 引用 UI 基元与死类型 `ConfigState` 清除 |
| P2 | ① CI 加 `permissions` + `npm audit`；`sharp`/`tailwind-merge`/`@types/node` 对齐；② 文档台账（H14/H15/M9/M10）修复完毕，文档门禁脚本接入；③ 死代码/重复实现（同名 `generateShareableLink`、`config-ui-store` persist、`useComparingConfigs` 重渲染）清除；④ `npm run check` 通过 `check-lines`、typecheck 进 pre-commit |

---

## 7. 待用户确认的决策点

1. **样式路线**：A 恢复源码式 Tailwind 并删 34 分片（推荐，长期可维护） vs B 锁定预编译产物为唯一真源、删 tailwind 配置/依赖并手写 CSS。
2. **版本方向**：把代码与 CHANGELOG bump 到 4.4.16（推荐，对齐现有 23 份文档），还是把文档回退到 4.4.15。
3. **排期与范围**：是否 P0 先行视为阻塞发版；P1/P2 是否纳入本轮；建议 6 周内完成 P0+P1。
4. **可选增强**：E2E（Playwright）+ axe 无障碍扫描、`npm audit` 是否作为阻塞门禁，纳入独立 workflow（建议非阻塞起步）。
