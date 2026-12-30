# 环境配置

> **路径**: `/docs/deployment/environments.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

本文档定义 Veloform 的环境变量契约、Supabase / Vercel 配置与 CI 运行参数。安装步骤与验证清单见 [安装与部署指南](./installation.md)。

> **时效性说明**：本文以当前 `package.json`、`.env.example`、`vercel.json`、`.github/workflows/ci.yml` 与 `supabase/migrations/` 为准。早期版本中的 Angular SSR / Firebase 配置属于迁移历史，已删除，不再作为部署依据；背景见 [迁移说明](../architecture/MIGRATION.md)。

---

## 一、环境变量契约

| 变量                                | 必填 | 作用域     | 示例                                             | 用途                                                       |
| :---------------------------------- | :--- | :--------- | :----------------------------------------------- | :--------------------------------------------------------- |
| `NEXT_PUBLIC_SUPABASE_URL`          | ✅   | 客户端可见 | `https://abcxyz.supabase.co`                     | Supabase 项目地址                                          |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY`     | ✅   | 客户端可见 | `eyJhbGciOi...`                                  | anon public key，用于 PostgREST / Auth                     |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID`     | 否   | 客户端可见 | `G-XXXXXXXXXX`                                   | GA4 衡量 ID；仅生产环境且格式为 `G-*` 时加载脚本           |
| `APP_URL`                           | 否   | 构建期     | `http://localhost:3000` / `https://veloform.app` | 预留，当前代码未读取                                       |
| `SUPABASE_SERVICE_ROLE_KEY`         | 否   | 仅服务端   | —                                                | 预留，当前代码未读取；严禁暴露给客户端                     |

### 配置规则

1. 仅使用 `NEXT_PUBLIC_*` 前缀暴露 **anon key** 与 GA ID；**严禁**把 `service_role` 写入任何前端可见变量。
2. `.env.example` 含占位值，本地复制为 `.env` 后替换；`isSupabaseConfigured()` 与 `isEnvPlaceholder()` 会拒绝 `YOUR_*` 占位值。
3. 本地 `.env*` 由 `.gitignore` 忽略；生产密钥只在 Vercel 环境变量面板配置。
4. 环境变量缺失时：`getSupabaseClient()` 返回 `null`，云端功能降级为本地模式，UI 给出提示（不静默伪装成功）；`src/lib/env.ts` 仅输出告警日志，不阻断启动。
5. GA4 接线见 `src/components/google-analytics.tsx`：`NODE_ENV !== 'production'` 或 ID 不匹配 `^G-[A-Z0-9-]+$` 时不渲染任何脚本。

---

## 二、Supabase 配置

### 项目初始化

1. 创建 Supabase 项目，记录 Project URL 与 anon public key（Project Settings → API）。
2. 在 SQL Editor 按序执行全部迁移：

   | 文件                                                   | 作用                    |
   | :----------------------------------------------------- | :---------------------- |
   | `20260619000000_initial_schema.sql`                    | 建表、索引、触发器、RLS |
   | `20260718000000_harden_rls_select_policy.sql`          | SELECT 策略收紧为所有者 |
   | `20261110000000_numeric_precision_and_constraints.sql` | 数值精度与约束          |

3. Authentication → Providers：启用 Email；Google OAuth 可预留开启，但当前应用界面未接入 Google 登录。
4. Authentication → URL Configuration：将各环境站点地址与回调地址加入 Site URL / Redirect URLs。

### 权限矩阵（RLS）

| 表               | SELECT                                       | INSERT                 | UPDATE                 | DELETE                 |
| :--------------- | :------------------------------------------- | :--------------------- | :--------------------- | :--------------------- |
| `configurations` | `auth.uid() = user_id`（仅 `authenticated`） | `auth.uid() = user_id` | `auth.uid() = user_id` | `auth.uid() = user_id` |
| `components`     | 公开只读（目录数据）                         | 禁止                   | 禁止                   | 禁止                   |

游客无 JWT，所有 `configurations` 操作被 RLS 拒绝；前端降级为本地草稿并明示。RLS 是唯一安全边界，前端判断仅为体验优化。

---

## 三、Vercel 部署配置

`vercel.json` 声明：

```json
{
  "version": 2,
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "installCommand": "npm ci",
  "devCommand": "npm run dev"
}
```

（`vercel.json` 另含静态资源 `Cache-Control` 响应头，详见 [CI/CD 流程](../development/ci-cd.md)。）

| 设置项           | 值              | 说明                  |
| :--------------- | :-------------- | :-------------------- |
| Framework Preset | Next.js         | 与 `vercel.json` 一致 |
| Install Command  | `npm ci`        | 使用锁文件保证可复现  |
| Build Command    | `npm run build` | 生产构建              |
| Output           | Next.js 默认    | 不自定义输出目录      |

环境变量按 Development / Preview / Production 分组配置，每组指向对应的 Supabase 项目（详见 [安装与部署指南 §四](./installation.md#四多环境部署方案)）。

---

## 四、CI 运行参数

| 项         | 值                                                                                       |
| :--------- | :--------------------------------------------------------------------------------------- |
| 触发       | `push` / `pull_request` 到 `main`、`dev`                                                 |
| Node 版本  | 20（与 `.nvmrc` 一致）                                                                   |
| 安装命令   | `npm ci`                                                                                 |
| Jobs       | `lint`（lint → typecheck → format:check）、`test`（test:coverage）、`build`（依赖前两者） |
| 覆盖率门槛 | `lines 80 / branches 75 / functions 85 / statements 80`                                  |
| 临时目录   | 本地隔离构建可 `npm run build:tmp` 写入 `.tmp/next/build`；CI / Vercel 默认 `.next/`      |

> 本机 `.nvmdrc`（26.13.1）为未跟踪的本地工具配置，不作为 CI / 部署基线。

---

## 五、配置验证

```bash
# 1. 变量占位检查
grep -q 'YOUR_SUPABASE' .env && echo '仍需填写真实值'

# 2. 本地构建验证
npm run build:tmp

# 3. 质量门禁
npm run check

# 4. RLS 验证（游客请求应拿不到其它用户配置）
curl -s 'https://<project-ref>.supabase.co/rest/v1/configurations?select=id' \
  -H "apikey: $NEXT_PUBLIC_SUPABASE_ANON_KEY" | head -c 200
```

验证清单见 [安装与部署指南 §六](./installation.md#六验证方法)。

---

## 相关文档

- [安装与部署指南](./installation.md)
- [API 接口文档](../api/supabase-api.md)
- [安全指南](../security/security-guidelines.md)

---

**文档路径**: `/docs/deployment/environments.md`
**最后更新**: 2026-12-30
**版本**: v4.4.16
