# Veloform 自行车装车配置器

[English Version](./README_EN.md) | [项目规范](./docs/README.md) | [原型说明](./docs/prototype-guide.md)

---

## 项目概述

Veloform 是一款基于 Next.js、Tailwind CSS 并由 **Supabase** 驱动的高级自行车配置器应用。它允许用户浏览和定制不同类别自行车的配置清单，包括公路车 (Road)、山地车 (MTB) 和折叠车 (Fold)。

**生产地址**: [https://veloform.app](https://veloform.app)
**代码仓库**: [https://github.com/Tanox/VeloForm](https://github.com/Tanox/VeloForm)

---

## 核心功能

- **工业奢华设计**: 极简克制、充足留白与清晰视觉层次，烧锡色 (Burnt Sienna) 单一品牌主色，SF Pro 系统字体栈
- **双主题支持**: 默认跟随系统（`next-themes` `system`），可手动切换深色 / 浅色
- **实时价格与重量计算**: 由 `src/lib/config-totals.ts` 统一计算并展示整车造价及预计重量
- **配置云同步**: 集成 **Supabase** Postgres 与 Row Level Security，按 `user_id` 隔离用户配置
- **自动同步机制**: 登录后拉取云端配置并按 `updatedAt` 与本地草稿合并，本地独有草稿不会丢失
- **车型分类**: 在公路车、山地车和折叠车之间无缝切换（快捷键 `1` / `2` / `3`）
- **完美响应式**: 贯彻移动端优先范式，保留桌面端设计体验
- **多语言支持**: 内置 `en` / `zh-CN` / `ja` 三语系统，导航栏循环切换并持久化偏好
- **配置库管理**: 保存、加载、对比（最多 3 条）、删除个人配置
- **流畅动画**: 基于 Framer Motion 的微交互动画，尊重 `prefers-reduced-motion`
- **性能优化**: 选择性状态订阅、非首屏区块 `next/dynamic` 按需加载
- **账号与云端**: 顶栏「登录」打开认证弹窗，支持邮箱 / 密码登录、注册与登出（`src/lib/auth.ts` 另提供 `loginWithGoogle` 客户端方法，界面暂未接入）；未登录保存明确降级为本地草稿并提示
- **分享与导出**: Share 面板生成带 zod 校验的 `?config=` 链接（UTF-8 base64 + `encodeURIComponent`），并可导出 JSON；打开分享链接后自动还原配置、清理 `config` 参数（保留其它查询参数与锚点）
- **配置版本历史**: 本地快照最多保留 10 条，可恢复为当前配置
- **版本可追溯**: 页脚统一展示 `V{版本}· build {yymmddhhmm}`，由 `package.json` 单一版本源在构建期注入，页眉不显示版本

---

## 技术栈

完整技术栈说明见 [架构概览](./docs/architecture/overview.md)。

### 核心框架

| 技术       | 版本     | 用途                                     |
| ---------- | -------- | ---------------------------------------- |
| Next.js    | v14.2.35 | App Router 架构                          |
| React      | v18.2.0  | UI 组件库                                |
| TypeScript | v5.x     | 类型安全（strict）                       |

### 状态管理与校验

| 技术    | 版本    | 用途                                         |
| ------- | ------- | -------------------------------------------- |
| Zustand | v4.5.0  | 全局状态管理（persist 持久化）               |
| zod     | v4.4.3  | 配置保存与分享链接的运行时结构校验           |

### 样式和 UI

| 技术                     | 版本     | 用途                          |
| ------------------------ | -------- | ----------------------------- |
| Tailwind CSS             | v3.4.0   | 样式框架 + CSS 变量设计 token |
| Framer Motion            | v10.16.4 | 动画效果                      |
| Lucide React             | v0.294.0 | 图标库                        |
| @base-ui/react           | v1.9.0   | 无样式 UI 原语                |
| class-variance-authority | v0.7.1   | 组件变体管理                  |
| next-themes              | v0.2.1   | 深浅主题切换                  |
| sonner                   | v2.0.7   | Toast 通知                    |

### 后端服务

| 技术                   | 版本     | 用途                               |
| ---------------------- | -------- | ---------------------------------- |
| **@supabase/supabase-js** | **v2.45.0** | **Postgres 数据库 + Auth + RLS** |

### 开发工具

| 技术              | 版本     | 用途                     |
| ----------------- | -------- | ------------------------ |
| Vitest            | v3.2.0   | 单元 / 组件测试          |
| @testing-library/react | v14.2.0 | 组件测试             |
| ESLint            | v8.x     | 代码检查                 |
| Prettier          | v3.2.0   | 代码格式化               |
| Husky             | v9.0.0   | Git Hooks（lint-staged） |

---

## 目录结构

```
src/
├── app/                              # App Router 路由文件
│   ├── layout.tsx                    # 根布局（ThemeProvider / SyncProvider / Toaster）
│   ├── page.tsx                      # 首页 / 配置器
│   ├── providers.tsx                 # 全局提供者（主题 + i18n 初始化 + ErrorBoundary）
│   ├── globals.css / whimsy.css      # 全局样式入口与彩蛋样式
│   ├── styles/                       # 由 split-styles 生成的设计 token / preflight 分片
│   ├── error.tsx / loading.tsx / not-found.tsx
│   ├── about/                        # 关于页（page.tsx + 子组件）
│   ├── faq/                          # FAQ 页
│   └── library/                      # 配置库页（page.tsx / loading.tsx / error.tsx）
├── components/                       # UI 组件
│   ├── configurator/                 # 配置器组件（BuildList、ComponentSelector、SummaryPanel、ComparePanel、ShareModal、VersionHistory 等）
│   ├── delight/                      # DelightLayer / DelightToast 彩蛋层
│   ├── layout/                       # Navbar（含 MobileMenu / NavLinks）、Footer、AuthModal、LanguageToggle、SyncProvider、ClientErrorBoundary
│   ├── onboarding/                   # 新手引导 OnboardingGuide 及步骤
│   ├── sections/                     # 首页区块 Hero / Features / Pricing / PlanCard / Cta
│   └── ui/                           # 通用 UI 组件（button、card、dialog、dropdown-menu/、select/、Modal、ThemeToggle 等）
├── lib/                              # 核心逻辑
│   ├── stores/                       # Zustand：config-store / config-ui-store / compare-store / user-store
│   ├── hooks/                        # useKeyboardShortcuts / use-shared-config / use-client-reduced-motion
│   ├── constants/                    # app.ts（常量与版本）/ defaults.ts（三车型默认配置）
│   ├── data/                         # component-alternatives.ts + component-details/（按车型与分类拆分）
│   ├── i18n/                         # index.ts（store / t / 回退 / 持久化）+ en.ts / zh-CN.ts / ja.ts 聚合器 + locales/{en,zh-CN,ja}/* + schema/* + types.ts
│   ├── auth.ts / auth-validators.ts  # Supabase Auth 封装与输入校验
│   ├── supabase.ts                   # Supabase 客户端（未配置时安全降级）
│   ├── supabase-service.ts           # configurations 表 CRUD（错误显式抛出）
│   ├── config-service.ts             # 保存 / 删除 / 分享 / 导出编排
│   ├── config-sync.ts                # 本地草稿与云端配置按 updatedAt 合并
│   ├── config-totals.ts              # 价格 / 重量唯一计算口径
│   ├── config-history.ts             # 本地版本快照（最多 10 条）
│   ├── shareable-config.ts           # 分享链接 zod 校验与编码
│   ├── recommended-configs.ts        # 推荐配置
│   ├── storage.ts                    # safeLocalStorage / safeJSONStorage
│   ├── env.ts                        # 环境变量校验（占位值视为缺失）
│   ├── version.ts                    # 版本与 build 标识
│   ├── toast.ts / logger.ts / utils.ts / animation.ts / whimsy-copy.ts
├── types/                            # TypeScript 类型定义（BikeType / ConfigComponent / Configuration 等）
└── middleware.ts                     # 安全响应头（CSP / HSTS 等）
supabase/migrations/                  # 数据库迁移（建表 / RLS 加固 / 数值精度与约束）
scripts/                              # build-tmp / clean-tmp / split-styles / split-prototype / check-lines / sync-file-headers
prototype/                            # 高保真原型（prototype.html + 样式 / 片段 / 脚本分片）
docs/                                 # 规范、架构、API、用户与部署文档（入口 docs/README.md）
```

详细开发规范请参阅 [docs/PROJECT_GUIDELINES.md](docs/PROJECT_GUIDELINES.md)。

---

## 快速开始

### 前置要求

- Node.js 20（`.nvmrc` = `20`，与 CI 一致）
- npm（仓库含 `package-lock.json`）
- Supabase 项目（用于 Postgres 数据库 + Auth + Row Level Security）

### 安装步骤

1. **克隆仓库**：

   ```bash
   git clone https://github.com/Tanox/VeloForm.git
   cd VeloForm
   ```

2. **安装依赖**：

   ```bash
   npm ci
   ```

3. **配置环境变量**：

   ```bash
   cp .env.example .env
   # 编辑 .env 填入 Supabase 项目的 URL 与 anon key
   ```

   必需变量为 `NEXT_PUBLIC_SUPABASE_URL` 与 `NEXT_PUBLIC_SUPABASE_ANON_KEY`，未替换占位值时应用会安全降级为纯本地模式。`.env.example` 中的 `APP_URL` 与 `SUPABASE_SERVICE_ROLE_KEY` 当前代码未读取（预留）；`NEXT_PUBLIC_GA_MEASUREMENT_ID` 为可选，仅在生产环境且格式合法时由 `src/components/google-analytics.tsx` 加载 GA4。详见 [环境配置](./docs/deployment/environments.md)。

4. **启动开发服务器**：

   ```bash
   npm run dev
   ```

5. **访问应用**：
   浏览器打开 `http://localhost:3000`

### Supabase 配置获取

1. 访问 [Supabase Dashboard](https://supabase.com/dashboard)
2. 创建新项目
3. 在 SQL Editor 中按文件名顺序运行 `supabase/migrations/` 目录下的全部迁移脚本（初始表结构与 RLS → SELECT 策略收紧 → 数值精度与约束）
4. 在 **Authentication → Providers** 启用 Email 登录（Google OAuth 客户端方法 `loginWithGoogle` 已提供但弹窗暂未接入，可按需启用）
5. 在 **Authentication → URL Configuration** 配置站点地址与重定向地址
6. 在 **Project Settings → API** 获取 Project URL 与 anon public key，填入 `.env`

### 主要功能操作步骤

1. **配置自行车**：首页选择 Road / MTB / Fold（快捷键 `1` / `2` / `3`）→ 点击清单中的部件 → 在弹窗中选择替代品；价格与重量实时更新。
2. **保存方案**：点击摘要条「保存」或按 `S`。游客（或云端未配置）保存为本地草稿并提示；登录用户写入 Supabase 并回写云端 id。按 `R` 可将当前车型重置为默认配置。
3. **配置库**：访问 `/library` 查看已保存方案，可勾选最多 3 条对比、加载回配置器或删除。
4. **分享方案**：在摘要条或配置库打开 Share，生成 `/?config=<编码字符串>` 链接并可导出 JSON；接收方打开后自动还原配置。
5. **版本历史**：摘要条「历史」查看本地快照（最多 10 条），可恢复为当前配置。
6. **登录与同步**：导航栏「登录」打开认证弹窗，支持邮箱密码登录 / 注册 / 登出；登录后云端配置与本地草稿按 `updatedAt` 合并，本地独有草稿不会丢失。

完整步骤见 [用户操作指南](./docs/user/user-guide.md)，模块逻辑见 [功能模块说明](./docs/product/feature-modules.md)，安装细节见 [安装与部署指南](./docs/deployment/installation.md)。

### 常见问题

| 问题                     | 简要回答                                                                                          |
| :----------------------- | :------------------------------------------------------------------------------------------------ |
| 必须注册才能使用吗？     | 不需要。游客可配置、算价、本地保存、对比与分享；仅云端同步需要登录。                              |
| 显示的价格是真实售价吗？ | 不是。为模拟配置成本，用于方案对比，不构成购买报价。                                              |
| 支持哪些语言？           | `en` / `zh-CN` / `ja`，导航栏循环切换，偏好保存在浏览器（`veloform-language`）。                  |
| 分享链接提示无效？       | 链接包含限长 10000 字符的编码配置，被截断、修改或由旧版本生成时会校验失败，请重新生成。           |
| 配置会丢失吗？           | 游客数据存于浏览器 localStorage，清理浏览器数据会丢失；登录后同步至 Supabase，按 `user_id` 隔离。 |
| 支持离线使用吗？         | 不支持完整离线，页面与云端功能需网络。                                                            |

更多问题与排障步骤见 [FAQ 与故障排除](./docs/user/faq-troubleshooting.md)。

---

## 可用脚本

### 开发命令

| 命令                 | 说明                                  |
| -------------------- | ------------------------------------- |
| `npm run dev`        | 启动开发服务器（端口 3000）           |
| `npm run build`      | 构建生产版本（输出 `.next/`）         |
| `npm run build:tmp`  | 构建到固定临时目录 `.tmp/next/build`  |
| `npm run start`      | 启动生产服务器                        |

### 代码质量与测试

| 命令                     | 说明                                   |
| ------------------------ | -------------------------------------- |
| `npm run lint`           | 运行 ESLint 检查                       |
| `npm run lint:fix`       | 自动修复 ESLint 错误                   |
| `npm run typecheck`      | TypeScript 类型检查（`tsc --noEmit`）  |
| `npm run format`         | 使用 Prettier 格式化代码               |
| `npm run format:check`   | 检查代码格式是否符合规范               |
| `npm run test`           | 运行单元测试（Vitest）                 |
| `npm run test:coverage`  | 运行测试并生成覆盖率报告               |
| `npm run check`          | `typecheck` + `lint` + `test` 一键门禁 |

### 维护工具

| 命令                        | 说明                                       |
| --------------------------- | ------------------------------------------ |
| `npm run split:styles`      | 从 `globals.css` 重新生成 `src/app/styles/` 分片 |
| `npm run split:prototype`   | 重新生成 `prototype/` 分片                  |
| `npm run clean:tmp`         | 清空 `.tmp/`（保留目录本身）               |
| `npm run prepare`           | 初始化 Git Hooks（Husky）                  |

---

## 国际化支持

本项目内置类型安全的国际化系统，当前支持以下语言：

- **英语 (English)** - `en`（默认）
- **简体中文** - `zh-CN`
- **日语 (日本語)** - `ja`

### 特性

- **类型安全**: 三语聚合器使用 `satisfies Translations` 校验，缺失键在编译期报错
- **回退机制**: 当前语言缺词时回退 `en`，仍缺失则返回 key
- **参数插值**: 支持动态参数替换 `{param}`
- **数组支持**: 支持返回字符串数组的翻译键
- **持久化**: 偏好写入 `localStorage`（key：`veloform-language`），读取时做枚举校验，并同步 `<html lang>`

### 使用方法

```typescript
import { useTranslation, useLanguage, useSetLanguage } from '@/lib/i18n';

function MyComponent() {
  const t = useTranslation();
  const language = useLanguage();
  const setLanguage = useSetLanguage();

  return (
    <div>
      <h1>{t('app.name')}</h1>
      <p>{t('configurator.totalCost', { cost: '¥12,000' })}</p>
      <button onClick={() => setLanguage(language === 'en' ? 'zh-CN' : 'en')}>
        {language === 'en' ? '切换到中文' : 'Switch to English'}
      </button>
    </div>
  );
}
```

### 添加新语言

1. 在 `src/lib/i18n/locales/` 下新建语言目录（如 `fr/`），按 `schema/*.ts` 的命名空间补齐全部词条文件
2. 在 `src/lib/i18n/` 新建聚合器（如 `fr.ts`），用 `satisfies Translations` 组装并确保编译期键对齐
3. 在 `src/lib/i18n/index.ts` 中导入并注册新语言，同时更新 `getInitialLanguage` 的枚举白名单
4. 同步更新语言切换入口（`LanguageToggle` 等）、`<html lang>` 相关处理与 `i18n.test.ts`

---

## 项目规范

完整的开发约定、分支与提交规则、测试要求和文档维护指南，请参阅：

- **[docs/README.md](./docs/README.md)** - 规范文档索引（推荐从这里开始）
- **[docs/PROJECT_GUIDELINES.md](./docs/PROJECT_GUIDELINES.md)** - 项目开发指南
- **[docs/design/ui-design-system.md](./docs/design/ui-design-system.md)** - UI 设计系统
- **[docs/prototype-guide.md](./docs/prototype-guide.md)** - 原型图说明
- **[docs/design/design-review.md](./docs/design/design-review.md)** - 设计审查与优化建议

---

## 部署

本项目支持以下部署平台：

- **Vercel**: 推荐部署平台，零配置自动部署
- **EdgeOne Pages**: 腾讯云边缘部署方案

部署指南见 [环境配置](./docs/deployment/environments.md) 与 [安装与部署指南](./docs/deployment/installation.md)。

---

## 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

提交前请确保：

- 所有测试通过 (`npm run test`)
- Lint 检查通过 (`npm run lint`)
- 遵循 [编码规范](./docs/development/coding-standards.md)

---

## 版本信息

当前版本：**v4.4.16**
最后更新：2026-12-30

详细变更记录见 [CHANGELOG.md](./CHANGELOG.md)。

---

## 许可证

本项目采用 **MIT License** 开源协议，全文见 [LICENSE](./LICENSE)。
