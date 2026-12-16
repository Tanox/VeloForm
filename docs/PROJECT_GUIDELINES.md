# Veloform 项目开发指南

> **路径**: `/docs/PROJECT_GUIDELINES.md`
> **版本**: v4.4.15
> **更新日期**: 2026-11-25

## 概述

本文档定义 Veloform 的协作流程、开发工作流与团队规范，适用于全部贡献者。技术架构与详细规范见 [规范文档索引](./README.md)，仓库级强制约定见 [`AGENTS.md`](../AGENTS.md)。

---

## 快速开始

### 本地开发环境

1. **克隆仓库**：

   ```bash
   git clone https://github.com/Tanox/VeloForm.git
   cd Veloform
   ```

2. **安装依赖**：

   ```bash
   npm install
   ```

3. **配置环境变量**：

   ```bash
   cp .env.example .env
   # 填入 Supabase 配置（URL 与 anon key），见 .env.example
   ```

4. **启动开发服务器**：`npm run dev`，浏览器访问 `http://localhost:3000`。

### 常用命令

| 命令                                       | 说明                                     |
| :----------------------------------------- | :--------------------------------------- |
| `npm run dev`                              | 本地开发服务器（端口 3000）              |
| `npm run build`                            | 生产构建                                 |
| `npm run build:tmp`                        | 生产构建到固定临时目录 `.tmp/next/build` |
| `npm run start`                            | 启动生产服务                             |
| `npm run typecheck`                        | TypeScript 类型检查                      |
| `npm run lint` / `lint:fix`                | ESLint 检查 / 修复                       |
| `npm run format:check` / `format`          | Prettier 检查 / 格式化                   |
| `npm test` / `npm run test:coverage`       | 单元测试 / 覆盖率报告                    |
| `npm run check`                            | typecheck + lint + test 一次性门禁       |
| `npm run clean:tmp`                        | 清空 `.tmp/`（保留目录本身）             |
| `npm run split:styles` / `split:prototype` | 重新生成样式 / 原型分片                  |

---

## 开发工作流

### 分支策略

- `main`：稳定版本，生产部署来源。
- `dev`：集成分支（如启用；仓库现仅保留 `main` 与 `dev`）。
- 功能分支命名：

  ```
  feature/<描述>     - 新功能
  fix/<描述>         - Bug 修复
  docs/<描述>        - 文档更新
  hotfix/<描述>      - 紧急修复
  refactor/<描述>    - 代码重构
  ```

### 提交与 PR

1. 从最新 `main` 创建分支；开发完成后本地跑 `npm run check` 与 `npm run format:check`。
2. 提交信息采用 Conventional Commits：`<type>(<scope>): <简短描述>`，scope 与描述使用中文。
3. 推送分支并创建 PR；PR 描述包含变更摘要、测试方式、关联 Issue。

**type 取值**：`feat` / `fix` / `docs` / `style` / `refactor` / `test` / `chore`。

**PR 前检查**：

- [ ] `npm run check` 与 `npm run format:check` 通过
- [ ] `npm run test:coverage` 达标（80 / 75 / 85 / 80）
- [ ] 构建通过（本地 `npm run build:tmp` 或 CI）
- [ ] 相关文档、词条与版本展示位已同步
- [ ] 临时文件均在 `.tmp/`，根目录无散落产物

**审核要点**：功能正确性、代码质量、测试覆盖、性能影响、安全性、可维护性。

---

## 文档体系

Veloform 采用分层规范体系，层级与冲突处理见 [规范文档索引](./README.md#规范优先级与适用范围)。

| 类别           | 入口                                                                          | 适用                       |
| :------------- | :---------------------------------------------------------------------------- | :------------------------- |
| 仓库级强制约定 | [`AGENTS.md`](../AGENTS.md)                                                   | 临时目录、门禁、版本、协作 |
| 规范索引       | [`docs/README.md`](./README.md)                                               | 所有规范文档导航           |
| 产品规范       | [`SPEC.md`](./SPEC.md)                                                        | 产品范围与技术边界         |
| 开发指南       | 本文                                                                          | 协作、提交、环境           |
| 专题规范       | `docs/{architecture,api,development,deployment,security,performance,design}/` | 各领域实现约束             |
| 任务单源       | [`tasks.md`](./tasks.md) / [`tasks-done.md`](./tasks-done.md)                 | 任务状态与归档             |

根目录文档：[README.md](../README.md) / [README_EN.md](../README_EN.md) / [CHANGELOG.md](../CHANGELOG.md)。

### 何时更新文档

| 变更类型        | 需更新的文档                                             |
| :-------------- | :------------------------------------------------------- |
| 新功能          | CHANGELOG.md、SPEC.md（如影响范围）、相关 API 文档       |
| Bug 修复        | CHANGELOG.md、tasks.md 状态                              |
| 架构 / API 调整 | 对应专题规范、数据模型                                   |
| 流程 / 规范调整 | AGENTS.md、本文、规范标准化.md                           |
| 新增语言 / 文案 | [国际化规范](./development/i18n-guidelines.md)、三语词条 |

---

## 编码规范快速参考

完整规范见 [编码规范](./development/coding-standards.md)。

### TypeScript

- `strict` 开启，避免 `any`、`@ts-ignore`；导出函数标注返回类型。
- 单源码文件超过 200 行按职责拆分；文档 `.md` 不拆分。

### React / Next.js

- 函数组件；客户端组件显式 `'use client'`，服务端组件用于静态渲染。
- 优先 Zustand 做全局状态管理，避免返回新对象的选择器引发全量重渲染。
- 主要容器与关键 DOM 元素加语义化 `id`（kebab-case）。

### 样式

- Tailwind CSS 实用类 + CSS 变量设计 token；移动优先；支持深浅主题。
- `src/app/styles/*.css` 为编译产物，改动须经 `npm run split:styles` 重新生成。

### 测试

- 新功能配套单元测试，Bug 修复补充回归测试；测试文件命名 `*.test.ts` / `*.test.tsx`。
- 覆盖率门槛：`lines 80 / branches 75 / functions 85 / statements 80`。

---

## 测试要求

```bash
npm test              # 运行全部测试
npm run test:coverage # 生成覆盖率报告
```

Vitest 3.x，测试池 `forks`（Windows 兼容）；覆盖率统计口径由 `vitest.config.ts` 显式限定，详见 [测试规范](./development/testing.md)。

---

## 临时文件与产物目录

完整强制规则见 [`AGENTS.md`](../AGENTS.md#1-临时文件与产物目录强制)。核心约束：

- `.tmp/` 是**唯一**临时目录；根目录禁止散落 `.tmp-*` / `*.log` / `*.txt`。
- 临时构建固定输出到 `.tmp/next/build`；`.next/` 为平台约定目录，不新增 `.next-*` 变体。
- `NEXT_DIST_DIR` 越出 `.tmp/` 时 `next.config.mjs` 直接抛错。
- 旧构建目录以「重命名归档」代替删除，规避 IDE 批量删除护栏；会话结束 `npm run clean:tmp`。

---

## 环境配置

1. `cp .env.example .env`，只保留 Supabase 契约所需变量（`NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY`）。
2. 私密值不得提交；本地 `.env*` 由 `.gitignore` 忽略（以实际配置为准）。
3. 生产密钥只在部署平台配置；前端代码与日志禁止出现密钥或 Token。
4. 获取配置：Supabase Dashboard → Project Settings → API。

---

## 常见问题

### Q: 如何调试浏览器 / SSR 差异？

```typescript
'use client';
// 客户端专属逻辑在 useEffect 或条件中访问 window
useEffect(() => {
  if (typeof window === 'undefined') return;
  // 浏览器 API 调用
}, []);
```

### Q: Supabase 认证错误如何排查？

检查 `.env` 两个必需变量、RLS 策略（`supabase/migrations/`）与 [安全指南](./security/security-guidelines.md)。

### Q: Bundle 超出预算？

检查未使用导入 → 用 `next/dynamic` 拆分非首屏区块 → 优化图片资源。详见 [性能优化](./performance/optimization.md)。

---

## 相关资源

- [仓库协作约定](../AGENTS.md)
- [规范索引](./README.md)
- [项目 README](../README.md) / [变更日志](../CHANGELOG.md)

---

**文档路径**: `/docs/PROJECT_GUIDELINES.md`
**最后更新**: 2026-11-25
**版本**: v4.4.15
