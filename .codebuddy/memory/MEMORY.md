# Veloform 项目记忆

> 项目：Veloform（Next.js 14.2 + React 18 + TypeScript + Tailwind + Supabase + Zustand）
> 当前版本：v4.4.12（main，2026-11-22）
> 维护规则：写文档 / 提交前重查 `git status` + `git log` + `package.json` 版本（见 [conventions.md](./conventions.md)）

## 文件结构（按主题检索）

| 文件                               | 角色            | 内容                                                       |
| :--------------------------------- | :-------------- | :--------------------------------------------------------- |
| [MEMORY.md](./MEMORY.md)           | 当前事实 + 索引 | 截至当前版本的有效事实、主题速查、历史入口                 |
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
| 源码拆分     | 单源码文件 ≤200 行；文档 `.md` 不拆分                                                           | [conventions.md](./conventions.md)                           |
| DOM id       | 主要容器 / 关键元素 kebab-case 语义 id                                                          | [conventions.md](./conventions.md)                           |

---

## 当前事实（截至 v4.4.12）

### 架构与实现

- `[事实]` 字体走系统字体栈（`--font-display` / `--font-sans`），不依赖 `next/font/google`，离线 / CI 构建稳健。
- `[事实]` `src/app/styles/*.css` 是编译产物（含 `@layer`，无 `@tailwind`）；`postcss.config.mjs` 只启用 autoprefixer，恢复 Tailwind 插件会触发 `@layer` 无匹配指令错误。
- `[事实]` 超长源码分片：`globals.css` → `src/app/styles/*.css`（`scripts/split-styles.mjs`）；`prototype.html` → `prototype/{styles,parts,scripts}`（`scripts/split-prototype.mjs`），片段用同步 `document.write` 保证 `file://` 可用。
- `[事实]` 认证入口 `AuthModal` 提供登录 / 注册 / 登出，会话经 `subscribeToAuthChanges` 同步到 user-store；未登录保存降级为本地草稿并提示；RLS 要求 `auth.uid() = user_id`。
- `[事实]` 版本展示固定 `V{version}· build {yymmddhhmm}`（10 位），仅页脚 `#footer-version`，页眉 / 移动抽屉不得出现。

### 环境与工具

- `[事实]` 本机 Node 26.x；CI 配置曾为 Node 20，升级时须核对 `.nvmrc` / `.nvmdrc` 与 CI 一致性。
- `[事实]` `npm install` / `npm ci` 会触发 IDE Safe-Delete 批量删除护栏（node_modules ≥500 文件）；中断会留下残缺依赖并伪装成代码错误，不要反复重试或改写等效删除，构建验证优先交 CI。
- `[事实]` 长命令（tsc / lint / test / build）用后台 detached node 脚本 + `.tmp/*-out.txt` 轮询，前台常被跳过。
- `[历史]` package.json 的 UTF-8 BOM 曾导致 `next build` 报 `Unexpected token`（v4.4.1 已修复）；再现时优先排查 BOM。
- `[事实]` Next 14.2.35 的 `writeConfigurationDefaults` 用精确字符串匹配 tsconfig `include` 中的 distDir 路径，不匹配会自动追加——临时构建目录名必须固定为 `.tmp/next/build`。

### 版本与文档

- `[事实]` 唯一任务源 `docs/tasks.md`，完成明细归档 `docs/tasks-done.md`；规范索引 `docs/README.md`；仓库级约定 `AGENTS.md`。
- `[事实]` 规范文档在 `docs/`（`openspec/` 于 v4.4.7 合入并删除）；本轮 v4.4.12 重组记忆为四层结构。
- `[事实]` 每次修改至少 bump patch，同步展示位清单见 `AGENTS.md` 第 3 节；只更新被改文件的头注释，历史 CHANGELOG 不改。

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
