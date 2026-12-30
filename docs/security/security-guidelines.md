# 安全指南

> **路径**: `/docs/security/security-guidelines.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

Veloform 为纯前端 Next.js 应用 + Supabase（Auth / Postgres），安全模型依赖三层：

1. **身份认证**：Supabase Auth 管理会话；
2. **数据授权**：Postgres 行级安全策略（RLS）在数据库端强制用户数据隔离；
3. **纵深防御**：客户端 zod 校验、环境变量约定与 `src/middleware.ts` 设置的安全响应头。

## 认证与授权

### 认证流程

- 登录 / 注册 / 登出入口为 `AuthModal`（`src/components/layout/AuthModal.tsx`），调用 `src/lib/auth.ts` 的 `loginWithEmail`、`signUpWithEmail`、`logout`。
- `useUserStore` 仅保存 `userId`，真实会话由 `@supabase/supabase-js` 管理；`SyncProvider` 订阅 `onAuthStateChange`，登录后拉取并合并云端配置，登出仅清空 `userId`（本地配置保留）。
- `src/lib/auth.ts` 虽导出 `loginWithGoogle`，但**当前界面尚未接入 Google 登录**，仅支持邮箱 / 密码。
- 客户端校验（`src/lib/auth-validators.ts`）：邮箱需匹配 `^[^\s@]+@[^\s@]+\.[^\s@]+$`，密码长度至少 6 位；最终校验由 Supabase 服务端负责。

### RLS 权限矩阵（`supabase/migrations/`）

| 表 | 操作 | 策略 | 条件 |
|---|---|---|---|
| `configurations` | SELECT | Users can read their own configurations | `TO authenticated`，`auth.uid() = user_id` |
| `configurations` | INSERT | Users can insert their own configurations | `TO authenticated`，`auth.uid() IS NOT NULL AND auth.uid() = user_id` |
| `configurations` | UPDATE | Users can update their own configurations | `TO authenticated`，`USING` 与 `WITH CHECK` 均为 `auth.uid() = user_id` |
| `configurations` | DELETE | Users can delete their own configurations | `TO authenticated`，`USING (auth.uid() = user_id)` |
| `components` | SELECT | Components are publicly readable | `USING (true)`（只读；当前应用未读取该表） |

- 迁移 `20260718000000_harden_rls_select_policy.sql` 加固了 `configurations` 的 SELECT 策略（去掉公开可读）。
- 迁移 `20261110000000_numeric_precision_and_constraints.sql` 将策略统一限定为 `TO authenticated`，并补充数值精度与非负约束。
- 应用层删除（`supabase-service.ts` 的 `deleteConfigurationFromSupabase`）额外以 `user_id` 双重过滤，防止误删。
- 原存储桶 `config-images` 的策略在初始迁移中已注释停用，未启用。

## 密钥与环境变量

| 变量 | 暴露范围 | 说明 |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | 浏览器可见（设计如此） | Supabase 项目 URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | 浏览器可见（设计如此） | 匿名公钥，访问受 RLS 约束 |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | 浏览器可见 | GA4 衡量 ID；仅在格式匹配 `^G-[A-Z0-9-]+$` 且 `NODE_ENV=production` 时加载脚本 |
| `SUPABASE_SERVICE_ROLE_KEY` | 仅服务端 | 预留，当前代码未读取；**严禁**加 `NEXT_PUBLIC_` 前缀或提交到仓库 |
| `APP_URL` | 任意 | 预留，当前代码未读取 |

- `.env*` 已加入 `.gitignore`（仅保留 `.env.example` 模板）；`.env.example` 中使用 `YOUR_*` 占位值，`isSupabaseConfigured()` 与 `isEnvPlaceholder()` 会将占位值视为未配置。
- 环境变量校验（`src/lib/env.ts`）：缺失时仅 `logger.warn`，不抛错，避免阻断部署；云端不可用时应用降级为本地模式。

## 输入与数据校验

| 环节 | 位置 | 校验内容 |
|---|---|---|
| 分享链接解析 / 生成 | `src/lib/shareable-config.ts` | `ShareableConfigSchema`（zod）：`bikeType` 仅允许 `Road` / `MTB` / `Fold`，限制 `name` 与 `components` 字段结构；`MAX_CONFIG_LENGTH = 10000` 字符上限；base64 / JSON 解析异常拒绝 |
| 保存到云端前 | `src/lib/config-service.ts` | 复用 `ShareableConfigSchema.safeParse`，校验失败中止保存并 toast |
| 价格与重量计算 | `src/lib/config-totals.ts` | 负值按 0 处理（`Math.max(0, price / weight)`） |
| 登录 / 注册输入 | `src/lib/auth-validators.ts` | 邮箱格式、密码最小长度 6 |
| 数据库约束 | 迁移 SQL | `bike_type IN ('Road','MTB','Fold')`、`char_length(name) <= 200`、`total_cost numeric(12,2) >= 0`、`estimated_weight numeric(10,2) >= 0` |
| 云端写入校验 | 迁移 `20261110000000` | RLS `WITH CHECK` + 数值精度与非负约束 |

## 安全响应头

由 `src/middleware.ts` 在匹配除 `_next/static`、`_next/image`、`favicon.ico`、`api` 之外的请求上设置：

### Content-Security-Policy

| 指令 | 值 |
|---|---|
| `default-src` | `'self'` |
| `script-src` | `'self' 'unsafe-inline' https://www.googletagmanager.com` |
| `style-src` | `'self' 'unsafe-inline' https://api.fontshare.com https://cdn.fontshare.com` |
| `connect-src` | `'self' https://*.google-analytics.com https://*.analytics.google.com https://www.googletagmanager.com https://*.supabase.co https://*.supabase.io` |
| `frame-src` | `'self' https://*.supabase.co` |
| `img-src` | `'self' data: blob: https://*.google-analytics.com https://*.supabase.co https://images.unsplash.com https://trae-api-cn.mchost.guru` |
| `font-src` | `'self' data: https://api.fontshare.com https://cdn.fontshare.com` |
| `manifest-src` | `'self'` |
| `base-uri` | `'self'` |
| `form-action` | `'self'` |
| `object-src` | `'none'` |
| `frame-ancestors` | `'none'` |
| 其它 | `upgrade-insecure-requests` |

说明：

- `script-src` 保留 `'unsafe-inline'` 是因为 Next.js App Router 会内联 RSC 水合脚本且 Next 14.1 不会自动注入 nonce；**不得**同时添加 nonce/hash（否则浏览器忽略 `'unsafe-inline'` 导致整站脚本被拦截）。
- 未添加 `'unsafe-eval'`，以缩小 XSS 危害面。
- `img-src` 白名单与 `next.config.mjs` 的 `images.remotePatterns` 保持一致，避免使用 `https:` 通配。

### 其它响应头

| Header | 值 | 作用 |
|---|---|---|
| `X-Content-Type-Options` | `nosniff` | 禁止 MIME 嗅探 |
| `X-Frame-Options` | `DENY` | 防点击劫持 |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | 限制 Referer 泄露 |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), payment=()` | 关闭无关浏览器能力 |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` | 仅 `NODE_ENV === 'production'` 时设置 |
| `Cache-Control` | `public, max-age=31536000, immutable` | 仅 `/_next/static`、`/_next/image` 及静态资源扩展名 |

## 依赖与代码安全

- 依赖锁定：使用 `npm ci` 安装，CI 与 Vercel 构建均基于 `package-lock.json`。
- 错误与日志：统一使用 `src/lib/logger.ts`（带前缀的封装），避免在组件中散落 `console.log`；敏感信息（密钥、token）不得写入日志。
- 第三方脚本：GA4 脚本仅在配置了合法 `NEXT_PUBLIC_GA_MEASUREMENT_ID` 且为生产环境时通过 `next/script`（`afterInteractive`）加载，并开启 `anonymize_ip: true`。
- 外部图片：通过 `next.config.mjs` 白名单控制（Supabase Storage、Unsplash、`trae-api-cn.mchost.guru`）。
- 客户端数据仅用于展示与本地存储，跨用户可见性由 RLS 强制；不能仅依赖前端过滤。

## 自查清单

- [ ] 未在代码 / 日志 / 提交历史中写入真实密钥
- [ ] 新增外部域名（脚本 / 连接 / 图片 / 字体）已同步更新 CSP 与 `next.config.mjs` 白名单
- [ ] 新增用户输入入口已做 zod 校验并考虑长度上限
- [ ] 新增数据库表已开启 RLS 并限定 `TO authenticated`
- [ ] 新增 `NEXT_PUBLIC_*` 变量确认不含敏感信息
- [ ] 涉及认证 / 授权的改动已核对 RLS 策略仍在应用侧做 `user_id` 过滤

## 相关文档

- [数据模型](../api/data-models.md)
- [API 文档](../api/supabase-api.md)
- [环境变量](../deployment/environments.md)
- [CI/CD](../development/ci-cd.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
