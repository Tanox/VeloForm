# 性能优化指南

> **路径**: `/docs/performance/optimization.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 目标与原则

- **首屏优先**：首页优先渲染核心配置器（车型选择、组件清单、摘要条），营销区块延后加载。
- **减少无效重渲染**：状态订阅保持原子化，派生计算按需执行。
- **构建稳健**：不依赖构建期外网（字体、图片走本地 / 白名单），避免 CI 与离线环境失败。
- **尊重用户偏好**：系统开启「减少动态效果」时降低动画与过渡。

## 已落地的优化

| 类别 | 实现 | 位置 |
|---|---|---|
| 首屏代码分包 | `Pricing`、`Cta`、`RecommendedConfigs` 使用 `next/dynamic` 动态导入 | `src/app/page.tsx` |
| 原子状态订阅 | 每个 store 提供细粒度 selector（如 `useActiveType`、`useComponents`、`useTotalCost`、`useTotalWeight`），避免整对象订阅 | `src/lib/stores/*.ts` |
| 派生值不落存储 | 总价与重量由 `calculateTotals()` 即时计算，避免重复存储与失同步 | `src/lib/config-totals.ts` |
| 字体加载策略 | 不使用 `next/font/google`；字体通过 `globals.css` 的 `--font-display` / `--font-sans` CSS 变量定义并包含系统字体栈回退，构建不依赖外网 | `src/app/globals.css`、`src/app/layout.tsx` |
| 样式拆分 | 全局样式按目录拆分为 `src/app/styles/` 下 `design-system`（15）、`preflight`（4）、`tokens`（1）、`utilities`（15）共 35 个分片，由 `npm run split:styles`（`scripts/split-styles.mjs`）生成 | `src/app/styles/` |
| CSS 管道 | PostCSS + Tailwind CSS + Autoprefixer，生产构建自动压缩与加前缀 | `postcss.config.mjs`、`tailwind.config.mjs` |
| 图片白名单 | `next.config.mjs` 的 `images.remotePatterns` 仅允许 Supabase Storage、Unsplash、`trae-api-cn.mchost.guru`，与 CSP `img-src` 一致 | `next.config.mjs`、`src/middleware.ts` |
| 静态资源缓存 | middleware 对 `/_next/static`、`/_next/image` 与静态扩展名设置 `Cache-Control: public, max-age=31536000, immutable`；`vercel.json` 为 `/assets/*`、`.js`、`.css` 设置长缓存，`.ico` / `.svg` 为 86400 | `src/middleware.ts`、`vercel.json` |
| 减少动态效果 | `useClientReducedMotion()` 封装 framer-motion 的 `useReducedMotion`，SSR 与首帧返回稳定默认值，避免水合不一致；组件按偏好跳过动画 | `src/lib/hooks/use-client-reduced-motion.ts` |
| 主题切换防闪烁 | `next-themes` 启用 `disableTransitionOnChange`，切换主题时禁用过渡 | `src/app/providers.tsx` |
| 水合安全 | 所有持久化 store `skipHydration: true`，由 `SyncProvider` 在客户端统一 `rehydrate()`，避免 SSR/CSR 不一致 | `src/lib/stores/*.ts`、`src/components/layout/SyncProvider.tsx` |
| 并发保存保护 | 模块级 `saveInFlight` 锁合并在途保存请求，避免重复 insert | `src/lib/config-service.ts` |
| 安全存储读写 | `safeJSONStorage` / `safeLocalStorage()` 捕获异常并降级，避免存储异常阻塞渲染 | `src/lib/storage.ts` |
| 第三方脚本 | GA4 仅在 `NODE_ENV === 'production'` 且配置了合法 `NEXT_PUBLIC_GA_MEASUREMENT_ID` 时以 `strategy="afterInteractive"` 加载，开启 `anonymize_ip` | `src/components/google-analytics.tsx` |
| 隔离构建产物 | 本地可通过 `NEXT_DIST_DIR=.tmp/next/build` 或 `npm run build:tmp` 将构建输出放到 `.tmp/`，默认仍为 `.next`（Vercel 约定） | `next.config.mjs`、`scripts/build-tmp.mjs` |
| 国际化字典内联 | `en` / `zh-CN` / `ja` 词条按 schema 与 locales 拆分并以静态 TS 模块打包，无运行时网络请求 | `src/lib/i18n/` |
| 错误边界 | `ClientErrorBoundary` 包裹应用，避免单点异常导致整页白屏 | `src/components/layout/ClientErrorBoundary.tsx` |

## 性能指标与度量方式

当前仓库**未建立性能基线**（无 Lighthouse CI / Web Vitals 上报 / bundle 体积门禁），可手动度量：

| 指标 | 建议目标 | 度量方式 |
|---|---|---|
| LCP | < 2.5s（4G / 中端移动设备） | Chrome DevTools Performance / Lighthouse |
| INP | < 200ms | Lighthouse / Web Vitals 扩展 |
| CLS | < 0.1 | Lighthouse |
| 首屏 JS | 以构建输出为准，逐步下降 | `npm run build` 输出的 Route 尺寸表 |
| 首屏 CSS | 以构建输出为准 | 同上 |

说明：`package.json` **未提供 `analyze` 脚本**，也未引入 `@next/bundle-analyzer`；如需分析产物可使用 `npm run build:tmp` 后检查 `.tmp/next/build/static/` 下的 chunk 大小。

## 后续优化方向

详细评估与实施方案见 [优化建议与未来展望](../optimization/improvements.md)：

- **OPT-01**：继续为首屏外弹窗 / 图表组件（`ComponentDetailModal`、`ShareModal`、`VersionHistory` 等）评估 `next/dynamic` 分包。
- **OPT-02**：评估 `src/app/styles/` 分片按需加载的收益（当前为全局入口统一导入）。
- **OPT-03**：装饰性动效组件延迟加载与减少动态效果的进一步落实。
- **OPT-04 / OPT-08 / OPT-09**：服务层解耦、请求超时与重试、错误分支回归测试。

## 优化时的注意事项

1. 动态导入的区块需保留骨架屏或占位高度，避免 CLS 上升（仓库已有 `SectionSkeleton` / `Skeleton` 组件可复用）。
2. 引入新字体或外部资源前，同步更新 CSP 白名单并评估对构建离线性的影响。
3. 修改样式拆分逻辑后运行 `npm run split:styles` 并确认 `format:check` 与 `build` 通过。
4. 不新增 `next/font/google` 等构建期外网依赖。
5. 改动性能相关代码后按 [测试指南](../development/testing.md) 与 [CI/CD](../development/ci-cd.md) 运行本地门禁。

## 相关文档

- [架构概览](../architecture/overview.md)
- [优化建议](../optimization/improvements.md)
- [CI/CD](../development/ci-cd.md)
- [任务清单](../tasks.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
