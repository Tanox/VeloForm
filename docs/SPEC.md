# Veloform 规范概览

> **路径**: `/docs/SPEC.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

本文档是 Veloform 项目规范体系的核心概览，提供项目背景与目标、技术栈、架构原则、目录结构和核心规范的快速参考。详细内容请访问 [规范文档索引](./README.md)。

Veloform 是一个本地化（`en` / `zh-CN` / `ja`）的自行车配置器，支持 **公路车**、**山地车** 和 **折叠车** 三类车型的自定义构建模拟，提供实时价格与重量计算、方案保存与对比、分享链接及登录后的云端同步。

- **生产地址**: `https://veloform.app`
- **代码仓库**: `https://github.com/Tanox/VeloForm`

### 项目背景

骑行者在组装或升级车辆时，需要在多个部件组合之间反复权衡成本、重量与兼容性。线下试装成本高、表格比价分散，缺少一个轻量、可分享的可视化配置工具。Veloform 以「无需注册即可完成一次完整配置模拟」为起点，逐步演进为支持云端同步与分享的在线工具。

### 项目目标

1. **低门槛**：游客无需注册即可选车、换件、算价、算重、本地保存与分享。
2. **口径一致**：价格 / 重量由 `src/lib/config-totals.ts` 唯一计算，避免多处口径漂移。
3. **可分享**：配置可编码进 URL（`?config=`），接收方打开即还原。
4. **可同步**：登录用户在多设备间同步自己的配置，他人不可越权访问（RLS）。
5. **可维护**：源码单文件 ≤200 行、分片可再生成、版本与文档单一来源。

### 非目标

- 不提供真实商品售卖、支付、库存或订单履约能力；展示价格为模拟值。
- 不提供后台管理端或管理员角色；组件目录以 `src/lib/data/` 静态只读数据为准。
- 不承诺完整离线使用；离线时仅保留已缓存的页面资源。

---

## 技术栈摘要

| 层级              | 技术                                 | 版本          |
| :---------------- | :----------------------------------- | :------------ |
| **框架**          | Next.js（App Router）                | 14.2.35       |
| **语言**          | React + TypeScript                   | ^18.2.0 / ^5  |
| **状态管理**      | Zustand + persist                    | ^4.5.0        |
| **数据校验**      | zod                                  | ^4.4.3        |
| **样式**          | Tailwind CSS + CSS 变量设计 token    | ^3.4.0        |
| **组件库**        | @base-ui/react（原语）+ 自研业务组件 | 1.9.0         |
| **主题 / 通知**   | next-themes / Sonner                 | ^0.2.1 / ^2.0.7 |
| **后端 / 数据库** | Supabase（Postgres / Auth / RLS）    | ^2.45.0       |
| **动画**          | Framer Motion                        | ^10.16.4      |
| **图标**          | Lucide React                         | ^0.294.0      |
| **测试**          | Vitest + Testing Library             | ^3.2.0 / ^14.2.0 |
| **部署**          | Vercel / EdgeOne Pages               | —             |

完整技术栈说明见 [架构概览](./architecture/overview.md)。

---

## 核心架构原则

1. **App Router 架构**：使用 Next.js 14 App Router 布局与路由约定；页面以客户端组件为主，服务端依赖由 Supabase 托管，项目无自建 API 路由
2. **单向数据流**：Zustand 原子选择器订阅，避免返回新对象引发全量重渲染
3. **响应式设计**：移动优先布局，摘要条固定底部
4. **组件化架构**：@base-ui/react 原语 + 自研业务组件，基础 UI 与业务组件分层
5. **服务层分离**：`supabase-service.ts`（数据层）与 `config-service.ts`（业务编排）分离，错误显式抛出/提示
6. **客户端安全**：客户端组件显式 `'use client'`，权限由 Supabase RLS 强制
7. **设计系统**：工业奢华极简风格，设计 token 由 `src/app/styles/tokens` 等分片统一管理

### 技术栈选型理由

| 选型                | 理由                                                                 | 换取的成本                                    |
| :------------------ | :------------------------------------------------------------------- | :-------------------------------------------- |
| Next.js App Router  | 文件路由、布局嵌套、Vercel 零配置部署；静态内容可直接 SSR            | 客户端组件边界需显式标注，构建依赖 Node 版本  |
| TypeScript strict   | 编译期拦截数据契约漂移，配合 `satisfies Translations` 保证三语键对齐 | 需维护类型定义与运行时字段一致                |
| Zustand             | 轻量、细粒度订阅、persist 中间件适合本地草稿与偏好                   | 持久化需显式版本迁移策略（见优化建议 OPT-06） |
| Supabase            | 免自建后端，PostgREST + Auth + RLS 直接支撑游客 / 登录双模式         | 浏览器直连 DB，安全依赖 RLS 正确性            |
| Tailwind + CSS 变量 | token 统一、响应式表达直接、与设计稿对齐                             | 超长样式需分片生成（已实现）                  |
| @base-ui/react      | 无样式原语，便于落地自定义设计系统                                   | 需自行补齐可访问性细节                        |
| zod                 | 保存前与分享链接均走同一套结构校验，阻断被污染数据入库              | 校验 schema 变更需同步三处调用                |

### 架构设计说明

系统由三层组成：**UI 层**（App Router 页面 + React 组件）→ **编排层**（Zustand stores + `config-service` / `config-sync` / `config-history` / `shareable-config`）→ **数据层**（`supabase-service` → PostgREST / Auth；`storage.ts` 封装的 localStorage 作为本地草稿与偏好）。客户端不直接拼接 SQL，所有云端读写经 supabase-js；权限在 RLS 强制，前端降级仅用于体验。详细的数据流与状态划分见 [数据流设计](./architecture/data-flow.md) 与 [状态管理](./architecture/state-management.md)。

## 优化建议与未来展望

当前版本仍存在可改进项（性能、架构、代码质量、UX），已按标准化格式（背景 / 实施方案 / 预期效果 / 优先级）汇总在 [优化建议与未来展望](./optimization/improvements.md)。未完成任务与待验证细节统一登记在 [任务清单](./tasks.md)。

详细架构设计见：

- [架构概览](./architecture/overview.md)
- [数据流设计](./architecture/data-flow.md)
- [组件设计规范](./architecture/component-design.md)
- [状态管理](./architecture/state-management.md)

---

## 目录结构

```
src/
├── app/                          # Next.js App Router 路由
│   ├── page.tsx                 # 首页/配置器
│   ├── layout.tsx               # 根布局（Providers / SyncProvider / Toaster / DelightLayer）
│   ├── providers.tsx            # 全局提供者（ThemeProvider + i18n 初始化 + ErrorBoundary）
│   ├── globals.css / whimsy.css # 全局样式入口与彩蛋样式
│   ├── styles/                  # split-styles 生成的分片（tokens / preflight / utilities / design-system）
│   ├── error.tsx / loading.tsx / not-found.tsx
│   ├── about/                   # 关于页面
│   ├── faq/                     # FAQ 页面
│   └── library/                 # 配置库页面（page / loading / error）
│
├── components/                   # UI 组件
│   ├── configurator/            # 配置器业务组件
│   │   ├── BikeTypeSelector.tsx / BuildList.tsx / BuildListItem.tsx
│   │   ├── build-list-data.ts / component-selector-logic.ts / recommended-config-data.ts
│   │   ├── ComponentSelector.tsx / ComponentSelectorItem.tsx
│   │   ├── ComponentDetailModal.tsx + ComponentDetail*.tsx 子组件
│   │   ├── CostBreakdownChart.tsx / RecommendedConfigs.tsx / RecommendedConfigCard.tsx
│   │   ├── ComparePanel.tsx / ComparePanelHeader.tsx / CompareTable.tsx / CompareActions.tsx
│   │   ├── ShareModal.tsx / VersionHistory.tsx
│   │   └── SummaryPanel.tsx + SummaryPanel.parts.tsx / SummaryPanel.actions.tsx
│   ├── delight/                 # DelightLayer.tsx / DelightToast.tsx（彩蛋与庆祝动效）
│   ├── layout/                  # Navbar（+ MobileMenu / NavLinks）、Footer、LanguageToggle、AuthModal、SyncProvider、ClientErrorBoundary
│   ├── onboarding/              # OnboardingGuide（+ StepContent / StepIndicator / onboarding-steps）
│   ├── sections/                # Hero / Features / Pricing / PlanCard / Cta
│   └── ui/                      # 基础 UI 组件（@base-ui/react 原语 + 自研适配）
│       ├── accordion, alert, alert-dialog, avatar, badge, button, card
│       ├── checkbox, dialog, dropdown-menu/, input, label, popover, progress
│       ├── radio-group, scroll-area, select/, separator, sheet, skeleton
│       ├── slider, sonner, switch, textarea, tooltip
│       ├── error-boundary.tsx, AsyncBoundary.tsx, ErrorPageView.tsx
│       └── LoadingScreen.tsx, SectionSkeleton.tsx, Modal.tsx, ThemeToggle.tsx
│
├── lib/                         # 核心功能
│   ├── i18n/                    # index.ts（store/t/持久化）+ en/zh-CN/ja.ts 聚合器 + locales/{en,zh-CN,ja}/* + schema/* + types.ts
│   ├── data/                    # component-details/（road / road-tires / mtb / fold）+ component-alternatives.ts
│   ├── constants/               # app.ts（常量与版本）/ defaults.ts（默认配置）/ index.ts
│   ├── stores/                  # config-store / config-ui-store / compare-store / user-store
│   ├── hooks/                   # useKeyboardShortcuts / use-shared-config / use-client-reduced-motion
│   ├── auth.ts / auth-validators.ts
│   ├── supabase.ts / supabase-service.ts
│   ├── config-service.ts / config-sync.ts / config-totals.ts / config-history.ts
│   ├── shareable-config.ts / recommended-configs.ts
│   ├── storage.ts / env.ts / version.ts / toast.ts / logger.ts / utils.ts / animation.ts / whimsy-copy.ts
│
├── types/                       # TypeScript 类型定义
│   └── index.ts
│
└── middleware.ts                # 安全响应头（CSP / HSTS / Permissions-Policy）
```

---

## 数据模型

### 核心实体

- **ConfigComponent** - 自行车组件（车架、传动、轮组等），含分类、价格、重量、品牌/型号、可选规格与图片
- **Configuration** - 用户保存的自行车构建配置，含组件列表、总价、总重量、时间戳
- **Supabase `configurations` / `components`** - 云端配置表与预留的组件目录表（公开只读）

完整数据模型定义见 [数据模型规范](./api/data-models.md)。

---

## API 接口

### Supabase 服务

项目无自建 HTTP API，均通过 `@supabase/supabase-js` 调用 Supabase 托管端点：

- `saveConfigurationToSupabase(config, userId?)` - 草稿 insert / 已有 uuid update（0 行视为失败并抛错）
- `loadConfigurationsFromSupabase(userId?)` - 获取当前用户配置列表（按 `updated_at` 倒序，错误向上抛出）
- `deleteConfigurationFromSupabase(configId, userId?)` - 删除配置（显式附加 owner 过滤）
- `config-service.ts`：`saveConfiguration()` / `deleteConfiguration(id)` / `generateShareableLink()` / `exportConfiguration()` 编排校验、降级与提示

完整契约见 [API 接口文档](./api/supabase-api.md) 与 [数据模型](./api/data-models.md)。

---

## 开发规范要点

### TypeScript

- 避免 `any`，使用明确类型
- 导出函数必须标注返回类型
- 使用类型推断保持代码简洁

### React / Next.js

- 客户端组件使用 `'use client'`
- 使用 Server Components 进行静态渲染
- 组件使用 Hooks 管理状态
- 使用 Framer Motion 处理动画（克制使用）
- 使用 @base-ui/react 作为无障碍组件原语

### 国际化 (i18n)

- 使用 `useTranslation()` Hook 获取翻译
- 支持 `en` / `zh-CN` / `ja` 三语切换（见 [国际化规范](./development/i18n-guidelines.md)）
- 翻译文件位于 `src/lib/i18n/`：聚合器 `en.ts` / `zh-CN.ts` / `ja.ts`，分片词条在 `locales/{en,zh-CN,ja}/*`，类型契约在 `schema/*.ts` 与 `types.ts`

### 样式

- 基础 UI 基于 @base-ui/react 原语自研，Tailwind CSS 工具类 + CSS 变量
- 遵循 4px 网格间距系统
- 使用 CSS 变量（HSL 格式）定义设计 tokens（`src/app/styles/tokens/`）
- 主题默认跟随系统（`next-themes` `system`），支持手动切换浅色 / 深色

完整开发规范见：

- [编码规范](./development/coding-standards.md)
- [测试规范](./development/testing.md)
- [组件模式](./architecture/component-patterns.md)

---

## 部署

- **平台**: Vercel / EdgeOne Pages
- **构建命令**: `npm run build`
- **输出目录**: `.next`
- **运行时**: Node.js 20（`.nvmrc` 与 CI 基线）
- **PWA**: 已移除（自 v4.4.2 弃用 next-pwa，不再提供离线能力）

完整部署指南见 [安装与部署指南](./deployment/installation.md) 与 [环境配置](./deployment/environments.md)。

---

## UI 组件清单

### 基础 UI 组件 (L1，`src/components/ui/`)

| 组件         | 文件                    | 说明                                  |
| ------------ | ----------------------- | ------------------------------------- |
| Button       | `button.tsx`            | 按钮（多 variant / size）             |
| Card         | `card.tsx`              | 卡片容器                              |
| Input        | `input.tsx`             | 文本输入框                            |
| Dialog       | `dialog.tsx`            | 模态对话框                            |
| AlertDialog  | `alert-dialog.tsx`      | 确认对话框                            |
| Select       | `select/`               | 下拉选择（Root/Trigger/Content/Item/Scroll） |
| DropdownMenu | `dropdown-menu/`        | 下拉菜单（Root/Content/Item/Sub/Checkbox/Radio） |
| Accordion    | `accordion.tsx`         | 手风琴折叠                            |
| Sheet        | `sheet.tsx`             | 侧边抽屉                              |
| Popover      | `popover.tsx`           | 弹出层                                |
| Tooltip      | `tooltip.tsx`           | 工具提示                              |
| Badge        | `badge.tsx`             | 徽章/标签                             |
| Avatar       | `avatar.tsx`            | 头像                                  |
| Progress     | `progress.tsx`          | 进度条                                |
| Skeleton     | `skeleton.tsx`          | 骨架屏                                |
| Slider       | `slider.tsx`            | 滑块                                  |
| Switch       | `switch.tsx`            | 开关                                  |
| Checkbox     | `checkbox.tsx`          | 复选框                                |
| RadioGroup   | `radio-group.tsx`       | 单选组                                |
| Label        | `label.tsx`             | 表单标签                              |
| Textarea     | `textarea.tsx`          | 多行文本                              |
| Separator    | `separator.tsx`         | 分隔线                                |
| ScrollArea   | `scroll-area.tsx`       | 滚动区域                              |
| Alert        | `alert.tsx`             | 警告提示                              |
| Sonner       | `sonner.tsx`            | Toast 主题适配                        |
| Modal        | `Modal.tsx`             | 通用模态框                            |
| ThemeToggle  | `ThemeToggle.tsx`       | 主题切换                              |
| SupportModal | `SupportModal.tsx`      | 帮助/支持                             |
| ErrorBoundary / AsyncBoundary | `error-boundary.tsx` / `AsyncBoundary.tsx` | 错误与异步边界 |

### 业务组件 (L3)

| 组件                 | 目录                         | 说明           |
| -------------------- | ---------------------------- | -------------- |
| BikeTypeSelector     | `components/configurator/`   | 自行车类型选择 |
| BuildList            | `components/configurator/`   | 配置清单       |
| ComponentSelector    | `components/configurator/`   | 组件选择器     |
| ComponentDetailModal | `components/configurator/`   | 组件详情模态框 |
| SummaryPanel         | `components/configurator/`   | 汇总面板       |
| ComparePanel         | `components/configurator/`   | 配置比较       |
| RecommendedConfigs   | `components/configurator/`   | 推荐配置       |
| ShareModal           | `components/configurator/`   | 分享模态框     |
| VersionHistory       | `components/configurator/`   | 版本历史       |
| CostBreakdownChart   | `components/configurator/`   | 成本分解图表   |

### 布局、区块与交互层

| 组件            | 目录                   | 说明                     |
| --------------- | ---------------------- | ------------------------ |
| Navbar          | `components/layout/`   | 顶部导航（含移动端菜单） |
| Footer          | `components/layout/`   | 页脚（含 `#footer-version`） |
| LanguageToggle  | `components/layout/`   | 语言切换                 |
| AuthModal       | `components/layout/`   | 登录 / 注册 / 登出弹窗   |
| SyncProvider    | `components/layout/`   | 认证订阅与云端配置合并   |
| Hero / Features / Pricing / PlanCard / Cta | `components/sections/` | 首页区块 |
| OnboardingGuide | `components/onboarding/` | 新手引导                 |
| DelightLayer / DelightToast | `components/delight/` | 彩蛋与庆祝动效   |

---

## 设计系统

Veloform 采用**工业奢华**设计哲学：

- **色彩**: 烧锡色 (Burnt Sienna `hsl(16 78% 56%)`) 单一品牌色；默认跟随系统主题，可切换深浅色
- **字体**: SF Pro 系统字体栈（`--font-display` / `--font-sans`，不依赖外部字体下载）
- **间距**: 4px 网格系统
- **圆角**: 8px-24px 层级
- **动效**: 150-300ms 克制动效，尊重 prefers-reduced-motion

详见：

- [prototype/design-system-spec.md](../prototype/design-system-spec.md)
- [docs/design/ui-design-system.md](./design/ui-design-system.md)
- [设计审查与优化建议](./design/design-review.md)

---

## 文档导航

### 完整规范体系

| 分类     | 文档                                                                                                                                                                                                                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **架构** | [概览](./architecture/overview.md) · [数据流](./architecture/data-flow.md) · [组件设计](./architecture/component-design.md) · [组件模式](./architecture/component-patterns.md) · [状态管理](./architecture/state-management.md) |
| **API**  | [API 契约](./api/supabase-api.md) · [数据模型](./api/data-models.md)                                                                                                                                                            |
| **设计** | [UI设计系统](./design/ui-design-system.md) · [设计审查](./design/design-review.md)                                                                                                                                              |
| **开发** | [编码规范](./development/coding-standards.md) · [测试](./development/testing.md) · [国际化](./development/i18n-guidelines.md)                                                                                                   |
| **部署** | [安装与部署](./deployment/installation.md) · [环境配置](./deployment/environments.md) · [CI/CD](./development/ci-cd.md)                                                                                                        |
| **性能** | [性能优化](./performance/optimization.md)                                                                                                                                                                                       |
| **安全** | [安全指南](./security/security-guidelines.md)                                                                                                                                                                                   |

### 相关文档

- **[docs/README.md](./README.md)** - 规范索引入口
- **[prototype/README.md](../prototype/README.md)** - 原型设计参考
- **[README.md](../README.md)** - 项目概述
- **[CHANGELOG.md](../CHANGELOG.md)** - 版本历史

---

## 版本历史

| 规范版本 | 项目版本 | 更新日期   | 说明                                                                                                                                              |
| -------- | -------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| v4.4.16  | 4.4.16   | 2026-12-30 | 文档准确性审计：修正 README / 架构 / API / 数据模型 / 部署 / 用户文档与当前实现的不一致；重写状态管理、数据流、测试、CI/CD、安全与性能文档          |
| v4.4.15  | 4.4.15   | 2026-12-16 | CI 触发分支改为 `dev`；数据模型文档统一为 Supabase 语义；VERIFY-07 / DOC-02 收口                                                                   |
| v4.4.14  | 4.4.14   | 2026-11-25 | 使用说明补操作步骤与 FAQ；变更记录按类型速查；项目记忆补架构 / 限制 / 待办                                                                        |
| v4.4.13  | 4.4.13   | 2026-11-25 | 六大文档模块落地；OpenAPI 3.1 契约；12 条标准化优化建议；登记 CI 分支同步待验证                                                                   |
| v4.4.12  | 4.4.12   | 2026-11-22 | 规范体系整理：统一术语与格式、新增规范优先级链与 i18n 规范、修复断链、记忆文档按主题分层归档                                                      |
| v4.4.11  | 4.4.11   | 2026-11-12 | 临时文件与产物目录治理：`.tmp/` 作为唯一临时目录、临时构建固定 `.tmp/next/build`、清理根目录 `.next-*` 变体残留、门禁忽略项补齐                   |
| v4.4.10  | 4.4.10   | 2026-11-11 | 任务体系重整、门禁与覆盖率口径修复、组件回归测试、onboarding 迁移与存储降级、占位交互收口                                                         |
| v4.4.9   | 4.4.9    | 2026-11-10 | 认证入口与云端同步合并、分享链路闭环、SQL 幂等与字段精度、超长源码拆分、页脚版本与门禁治理                                                        |
| v4.4.8   | 4.4.8    | 2026-11-10 | 修复云端保存静默失败与分享链接编码、RLS 迁移幂等、推荐配置总价派生、原型 id 规范化                                                                |
| v4.4.7   | 4.4.7    | 2026-10-14 | openspec 规范文档合入 docs/ 并统一交叉引用                                                                                                        |
| v4.4.6   | 4.4.6    | 2026-10-14 | 修复新建配置无法写入 Supabase 的 bug、升级 next 至 14.2.35、auth 增加输入校验、清理 PWA 残留、拆分超 200 行组件                                   |
| v4.4.5   | 4.4.5    | 2026-10-14 | 派生自 OpenSpec：新增日语（ja）语言包，i18n 扩展至三语；修正 app.ts 展示版本漂移                                                                  |
| v4.4.4   | 4.4.4    | 2026-10-14 | 新增 CI 回归门禁（lint/test/build 工作流），推进 T-17；评估 T-18 虚拟化（当前规模无需）                                                           |
| v4.4.3   | 4.4.3    | 2026-10-14 | 派生自 OpenSpec 的新增：完成度指示器、全局快捷键、移动端摘要条、Toast 增强、滑动切换车型、智能推荐、配置版本历史；对齐安全/性能规范技术栈         |
| v4.4.2   | 4.4.2    | 2026-08-12 | 修复 supabase 保存逻辑误判、移除死依赖 next-pwa、同步文档版本与 Vitest 版本、修正 vitest 池为 forks                                               |
| v4.4.1   | 4.4.1    | 2026-08-09 | 修复 CSP 头、优化静态生成、i18n 补全、测试与类型稳定                                                                                              |
| v4.4.0   | 4.4.0    | 2026-08-02 | 安全加固（保存校验/移除 unsafe-eval）、storage/supabase-service 测试、动画常量统一、删死代码                                                      |
| v4.3.1   | 4.3.1    | 2026-08-02 | UI 修复：ComparePanel 遮挡、Hero 溢出、ShareModal 滚动、对比度、骨架屏                                                                            |
| v4.3.0   | 4.3.0    | 2026-08-01 | 删除废弃 store 兼容层、修复持久化与定时器、i18n 补全、容器语义化 id、测试补齐                                                                     |
| v4.2.2   | 4.2.2    | 2026-07-30 | 测试运行器修复、persist 持久化鲁棒性、版本号统一至 v4.2.2                                                                                         |
| v4.2.1   | 4.2.1    | 2026-07-28 | 工业奢华设计系统完善、DelightLayer微交互、@base-ui/react集成                                                                                      |
| v4.2.0   | 4.2.0    | 2026-07-17 | 工业奢华风格、烧锡色品牌、SF Pro字体、深浅双模式                                                                                                  |
| v4.1.0   | 4.1.0    | 2026-07-10 | 极简主义重构、色彩克制、统一圆角、shadcn/ui完全对齐                                                                                               |
| v4.0.0   | 4.0.0    | 2026-07-05 | 极简主义初始版本、代码对齐、文档统一                                                                                                              |
| v3.8.0   | 3.8.0    | 2026-06-17 | 原型对齐、Supabase迁移、品牌渐变Button                                                                                                            |
| v3.7.0   | 3.7.0    | 2026-06-14 | 交互标准完善、空状态设计、错误处理                                                                                                                |
| v3.6.1   | 3.6.0    | 2026-06-04 | 组件文档对齐代码、版本号统一、完善Button/Card/Footer                                                                                              |
| v3.6.0   | 3.6.0    | 2026-06-04 | 完善规范文档体系、shadcn/ui集成、视觉效果规范                                                                                                     |
| v3.5.0   | 3.5.0    | 2026-06-03 | 新增页脚组件、深色/浅色主题切换、完整主题系统                                                                                                     |
| v3.4.1   | 3.4.0    | 2026-05-26 | 迁移至Next.js、添加i18n、错误边界、项目重构                                                                                                       |
| v3.3.0   | 3.3.0    | 2026-05-11 | Feature-Based分层架构、修复UI Bug                                                                                                                 |
| v3.2.0   | 3.2.0    | 2026-05-01 | 组件编辑模态框、路由系统、通知系统                                                                                                                |

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
