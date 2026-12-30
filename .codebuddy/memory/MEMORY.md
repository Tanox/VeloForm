# Veloform 项目记忆

> 项目：Veloform（Next.js 14.2 + React 18 + TypeScript + Tailwind + Supabase + Zustand）
> 当前版本：v4.4.16（main，2026-12-30）
> 维护规则：写文档 / 提交前重查 `git status` + `git log` + `package.json` 版本（见 [conventions.md](./conventions.md)）

## 文件结构（按主题检索）

| 文件                               | 角色            | 内容                                                       |
| :--------------------------------- | :-------------- | :--------------------------------------------------------- |
| [MEMORY.md](./MEMORY.md)           | 当前事实 + 索引 | 截至当前版本的有效事实、主题速查、限制与待办入口           |
| [decisions.md](./decisions.md)     | 核心决策        | 架构 / 版本 / 构建 / i18n / 测试等决策的背景、结论、有效期 |
| [conventions.md](./conventions.md) | 外部与项目约定  | 用户全局规则、仓库级强制约定的来源与适用范围               |
| [archive/](./archive/)             | 历史日志        | 2026-08-01 / 08-02 / 08-09 / 10-14 原始会话记录，仅作追溯  |

## 时效性与可信度标记

| 标记     | 含义                          | 使用规则                                   |
| :------- | :---------------------------- | :----------------------------------------- |
| `[事实]` | 可由代码 / git / 配置直接验证 | 仍须按当前版本复核，过期即更新             |
| `[决策]` | 经确认的设计或流程选择        | 标注生效版本；被新决策取代时标记「已废止」 |
| `[约定]` | 用户全局规则或仓库强制约定    | 长期有效，不随版本变化                     |
| `[历史]` | 特定版本时的快照或推断        | 不得作为当前实现依据；引用前核对现状       |

---

## 快速检索（当前结论）

| 主题         | 当前结论                                                                                        | 详情                                                         |
| :----------- | :---------------------------------------------------------------------------------------------- | :----------------------------------------------------------- |
| 版本单一来源 | `package.json` → `next.config.mjs` 注入 → `src/lib/version.ts` → 页脚 `#footer-version`         | [decisions.md#版本治理](./decisions.md#版本治理)             |
| 临时文件     | `.tmp/` 为唯一临时目录；构建固定 `.tmp/next/build`；`npm run clean:tmp` 回收                    | [decisions.md#临时文件与构建](./decisions.md#临时文件与构建) |
| i18n         | `en / zh-CN / ja` 三语，`satisfies Translations`，偏好存 localStorage 并做枚举校验              | [decisions.md#国际化](./decisions.md#国际化)                 |
| 云端同步     | `SyncProvider` + `mergeConfigurations` 按 `updatedAt` 合并；本地草稿不丢；失败保持本地          | [decisions.md#数据与同步](./decisions.md#数据与同步)         |
| 分享         | `encodeURIComponent(base64)` 生成；`use-shared-config.ts` 解析 + zod 校验 + 保留其它 query/hash | [decisions.md#数据与同步](./decisions.md#数据与同步)         |
| 样式构建     | `src/app/styles/*.css` 为编译产物，改动后跑 `npm run split:styles`                              | [decisions.md#架构与样式](./decisions.md#架构与样式)         |
| 测试         | Vitest 3.x，`pool: forks`（Windows）；`coverage.include/exclude` 显式口径                       | [decisions.md#测试与门禁](./decisions.md#测试与门禁)         |
| 使用说明     | README 含安装 / 操作步骤 / FAQ 速查；详细版在 `docs/user/` 与 `docs/deployment/`                | [README.md](../../README.md)                                 |
| 变更记录     | CHANGELOG 按版本记录，顶部附「新增 / 修改 / 修复」速查                                          | [CHANGELOG.md](../../CHANGELOG.md)                           |

---

## 架构说明

- `[事实]` **渲染与路由**：Next.js 14 App Router；`app/layout.tsx` 提供全局 Provider（SyncProvider / ThemeProvider / i18n）；除 layout 外主要页面为客户端组件（`src/app/**/page.tsx`），服务端依赖由 Supabase 托管，项目**无自建 API 路由**。
- `[事实]` **UI 层**：`components/ui/` 基础组件（kebab-case）、`components/configurator/` 业务组件（PascalCase）、`components/layout/` 与 `components/sections/` 布局/区块；动画用 Framer Motion，图标用 Lucide React。
- `[事实]` **状态层**：Zustand 4 个 persist store —— `config`（当前配置）、`compare`（配置库 / 对比）、`user`（userId）、`config-ui`（瞬时 UI 状态，`partialize: () => ({})` 不落盘）；新手引导已读标记为独立 localStorage 键 `veloform_onboarding_v2`（不是 persist store）；消费方使用原子选择器订阅，避免返回新对象引发全量重渲染。
- `[事实]` **服务与数据层**：`lib/config-service.ts` 编排校验 / 降级 / 错误提示；`lib/supabase-service.ts` 封装 PostgREST CRUD（错误显式抛出，0 行影响视为失败）；`lib/config-sync.ts` 负责按 `updatedAt` 合并；`lib/shareable-config.ts` 负责编码 / zod 校验；权限由 Supabase RLS 强制执行。
- `[事实]` **样式与构建**：Tailwind 3 + CSS 变量设计 token；`globals.css` 与 `prototype.html` 为入口，分片由 `scripts/split-styles.mjs` / `split-prototype.mjs` 幂等生成。
- **详细文档**：[架构概览](../../docs/architecture/overview.md) · [数据流设计](../../docs/architecture/data-flow.md) · [状态管理](../../docs/architecture/state-management.md) · [组件模式](../../docs/architecture/component-patterns.md)。

---

## 当前事实（截至 v4.4.16）

- `[事实]` 字体走系统字体栈（`--font-display` / `--font-sans`），不依赖 `next/font/google`，离线 / CI 构建稳健。
- `[事实]` `postcss.config.mjs` 只启用 autoprefixer，恢复 Tailwind 插件会触发 `@layer` 无匹配指令错误。
- `[事实]` 认证入口 `AuthModal` 提供邮箱 / 密码登录、注册、登出，会话经 `subscribeToAuthChanges` 同步到 user-store；`loginWithGoogle` 已导出但界面未接入 Google 登录；未登录保存降级为本地草稿并提示。
- `[事实]` GA4 已接入：`src/components/google-analytics.tsx` 读取 `NEXT_PUBLIC_GA_MEASUREMENT_ID`，仅在 `NODE_ENV === 'production'` 且格式匹配 `^G-[A-Z0-9-]+$` 时加载；`src/middleware.ts` 的 CSP 已放行 googletagmanager / google-analytics 域。
- `[事实]` 版本展示固定 `V{version}· build {yymmddhhmm}`（10 位），仅页脚 `#footer-version`，页眉 / 移动抽屉不得出现。
- `[事实]` 环境基线：`.nvmrc=20`、CI 三处 `node-version: '20'`；本机 `.nvmdrc=26.13.1` 为未跟踪文件，不入版本库（VERIFY-01 已核验）。
- `[事实]` `npm install` / `npm ci` 会触发 IDE Safe-Delete 批量删除护栏（node_modules ≥500 文件）；中断会留下残缺依赖，不要反复重试或改写等效删除，构建验证优先交 CI。
- `[事实]` 唯一任务源 `docs/tasks.md`，完成明细归档 `docs/tasks-done.md`；规范索引 `docs/README.md`；仓库级约定 `AGENTS.md`。
- `[事实]` 仓库仅保留 `main` / `dev` 两个分支（本地与远程）；合并历史中含 4 个以 main 实现为准的 merge commit。

---

## 已知限制

| 限制           | 说明                                                                      | 关联                                                                             |
| :------------- | :------------------------------------------------------------------------ | :------------------------------------------------------------------------------- |
| 无自建后端 API | 所有服务端能力通过 supabase-js 调用 Supabase 托管 API；无 `app/api/` 路由 | [API 契约](../../docs/api/supabase-api.md)                                       |
| 不支持完整离线 | 页面与云端功能需网络，仅已缓存资源可用                                    | [FAQ](../../docs/user/faq-troubleshooting.md)                                    |
| 游客无云端权限 | 游客仅本地草稿；RLS 拒绝匿名写入，前端降级仅为体验优化                    | [用户指南](../../docs/user/user-guide.md)                                        |
| 规模上限       | 配置库对比最多 3 条（超出静默忽略，见 OPT-10）；本地快照最多 10 条        | [优化建议](../../docs/optimization/improvements.md#opt-10-对比上限的可见反馈-p2) |
| 价格为模拟值   | 不构成购买报价，无支付 / 库存 / 订单能力                                  | [SPEC 非目标](../../docs/SPEC.md#非目标)                                         |
| Next 14 已 EOL | 安全维护终止；升级 Next 16 / React 19 为 P3 独立计划，需专项回归          | V-01（见 tasks.md）                                                              |
| 本机工具护栏   | Safe-Delete 拦截 `.next` 批量删除；长命令需后台执行 + 轮询输出            | [AGENTS.md](../../AGENTS.md)                                                     |
| Google 登录未接入 | `loginWithGoogle` 已导出但 `AuthModal` 仅支持邮箱 / 密码              | [安全指南](../../docs/security/security-guidelines.md)                           |

---

## 后续待办

> 完整清单、责任角色与计划时间见 [docs/tasks.md](../../docs/tasks.md)；方案细节见 [优化建议](../../docs/optimization/improvements.md)。

| 优先级 | 任务                                                                                                        | 计划完成      |
| :----- | :---------------------------------------------------------------------------------------------------------- | :------------ |
| P1     | VERIFY-06：为所有角色占位指派具体责任人                                                                     | 2026-12-02    |
| P1     | DOC-01：用 OpenAPI 校验器机器校验接口契约                                                                   | 2026-12-02    |
| P1     | VERIFY-02：空库顺序执行 3 个迁移 + RLS 越权验证                                                             | 2026-12-09    |
| P1     | OPT-01 / 04 / 08 / 09：真分包、服务层解耦、超时重试、数据层回归测试                                         | 2026-12-09    |
| P2     | VERIFY-03 / 04：性能基线、键盘与动效走查                                                                    | 2026-12-16    |
| P2     | OPT-02 / 03 / 05 / 06 / 07 / 10 / 11：样式路由化、动画降级、Server Component、store 迁移、契约统一、UX 修复 | 2026-12-23    |
| P3     | OPT-12 / V-01 / V-02 / V-03 / VERIFY-05：列表 key、框架升级、CSP nonce、Lighthouse CI、schema 复核          | 2027-01-25 起 |

---

## 历史日志索引（仅追溯）

| 日期       | 对应版本        | 文件                                             | 注意事项                                                            |
| :--------- | :-------------- | :----------------------------------------------- | :------------------------------------------------------------------ |
| 2026-08-01 | v4.3.0          | [archive/2026-08-01.md](./archive/2026-08-01.md) | store 迁移、i18n、语义 id；含当时会话过程记录                       |
| 2026-08-02 | v4.3.1 / v4.4.0 | [archive/2026-08-02.md](./archive/2026-08-02.md) | UI 修复与安全加固；测试环境故障描述已过时                           |
| 2026-08-09 | v4.4.1          | [archive/2026-08-09.md](./archive/2026-08-09.md) | BOM / 字体 / 测试框架；`pool: threads` 结论**已废止**，现为 `forks` |
| 2026-10-14 | v4.4.7          | [archive/2026-10-14.md](./archive/2026-10-14.md) | `openspec/` → `docs/` 迁移；当时路径描述仅截至 v4.4.7               |

> 历史日志中的 `openspec/` 路径、`pool: threads`、两语言词条、测试通过数量均为当时快照，已被后续决策取代。

---

## 与规范文档的关系

- 仓库协作约定：[AGENTS.md](../../AGENTS.md)（临时目录、门禁忽略、版本同步、提交协作）。
- 规范入口：[docs/README.md](../../docs/README.md)（分类索引 + 优先级链 + 冲突处理）。
- 文档格式：[docs/规范标准化.md](../../docs/规范标准化.md)（术语、头尾模板、命名）。
- 冲突处理：规范或记忆与当前代码 / 构建结果不一致时，以可验证事实为准，并将修订登记到 `docs/tasks.md`。
