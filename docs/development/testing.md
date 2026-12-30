# 测试指南

> **路径**: `/docs/development/testing.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 测试栈

| 工具 | 版本 | 用途 |
|---|---|---|
| Vitest | ^3.2.0 | 测试运行器（`vitest run`） |
| @vitest/coverage-v8 | ^3.2.0 | V8 覆盖率统计与阈值门禁 |
| jsdom | ^24.0.0 | 浏览器 DOM 环境 |
| @testing-library/react | ^14.2.0 | 组件测试 |
| @testing-library/jest-dom | ^6.4.0 | DOM 断言匹配器 |
| @vitejs/plugin-react | ^4.2.1 | JSX 转换 |

## 配置现状（`vitest.config.ts`）

配置文件位于仓库**根目录的 `vitest.config.ts`**（不是 `vite.config.ts`），要点：

| 配置项 | 值 | 说明 |
|---|---|---|
| `environment` | `jsdom` | 提供 DOM / 浏览器 API 模拟 |
| `pool` | `forks` | Windows 下 threads 池不稳定，改用进程池 |
| `globals` | `true` | 可直接使用 `describe` / `it` / `expect` |
| `setupFiles` | `./vitest.setup.ts` | 引入 `@testing-library/jest-dom`，并在 jsdom 缺失时注入内存版 `localStorage` 垫片 |
| `exclude` | 默认 + `.tmp/**`、`**/.tmp/**` | 防止临时目录产物被测试发现 |
| `resolve.alias` | `@` → `./src` | 与 Next.js `tsconfig.json` 路径别名一致 |

### 覆盖率口径

- `provider: v8`，`all: false`（未 import 的源码不计入 0%）。
- `include: ['src/lib/**/*.{ts,tsx}']`：门禁只统计 `src/lib` 业务逻辑层。
- `exclude`：测试文件、`src/lib/i18n/locales/**`、`src/lib/i18n/schema/**`、`src/types/**`，以及薄封装 / 外部 SDK 模块 `auth.ts`、`supabase.ts`、`logger.ts`、`toast.ts`、`whimsy-copy.ts`。
- 阈值：**lines 80% / branches 75% / functions 85% / statements 80%**。
- 报告器：`text`、`json`、`html`，默认输出到 `coverage/`（已在 `.gitignore`，CI 上传为 `coverage-report` 产物）。

> 注：`i18n/locales/**` 与 `i18n/schema/**` 为词条数据与类型定义，按配置排除在覆盖率统计之外；聚合器 `en.ts` / `zh-CN.ts` / `ja.ts` 与 `index.ts` 仍纳入统计。

## 常用命令

| 命令 | 说明 |
|---|---|
| `npm test` | 运行全部测试（`vitest run`） |
| `npm run test:coverage` | 带覆盖率运行，低于阈值时失败 |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | `next lint` |
| `npm run format:check` | Prettier 格式检查 |
| `npm run check` | 依次执行 `typecheck` + `lint` + `test` |

运行单个文件：`npx vitest run src/lib/config-service.test.ts`。

## 测试文件布局

当前共 **37 个**测试文件（`*.test.ts` / `*.test.tsx`），与被测模块同目录：

| 目录 | 代表文件 | 覆盖内容 |
|---|---|---|
| `src/lib/` | `config-service.test.ts`、`config-sync.test.ts`、`shareable-config.test.ts`、`config-history.test.ts`、`config-totals`（含于 store 测试） | 保存链路与校验、合并策略、分享编解码、版本历史 |
| `src/lib/stores/` | `config-store.*.test.ts`（按 action 拆分 8 个）、`compare-store.test.ts`、`user-store.test.ts`、`config-ui-store.test.ts` | Store 状态与派生计算 |
| `src/lib/hooks/` | `use-shared-config.test.ts`、`useKeyboardShortcuts.test.ts` | Hook 行为与边界 |
| `src/lib/i18n/` | `i18n.test.ts` | 回退链、语言切换与持久化 |
| `src/lib/`（其它） | `supabase.test.ts`、`supabase-service.test.ts`、`env.test.ts`、`env.placeholder.test.ts`、`storage.test.ts`、`auth.test.ts`、`auth-validators.test.ts`、`toast.test.ts`、`utils.test.ts` | 环境配置、云端服务、校验与工具 |
| `src/components/` | `SyncProvider.test.tsx`、`SummaryPanel.test.tsx`、`BuildList.test.tsx`、`OnboardingGuide.test.tsx`、`ErrorBoundary.test.tsx`、`LoadingScreen.test.tsx`、`Skeleton.test.tsx` | 组件渲染与交互 |
| `src/` | `middleware.test.ts` | 安全响应头与 middleware 行为 |

## 编写要求与示例

1. **隔离外部状态**：每个用例前清理 `localStorage`（memory shim 的 `clear()`）并重置 Store；对 Supabase 模块用 `vi.mock` 模拟（如 `supabase-service.test.ts`、`config-service.test.ts`）。
2. **不访问真实网络 / 真实配置**：禁止连真实 Supabase 项目，禁止依赖开发者本机环境变量；环境变量用 `vi.stubEnv` 或直接 mock `env.ts`。
3. **测试名称与行为对应**：`describe('模块', () => it('should ...'))`，断言实际返回值或 store 状态变化。
4. **覆盖边界**：空值、非法输入、超长分享字符串（>10000 字符）、并发保存（in-flight 锁）、云端异常错误码 `42501` / `PGRST301` 等。

示例（Store 行为测试）：

```ts
import { beforeEach, describe, expect, it } from 'vitest';
import { useConfigStore } from './config-store';

describe('useConfigStore.setActiveType', () => {
  beforeEach(() => {
    useConfigStore.setState(useConfigStore.getInitialState(), true);
  });

  it('切换车型后重置为对应默认组件并清空配置标识', () => {
    useConfigStore.getState().setActiveType('MTB');
    const state = useConfigStore.getState();
    expect(state.activeType).toBe('MTB');
    expect(state.configId).toBeNull();
    expect(state.components.length).toBeGreaterThan(0);
  });
});
```

## 质量门禁

- 提交前本地应通过：`npm run typecheck`、`npm run lint`、`npm run format:check`、`npm test`（或 `npm run check`）。
- CI 额外运行 `npm run test:coverage`（阈值见上）与 `npm run build`，详见 [CI/CD](./ci-cd.md)。
- 源码覆盖率下降时先补测试；排除项变更需有明确理由并在 PR 说明。

## 常见问题

| 问题 | 原因与处理 |
|---|---|
| 测试中报 `localStorage is undefined` | 确认 `vitest.setup.ts` 被加载（配置了 `setupFiles`），或该测试手动 stub |
| Windows 下测试卡住 / 池启动失败 | 已固定 `pool: 'forks'`；仍失败时检查是否有残留进程并重试 |
| 覆盖率未达阈值 | 查看 `coverage/` 下的 HTML 报告定位未覆盖分支；检查是否新增了未排除的 `src/lib` 文件 |
| `.tmp/` 下脚本报错导致假红 | 配置已排除 `.tmp/**`；确认临时脚本不放在 `src/` 内 |

## 相关文档

- [CI/CD](./ci-cd.md)
- [代码规范](./coding-standards.md)
- [性能优化](../performance/optimization.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
