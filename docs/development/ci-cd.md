# CI/CD 与部署配置

> **路径**: `/docs/development/ci-cd.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 持续集成（GitHub Actions）

工作流文件：`.github/workflows/ci.yml`，名称 `CI`。

### 触发条件

| 事件 | 分支 |
|---|---|
| `push` | `main`、`dev` |
| `pull_request` | `main`、`dev` |

### 运行环境

- 运行器：`ubuntu-latest`
- Node.js：**20**（`actions/setup-node@v4`，`cache: 'npm'`）
- 安装依赖：`npm ci`

### Jobs

| Job | 名称 | 依赖 | 步骤 | 产物 |
|---|---|---|---|---|
| `lint` | Lint | — | `npm run lint` → `npm run typecheck` → `npm run format:check` | — |
| `test` | Test | — | `npm run test:coverage` | `coverage-report`（`coverage/`，保留 7 天） |
| `build` | Build | `lint`、`test` | `npm run build` | `nextjs-build`（`.next/`，保留 7 天） |

说明：

- `lint` 与 `test` 并行执行，`build` 仅在两者都通过后运行。
- 覆盖率阈值（lines 80 / branches 75 / functions 85 / statements 80）未达标时 `test` 失败，详见 [测试指南](./testing.md)。
- 工作流文件末尾注释明确：**Lighthouse / E2E 需独立专项排期，不在当前工作流内**；当前以 lint / typecheck / format / test / build 作为回归门禁。
- 仓库未配置 CD 工作流（无 `deploy.yml`）、未接入 Codecov、未配置跨平台矩阵与 bundle 体积检查。

## 本地等价检查

提交前建议在本地复现 CI 步骤：

```bash
npm run lint
npm run typecheck
npm run format:check
npm run test:coverage
npm run build
```

或使用聚合命令：`npm run check`（`typecheck` + `lint` + `test`）。

### Git 钩子

- Husky 的 `prepare` 脚本安装钩子；`.husky/pre-commit` 优先执行 `lint-staged`，当本地 `node_modules/.bin/lint-staged` 不可执行时回退为 `git diff --cached --check`（完整门禁仍由 CI 保证）。
- `lint-staged` 配置位于 `.lintstagedrc.json`：
  - `*.{js,jsx,ts,tsx}` → `eslint --fix`、`prettier --write`
  - `*.{json,md,css}` → `prettier --write`

## 部署（Vercel）

`vercel.json` 配置：

| 配置项 | 值 |
|---|---|
| `framework` | `nextjs` |
| `installCommand` | `npm ci` |
| `buildCommand` | `npm run build` |
| `devCommand` | `npm run dev` |

### 缓存响应头（`vercel.json`）

| 路径 | Cache-Control |
|---|---|
| `/assets/(.*)` | `public, max-age=31536000, immutable` |
| `/(.*).js` | `public, max-age=31536000, immutable` |
| `/(.*).css` | `public, max-age=31536000, immutable` |
| `/(.*).ico` | `public, max-age=86400` |
| `/(.*).svg` | `public, max-age=86400` |

> 安全响应头（CSP、HSTS、X-Frame-Options 等）由 `src/middleware.ts` 设置，不写在 `vercel.json` 中，详见 [安全指南](../security/security-guidelines.md)。

### 环境变量

Vercel 项目需配置：

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

（可选）`NEXT_PUBLIC_GA_MEASUREMENT_ID`（如启用 GA4）；`APP_URL`、`SUPABASE_SERVICE_ROLE_KEY` 当前代码未读取。详见 [环境变量](../deployment/environments.md)。

### 分支环境

- `main` → 生产环境（`https://veloform.app`）
- `dev` / 功能分支 → Preview 环境

## 发布前检查清单

- [ ] 本地 `npm run check` 通过
- [ ] `npm run format:check` 通过
- [ ] `npm run build` 通过（产物目录为 `.next/`；如需隔离构建请用 `npm run build:tmp`，输出到 `.tmp/next/build`）
- [ ] 版本号与 `CHANGELOG.md` 已同步（`package.json` / `package-lock.json` / `README.md` / `README_EN.md` / `src/lib/constants/app.ts` 等版本展示位）
- [ ] 新增环境变量已在 Vercel 与环境文档中登记
- [ ] 临时产物未入库（`.tmp/` 已在 `.gitignore`）

## 回滚

- **Vercel**：在 Deployments 中选择上一个正常部署执行 Promote to Production / Instant Rollback。
- **Git**：对 `main` 上的合并提交执行 `git revert`，通过 PR 重新走 CI 后部署。
- **数据库**：Supabase 变更通过迁移文件管理（`supabase/migrations/`），回滚需编写反向迁移并在 Supabase 控制台执行；应用回滚不会自动回滚数据库结构。

## 未实施的监控 / 质量项

以下内容在当前仓库中**不存在**，如需启用应单独排期：

| 项目 | 现状 |
|---|---|
| Sentry / 错误追踪 | 未接入；客户端错误由 `ClientErrorBoundary` 兜底展示 |
| Google Analytics 4 | 仅在配置 `NEXT_PUBLIC_GA_MEASUREMENT_ID` 时可能加载；CI 不校验 |
| Lighthouse CI | 未配置 |
| Uptime 监控 | 未配置 |
| Playwright / E2E | 未配置（无 `playwright` 依赖与相关脚本） |

## 相关文档

- [测试指南](./testing.md)
- [环境变量](../deployment/environments.md)
- [部署安装](../deployment/installation.md)
- [安全指南](../security/security-guidelines.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
