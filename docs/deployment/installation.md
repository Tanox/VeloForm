# 安装与部署指南

> **路径**: `/docs/deployment/installation.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

本文档说明 Veloform 从本地开发到生产发布的完整安装部署流程，包括环境依赖、配置步骤、多环境方案与验证方法。适用于开发者、部署运维与验收人员。

**适用范围**：Next.js 14 App Router + Supabase（Postgres / Auth / RLS）+ Vercel。项目无自建 API 服务，服务端依赖由 Supabase 托管。

---

## 一、环境依赖清单

| 依赖          | 版本要求                                                    | 用途                           | 来源                                 |
| :------------ | :---------------------------------------------------------- | :----------------------------- | :----------------------------------- |
| Node.js       | **20 LTS**（`.nvmrc` = `20`）；本机 26.x 可运行但非 CI 基线 | 构建与运行时                   | `.nvmrc`、`.github/workflows/ci.yml` |
| npm           | 随 Node 20 自带（建议 ≥10）                                 | 包管理                         | `package-lock.json`                  |
| Git           | ≥2.40                                                       | 版本控制                       | —                                    |
| Supabase 项目 | 任意活跃套餐（免费层可起步）                                | Postgres、Auth、PostgREST、RLS | Supabase Dashboard                   |
| Vercel 账号   | 生产部署时使用                                              | 托管与 CDN                     | [vercel.json](../../vercel.json)     |

**可选工具**：

- `nvm` 或 `fnm`：切换 Node 版本。
- Supabase CLI：本地启动 Postgres / 生成类型（非必需，迁移可直接在 Dashboard SQL Editor 执行）。

**不需要**：独立后端服务器、Redis、消息队列、自托管数据库。

---

## 二、本地开发安装

### 步骤 1：获取代码并切换 Node

```bash
git clone https://github.com/Tanox/VeloForm.git
cd Veloform
nvm use                 # 读取 .nvmrc（Node 20）
```

### 步骤 2：安装依赖

```bash
npm ci          # 推荐：严格按 package-lock.json 安装（与 CI 一致）
# 或 npm install # 本地调试依赖时可简化，但会产生 lock 变更
```

> 本机若触发 IDE Safe-Delete 批量删除护栏（node_modules ≥500 文件），不要在工具中反复重试，按 IDE 提示确认或交由 CI 验证。

### 步骤 3：准备 Supabase

1. 在 [Supabase Dashboard](https://supabase.com/dashboard) 创建项目。
2. 进入 **Project Settings → API**，记录 `Project URL` 与 `anon public` key。
3. 进入 **SQL Editor**，按文件名顺序执行迁移：

   | 顺序 | 文件                                                                       | 作用                                                       |
   | :--- | :------------------------------------------------------------------------- | :--------------------------------------------------------- |
   | 1    | `supabase/migrations/20260619000000_initial_schema.sql`                    | 建表（`configurations` / `components`）、索引、触发器、RLS |
   | 2    | `supabase/migrations/20260718000000_harden_rls_select_policy.sql`          | SELECT 策略收紧为仅所有者                                  |
   | 3    | `supabase/migrations/20261110000000_numeric_precision_and_constraints.sql` | 数值精度与约束加固                                         |

4. 在 **Authentication → Providers** 启用 Email（当前界面仅支持邮箱 / 密码登录；Google OAuth 可预留开启但未接入 UI），并在 **URL Configuration** 将站点地址与重定向地址指向本地或部署域名。

### 步骤 4：配置环境变量

```bash
cp .env.example .env
```

编辑 `.env`：

```bash
NEXT_PUBLIC_SUPABASE_URL="https://<project-ref>.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="<anon public key>"
# 可选：GA4 衡量 ID（仅生产环境且格式合法时加载）
# NEXT_PUBLIC_GA_MEASUREMENT_ID="G-XXXXXXXXXX"
# APP_URL 为 .env.example 中的预留项，当前代码未读取
```

> 占位值 `YOUR_SUPABASE_URL` / `YOUR_SUPABASE_ANON_KEY` 会被 `isSupabaseConfigured()` 判定为未配置，必须替换。禁止把 `service_role` 写入任何 `NEXT_PUBLIC_*` 变量；`SUPABASE_SERVICE_ROLE_KEY` 当前代码未读取，仅在服务端场景预留。

### 步骤 5：启动与验证

```bash
npm run dev
```

浏览器打开 `http://localhost:3000`，按 [验证清单](#六验证方法) 逐项检查。

---

## 三、构建与质量门禁

| 命令                                 | 用途                                     | 何时执行     |
| :----------------------------------- | :--------------------------------------- | :----------- |
| `npm run typecheck`                  | TypeScript 类型检查                      | 提交前       |
| `npm run lint`                       | ESLint                                   | 提交前       |
| `npm run format:check`               | Prettier 格式检查                        | 提交前       |
| `npm test` / `npm run test:coverage` | 单元测试 / 覆盖率                        | 提交前 / CI  |
| `npm run check`                      | 上述 typecheck + lint + test 组合        | 提交前一键   |
| `npm run build`                      | 生产构建（默认 `.next/`）                | 发布前 / CI  |
| `npm run build:tmp`                  | 构建到 `.tmp/next/build`，避免污染根目录 | 本地验证构建 |
| `npm run clean:tmp`                  | 清理临时目录                             | 会话结束     |

覆盖率门槛：`lines 80 / branches 75 / functions 85 / statements 80`（统计口径见 [测试规范](../development/testing.md)）。

---

## 四、多环境部署方案

### 环境划分

| 环境        | 分支         | 域名                    | 用途           | Supabase 项目             |
| :---------- | :----------- | :---------------------- | :------------- | :------------------------ |
| Development | 本地任意分支 | `http://localhost:3000` | 开发与调试     | 独立 dev 项目（建议）     |
| Staging     | `dev`        | 由 Vercel Preview 生成  | 集成验证、验收 | 独立 staging 项目（建议） |
| Production  | `main`       | `https://veloform.app`  | 正式对外       | 生产项目                  |

### Vercel 部署步骤

1. 在 Vercel 导入仓库，框架预设选择 **Next.js**（`vercel.json` 已声明 `framework: nextjs`、`npm ci` 安装、`npm run build` 构建）。
2. 在 **Project Settings → Environment Variables** 按环境分别配置：

   | 变量                            | Development  | Preview          | Production             |
   | :------------------------------ | :----------- | :--------------- | :--------------------- |
   | `NEXT_PUBLIC_SUPABASE_URL`      | dev 项目 URL | staging 项目 URL | 生产项目 URL           |
   | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | dev anon key | staging anon key | 生产 anon key          |
   | `NEXT_PUBLIC_GA_MEASUREMENT_ID` | 可选（通常不填） | 可选         | 生产 GA4 ID（可选）    |
   | `APP_URL`                       | 预留未读取   | 预留未读取       | 预留未读取             |

3. 每个 Supabase 项目分别执行第三节的迁移脚本；不要在生产库直接试跑未经验证的 SQL。
4. 在 Supabase **Auth → URL Configuration** 将各环境域名加入 Site URL / Redirect URLs。
5. 推送到 `dev` 触发 Preview 部署与 CI 门禁（push / PR 到 `main`、`dev` 均会触发）；验收通过后合并 `main` 触发生产部署。

### CI 门禁

`.github/workflows/ci.yml` 当前在 push / PR 到 `main`、`dev` 时并行执行 `lint`、`test:coverage`、`build`，全部通过后才可合并，与仓库现存的 `main` / `dev` 分支一致。详见 [CI/CD 流程](../development/ci-cd.md)。

> 目录与临时文件约定（`.tmp/`、固定构建路径）见 [AGENTS.md](../../AGENTS.md)。

---

## 五、回滚与数据说明

- **代码回滚**：在 Vercel Deployments 选择历史部署执行 Rollback；或回退 `main` 提交并推送。
- **数据库回滚**：迁移脚本为幂等 / 增量式，不建议直接降级 schema；若需回滚，先在 staging 验证备份与 restore 流程。
- **用户数据**：配置存于 Supabase `configurations` 表，本地草稿存于浏览器 localStorage；部署回滚不会删除任何一端的数据。

---

## 六、验证方法

### 功能验证清单

- [ ] 首页加载无控制台错误；车型切换后组件清单与价格同步变化
- [ ] 组件选择弹窗可打开、替换后总价与重量更新
- [ ] 未登录点击保存：提示「请登录，已本地保存」，配置出现在配置库
- [ ] 登录后保存：配置写入云端（Supabase Table Editor 可见），刷新后仍在
- [ ] 登出后再登录：本地草稿未丢失，云端配置合并展示
- [ ] 生成分享链接并在无痕窗口打开：配置正确还原，其它 query 保留
- [ ] 语言切换 `en / zh-CN / ja` 全站文案更新；刷新后偏好保持
- [ ] 深浅主题切换生效；移动端导航与固定摘要条不遮挡内容

### 安全与数据验证

- [ ] 使用 anon key 直接请求他人 `configurations.id`：应被 RLS 拒绝（返回空或 401/403）
- [ ] 未登录执行 insert：被策略拒绝，前端显示明确提示而非「保存成功」
- [ ] 浏览器开发者工具中无 service_role key、无 Token 明文日志

### 部署验证

- [ ] `npm run check` 与 `npm run build:tmp` 本地通过
- [ ] CI 三个 job（lint / test / build）全绿
- [ ] Vercel Preview 与 Production 环境变量分别为对应项目
- [ ] 生产页脚显示 `V{version}· build {10 位时间戳}`（见 [SPEC.md](../SPEC.md)）

---

## 相关文档

- [环境配置](./environments.md)
- [功能模块说明](../product/feature-modules.md)
- [API 接口文档](../api/supabase-api.md)
- [FAQ 与故障排除](../user/faq-troubleshooting.md)

---

**文档路径**: `/docs/deployment/installation.md`
**最后更新**: 2026-12-30
**版本**: v4.4.16
