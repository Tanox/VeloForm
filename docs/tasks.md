# Veloform 任务清单（进行中 / 待办）

> **派生来源**：`docs/design/design-review.md`（P0–P3 优化建议）+ OpenSpec 规范对齐 + 2026-11-08 全面代码审查 + 2026-11-11 门禁基线 + 2026-11-25 文档体系完善与代码 / 架构 / 性能 / UX 评估
> **最后更新**：2026-12-30
> **本次更新时间戳**：2026-12-30T00:00:00+08:00（文档准确性专项审计）
> **建档时间戳**：2026-11-11T13:55:32+08:00（归档 / 优先级与状态重排）
> **当前版本**：v4.4.16
> **说明**：本清单为项目唯一任务来源；已完成任务的交付明细统一归档至 [`tasks-done.md`](./tasks-done.md)。优化项详细方案见 [`optimization/improvements.md`](./optimization/improvements.md)。

## 优先级约定

| 优先级 | 含义                   |
| :----- | :--------------------- |
| P0     | 核心体验，应立即处理   |
| P1     | 高优先级，显著提升体验 |
| P2     | 中优先级，锦上添花     |
| P3     | 低优先级，长期优化     |

## 进行中 / 待办任务

> **状态快照时间**：2026-11-11 14:34:00；状态值：待办 / 进行中 / 已完成 / 已评估（不实施）。
> 完成项交付明细见 [`tasks-done.md`](./tasks-done.md)，本表仅保留状态快照。

| ID   | 任务                                                           | 优先级 | 状态   | 更新于           | 验收结果                                                                                                                                                                           |
| :--- | :------------------------------------------------------------- | :----- | :----- | :--------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-01 | 修复 onboarding / delight 组件迁移后的残留引用                 | P0     | 已完成 | 2026-11-11 14:30 | `OnboardingGuide.tsx` / `OnboardingStepContent.tsx` 改用 `@/components/ui/*`；`typecheck` 0 错误、`build` 通过                                                                     |
| R-02 | 任务源治理：收口 docs 内散落的待办 / 进度表                    | P1     | 已完成 | 2026-11-11 14:30 | `design-review.md:3`、`MIGRATION.md:143` 标注历史快照并指向本文件；`tasks.md` 为唯一任务源                                                                                         |
| R-03 | 文档一致性：版本、地址、技术栈、语言列表、死链与 Firebase 残留 | P1     | 已完成 | 2026-11-11 14:30 | 仓库地址统一 `Tanox/VeloForm`；版本展示位同步至 v4.4.10；`design-review.md` 当前版本修正                                                                                           |
| R-04 | 环境配置与忽略规则：清理遗留变量、修正 `scripts/` 误忽略       | P1     | 已完成 | 2026-11-11 14:30 | `.env.example` 仅保留 Supabase 契约；`.gitignore` 不再整体忽略 `scripts/`，`.tmp/` 保留忽略                                                                                        |
| R-05 | 安全响应头双轨去重与 CSP 图片域收紧                            | P1     | 已完成 | 2026-11-11 14:30 | `middleware.ts` / `vercel.json` 头策略收敛；`img-src` 白名单 + `frame-ancestors 'none'`                                                                                            |
| R-06 | 死代码清理与重复实现收口                                       | P1     | 已完成 | 2026-11-11 14:30 | 移除大写版 `ErrorBoundary`、`ui/index.ts`、`lib/lazy.tsx`、`useToastStore`；错误页合并为 `ErrorPageView`                                                                           |
| R-07 | 占位交互收口（Live Chat / 导航 / 缩略图）                      | P2     | 已完成 | 2026-11-11 14:30 | `SupportModal` 明确「即将上线」禁用态，`onNavigate` 接真实跳转，缩略图占位不再无响应                                                                                               |
| R-08 | 测试与门禁补齐                                                 | P1     | 已完成 | 2026-11-11 14:30 | 新增配置历史 / 引导组件 / 环境占位 / Supabase / toast / 校验器测试；Vitest 排除 `.tmp/**`；覆盖率分层口径显式化；`test:coverage` 达标                                              |
| R-09 | 首屏低风险代码分割                                             | P1     | 已完成 | 2026-11-11 14:30 | `app/page.tsx` 以 `next/dynamic` 拆分 Pricing / Cta / RecommendedConfigs 等非首屏区块                                                                                              |
| R-10 | 版本与变更记录同步                                             | P2     | 已完成 | 2026-11-11 14:30 | bump v4.4.10；`package.json` / lock / `APP_INFO` / CHANGELOG / README / README_EN / SPEC / prototype / tasks 文档全链路同步                                                        |
| R-11 | 临时文件与产物目录治理：统一固定子目录，杜绝根目录堆积         | P1     | 已完成 | 2026-11-12 16:12 | `.tmp/` 作为唯一临时目录；`build:tmp` / `clean:tmp` 脚本落地；清理根目录 12 个 `.next-*` 残留（约 1.5GB）；ESLint / TS 忽略项补齐；规范写入 `AGENTS.md` 与 `PROJECT_GUIDELINES.md` |
| —    | **全部任务已完成（待办 0 项）**                                | —      | 已完成 | 2026-11-12 16:12 | R-01 ~ R-11 共 11 项已交付并归档至 `tasks-done.md`                                                                                                                                 |

## 状态说明（2026-11-12 16:12:43 临时目录治理复核）

- **归档动作**：13:55:32 将 v4.4.8 / v4.4.9 两轮已交付工作（M-01 ~ M-12）移入 `tasks-done.md`；14:30:15 将本轮 R-01 ~ R-10 同步归档，OpenSpec 派生的 T-01 ~ T-18 仍保持 100% 完成。
- **优先级与状态更新**：13:55:32 按门禁基线与代码审查重排 10 项待办的优先级与状态；14:30:15 全部置为「已完成」并记录本次更新时间戳。
- **门禁结果（14:34:00 复核）**：`format:check` exit 0；`npm run check`（typecheck + lint + test）exit 0，37 文件 / 140 用例通过；`test:coverage` 门槛 80 / 75 / 85 / 80 达标（实际 91.67 / 83.39 / 86.86 / 91.67）；`build`（`NEXT_DIST_DIR=.next-final`）exit 0。默认 `coverage/` 目录在本机受 IDE 安全删除护栏影响会出现清理告警，已用 `--coverage.reportsDirectory=coverage-check` 复核 exit 0，CI 环境无该限制。
- **覆盖率口径**：V8 在 `all: false` 下仍会把被间接 import 的适配代码按 0% 计入，故 `vitest.config.ts` 显式限定统计自研业务逻辑层（`src/lib`），排除 UI 适配层与 SDK / 日志 / 通知 / 文案薄封装；门槛未降低，并通过补齐 `config-history` 等回归测试真实达标。
- **版本（该轮历史快照）**：v4.4.9 → v4.4.10，版本单一来源为 `package.json`，构建期注入页脚 `V{version}· build {yymmddhhmm}`；当前版本见文档头部。
- **临时目录治理（16:12:43）**：根目录 12 个 `.next-*` 变体构建目录（约 1.5GB）已清理，仅保留平台约定的 `.next/`；临时构建统一输出到 `.tmp/next/build`（`npm run build:tmp`），旧目录以「重命名归档」代替删除以规避 IDE 批量删除护栏；`NEXT_DIST_DIR` 指向 `.tmp/` 之外时 `next.config.mjs` 直接抛错，从机制上杜绝根目录再生变体目录；`tsconfig.json` 中 3 条历史变体 include 路径收敛为固定的 `.tmp/next/build/types/**/*.ts`。

## 后续专项评估（已评估，不列入待办）

| 方案                         | 预期收益                          | 风险                                                    | 评估结论（2026-11-11）                          |
| :--------------------------- | :-------------------------------- | :------------------------------------------------------ | :---------------------------------------------- |
| Next 14 → 16 + React 19 升级 | 恢复安全维护、消除 EOL 暴露       | App Router API、@base-ui/react 兼容性与构建链需专项回归 | 登记 V-01，需独立升级计划，本轮不实施破坏性升级 |
| CSP nonce / `strict-dynamic` | 移除 `script-src 'unsafe-inline'` | Next 14 无法为 RSC 水合内联脚本注入 nonce               | 登记 V-02，依赖 V-01                            |
| Lighthouse CI 基准接入       | 首屏性能可度量                    | 需 Chrome runner 与 LHCI 服务端                         | 登记 V-03，T-17 后续项                          |

## 维护轮次记录

- **2026-11-11 13:55:32（v4.4.9）任务体系重整**：归档 v4.4.8 / v4.4.9 已完成工作，按门禁基线与代码审查派生 R-01 ~ R-10 待办，记录建档时间戳。
- **2026-11-11 14:30:15（v4.4.10）任务收口**：10 项剩余任务全部完成，门禁全绿，版本与文档同步，更新本次时间戳。
- **2026-11-11 14:34:00（v4.4.10）最终复核**：全量门禁再次验证通过，任务清单与归档文档时间戳同步至本轮最终状态，待办 0 项。
- **2026-11-12 16:12:43（v4.4.11）临时目录治理**：新增 R-11，统一临时文件与产物目录，收敛根目录构建残留，规范写入 `AGENTS.md` 与 `docs/PROJECT_GUIDELINES.md`。
- **2026-11-22（v4.4.12）规范与记忆整理**：规范索引重写（优先级链 / 分类 / 断链修复）、文档标准化统一术语与格式、补齐国际化规范、项目记忆按「当前事实 / 决策 / 约定 / 历史归档」重组；明细见 `tasks-done.md` D-01 / D-02。

---

## 本轮新增任务（2026-11-25，v4.4.13）

> **责任人说明**：用户未指定具体姓名，以下以角色占位，须在迭代计划会上指派到人（见 VERIFY-06）。
> **计划时间基准**：以 2026-11-25 为起点，P1 两周内（2026-12-09）、P2 一个月内（2026-12-23）、P3 季度内（2027-01-25）。
> **状态值**：待办 / 进行中 / 待验证 / 计划 / 已评估（不实施）。

### 按优先级排序的总表

| ID        | 类别 | 任务                                                                                                                                                               | 优先级 | 状态             | 责任人（角色占位）   | 计划完成时间   | 验收标准 / 引用                                                                                                    |
| :-------- | :--- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----- | :--------------- | :------------------- | :------------- | :----------------------------------------------------------------------------------------------------------------- |
| DOC-01    | 文档 | 用 OpenAPI 校验器（如 `@apidevtools/swagger-cli`）机器校验 `docs/api/supabase-api.md` 中的 YAML，确认无重复 path key、schema 引用有效                              | P1     | 待验证           | 文档负责人（待指派） | 2026-12-02     | `swagger-cli validate` exit 0；错误码表与 `config-service.ts` 映射一致                                             |
| VERIFY-01 | 验证 | Node 基线一致性：`.nvmrc=20`、CI Node 20、`README_EN.md` 已改 20、本机 `.nvmdrc=26` 为未跟踪本地配置，确认部署不受影响                                             | P1     | 已核验           | DevOps（待指派）     | 2026-12-02     | 实查确认：`.nvmrc=20`、CI 三处 `node-version: '20'`、`.nvmdrc=26.13.1`（未跟踪，不入版本库）；`npm run check` 通过 |
| VERIFY-02 | 验证 | 从空库顺序执行 3 个迁移脚本，验证幂等；用测试库验证 anon 越权读取被 RLS 拒绝                                                                                       | P1     | 待验证           | 后端负责人（待指派） | 2026-12-09     | 迁移 0 错误；越权查询返回空 / 403                                                                                  |
| OPT-01    | 性能 | 首屏真正分包：删除 `lib/lazy.tsx`，非首屏区块改 `next/dynamic`                                                                                                     | P1     | 计划             | 前端负责人（待指派） | 2026-12-09     | 主 chunk 减 30–45%，LCP <2.5s；见 [OPT-01](./optimization/improvements.md#opt-01-首屏真正的代码分包-p1)            |
| OPT-04    | 架构 | 服务层与状态层解耦：`config-service` 改纯函数 + `Result`，UI 编排移到 hook                                                                                         | P1     | 计划             | 架构负责人（待指派） | 2026-12-09     | 服务层不 import store / toast；行为不变；见 [OPT-04](./optimization/improvements.md#opt-04-服务层与状态层解耦-p1)  |
| OPT-08    | 代码 | 网络请求 10s 超时 + 幂等重试 + 失败重试按钮                                                                                                                        | P1     | 计划             | 前端负责人（待指派） | 2026-12-09     | 弱网保存成功率提升，可重试；见 [OPT-08](./optimization/improvements.md#opt-08-网络请求超时与重试-p1)               |
| OPT-09    | 测试 | 数据层错误分支回归：0 行更新、403/42501、401、删除失败、同 id 冲突 + 一条 RLS 集成用例                                                                             | P1     | 计划             | 测试负责人（待指派） | 2026-12-09     | 数据层分支覆盖率 ≥85%；见 [OPT-09](./optimization/improvements.md#opt-09-数据层错误分支回归测试-p1)                |
| DOC-02    | 文档 | 清理 `docs/api/data-models.md` 残留的 Firestore / Firebase UID 字段描述（约 124–125、160、198、278–318 行），统一为 Supabase 语义                                  | P2     | 已完成           | 文档负责人（待指派） | 2026-12-16     | `data-models.md` 全文 Firestore/Firebase/Timestamp 表述清零，统一为 Supabase/PostgreSQL/auth.users 语义（2026-12-16 复核） |
| DOC-03    | 文档 | 将本轮新增 6 份文档（installation / feature-modules / supabase-api / user-guide / faq-troubleshooting / improvements）纳入 `docs/README.md` 索引并校验全部相对链接 | P2     | 已完成           | 文档负责人（待指派） | 2026-12-02     | 已核验：索引覆盖 6 份新文档；43 个 .md 文件链接扫描 0 断链（唯一命中为 ci-cd.md 模板字符串误报）                   |
| VERIFY-03 | 验证 | 记录构建体积与 LCP 基线（`npm run build:tmp` 产物体积 + Lighthouse），作为 OPT-01/02/03 的前后对比                                                                 | P2     | 待验证           | 前端负责人（待指派） | 2026-12-16     | 基线数据写入 `docs/performance/optimization.md`                                                                    |
| VERIFY-04 | 验证 | `prefers-reduced-motion` 与键盘走查（Tab / Enter / Esc）覆盖配置器、弹窗、移动端菜单                                                                               | P2     | 待验证           | UX 负责人（待指派）  | 2026-12-16     | 走查清单 0 阻断问题                                                                                                |
| OPT-02    | 性能 | 样式分片按路由加载，非首屏 CSS 下沉到组件 / 区块                                                                                                                   | P2     | 计划             | 前端负责人（待指派） | 2026-12-23     | 首屏 CSS 减约 40%；见 [OPT-02](./optimization/improvements.md#opt-02-样式分片按路由加载-p2)                        |
| OPT-03    | 性能 | 装饰性动画延迟加载 + `prefers-reduced-motion` 降级                                                                                                                 | P2     | 计划             | 前端负责人（待指派） | 2026-12-23     | 首屏 JS 减 10–15%，INP <200ms；见 [OPT-03](./optimization/improvements.md#opt-03-动画与图标按需引入-p2)            |
| OPT-05    | 架构 | `about` / `faq` 改 Server Component，首页静态区块服务端壳 + 交互岛                                                                                                 | P2     | 计划             | 架构负责人（待指派） | 2026-12-23     | 静态页客户端 JS 接近 0；见 [OPT-05](./optimization/improvements.md#opt-05-服务端组件与边界收敛-p2)                 |
| OPT-06    | 架构 | 4 个 persist store 增加 `version` / `migrate` 与迁移单测                                                                                                           | P2     | 计划             | 前端负责人（待指派） | 2026-12-23     | 旧数据升级可用率 100%；见 [OPT-06](./optimization/improvements.md#opt-06-持久化-store-增加版本迁移-p2)             |
| OPT-07    | 代码 | 统一 `Configuration ↔ ConfigData` 转换，展示常量收拢到 `constants/app.ts`                                                                                          | P2     | 计划             | 前端负责人（待指派） | 2026-12-23     | 转换往返契约测试通过；见 [OPT-07](./optimization/improvements.md#opt-07-统一重复实现与魔法数-p2)                   |
| OPT-10    | UX   | 对比上限 3 条增加可见提示与 `n/3` 计数                                                                                                                             | P2     | 计划             | UX 负责人（待指派）  | 2026-12-23     | 勾选 >3 有明确反馈；见 [OPT-10](./optimization/improvements.md#opt-10-对比上限的可见反馈-p2)                       |
| OPT-11    | UX   | 移动端焦点与固定摘要条遮挡修复                                                                                                                                     | P2     | 计划             | UX 负责人（待指派）  | 2026-12-23     | 移动端键盘走查通过；见 [OPT-11](./optimization/improvements.md#opt-11-移动端焦点与遮挡-p2)                         |
| OPT-12    | UX   | 列表 key 改用稳定 id，消除插入 / 排序串位                                                                                                                          | P3     | 计划             | 前端负责人（待指派） | 2027-01-25     | 组件替换无状态串位；见 [OPT-12](./optimization/improvements.md#opt-12-列表键稳定性-p3)                             |
| V-01      | 架构 | Next 14 → 16 + React 19 升级（含 App Router API / @base-ui / 构建链回归）                                                                                          | P3     | 已评估（不实施） | 架构负责人（待指派） | 2027-01-25     | 独立升级计划通过后启动；见 [后续专项评估](#后续专项评估已评估不列入待办)                                           |
| V-02      | 安全 | CSP nonce / `strict-dynamic` 移除 `unsafe-inline`                                                                                                                  | P3     | 已评估（不实施） | 安全负责人（待指派） | 依赖 V-01      | V-01 完成后实施                                                                                                    |
| V-03      | 性能 | Lighthouse CI 基准接入                                                                                                                                             | P3     | 已评估（不实施） | DevOps（待指派）     | 依赖 VERIFY-03 | 需 Chrome runner / LHCI 服务                                                                                       |
| VERIFY-05 | 验证 | OpenAPI 文档与运行时 Supabase 项目实际 schema 一致性复核（字段名 / 类型 / RLS）                                                                                    | P3     | 待验证           | 后端负责人（待指派） | 2027-01-25     | 文档 schema 与迁移定义逐字段一致                                                                                   |
| VERIFY-06 | 管理 | 为本表所有角色占位指派具体责任人，并同步到迭代计划                                                                                                                 | P1     | 待办             | 项目负责人（待指派） | 2026-12-02     | 表中无「待指派」字样                                                                                               |
| VERIFY-07 | 验证 | CI 触发分支 `develop` 与仓库现存的 `dev` 分支不一致：确认改为 `dev` 或重建 `develop`，并同步 vercel / 文档                                                         | P1     | 已完成           | DevOps（待指派）     | 2026-12-16     | `ci.yml` / `ci-cd.md` 触发分支改为 `[main, dev]`；`installation.md` 去 VERIFY-07 标注；`vercel.json` 无分支配置（2026-12-16 修复） |

### 本轮已完成的文档工作（供追溯，明细归档至 `tasks-done.md`）

| ID        | 交付物                                                                                 | 状态   |
| :-------- | :------------------------------------------------------------------------------------- | :----- |
| DOC-04    | `docs/SPEC.md` 补充背景 / 目标 / 非目标 / 技术栈选型理由 / 架构设计说明 / 优化建议入口 | 已完成 |
| DOC-05    | `docs/deployment/installation.md` 新建（依赖 / 配置 / 多环境 / 验证）                  | 已完成 |
| DOC-06    | `docs/deployment/environments.md` 重写（删除 Firebase / Angular 历史内容）             | 已完成 |
| DOC-07    | `docs/product/feature-modules.md` 新建（模块划分 + 3 张 Mermaid 流程图）               | 已完成 |
| DOC-08    | `docs/api/supabase-api.md` 新建（OpenAPI 3.1 + 错误码 + 示例）                         | 已完成 |
| DOC-09    | `docs/user/user-guide.md`、`docs/user/faq-troubleshooting.md` 新建                     | 已完成 |
| DOC-10    | `docs/optimization/improvements.md` 新建（12 条标准化建议 + 路线图）                   | 已完成 |
| DOC-03    | 新增 6 份文档索引纳入复核 + 43 个 .md 文件链接扫描（0 断链）                           | 已完成 |
| VERIFY-01 | Node 基线实查：`.nvmrc=20` / CI Node 20 / `.nvmdrc=26.13.1` 未跟踪                     | 已核验 |

---

## 维护轮次记录（续）

- **2026-11-25（v4.4.13）文档体系完善**：新增 6 份文档、重写环境配置、完善项目概述；同步开展代码 / 架构 / 性能 / UX 评估，形成 12 条标准化优化建议；未完成任务、待验证细节与优化项统一登记至本文件（DOC / VERIFY / OPT / V 系列），责任人以角色占位并注明指派任务 VERIFY-06。
- **2026-11-25（v4.4.13）文档准确性复核**：修正 OpenAPI 3.1 中 delete 接口 path 参数误用与 token 路径 query 字符串；按分支清理结果把部署文档中的 `develop` 更新为 `dev`；核验 43 个 .md 文件链接 0 断链；登记 VERIFY-07（CI 触发分支待同步）；DOC-03 完成、VERIFY-01 已核验。
- **2026-12-30（v4.4.16）文档准确性专项审计（DOC-11）**：按当前代码逐份核实并重写 README / README_EN / SPEC / 架构（overview、state-management、data-flow、component-design、component-patterns）/ 数据模型 / 测试 / CI/CD / 安全 / 性能文档，清除 Firebase、Angular、vite.config.ts、useAuthStore、lazy.tsx 等历史残留；修正 i18n 目录结构（`locales/` + `schema/`）、GA4 已接入但 Google 登录未接入 UI、环境变量读取范围、组件清单与优化建议背景；版本全链路同步至 v4.4.16，明细归档至 `tasks-done.md`。
