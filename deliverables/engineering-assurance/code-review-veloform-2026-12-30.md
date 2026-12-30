# VeloForm 全仓工程审查报告

**日期**：2026-12-30
**工作流**：工作流 1 — 综合代码审查（含架构 / 测试 / 文档专项）
**审查对象**：`E:\Github\velo-form`（Next.js 14 App Router · TypeScript · Zustand · Supabase · Tailwind 预编译产物）
**参与成员**：Cody（代码审查师）· Archi（系统架构师）· Tessa（测试专家）· Docu（技术文档师），主理人甄宇航汇编

---

## 📌 TL;DR（执行摘要）

- **整体结论**：项目基线不错（RLS 收敛、分享链接 zod 校验、错误处理骨架、依赖基本真实使用），但存在 **1 个核心功能确定性缺陷**（分享链接被 persist rehydrate 覆盖）、**样式体系与构建链脱节**（Tailwind 已不在构建链、2 个语义类缺失、34 个 CSS 分片不可再生）、以及 **版本单一来源 / CHANGELOG / ADR 与代码事实不一致**。判定为 **🔴 不通过（Request Changes）**，修复 🔴 后即可进入正常迭代。
- **严重度分布**：🔴 严重 5 项 / 🟠 高 15 项 / 🟡 中 11 项 / 🟢 低 8 项（共 39 项）
- **阻塞 / 非阻塞**：5 项阻塞（R1 分享链路、R2 样式链路、R3 产品目录、R4 版本/CHANGELOG、R5 ADR），其余为非阻塞改进项
- **评分**：安全 ⚠️ B- / 正确性 ❌ C- / 架构与结构 B- / 命名风格 C+ / 重复与耦合 D+ / 测试 B-（口径失真）/ 文档充分性 B、一致性 D

---

## 🎯 核心结论卡片

| 项目 | 内容 |
|------|------|
| 整体评级 | 🔴 不通过（需修复后复核） |
| 阻塞项数量 | 5（🔴 级） |
| 关键行动项 | 16 条（P0×7 / P1×5 / P2×4） |
| 建议下一步 | 先修 R1/R4，再就 R2（样式路线二选一）与 R3（产品目录收敛）做一次架构决策，然后按 P0 补齐云端写路径与认证测试 |

---

## 一、🔴 严重（Must Fix，阻塞）

### R1. 分享链接载入的配置被 persist rehydrate 覆盖，核心分享功能失效

| 项 | 内容 |
|---|---|
| 类别 | 正确性 |
| 证据 | `src/lib/hooks/use-shared-config.ts:41-63`、`src/components/layout/SyncProvider.tsx:28-35`、`src/lib/stores/config-store.ts:79-85`（`skipHydration: true`） |
| 来源 | Cody #1（主理人复核确认） |

- **问题**：`page.tsx` 是 `SyncProvider` 的子节点，React 挂载 effect 自下而上执行 → `useSharedConfig` 的 effect 先 `loadConfiguration(分享配置)` 并弹出「已加载」toast，随后 `SyncProvider` 的 effect 才调用 `useConfigStore.persist.rehydrate()`，把 localStorage 里的旧 `activeType/components/configId/manualConfigName` 覆盖回来。任何访问过站点的用户打开分享链接都会看到自己的旧配置，却提示「加载成功」。
- **建议**：由 `SyncProvider` 暴露 `hydrated` 状态（Context 或 store 字段），把 `useSharedConfig` 的解析延后到 `hydrated === true`；或由 `SyncProvider` 在 rehydrate 完成后统一消费 `?config=`。补一条「localStorage 已有状态时打开分享链接」的集成测试。

### R2. 样式体系与构建链脱节：Tailwind 已脱离构建，语义类缺失，34 个 CSS 分片不可再生

| 项 | 内容 |
|---|---|
| 类别 | 架构 / 构建 / 正确性 |
| 证据 | `postcss.config.mjs:5-8`（仅 autoprefixer）、`src/app/globals.css:6-39`（34 条 `@import`，无 `@tailwind`）、`src/components/ui/error-boundary.tsx:58,61` 用 `bg-error/5`、`bg-error/10`、`src/components/layout/AuthModal.tsx:96` 用 `text-warning`（两处均无对应 CSS）、`scripts/split-styles.mjs:11-16`（硬编码 `BOUNDARIES=560/727/3032`，与现有分片边界 683/836/3078 不符）、`tailwind.config.mjs` 不参与构建、`package.json:37,58` 的 `tailwindcss`/`tailwindcss-animate` 闲置 |
| 来源 | Archi S1/S2、Cody #12、Docu 补充 A（主理人复核：`grep bg-error\|text-warning` 0 命中、`postcss.config.mjs` 仅 autoprefixer 属实） |

- **问题**：
  1. 分片内容全是 Tailwind 编译产物（如 `utilities-01.css:146-149` `.ml-4`），但构建期不再跑 Tailwind → 任何新增工具类（`mt-7`、`grid-cols-4` 等）**静默无样式**，改 `tailwind.config.mjs` 的主题 token 也不生效；已声明的 `bg-error` / `text-warning` 实际缺失，错误态与警告态无色。
  2. 分片名不副实（`tokens-01.css` 无 token，装的是滚动条与间距工具类；`:root` token 在 `design-system-13.css:4`），`.text-balance` 在三处重复定义（`utilities-07.css:79`、`utilities-15.css:120`、`design-system-14.css:18`），整组 5110 行 / 184KB 随首屏全量下发，无法 tree-shake。
  3. `split:styles` 生成器与现有分片**漂移**：边界行号硬编码，重跑会把 preflight 后半段改名成 tokens-XX、大量工具类改名成 design-system-XX，不幂等；文档却把它写成日常维护动作。
  4. `@layer` 只在末尾 3 个分片出现，未分层规则优先于分层规则，token 优先级实际由「是否写了 @layer」偶然决定（`preflight-04.css:56-64` 未分层 `--primary: 16 78% 56%` 生效、`design-system-13.css:4-11` 蓝色 `--primary` 成死代码）。
- **建议（须由负责人二选一决断）**：
  - **方案 A（推荐）**：恢复源码式 Tailwind —— `postcss.config.mjs` 加 `tailwindcss` 插件、`globals.css` 顶部加 `@tailwind base/components/utilities`、删除 `src/app/styles/**` 34 个分片与 `split:styles` 脚本；对 CSS 生成产物显式豁免 200 行门禁。
  - **方案 B**：锁定预编译产物为唯一真源 —— 删除 `tailwind.config.mjs` 与 `tailwindcss`/`tailwindcss-animate` 依赖，补齐 `.bg-error` / `.text-warning` 等缺失规则，并在 README / PROJECT_GUIDELINES 明确「新增 class 必须手写 CSS」。
  - 无论哪种方案，先消除 `--primary` 双份冲突并把 `.text-balance` 去重。

### R3. 产品目录同一批数据在 4 处重复定义，id 互不相通，specs 类型三套写法

| 项 | 内容 |
|---|---|
| 类别 | 架构 / 重复代码 / 数据完整性 |
| 证据 | `src/lib/constants/defaults.ts:5-45`、`src/lib/data/component-details/road.ts:6-45`、`src/lib/data/component-alternatives.ts:3-40`、`src/lib/recommended-configs.ts:9-60`（同一批 Dura-Ace Di2 / SRAM Red AXS / Roval Rapide CLX II / Turbo Cotton，价格重量一致）；id：`road-drivetrain-1` vs `d1` / `w1` / `c1`；specs 键 style：`src/types/index.ts:6-12` camelCase vs `road.ts:18-24` Title-Case，`data/component-details/types.ts:4-5` 用 `Record<string, unknown>` 抹平类型 |
| 来源 | Archi S3 |

- **问题**：同一组件无法从「配置器默认项」交叉跳转到「详情 / 替代品 / 推荐位」，只能人工对齐；`defaults.ts:14` 的 `shiftSpeed: 'fast'` 与 `types/index.ts` 声明的数字语义不一致；`ComponentDetail` 重复声明了基类已有的 `description/specs/rating/reviewCount/imageUrl`（`types.ts:4-9` 对 `types/index.ts:66-71`）。
- **建议**：抽 `src/lib/data/catalog.ts` 为唯一产品目录（id 统一，价格/重量/规格只写一处），details / alternatives / defaults / recommended 全部按 id 引用；specs 只保留 `types/index.ts` 的映射类型，展示用标题交给 i18n 字典。

### R4. 版本单一来源破坏：package.json 为 4.4.15，23 份文档已自称 v4.4.16，CHANGELOG 缺 4.4.16 及近两周提交

| 项 | 内容 |
|---|---|
| 类别 | 一致性 / 发布溯源 |
| 证据 | `package.json:3` = `4.4.15`、`package-lock.json:3` = 4.4.15、`src/lib/constants/app.ts:20` = `4.4.15`、`CHANGELOG.md` 最新条目 `[4.4.15] - 2026-12-16`；`README.md:338`、`README_EN.md:248`、`docs/SPEC.md:4`、`docs/README.md:4` 等 23 份 .md 写 v4.4.16；git log 中 `fee44c7 feat(analytics): 接入 GA4 统计并放行 CSP`、`d46f6b4 fix(vercel): 修正 headers.source 通配写法，恢复部署`、`0b3e4c3/d6e8859/edd0530 docs` 均未入 CHANGELOG |
| 来源 | Docu 1/2、Cody #22（主理人复核：`package.json` 4.4.15 与 `README.md:338` v4.4.16 属实） |

- **问题**：README 声称「版本单一来源 package.json」，但页脚构建期读 `APP_INFO.version` 渲染 `V4.4.15`，与文档写的 v4.4.16 矛盾；`CHANGELOG.md:3-6` 自述遵循 Keep a Changelog 却无 `4.4.16` / `[Unreleased]` 条目，发布溯源链断裂。
- **建议**：把 `package.json` / `package-lock.json` / `src/lib/constants/app.ts` 同步到 4.4.16（或把 23 份文档回退为 4.4.15，二选一，不要留中间态），并补 `## [4.4.16] - 2026-12-30`（Added: GA4 接入 + CSP 放行；Fixed: vercel.json headers.source 通配；Changed: 文档审计）。加一条 `scripts/sync-version.mjs --check` 进 CI 防再漂移。

### R5. 唯一一份 ADR（001）仍标「已接受」，内容却是已废弃的 Angular Signals，并引用不存在的 ADR

| 项 | 内容 |
|---|---|
| 类别 | 架构文档 / 误导性文档 |
| 证据 | `docs/architecture/adr/001-signal-based-state.md:9,15,21-26,37-110,179-180`（Angular 21 Signals、`@Component`/`signal()`，引用 ADR 002/004）、`docs/architecture/adr/README.md:17`（登记为已接受 / 2026-05-05）；实际为 Zustand + persist（`package.json:24`、`src/lib/stores/*`），`docs/architecture/state-management.md:4` 已是 Zustand 版 |
| 来源 | Docu 3（主理人复核属实） |

- **建议**：001 状态改为 **已废弃（被 Zustand 方案取代）** 并加「历史快照」标记；新增 `002-zustand-state.md`（Zustand + persist 选型）与 `003-supabase-backend.md`（Supabase 替代 Firebase）；删除不存在的 ADR 002/004 引用，同步 `adr/README.md` 索引。

---

## 二、🟠 高（Should Fix）

### 代码 · 安全 · 正确性（Cody）

| # | 类别 | 文件:行 | 问题 | 修复建议 | 来源 |
|---|---|---|---|---|---|
| H1 | 正确性 | `src/components/layout/SyncProvider.tsx:44-65` | `onAuthStateChange` 回调（async）内直接 `await loadConfigurationsFromSupabase`，supabase-js v2 在持锁期回调内再取 session 会死锁（登录后长时间无响应） | 回调内只做状态更新，用 `setTimeout(() => void handleAuthChange(user), 0)` 延后，或写 state 后由独立 effect 拉取 | Cody #2 |
| H2 | 安全/供应链 | `src/lib/data/component-details/{road,mtb,fold,road-tires}.ts`（16 处，如 `road.ts:27-28`）、`next.config.mjs:47`、`middleware.ts:35` | 生产商品图依赖第三方 AI 生图端点 `trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=...`，且域名进了 `remotePatterns` 与 `img-src` 白名单 | 图片落 `public/` 或自有存储，数据只留文件名；随后从 `next.config.mjs` 与 CSP 白名单删除该域名 | Cody #3 / Archi M5 |
| H3 | 正确性 | `src/components/configurator/SummaryPanel.tsx:46-63` | 保存后以 `configId` 非空判定「已保存/派发庆祝事件」，上次保存留下的云端 id 会让本次失败（离线/42501）也误报成功 | `saveConfiguration()` 返回 `{ ok, id }` 或 `'cloud' \| 'local' \| 'failed'`，组件按返回值判定 | Cody #4（复核属实） |
| H4 | 前端健壮性 | `src/lib/supabase.ts:62-64`、`storage.ts:44-51`、`lib/config-history.ts:25-34`、`components/ui/error-boundary.tsx:67-70`、`onboarding/OnboardingGuide.tsx:20,30` | ① 云端请求无超时/取消，`isSaving` 可能长期挂死；② `safeLocalStorage()` 只保护属性访问，`getItem/setItem` 在隐私模式/配额耗尽时仍抛错；③ 版本快照只校验 `activeType` 是 string、`components` 是数组，篡改数据会让 `BuildListItem` 的 `category.toLowerCase()` 抛 TypeError；④ 全局边界生产环境把原始 `error.message` 展示给用户 | ① fetch 注入 `AbortSignal.timeout(10_000)` 并捕获 `TimeoutError`；② 返回逐方法 try/catch 的包装对象并降级到内存实现；③ 用 zod `safeParse` 校验快照；④ 生产只展示通用文案，详情写日志 | Cody #8-11 |
| H5 | 安全 | `src/middleware.ts:25`、`src/lib/supabase.ts:57-61` | CSP `script-src 'unsafe-inline'` + Supabase session 落 localStorage：任一注入点即可执行脚本并接管账号；无 `report-to` 无观测 | 分阶段：middleware 生成 nonce 传 `<Script nonce>`，改 `'nonce-…' 'strict-dynamic'`；过渡期至少加 report 收集并评估 session 存储策略 | Cody #5 |
| H6 | 配置冲突 | `src/middleware.ts:75-81`、`vercel.json:7-53` | matcher 排除了 `_next/static` 与 `_next/image`，middleware 里针对它们的判断是死代码；且对 `ico/svg/png/...` 一律 `immutable` 1 年，与 vercel.json 对 `.ico/.svg` 的 `86400` 冲突，`public/` 无哈希图片换图后用户看不到 | 删除 middleware 的 Cache-Control 分支，缓存策略只留 vercel.json；无哈希资源统一 `max-age=86400` | Cody #6 |
| H7 | 安全 | `next.config.mjs:44-48` | `remotePatterns` 对 Supabase 用 `**.supabase.co` 通配（任意租户可经本站图片优化器代理），且 `images.unsplash.com` 全仓 0 引用 | 从 `NEXT_PUBLIC_SUPABASE_URL` 解析精确 hostname；删除 unsplash 条目 | Cody #7 |

### 架构 · 可维护性（Archi）

| # | 类别 | 文件:行 | 问题 | 修复建议 | 来源 |
|---|---|---|---|---|---|
| H8 | i18n 契约 | `src/lib/i18n/index.ts:5,66,98`、`whimsy-copy.ts:5-9`、`i18n/schema/*`（7 文件 338 行）、`locales/*/`（3×23 文件）；硬编码文案：`app/page.tsx:53-54`、`CompareActions.tsx:30`、`BikeTypeSelector.tsx:46-61,139,147`、`BuildList.tsx:84,134`、`ComponentSelector.tsx:117-190`、`CostBreakdownChart.tsx:87,122,181`、`hooks/use-shared-config.ts:47,57`、`config-history.ts:65` | 自称「compile-time key validation」但 `t(key: string)` 无约束，全仓 21 处 `as string` 逃逸；`whimsy-copy.ts` 另起第二套三语字典；schema 与字典同一棵树四处手写（新增 key 改 4 处）；en/ja 用户在配置器主流程看到中文 | `type TranslationKey = NestedKeyOf<typeof en>`，拆 `t(): string` 与 `tList()`，先清 `as string` 再逐屏清硬编码；以 `locales/en/*` 的 `as const` 为唯一真源删除 `schema/*` 与 whimsy 平行字典；常量字典豁免 200 行门禁 | Archi H1/H2、Cody #17、Docu B |
| H9 | 类型安全 | `src/types/index.ts:90-91,96-107`、`src/lib/storage.ts:54`、`config-sync.ts:3-7` | `createdAt?: Date` 与 JSON persist 现实冲突（水合后是 string，被迫写 `instanceof Date` 兜底）；`ConfigState`（96-107）是拆分前单体 store 模型，全仓 0 引用；`as unknown as` 出现在 `use-shared-config.ts:25`、`faq/page.tsx:63`、`google-analytics.tsx:25`、`compare-store.ts:55,90`、`supabase-service.ts:38`；eslint 无 `no-explicit-any` / `consistent-type-assertions` | 持久化边界统一 ISO string 类型或加 codec；删除 `ConfigState`；把断言收敛到边界并用 eslint 规则兜底 | Archi H4 |
| H10 | UI 基元层 | `components/ui/Modal.tsx`、`ui/sonner.tsx`、`ui/ThemeToggle.tsx`、`AsyncBoundary.tsx` 及 alert/avatar/badge/checkbox/label/popover/progress/radio-group/scroll-area/slider/switch/textarea 等 0 引用；`app/layout.tsx:5,62` 直接用 sonner 原生 `Toaster`，`lib/toast.ts:32` 又 `export const Toast = Toaster`；`ui/dropdown-menu/`（7 文件）、`ui/select/`（6 文件）均为 0 消费者，`dropdown-menu-root.tsx:5` 有未使用导入 `cn` | 零使用基元 + 自研无焦点陷阱 Modal 与 @base-ui `dialog` 并存 + 三套 toaster 入口 + 为行数切碎的目录式基元 | 只留 `lib/toast.ts` 出口让 layout 使用；删 `Modal.tsx` 与未用基元（或标注「预留」）；`components/ui` 豁免 200 行门禁并恢复单文件 | Archi H5 |
| H11 | 工程门禁 | `scripts/check-lines.mjs:1-40`、`package.json:6-23`、`.github/workflows/ci.yml:10-88` | 200 行硬门禁脚本存在但未接入 `check` / lint-staged / CI；实跑 `OVER_200_COUNT=5`：`split-styles.mjs`(202)、`ComponentSelector.tsx`(214)、`Hero.tsx`(217)、`component-details/road.ts`(204)、`recommended-configs.ts`(218) | 接入检查流程前先决定：拆掉 5 个超限 或 记录阈值/例外清单（CSS 产物、i18n 常量字典、ui 基元豁免） | Archi H6、Docu 7（主理人实跑确认） |
| H12 | 状态设计 | `src/lib/stores/compare-store.ts:87-91`、`config-ui-store.ts:23-57`、`SyncProvider.tsx:30-33`、`lib/config-service.ts:35,57,95-105`、`SummaryPanel.tsx:49-66` | `useComparingConfigs` 每次渲染新建数组且订两个 slice → ComparePanel 无关重渲染；`config-ui-store` 是纯瞬时 UI 态却套 `persist` + `partialize: () => ({})` + 手动 rehydrate（每次交互写空对象到 localStorage）；save 编排下沉到服务层、`isSaving` 由组件维护，组件与 store 耦合过散 | 用 `useShallow` / `useMemo` 派生；去掉 `config-ui-store` 的 persist 并在 SyncProvider 移除其 rehydrate；把保存编排收进 store action 或 `useSaveConfiguration` | Archi H3、Cody #18/#19 |

### 依赖 · 供应链（Cody）

| # | 类别 | 文件:行 | 问题 | 修复建议 | 来源 |
|---|---|---|---|---|---|
| H13 | 依赖卫生 | `package.json:36,44,50,57`、`ci.yml`、lockfile `tailwindcss@3.4.19` `eslint@8.57.1` | ① `sharp` 在 devDependencies（Next 14 自托管 `npm ci --omit=dev` 后图片优化失效）；② `tailwind-merge@^3` 按 Tailwind v4 类分组，与 TW 3.4 冲突解析可能不一致；③ `@types/node@^24` 与运行时/CI Node 20 错位且无 `engines`；④ CI 无 `npm audit`/Dependabot、无 `permissions:` 最小权限、actions 未 pin，ESLint 8 已 EOL | `sharp` 移入 dependencies；`tailwind-merge` 降到 `^2.5`（或整体升 TW4）；`@types/node` 降 `^20` + 加 `engines`；CI 加 `permissions: contents: read` 与 `npm audit --omit=dev --audit-level=high`；把 ESLint 9 / Next 15 升级列入排期 | Cody #13-16 |

### 文档（Docu）

| # | 类别 | 证据 | 问题 | 修复建议 |
|---|---|---|---|---|
| H14 | 规范残留 | `docs/architecture/component-patterns.md:53,278,305`（`firebase-service.ts` 已不存在）、`docs/development/coding-standards.md:741,1002`（`firebaseService.saveConfiguration`、`fix/firebase-auth-error`）；`i18n-guidelines.md` 与 `README.md:258` 夸大「缺失键编译期报错」 | 现行规范文档仍教 Firebase 写法；i18n 文档描述与代码实现不符 | 替换为 `supabase-service.ts` / `config-service.ts` 真实示例；i18n 文档改为「`satisfies` 保证三语字典键一致，`t()` 入参为 string，调用点不做编译期校验」；加 `grep -riE "firebase\|firestore" docs/` 文档门禁 |
| H15 | 任务/优化台账失真 | `docs/tasks.md:26-37,83,85,100-110`（已完成项 R-01~R-11/DOC-02/03/VERIFY-07 仍留主表，`:102-110` 与 tasks-done 重复维护）、`:79` OPT-01 状态=计划（与 `:31` R-06、`:34` R-09 及 `page.tsx:5,20-24` 已用 `next/dynamic` 矛盾）；`docs/optimization/improvements.md:21,31`（仍描述 8 个 CSS 分片 / `ui.css` / `lib/lazy.tsx`，实际 34 分片 5110 行且 lazy.tsx 已删） | 主表违反「已完成归档」规则，且与代码事实互相矛盾，会误导排期 | 把已完成行全部移入 `docs/tasks-done.md`，OPT-01 删或改写为剩余范围，重写 improvements OPT-01/02 背景数字，更新表头时间与版本，补登 GA4 / vercel / 文档审计条目 |

---

## 三、🟡 中（建议修复）

| # | 类别 | 证据 | 问题与建议 | 来源 |
|---|---|---|---|---|
| M1 | 命名风格 | `SummaryPanel.parts.tsx` / `SummaryPanel.actions.tsx` ↔ `ComparePanelHeader.tsx` / `ComponentDetailSpecRow.tsx` ↔ `ui/dropdown-menu/*`；`components/configurator/{build-list-data,component-selector-logic,recommended-config-data}.ts` 无 JSX 却在 components；`hooks/useKeyboardShortcuts.ts` vs `use-client-reduced-motion.ts`；`google-analytics.tsx`（kebab + default export）vs 其余 | 同名职责四套拆分写法、纯逻辑住在 components、hooks/组件命名两套 | 统一拆分后缀（如统一独立 PascalCase 或 `XxxParts`）；纯逻辑迁 `lib/`；统一 hooks 用 camelCase、组件 PascalCase 命名导出 | Archi M1、Tessa T-14 |
| M2 | 领域词汇 | `components/configurator/build-list-data.ts:1-17`（frame/drivetrain/wheels/handlebar/saddle/tires + 硬编码 `'Frame / 车架'`）vs `types/index.ts:2-3`（Frame/Drivetrain/Wheelset/Suspension/Cockpit/Tires） | 两套分类 key 需人工映射，图标混用内联 SVG 字符串与 lucide | 分类唯一化，展示名走 i18n `categories.*`，图标统一 lucide | Archi M2 |
| M3 | 导航抽象 | `Navbar.tsx:17-21,33-65`、`app/page.tsx:31-33`（handler 只 `uiLogger.debug`）、`app/library/page.tsx:25-27` | `onNavigate(page: string)` 字符串回调 + 空 handler + 同组件内混用 router 与 `scrollIntoView` | 改用 `next/link` + hash 锚点或统一 `useNavigation`，删空 handler | Archi M3 |
| M4 | 重复实现 | `shareable-config.ts:174` 与 `config-service.ts:137` 同名 `generateShareableLink`（不同签名）；`ShareModal.tsx:12,27,52`（渲染期两次调用 base64 编码）；剪贴板/Blob 逻辑内联（`26-50`） | 同名两实现、渲染期重复编码、剪贴板逻辑无封装 | 纯函数留 shareable-config，config-service 侧改名 `getCurrentShareLink()`，组件 `useMemo`，抽 `copyToClipboard` | Archi M4 |
| M5 | 测试质量 | `SummaryPanel.test.tsx:6-15`、`BuildList.test.tsx:17-23`、`config-store*.test.ts`（8 文件，6 个无 `beforeEach` 重置，直接操作全局单例）、`config-totals.ts:14-27` / `utils.ts:11,22,27-30` / `i18n/index.ts:42-54,103-114,131-136` 边界未测、`i18n.test.ts:46` 注释与断言不符、`vitest.setup.ts` 无全局清理 | 组件测试仅断言容器存在，store 测试顺序耦合、断言弱；纯函数 NaN/Infinity/负值/空数组与 i18n 回退分支缺失；测试间 localStorage 残留；`as never` 绕过类型 | 合并 config-store 测试并用 `getInitialState()` 重置，断言精确值；补纯函数边界表驱动；`vitest.setup.ts` 加 `beforeEach` 清 localStorage、afterEach `unstubAllGlobals`；抽测试工厂 | Tessa T-06/09/10/11/13 |
| M6 | 测试基础设施 | `.husky/pre-commit`、`.lintstagedrc.json`、`ci.yml`（upload-artifact 无 `if: always()`）；仓库根遗留 `coverage/` 与重复 `coverage-check/`（均 2026-11-11 快照） | pre-commit 不跑 typecheck；覆盖率门禁失败时拿不到报告；无 E2E/axe；旧产物误导审计 | pre-commit 加 `tsc --noEmit`；artifact 加 `if: always()`；独立非阻塞 workflow 跑 Playwright 核心闭环 + axe；删除旧 coverage 产物 | Tessa T-08 |
| M7 | 中间件测试 | `middleware.test.ts`（无 production/HSTS 分支、无 `.css/.svg/_next/image` 用例）、`next.config.mjs:44-48` 与 `middleware.ts:35` 白名单 | HSTS 分支与静态资源正则未测，两处域名白名单无一致性校验 | `vi.stubEnv('NODE_ENV','production')` 断言 HSTS，补静态资源用例，域名白名单抽共享常量并快照测试 | Tessa T-12 |
| M8 | 配置残留 | `next.config.mjs:50-67`（全仓 0 个 `*.module.css`，css-loader 补丁无效）、`tsconfig.json:32` exclude `angular-backup`（目录不存在）、`prototype/`（22 文件 188KB）+ `scripts/split-prototype.mjs` + `package.json:19` `split:prototype`（v3.8 遗留，src 0 引用） | 贴着 Next 内部结构改的无效补丁、历史路径、原型目录与脚本残留 | 删 css-loader 补丁；清 tsconfig 残留；prototype 归档到 `docs/archive` 或删脚本与 npm script | Archi M6 |
| M9 | 文档过期 | `docs/architecture/MIGRATION.md:63-68,143-170,186,219-220`（依赖清单含 React Hook Form/SWR/TanStack Query 实际未用、example.com 占位链接、任务勾选与「已完成」矛盾）；`prototype/{component-library,design-system-spec,interaction-standards}.md:4`（停在 v4.2.1）；`docs/prototype-guide.md:1-36`（重定向存根，`docs/README.md:102` 描述不符）；`README.md:248-291` 有「国际化支持」章节而 `README_EN.md` 无；`.github/PULL_REQUEST_TEMPLATE.md:1,11-36`（v3.5.0、`file:///workspace/...` 死链、指向已合并的 openspec） | 多处与现状不符的历史/存根/过期模板 | MIGRATION 标注「历史快照」并移除非事实内容；3 份 prototype 子文档统一版本或标「历史参考」；删 prototype-guide 存根改指 `prototype/README.md`；README_EN 补 i18n 章节；PR 模板重写为通用结构 | Docu 4/11/12/13/14 |
| M10 | 文档缺失/不一致 | `src/components/google-analytics.tsx`（`layout.tsx:11,54` 挂载）未入 `README.md:88-131`、`README_EN.md:58-100`、`docs/architecture/overview.md:86-116` 目录树与功能列表；`preflight-04.css:56-64` 与 `design-system-13.css:4-11` 双份 `--primary` 文档未标权威；`.codebuddy/memory/MEMORY.md:4`（4.4.15）vs `conventions.md:5`/`decisions.md:5`（4.4.12）；`docs/development/coding-standards.md:1,3,1154-1158`（标题残留 v3.4.1、缺规范标准化强制头部，全文 1158 行） | 新模块未入文档、token 权威位置未写明、AI 记忆三口径、最大规范文档违反自家头部规则且含 `useAuthStore`（:456）过期引用 | 三处目录树补 GA4 并说明「仅 production 且 ID 合法时加载」；补 token 权威位置表；记忆只保留 MEMORY.md 单一版本行；补齐头部/尾部并修正标题 | Docu 10/15/17/6 |
| M11 | 性能与小缺陷 | `src/lib/utils.ts:12-17`（每次 new `Intl.NumberFormat`，且默认 zh-CN/CNY）、`Navbar.tsx:74-79`（scroll 非 passive）、`app/page.tsx:2`（整页 `'use client'`）、`config-service.ts:41-42,95-102`（`local_${Date.now()}` 同毫秒撞 id、伪 `'anonymous'` userId、云端保存后 `findIndex` 用新 uuid 查不到本地草稿造成重复条目）、`config-store.ts:79-85`（persist 无 `version`/`migrate`/水合校验）、`initial_schema.sql:55-61`（`handle_updated_at()` 未设 `search_path`）、`animation.ts:1-7` 与 5 处手写 `ease: [0.4,0,0.2,1]`、17 处模板字符串绕过 `cn` | 性能与一致性小项 | 缓存 formatter 并跟随语言；scroll passive + rAF；静态区块拆 Server Component；`crypto.randomUUID()`、用旧 id 替换、去伪 userId；persist 加 `version` 与 merge 校验；`ALTER FUNCTION … SET search_path = ''`；复用动画常量与 `cn()` | Cody #20-25、Archi L2 |

---

## 四、🟢 低（可选改进）

| # | 证据 | 建议 | 来源 |
|---|---|---|---|
| L1 | `i18n/index.ts:19-23,46`（语言枚举三处硬编码，新增语言要改 3 个入口各 23 条 import） | `as const satisfies Record<Language, Translations>` + `isLanguage()` 守卫 | Archi L1 |
| L2 | `config-service.ts:84` 等错误捕获处 `as { code?: string }`、`VersionHistory.tsx:65` 用 `toLocaleString()` 与 locale 无联动、`CostBreakdownChart.tsx:30` / `CompareTable.tsx:125,138` 散落 `.toFixed(1)` | 统一走 `formatCurrency`/`formatWeight`，错误类型用 type guard | Archi L2 |
| L3 | `docs/api/data-models.md:73`（英文残片「Documented 草稿 id」）、`initial_schema.sql:149`（指向不存在的 `src/lib/constants.ts`）、`.env.example:1`（头注 v4.4.9）、`docs/development/testing.md:61`（8 个 config-store 拆分文件计数不准） | 逐条 trivial fix，可加「文档引用路径存在性」lint | Docu 19 |
| L4 | 版本展示位清单 / 临时目录规则 / 任务规则在 AGENTS.md、PROJECT_GUIDELINES.md、规范标准化.md 3-4 处重复声明 | AGENTS.md 第 3 节作为唯一权威，其余只引用 | Docu 20 |
| L5 | 测试命名中英混杂（`ErrorBoundary.test.tsx` vs `utils.test.ts`）；`vitest.config.ts:8` `globals: true` 但全部显式 import；`SyncProvider.test.tsx:25-27` 借模块对象挂 `__cb` | 统一命名语言；`globals: false` 或去掉冗余 import；暴露可注入 test seam | Tessa T-14 |
| L6 | `docs/SPEC.md:51,219`、`README.md:312-313`、`README_EN.md:216` 写「Vercel / EdgeOne Pages」，全仓无 EdgeOne 配置 | 统一为「Vercel（已配置）」，或补 EdgeOne 说明与配置 | Docu 18 |
| L7 | `config-ui-store.ts` / `compare-store.ts` 的选择器 hooks 未测；`config-ui-store.ts:56` `partialize` 意图未测 | 用 `renderHook` 覆盖选择器 hooks | Tessa T-10 |
| L8 | `src/lib/auth.ts` 鉴权已测「未配置」路径，但 `validateAuthInput` 之外的成功/错误分支仅在 `auth.test.ts`（2 用例） | 随 H-T01/T-02 P0 一起补齐 | Tessa T-02 |

---

## 🏗️ 架构影响评估（Archi）

- **结构与模块划分**：`app / components{configurator,layout,onboarding,sections,ui} / lib{stores,hooks,i18n,data,constants}` 方向正确，4 个 store 无循环依赖（`config-store` 仅依赖 constants / config-totals，服务层单向依赖存储）。问题在于**抽象边界由「200 行规则」而非职责驱动**：CSS 34 分片、i18n 70 个碎片、`dropdown-menu`+`select` 13 个文件都是「为行数而拆」，且门禁脚本未接线。评级 **B-**。
- **命名风格**：领域层尚可，组件层三套拆分后缀 / hooks 两套命名 / 两套分类词表 / 同名两个 `generateShareableLink`。评级 **C+**。
- **重复与耦合**：最重的是产品目录 4 处重复 + specs 类型三套（R3），其次 i18n 双轨（H8）、两套模态 + 三套 toaster 入口 + 死代码 `ui/Modal.tsx`（H10）。评级 **D+**。
- **工程配置**：prettier / tsconfig / eslint 三者自洽（LF、单引号、printWidth 100、strict、`@/*`），但 Tailwind 已摘出构建链却仍以「Tailwind 项目」自居，预编译 CSS 与 class 用法已漂移。评级 **C**。
- **做得好的地方**：RLS 三份迁移最终态一致，`configurations` 四个操作都 `TO authenticated` 且 `auth.uid() = user_id` 收口（`20261110000000_numeric_precision_and_constraints.sql:19-43`），IDOR 已关闭；`shareable-config.ts:99-137` 有长度上限、双层 try/catch、zod 枚举与数值上下限、危险协议拦截；`.env` 未入库（仅 `.env.example` 被跟踪），公共变量无 service_role；`dangerouslySetInnerHTML` 仅用于编译期静态 SVG 常量；`mergeConfigurations` 保护本地草稿。

---

## 🧪 测试覆盖评估（Tessa）

**口径声明**：仓库无 `node_modules`，按纪律未安装依赖，**未实跑 `vitest run --coverage`**；下述覆盖率来自仓库既有产物 `coverage/coverage-final.json`（index.html 标注生成于 2026-11-11T06:32:46Z），仅含 25 个文件、路径为旧 `E:\Github\Veloform\src`，属旧快照，不代表当前门禁结论。静态统计：测试文件 37 个、用例 140 个、组件非测试 tsx 87 个、组件测试 7 个；CI 跑 `npm run test:coverage`（阈值 lines 80 / branches 75 / functions 85 / statements 80）。

- **旧报告基线**：All files Stmts 1344/1466 = 91.67%、Branches 83.39%、Funcs 86.86%。**functions 仅高出阈值 1.86pp，余量极薄**。
- **覆盖率口径失真（Tessa T-03，对应行动清单 #7）**：`vitest.config.ts:20-24` 用 `all: false` + `include: ['src/lib/**']` + 排除 `auth.ts`/`supabase.ts` → 未被 import 的 lib 模块、87 个组件、`src/app/**`、`middleware.ts` 全部不计入；91.67% 是「被 import 的 lib」高分，不是项目覆盖率。
- **关键路径零覆盖（P0）**：
  - `config-service.test.ts:11-13` 模块级 mock `isSupabaseConfigured: () => false`，整个文件 6 个用例永远走本地分支；云端可用/未登录降级/42501/PGRST301/通用异常、in-flight 并发锁（`config-service.ts:54,112-118`）、云端删除、校验失败为 0 覆盖（旧报告该文件 stmts 73.1% / branches 56.5%）。
  - `auth.test.ts` 仅 2 用例且 mock `getSupabaseClient: () => null`，`auth.ts:82-195` 的 login/signUp/loginWithGoogle/logout 已配置分支全未测，且被 exclude 出覆盖率门禁。
  - `supabase-service.ts` branches 12/28 = 42.9%（`local_` 草稿 insert、update `.single()` 返回 `data=null` 的 RLS 0 行分支、各 error 抛出、未配置返回值均未测）。
  - `use-shared-config.ts` stmts 54%，测试只覆盖两个纯函数，`useSharedConfig` hook 未测。
  - `SyncProvider.test.tsx:45-58` 名为「加载配置」却只断言 userId，合并/失败保留本地/`unsubscribe`/`rehydrate` 都未验证。
- **组件测试**：`SummaryPanel.test.tsx` / `BuildList.test.tsx` 仅断言容器存在与正则命中；`ShareModal`、`ComponentSelector`、`ComparePanel`、`AuthModal`、`Navbar`、`VersionHistory`、`ComponentDetailModal`、`RecommendedConfigs`、`CostBreakdownChart`、`app/library/page.tsx` 全部 0 测试。
- **测试治理**：`config-store*.test.ts` 8 文件 6 个无 `beforeEach` 直接改全局单例；`vitest.setup.ts` 无全局 localStorage 清理；`as never`（`config-service.test.ts:90`、`supabase-service.test.ts:89,103`）绕过类型。
- **做得好的测试范式**：`config-sync.test.ts`、`shareable-config.test.ts`、`middleware.test.ts`、`OnboardingGuide.test.tsx`、`config-history.test.ts`、`supabase.test.ts`、`env.test.ts`。

---

## 📚 文档评估（Docu）

- **充分性 B**：47 个 .md，架构/API 数据模型/安全/部署/测试/用户/原型/CHANGELOG 齐备，data-models、security-guidelines、ci-cd、testing、environments 与迁移脚本/中间件/工作流逐项核对基本准确；缺口是 GA4 新模块未入目录树（M10）、无现行 ADR（R5）、无 Firebase→Supabase 迁移记录。
- **一致性 D**：版本三方不一致（R4）、CHANGELOG 脱节（R4）、ADR 与实现相反（R5）、tasks/improvements 与代码矛盾（H15）、Firebase 残留（H14）、PR 模板 v3.5.0（M9）、记忆漂移（M10）。
- **质量 C+**：47 个 .md 相对链接扫描 0 断链（唯一命中是 PR 模板 `file:///` 绝对路径）；但必填字段缺失（M10）、重定向存根（M9）、中英不对称（M9）、样式产物链描述写反（R2）。

---

## ✅ 行动清单（按优先级排序）

| # | 行动 | 负责角色 | 紧急度 | 预期完成 |
|---|------|---------|--------|---------|
| 1 | 修 R1：`useSharedConfig` 延后到 `SyncProvider` rehydrate 完成后再解析 `?config=`，补集成测试 | 前端开发 + Tessa 补测 | P0 | 立即 |
| 2 | 修 R4：对齐 `package.json`/`package-lock.json`/`constants/app.ts` 与 23 份文档版本，补 `CHANGELOG [4.4.16]`（含 GA4 / vercel） | Docu / 维护者 | P0 | 1 天 |
| 3 | 决策 R2：样式路线 A（恢复源码式 Tailwind、删 34 分片）或 B（删 tailwind 配置与依赖、补 `bg-error`/`text-warning`、写明手写 CSS 契约） | Archi 出 ADR + 维护者拍板 | P0 | 3 天 |
| 4 | 修 R5：ADR-001 改「已废弃」+ 新增 002-zustand / 003-supabase，同步索引 | Docu | P0 | 2 天 |
| 5 | 修 H1 / H3：`onAuthStateChange` 回调 `setTimeout(0)` 延后；`saveConfiguration()` 返回结果对象，SummaryPanel 按返回值判定庆祝 | 前端开发 | P0 | 3 天 |
| 6 | 补 P0 测试：config-service 云端分支全量、auth.ts 已配置分支并纳入 coverage include、supabase-service 分支、use-shared-config hook | Tessa | P0 | 1-2 周 |
| 7 | 修正覆盖率口径：`src/lib` 改 `all: true`（排除纯数据），组件层分阶段纳入，清理 `coverage/` 与 `coverage-check/` 旧产物 | Tessa | P0 | 1 周 |
| 8 | 收敛 R3：抽 `src/lib/data/catalog.ts` 统一 id/价格/重量，删除四处重复定义，specs 类型单一化 | Archi 设计 + 开发 | P1 | 2 周 |
| 9 | 替换 H2 第三方生图端点：图片落 `public/`，同步清理 `remotePatterns` 与 CSP 白名单 | 前端开发 | P1 | 1 周 |
| 10 | 修 H4 / H5 / H6 / H7：请求超时、safeLocalStorage 逐方法保护、快照 zod 校验、生产错误文案收敛；CSP nonce 方案排期；缓存头只留 vercel.json；remotePatterns 精确化 | 前端开发 | P1 | 2 周 |
| 11 | 把 `check-lines.mjs` 接入 `npm run check`（先拆 5 个超限或写例外清单），并清理 M8 的无效补丁与原型残留 | 维护者 | P1 | 1 周 |
| 12 | i18n 治理（H8）：`t()` 改 `string` 返回 + `TranslationKey`、清 21 处 `as string`、清配置器硬编码中文、合并 schema/whimsy 平行字典 | 前端开发 | P1 | 2-3 周 |
| 13 | 依赖卫生（H13）：`sharp` 移 dependencies、`tailwind-merge` 降 `^2.5`、`@types/node` 降 `^20` + `engines`、CI 加 `permissions` 与 `npm audit` | 维护者 | P2 | 1 周 |
| 14 | 测试治理（M5-M7）：合并 config-store 测试并重置单例、组件行为测试（ShareModal/AuthModal/ComparePanel/Navbar/VersionHistory）、`vitest.setup.ts` 全局清理、pre-commit 加 typecheck、CI artifact `if: always()` | Tessa | P2 | 3 周 |
| 15 | 文档与台账（H14/H15/M9/M10）：清 Firebase 残留、tasks.md 归档、improvements 重写、MIGRATION 标注、补 GA4 目录树、统一版本口径 | Docu | P2 | 1-2 周 |
| 16 | 清理 H10 零使用基元与死类型（`ui/Modal.tsx`、`ConfigState`）、统一 toast 出口、`config-ui-store` 去 persist、ComparePanel 派生 memo | 前端开发 | P2 | 2 周 |

---

## ⚠️ 待完善 / 已知局限

- 仓库当前无 `node_modules`，按审查纪律未执行 `npm install` / 联网 / 构建 / `vitest` / `npm audit` / `tsc`；本报告所有结论为**静态审查**（真实读取文件 + 只读命令），覆盖率数字来自 2026-11-11 的旧快照，需依赖安装后重跑 `npm run test:coverage`、`npm run typecheck`、`npm run lint`、`npm run build` 校准。
- 审查期间仓库被**并行会话持续改写**：期间新增 `d6e8859`、`edd0530` 两次提交，工作区另有 9 份未提交的 docs 改动（`docs/PROJECT_GUIDELINES.md`、`docs/README.md`、`docs/api/supabase-api.md`、`docs/architecture/component-design.md`、`docs/architecture/component-patterns.md`、`docs/design/ui-design-system.md`、`docs/development/coding-standards.md`、`docs/prototype-guide.md`、`prototype/README.md`）。文档类行号以 2026-12-30 22:01 时点为准，整改前请先让并行会话收敛。
- 依赖漏洞（CVE）未做实际审计，仅指出 CI 缺 `npm audit` 与 ESLint 8 EOL。
- 安全审查限于仓库内代码与配置，未覆盖 Supabase 控制台实际策略、Vercel 环境变量与 DNS 配置。
- 未做运行时/浏览器级验证（无 E2E 环境），R1、H1、H2 等运行时缺陷由静态调用链推断，置信度高但建议以集成测试复现确认。

---

## 📚 数据来源 & 成员产出索引

- **Cody（代码审查师）** 原始产出：任务 #1 — 25 条问题（安全 / 错误处理 / 正确性 / 依赖 / 性能），含 `file:line` 证据；本报告采纳并合并为 R1、H1-H7、H13、M11、L2。
- **Archi（系统架构师）** 原始产出：任务 #2 — 17 条问题（S1-S3 / H1-H6 / M1-M6 / L1-L2），含样式分片与生成器实测、产品目录四处重复、i18n 双轨、UI 基元 0 引用统计；本报告采纳为 R2、R3、H8-H12、M1-M4、M8、L1。
- **Tessa（测试专家）** 原始产出：任务 #3 — 14 条问题（T-01~T-14）+ 静态统计（37 测试文件 / 140 用例 / 87 组件 / 7 组件测试）+ 旧覆盖率基线 + P0/P1/P2 补齐清单与示例用例；本报告采纳为 H-T 段、M5-M7、L7-L8。
- **Docu（技术文档师）** 原始产出：任务 #4 及补充 — 20+ 条问题 + 与 Archi 交叉复核的升级项（样式产物链升 🟠、i18n 文档夸大「编译期键校验」）；本报告采纳为 R4、R5、H14、H15、M9、M10、L3、L4、L6。
- **主理人复核**：实跑 `node scripts/check-lines.mjs` 确认 5 个文件超限；`grep bg-error|text-warning` 确认 0 命中；核对 `package.json` 4.4.15 vs `README.md:338` v4.4.16；核对 `use-shared-config.ts:41-63` / `SyncProvider.tsx:28-35` / `SummaryPanel.tsx:46-63` 代码属实；核对 `adr/001-signal-based-state.md:9,15` 属实。

---

> 本报告由工程保障团队 AI 协作生成，关键决策请由人类工程负责人复核。
