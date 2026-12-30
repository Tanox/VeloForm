# Veloform 架构概览

> **路径**: `/docs/architecture/overview.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 项目概述

Veloform 是一个本地化（`en` / `zh-CN` / `ja` 三语）、高性能的自行车配置器，专为骑行者设计，支持 **公路车**、**山地车** 和 **折叠车** 三类车型的自定义构建模拟。具备实时价格和重量计算、Supabase 后端同步，采用工业奢华极简设计风格。

- **生产地址**: `https://veloform.app`
- **代码仓库**: `https://github.com/Tanox/VeloForm`

---

## 技术栈

| 层级              | 技术                                  | 版本             |
| :---------------- | :------------------------------------ | :--------------- |
| **框架**          | Next.js（App Router）                 | 14.2.35          |
| **UI 库**         | React                                 | ^18.2.0          |
| **语言**          | TypeScript                            | ^5               |
| **样式**          | Tailwind CSS（Mobile-first）+ CSS 变量 | ^3.4.0           |
| **组件系统**      | @base-ui/react + 自研 UI 适配         | 1.9.0            |
| **状态管理**      | Zustand + persist                     | ^4.5.0           |
| **数据校验**      | zod                                   | ^4.4.3           |
| **后端 / 数据库** | Supabase（PostgreSQL）+ RLS           | ^2.45.0          |
| **认证**          | Supabase Auth（邮箱密码）             | ^2.45.0          |
| **动画**          | Framer Motion                         | ^10.16.4         |
| **图标**          | Lucide React                          | ^0.294.0         |
| **主题 / 通知**   | next-themes / Sonner                  | ^0.2.1 / ^2.0.7  |
| **代码检查**      | ESLint + Prettier                     | ^8 / ^3.2.0      |
| **测试**          | Vitest + Testing Library              | ^3.2.0 / ^14.2.0 |
| **部署**          | Vercel                                | —                |
| **国际化**        | `en` / `zh-CN` / `ja` 三语            | —                |

---

## 核心架构原则

### 1. App Router 与客户端组件边界

项目使用 Next.js 14 App Router。`src/app/layout.tsx` 为服务端根布局，挂载 `Providers`（`ThemeProvider` + `useI18nInit` + `ErrorBoundary`）、`TooltipProvider`、`ClientErrorBoundary`、`SyncProvider`、`DelightLayer` 与 `Toaster`。业务页面（`page.tsx`、`library/page.tsx` 等）为客户端组件（`'use client'`），数据来自 `src/lib/data/` 静态模块与 Supabase 客户端调用；项目**无自建 API 路由**（`src/app/` 下无 `route.ts`）。

### 2. Zustand 状态管理

Store 按职责拆分为四个（均使用 `persist` + `skipHydration`，由 `SyncProvider` 在客户端 hydration 后统一 `rehydrate`）：

| Store             | 文件                             | 持久化 key                    | 职责                                               |
| :---------------- | :------------------------------- | :---------------------------- | :------------------------------------------------- |
| `useConfigStore`  | `src/lib/stores/config-store.ts` | `veloform-config-storage`     | 当前车型、组件列表、configId、自定义名称、算价算重 |
| `useCompareStore` | `src/lib/stores/compare-store.ts`| `veloform-compare-storage`    | 配置库 `myConfigs`、对比选择 `comparingConfigIds`（最多 3 条） |
| `useUserStore`    | `src/lib/stores/user-store.ts`   | `veloform-user-storage`       | 登录用户 `userId`                                  |
| `useConfigUIStore` | `src/lib/stores/config-ui-store.ts` | `veloform-config-ui-storage` | 选择器开关、编辑中组件、保存中标记（`partialize: () => ({})`，不持久化瞬时状态） |

组件通过导出的原子选择器（如 `useComponents`、`useTotalCost`、`useMyConfigs`）订阅状态，避免返回新对象导致全量重渲染。详见 [状态管理](./state-management.md)。

### 3. 服务与数据层

- `src/lib/supabase.ts`：`isSupabaseConfigured()` 同时校验 URL 与 anon key（拒绝 `YOUR_*` 占位值），`getSupabaseClient()` 未配置时返回 `null`，客户端降级为纯本地模式。
- `src/lib/supabase-service.ts`：`configurations` 表 CRUD。草稿（id 为空或 `local_` 前缀）走 insert，已有 uuid 走 update；错误显式抛出，update 受影响 0 行视为失败。
- `src/lib/config-service.ts`：保存 / 删除 / 分享 / 导出编排。保存前用 zod schema 校验，模块级 in-flight 锁防止并发重复 insert，按错误码（`42501` / `PGRST301` 等）给出 toast 提示并把结果写入 `compareStore`。
- `src/lib/config-sync.ts`：`mergeConfigurations(local, remote)` 按 `updatedAt` 取较新者，本地独有草稿始终保留。
- `src/lib/config-totals.ts`：价格与重量唯一计算口径，`estimatedWeight = (BASE_WEIGHTS[type] + Σ weight) / 1000`。
- `src/lib/shareable-config.ts`：分享配置的 zod 白名单校验、UTF-8 base64 编解码与长度限制（10000 字符）。
- `src/lib/config-history.ts`：本地配置快照，localStorage key `veloform-config-history`，最多 10 条。
- `src/lib/storage.ts`：`safeLocalStorage()` / `safeJSONStorage()`，SSR、测试或隐私模式下退化为内存存储。

### 4. 组件设计原则

- 基础 UI 位于 `src/components/ui/`（kebab-case，基于 @base-ui/react 原语）；业务组件位于 `configurator/`、`layout/`、`sections/`、`onboarding/`、`delight/`（PascalCase 文件名，导出统一 PascalCase）。
- 选择头部组件超过 200 行时按职责拆分子文件（如 `SummaryPanel.parts.tsx`、`ComponentDetail*.tsx`、`DropdownMenu` 子组件）。
- 遵循 4px 网格系统与 CSS 变量设计 token。
- 首页非首屏区块通过 `next/dynamic` 按需加载。

---

## 目录结构

```
src/
├── app/                           # Next.js App Router
│   ├── page.tsx                   # 首页/配置器（客户端）
│   ├── layout.tsx                 # 根布局（Provider 组装）
│   ├── providers.tsx              # ThemeProvider + i18n 初始化 + ErrorBoundary
│   ├── globals.css / whimsy.css   # 全局样式入口
│   ├── styles/                    # split-styles 生成的分片（tokens / preflight / utilities / design-system）
│   ├── error.tsx / loading.tsx / not-found.tsx
│   ├── about/                     # 关于页
│   ├── faq/                       # FAQ 页
│   └── library/                   # 配置库页（page / loading / error）
│
├── components/                    # React 组件
│   ├── configurator/              # 配置器业务组件（BuildList、ComponentSelector、SummaryPanel、ComparePanel、ShareModal、VersionHistory 等）
│   ├── delight/                   # DelightLayer / DelightToast
│   ├── layout/                    # Navbar（+ MobileMenu / NavLinks）、Footer、LanguageToggle、AuthModal、SyncProvider、ClientErrorBoundary
│   ├── onboarding/                # OnboardingGuide 及步骤子组件
│   ├── sections/                  # Hero / Features / Pricing / PlanCard / Cta
│   └── ui/                        # 基础 UI 组件（含 dropdown-menu/、select/ 子目录）
│
├── lib/                           # 核心功能
│   ├── i18n/                      # index.ts + en/zh-CN/ja.ts 聚合器 + locales/{en,zh-CN,ja}/* + schema/* + types.ts
│   ├── data/                      # component-details/ + component-alternatives.ts
│   ├── constants/                 # app.ts / defaults.ts / index.ts
│   ├── stores/                    # config-store / config-ui-store / compare-store / user-store
│   ├── hooks/                     # useKeyboardShortcuts / use-shared-config / use-client-reduced-motion
│   ├── auth.ts / auth-validators.ts
│   ├── supabase.ts / supabase-service.ts
│   ├── config-service.ts / config-sync.ts / config-totals.ts / config-history.ts
│   ├── shareable-config.ts / recommended-configs.ts
│   ├── storage.ts / env.ts / version.ts / toast.ts / logger.ts / utils.ts / animation.ts / whimsy-copy.ts
│
├── types/                         # TypeScript 类型定义
│   └── index.ts
│
└── middleware.ts                  # 安全响应头（CSP / HSTS / Permissions-Policy）
```

---

## 架构分层

| 层                 | 内容                                                                                   |
| :----------------- | :------------------------------------------------------------------------------------- |
| **路由与布局层**   | `src/app/` 页面、根布局、`Providers`、`middleware.ts` 安全响应头                       |
| **UI 组件层**      | `components/{ui,configurator,layout,sections,onboarding,delight}`                      |
| **状态与编排层**   | `lib/stores`、`lib/hooks`、`config-service`、`config-sync`、`config-history`、`shareable-config`、`i18n` |
| **数据与服务层**   | `supabase-service`、`supabase`、`auth`、`auth-validators`、`lib/data`、`lib/constants`、`storage` |
| **类型与工具**     | `types/index.ts`、`utils`、`logger`、`toast`、`env`、`version`、`animation`             |

---

## 关键设计决策

### 为什么选择 Next.js App Router？

- App Router 提供文件路由、嵌套布局与静态预渲染；Vercel 零配置部署。
- 交互页面以客户端组件为主，降低 RSC/客户端边界迁移成本；静态内容可由服务端预渲染。

### 为什么使用 Zustand？

- 轻量、无 Provider 包裹、TypeScript 推断良好。
- `persist` 中间件配合 `safeJSONStorage` 与 `skipHydration` + 手动 rehydrate，避免 SSR 水合不一致。
- 原子选择器订阅避免不必要重渲染。

### 为什么选择 @base-ui/react + 自研 UI？

- @base-ui/react 提供无障碍原语（ARIA、键盘导航、焦点管理），样式完全由 Tailwind 与设计 token 控制。
- UI 组件位于 `src/components/ui/`，可按需拆分与扩展。

### 为什么选择 Framer Motion？

- 仅用于关键微交互（卡片入场、面板过渡、彩蛋动效），并配合 `useReducedMotion` 尊重 `prefers-reduced-motion`。

### 安全与权限

- 所有云端访问经 supabase-js 直连 Supabase；用户隔离由 PostgreSQL RLS（`auth.uid() = user_id`，仅 `authenticated`）强制。
- 响应头由 `middleware.ts` 统一设置（CSP、HSTS、X-Frame-Options、Permissions-Policy 等），`vercel.json` 仅配置静态资源缓存。
- 详见 [安全指南](../security/security-guidelines.md)。

---

## 相关文档

- [数据流设计](./data-flow.md)
- [组件设计规范](./component-design.md)
- [组件模式](./component-patterns.md)
- [状态管理](./state-management.md)
- [数据模型](../api/data-models.md)
- [API 接口文档](../api/supabase-api.md)
- [开发规范](../development/coding-standards.md)
- [UI 设计系统](../design/ui-design-system.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
