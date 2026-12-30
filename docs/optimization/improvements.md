# 优化建议与未来展望

> **路径**: `/docs/optimization/improvements.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

本文档汇总基于当前代码（v4.4.16）在**代码实现、架构设计、性能优化、用户体验**四方面的评估结论。每条建议统一包含：问题背景、实施方案（技术选型与步骤）、预期效果（量化优先）、实施优先级。部分建议的背景已按当前实现更新，历史评估结论保留供追溯。

优先级定义：**P0** 阻断 / 安全 / 数据丢失；**P1** 高收益，本迭代；**P2** 中收益，计划迭代；**P3** 低收益，长期。

任务登记、责任人与计划时间见 [任务清单](../tasks.md)。

---

## 一、性能优化

### OPT-01 首屏真正的代码分包 `[P1]`

- **问题背景**：`src/lib/lazy.tsx` 死代码已移除，`src/app/page.tsx` 已将 `Pricing`、`Cta`、`RecommendedConfigs` 改为 `next/dynamic` 动态导入；但 `CostBreakdownChart`、`ComponentDetailModal`、`ShareModal`、`VersionHistory` 等仍随主包静态引入，存在进一步分包空间。
- **实施方案**：
  1. 对非首屏区块（`CostBreakdownChart`、`ComponentDetailModal`、`ShareModal`、`VersionHistory`）评估并改用 `next/dynamic(..., { ssr: false, loading: ... })`；
  2. 首屏仅保留 `Hero`、`BikeTypeSelector`、`BuildList`、`SummaryPanel`；
  3. 用 `npm run build` / `npm run build:tmp` 对比构建产物的首屏 chunk 体积。
- **预期效果**：首屏主 chunk 减少约 30–45%（以构建报告为准），LCP 目标 <2.5s（4G / 中端机）。
- **风险**：动态加载区块需保留骨架屏，避免布局抖动（CLS）。

### OPT-02 样式分片按路由加载 `[P2]`

- **问题背景**：`src/app/styles/` 现有 4 个目录共 35 个分片（`design-system` 15、`preflight` 4、`tokens` 1、`utilities` 15），全部由 `globals.css` 无条件导入；弹窗、图表、配置库等非首屏样式仍在全局入口中。
- **实施方案**：
  1. 保持 `scripts/split-styles.mjs` 生成机制不变；
  2. 评估将弹窗 / 图表 / 配置库等非首屏样式从全局入口迁移到对应组件的 CSS Module 或 `next/dynamic` 区块旁；
  3. 用 `npm run split:styles` 重新生成并确认全局入口仅含 tokens / base / utilities。
- **预期效果**：首屏 CSS 减少（以构建产物为准），样式重算范围缩小；保持 `format:check` 与构建门禁绿。

### OPT-03 动画与图标按需引入 `[P2]`

- **问题背景**：`framer-motion` 在 30+ 文件静态引入，装饰性动效（`DelightLayer`、`OnboardingGuide`、卡片入场）在首屏执行；`lucide-react` 具名导入已可 tree-shake，但部分组件在非首屏区块。`Hero`、`Footer`、`Cta`、`Features`、`DelightLayer`、`DelightToast` 已接入 `useClientReducedMotion()`。
- **实施方案**：
  1. 装饰性动效组件用 `next/dynamic` 延迟到首屏交互后加载；
  2. 继续将剩余入场动画接入 `useClientReducedMotion()`（SSR 安全的 `useReducedMotion` 封装），为 true 时跳过动画；
  3. 页面切换动画改用 CSS transition 替代 JS 动画。
- **预期效果**：首屏 JS 减少约 10–15%，INP 目标 <200ms；低性能设备动画卡顿减少。

---

## 二、架构设计

### OPT-04 服务层与状态层解耦 `[P1]`

- **问题背景**：`src/lib/config-service.ts:1-13` 直接 import `configStore` / `compareStore` / `toast`，`src/lib/supabase-service.ts` 位于数据层但被服务层直接耦合 UI 通知；服务函数无法在服务端或独立测试中复用，异常路径与 UI 提示强绑定。
- **实施方案**：
  1. `config-service` 改为纯函数式：`saveConfiguration(config, deps)` 返回 `Result<{id}, SaveError>`，deps 注入 client 与 logger；
  2. UI 编排移到 `hooks/use-save-config.ts`，负责 toast 与 store 更新；
  3. 保持对外行为不变（游客降级、错误码提示、in-flight 锁）。
- **预期效果**：服务层单元测试覆盖率从当前依赖 mock 提升到可直测；新增调用方（如 Server Action）无需改服务层。

### OPT-05 服务端组件与边界收敛 `[P2]`

- **问题背景**：`src/app/` 除 `layout.tsx` 外 14 个文件全部 `'use client'`，无 API 路由 / Server Actions；静态营销区（`Hero`、`Features`、`Pricing`、`about`、`faq`）也被打包进客户端。
- **实施方案**：
  1. 将 `about` / `faq` 页面改为 Server Component（纯内容无交互）；
  2. 首页 `Hero` / `Features` / `Pricing` 拆为服务端壳 + 少量客户端交互岛；
  3. 保留配置器与配置库为客户端页面。
- **预期效果**：静态页面客户端 JS 降为接近 0；SEO 与首屏内容可见性提升。

### OPT-06 持久化 store 增加版本迁移 `[P2]`

- **问题背景**：4 个 `persist` store（`config` / `compare` / `user` / `config-ui`）均未声明 `version` / `migrate`；字段变更（如新增 `estimatedWeight`）会导致旧数据缺字段，虽有格式化兜底但语义不完整。（新手引导不是 persist store，而是独立 localStorage 键 `veloform_onboarding_v2`。）
- **实施方案**：
  1. 每个 persist store 增加 `version: N` 与 `migrate(persisted, version)`；
  2. 对 `myConfigs[]` 旧记录补默认值与字段裁剪；
  3. 增加迁移单测（v1 → v2 数据结构）。
- **预期效果**：旧版本用户升级后配置可用率 100%，不再依赖运行时兜底掩盖脏数据。

### OPT-07 统一重复实现与魔法数 `[P2]`

- **问题背景**：`config-totals.ts` 已成为唯一计算口径，但 `ConfigData` 解析（`parseConfigData` / `config-service.ts`、`shareable-config.ts`）仍存在多处类型映射；`BikeTypeSelector` 等硬编码 `'¥32k'` 等展示值。
- **实施方案**：
  1. 抽取 `src/lib/config-data.ts` 统一 `Configuration ↔ ConfigData` 转换与校验；
  2. 展示用价格 / 重量常量收拢到 `constants/app.ts`；
  3. 增加契约测试验证转换往返一致。
- **预期效果**：修改数据契约时只需改一处；消除重复映射导致的数据丢失风险。

---

## 三、代码质量与错误处理

### OPT-08 网络请求超时与重试 `[P1]`

- **问题背景**：`supabase-service.ts` 的 CRUD 无超时 / 重试配置；`config-service.ts` 写入失败仅提示一次，无恢复入口；移动端弱网下用户需手动重试整个流程。
- **实施方案**：
  1. `getSupabaseClient()` 增加 `global: { fetch: withTimeout(10s) }`；
  2. 对 `select` / `insert` 增加指数退避重试（最多 2 次，仅幂等操作）；
  3. 失败 toast 增加「重试」按钮，复用同一份 payload。
- **预期效果**：弱网下保存成功率提升（以埋点为准）；用户无需重新配置即可重试。

### OPT-09 数据层错误分支回归测试 `[P1]`

- **问题背景**：`config-sync.test.ts` 已覆盖本地独有 / 远端独有 / 同 id 新旧冲突 / 时间戳相同；但 `supabase-service.test.ts` 仍全 mock，以下关键分支缺少直接用例：update 影响 0 行、403/42501、401/PGRST301、删除失败。这些正是历史上造成静默数据丢失的路径。
- **实施方案**：
  1. 为 `supabase-service.ts` 的每种错误分支补充单测（含 update 0 行抛错、删除失败、权限错误码）；
  2. 如引入 `Result` 返回类型，同步补对应错误码单测；
  3. 增加一条针对测试库（非生产）的集成用例验证 RLS 越权失败。
- **预期效果**：数据层分支覆盖率 ≥85%；权限回归 0 漏检。

---

## 四、用户体验

### OPT-10 对比上限的可见反馈 `[P2]`

- **问题背景**：`compare-store.ts` 超过 3 条静默忽略，用户勾选后看不到选中效果，无解释（UX-04）。
- **实施方案**：在选择处理器中判断 `length >= 3` 时 toast 提示「最多对比 3 条方案」，并禁用其余复选框；UI 展示 `n/3` 计数。
- **预期效果**：因"勾选无反应"产生的用户困惑与反馈降为 0。

### OPT-11 移动端焦点与遮挡 `[P2]`

- **问题背景**：`SummaryPanel.tsx:176-186` 点击「查看组件列表」用 `document.getElementById('summary-panel')?.focus()` 聚焦固定摘要条；移动端底部固定条被聚焦时可能遮挡清单与键盘（UX-06）。
- **实施方案**：
  1. 改为滚动到清单锚点 `list-heading` 并临时高亮；
  2. 移动端用 `scroll-margin-bottom` 为固定摘要条预留空间；
  3. 增加键盘操作验证（Tab / Enter / Esc）。
- **预期效果**：移动端清单可视区域增加；焦点顺序可通过键盘走查。

### OPT-12 列表键稳定性 `[P3]`

- **问题背景**：`BuildListItem.tsx:65` 用 `key={category + index}`；插入 / 排序组件时索引变化会复用错误 DOM，导致展开状态串位与动画抖动（UX-07）。
- **实施方案**：以 `category` 或组件 `id` 作为稳定 key；无 id 时生成稳定派生 key。
- **预期效果**：组件插入 / 替换时无状态串位，减少无谓重渲染。

---

## 五、未来展望（路线图）

| 阶段           | 时间窗口 | 主题               | 包含建议                                               |
| :------------- | :------- | :----------------- | :----------------------------------------------------- |
| 近期（v4.5.x） | 2 周内   | 稳定性与数据可信度 | OPT-01 / OPT-04 / OPT-08 / OPT-09                      |
| 中期（v4.6.x） | 1 个月   | 加载性能与架构收敛 | OPT-02 / OPT-03 / OPT-05 / OPT-06 / OPT-07             |
| 长期（v5.x）   | 季度     | 体验精细化         | OPT-10 / OPT-11 / OPT-12；评估 Next 16 / React 19 升级 |

> 升级 Next 主版本前须复核 `next.config.mjs`、`proxy.ts`、ESLint 配置与 Supabase Auth cookie 处理，按 [变更日志](../../CHANGELOG.md) 逐项验证。

---

## 相关文档

- [任务清单](../tasks.md)
- [架构概览](../architecture/overview.md)
- [功能模块说明](../product/feature-modules.md)
- [测试规范](../development/testing.md)

---

**文档路径**: `/docs/optimization/improvements.md`
**最后更新**: 2026-12-30
**版本**: v4.4.16
