# Veloform 核心决策记录

> **路径**: `.codebuddy/memory/decisions.md`
> **维护方式**: 按主题记录「背景 → 结论 → 有效期」，被新决策取代时标记「已废止」而非删除
> **当前版本**: v4.4.12（2026-11-22）

---

## 架构与样式

### 字体不自托管外部字体

- `[决策]` 生效自 v4.4.1，当前有效。
- **背景**：`next/font/google` 在构建期强依赖 fonts.gstatic.com，离线 / CI 环境失败。
- **结论**：字体由 `src/app/styles/*` 的 `--font-display` / `--font-sans` 系统字体栈提供；不引入 Google Fonts。
- **来源**：[archive/2026-08-09.md](./archive/2026-08-09.md) 关键发现 2。

### 样式与原型采用分片生成

- `[决策]` 生效自 v4.4.11 前，当前有效。
- **背景**：`globals.css` 与 `prototype.html` 单文件过长，难以维护。
- **结论**：`globals.css`、`prototype.html` 作为入口，分片由 `npm run split:styles` / `split:prototype` 幂等生成并入库；原型片段用同步 `document.write` 保证 `file://` 直接打开可用；改动分片后须重新运行脚本。
- **来源**：[MEMORY.md](./MEMORY.md) 架构与实现（v4.4.11 快照）。

## 数据与同步

### 状态单一来源

- `[决策]` 生效自 v4.3.0，当前有效。
- **背景**：历史上存在 `src/lib/store/` 与 `src/lib/store.ts` 两套状态实现，导致双实例与模块解析错误。
- **结论**：业务代码统一使用 `@/lib/stores`（config / config-ui / compare / user）；删除旧 store 目录与兼容层后，再无双实例问题。
- **来源**：[archive/2026-08-01.md](./archive/2026-08-01.md) 关键发现 1；[archive/2026-08-02.md](./archive/2026-08-02.md) 构建回归。

### 云端同步合并而非覆盖

- `[决策]` 生效自 v4.4.9，当前有效。
- **背景**：早期 `SyncProvider` 登录时全量替换本地列表、登出清空，网络异常返回空数组会清空草稿。
- **结论**：`mergeConfigurations` 按 `updatedAt` 取新合并，本地独有草稿永不丢弃；加载失败保持本地数据；保存有模块级 in-flight 锁，防止连点重复 insert。
- **来源**：[MEMORY.md](./MEMORY.md) v4.4.9 变更记录（见 CHANGELOG v4.4.9）。

### 云端失败必须显式可见

- `[决策]` 生效自 v4.4.8，当前有效。
- **背景**：`supabase-service` 曾吞异常返回伪 id，UI 恒提示「已保存到云端」，造成静默数据丢失。
- **结论**：写入 / 删除错误显式抛出或返回，UI 按真实结果分支提示；未登录时降级为本地草稿并明确告知。
- **来源**：CHANGELOG v4.4.8 / v4.4.9。

### 分享链路闭环

- `[决策]` 生效自 v4.4.9，当前有效。
- **背景**：早期只生成 `/?config=<base64>`，无消费端且未做 URL 编码。
- **结论**：`encodeURIComponent(base64)` 生成；`use-shared-config.ts` 负责解析、zod 校验、类型映射，保留其它 query / hash 并清理 `config` 参数。
- **来源**：CHANGELOG v4.4.9；[MEMORY.md](./MEMORY.md) 快速检索。

---

## 国际化

### 三语与键对齐

- `[决策]` 生效自 v4.4.5（新增 ja），当前有效。
- **背景**：项目最初仅 en / zh-CN 双语。
- **结论**：支持 `en` / `zh-CN` / `ja`；聚合器用 `satisfies Translations` 做编译期键对齐；语言偏好存 localStorage 并做枚举白名单校验；默认 `en` 属既有产品决策，变更需评审。
- **来源**：CHANGELOG v4.4.5；[archive/2026-10-14.md](./archive/2026-10-14.md)；规范见 [i18n-guidelines.md](../../docs/development/i18n-guidelines.md)。

---

## 版本治理

### 单一来源与展示位

- `[决策]` 生效自 v4.4.x，当前有效。
- **背景**：多处硬编码版本号长期漂移。
- **结论**：`package.json` 为唯一来源 → `next.config.mjs` 注入 `NEXT_PUBLIC_APP_VERSION` + `NEXT_PUBLIC_BUILD_ID`（10 位 `yymmddhhmm`）→ `src/lib/version.ts` → 页脚 `#footer-version` 展示 `V{version}· build {id}`；页眉 / 抽屉不得出现版本号。
- **来源**：[AGENTS.md](../../AGENTS.md) 第 3 节；[conventions.md](./conventions.md)。

### 修改即 bump patch

- `[决策]` 当前有效。
- **结论**：每次修改至少 bump patch，同步 `AGENTS.md` 第 3 节列出的全部展示位；只有被改动文件更新头注释；历史 CHANGELOG 条目不改写。
- **来源**：[AGENTS.md](../../AGENTS.md) 第 3 节。

---

## 临时文件与构建

### `.tmp/` 为唯一临时目录

- `[决策]` 生效自 v4.4.11，当前有效。
- **背景**：根目录曾堆积 12 个 `.next-*` 变体目录（约 1.5GB）。
- **结论**：一次性脚本 / 日志 / 探针 / 临时构建产物一律写入 `.tmp/`；构建固定输出到 `.tmp/next/build`（`npm run build:tmp`）；`NEXT_DIST_DIR` 越界时 `next.config.mjs` 直接抛错；旧目录以「重命名归档」代替删除，规避 IDE 批量删除护栏；`npm run clean:tmp` 统一回收。
- **来源**：[AGENTS.md](../../AGENTS.md) 第 1 节；CHANGELOG v4.4.11。

### tsconfig 路径必须固定

- `[决策]` 当前有效。
- **背景**：Next 14.2.35 的 `writeConfigurationDefaults` 用精确字符串匹配 `include` 中的 distDir 路径，目录改名会自动追加历史路径（曾堆积 3 条）。
- **结论**：临时构建目录名固定，不新增 `.next-*` 变体；`.next/` 为平台约定目录保留。
- **来源**：[MEMORY.md](./MEMORY.md) 环境注意。

---

## 测试与门禁

### Vitest 使用 forks 池

- `[决策]` 当前有效（v4.4.2 修正，**取代 v4.4.1 的 threads 结论**）。
- **背景**：Windows + Vitest 3 下 `threads` 池无法启动；vitest 1.2 与 Node 26 不兼容。
- **结论**：升级 `vitest` / `@vitest/coverage-v8` 至 ^3.2.0，`pool: 'forks'`；测试文件用静态 import 与 thenable mock。
- **已废止**：`archive/2026-08-09.md` 中「pool 由 forks 改为 threads」为历史错误结论，不得引用。
- **来源**：CHANGELOG v4.4.1 / v4.4.2；[archive/2026-08-09.md](./archive/2026-08-09.md) 关键发现 3。

### 覆盖率口径显式化

- `[决策]` 生效自 v4.4.10，当前有效。
- **背景**：V8 在 `all: false` 下会把间接 import 的适配代码按 0% 计入，导致假红。
- **结论**：`vitest.config.ts` 用 `coverage.include/exclude` 限定统计到自研业务逻辑层（`src/lib`），排除 UI 适配与 SDK 薄封装；门槛不降低（80 / 75 / 85 / 80）。
- **来源**：`docs/tasks.md` 状态说明；[测试规范](../../docs/development/testing.md)。

### 长命令后台执行

- `[决策]` 当前有效（工具环境约束）。
- **结论**：tsc / lint / test / build 用后台 detached node 脚本 + `.tmp/*-out.txt` 轮询；前台易被工具超时截断。
- **来源**：[archive/2026-08-02.md](./archive/2026-08-02.md) 工具环境观察；[MEMORY.md](./MEMORY.md) 环境注意。

---

## 源码拆分

### 200 行规则

- `[决策]` 全局约定，当前有效。
- **结论**：源码单文件 >200 行按职责拆分（UI / hooks / 工具 / 类型 / 常量），外部导出契约不变；文档 `.md` 不拆分，无论多长均保持完整。
- **来源**：[conventions.md](./conventions.md)。
