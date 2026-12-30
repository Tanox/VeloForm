# 功能模块说明

> **路径**: `/docs/product/feature-modules.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

本文档按用户可感知的能力划分 Veloform 的功能模块，说明每块的入口、核心逻辑、关键状态与业务流程图。实现细节见 [架构概览](../architecture/overview.md) 与 [数据流设计](../architecture/data-flow.md)。

---

## 一、模块总览

| 模块           | 用户价值                              | 入口组件                                       | 核心逻辑                                                     | 主要状态                              |
| :------------- | :------------------------------------ | :--------------------------------------------- | :----------------------------------------------------------- | :------------------------------------ |
| 车型选择       | 切换 Road / MTB / Fold 并载入默认配置 | `BikeTypeSelector.tsx`                         | `config-store.ts` `setActiveType`                            | `activeType`、`components`            |
| 组件选择与替换 | 浏览候选、详情、促销价并替换部件      | `BuildList.tsx`、`ComponentSelector.tsx`       | `component-alternatives.ts`、`recommended-configs.ts`        | `editingComponentId`、`components[]`  |
| 价格与重量计算 | 实时反馈整车成本与重量                | `SummaryPanel.tsx`、`CostBreakdownChart.tsx`   | `config-totals.ts`（唯一口径）                               | `useTotalCost`、`useTotalWeight`      |
| 配置库与对比   | 保存多方案、并排比较、加载历史        | `library/page.tsx`、`ComparePanel.tsx`         | `compare-store.ts`（最多 3 项）                              | `myConfigs[]`、`comparingConfigIds[]` |
| 保存与云同步   | 本地草稿 + 登录用户跨设备同步         | `SummaryPanel.actions.tsx`、`SyncProvider.tsx` | `config-service.ts`、`supabase-service.ts`、`config-sync.ts` | `configId`、`userId`、`isSaving`      |
| 认证           | 邮箱密码登录 / 注册 / 登出（Google 已预留未接入 UI） | `AuthModal.tsx`                                | `auth.ts`、`auth-validators.ts`                              | `useUserStore.userId`                 |
| 分享链接       | 生成 / 还原带配置的 URL               | `ShareModal.tsx`、`use-shared-config.ts`       | `shareable-config.ts`（zod 校验）                            | `?config=`                            |
| 版本历史       | 本地快照（最多 10 条）                | `VersionHistory.tsx`                           | `config-history.ts`                                          | `ConfigSnapshot[]`                    |
| 引导与彩蛋     | 新手引导、庆祝动效、Konami 彩蛋       | `OnboardingGuide.tsx`、`DelightLayer.tsx`      | `onboarding-steps.ts`、`whimsy-copy.ts`                      | `veloform_onboarding_v2`              |
| 国际化与主题   | 三语切换、深浅主题                    | `Navbar.tsx`、`ThemeToggle.tsx`                | `lib/i18n/index.ts`、`next-themes`                           | `language`、`theme`                   |

---

## 二、模块说明

### 2.1 车型选择

- **入口**：`src/components/configurator/BikeTypeSelector.tsx`
- **逻辑**：点击车型卡片、横向滑动或键盘 `1/2/3` → `setActiveType(type)` → 载入该车型默认组件，清空 `configId` 与自定义名称。
- **关键约束**：切换车型会**重置当前未保存配置**；已保存方案需在配置库中加载。
- **状态**：`activeType: 'Road' | 'MTB' | 'Fold'`。

### 2.2 组件选择与替换

- **入口**：`BuildList.tsx` 列表项 → `ComponentSelector.tsx` 弹窗；详情由 `ComponentDetailModal.tsx` 展示。
- **逻辑**：按分类筛选候选 → 展示推荐 / 促销折扣 → 选择后 `replaceComponent()` 按 category 替换。
- **关键约束**：价格与重量由 `config-totals.ts` 统一计算，组件数据来自 `src/lib/data/`，推荐配置见 `recommended-configs.ts`。

### 2.3 价格与重量计算

- **入口**：`SummaryPanel.tsx`、`CostBreakdownChart.tsx`
- **公式**：`totalCost = Σ max(0, price)`；`estimatedWeight = (BASE_WEIGHTS[type] + Σ max(0, weight)) / WEIGHT_CONVERSION_FACTOR`（Road 900 / MTB 1800 / Fold 2000 克，`WEIGHT_CONVERSION_FACTOR = 1000`）。
- **统一口径**：`src/lib/config-totals.ts`，禁止在组件内另写求和或硬编码换算系数；负值价格 / 重量按 0 处理。

### 2.4 配置库与对比

- **入口**：`src/app/library/page.tsx`
- **逻辑**：从 `myConfigs` 加载 → 勾选最多 3 条 → `ComparePanel` 按分类展示最优值 → 可加载某条配置回配置器或删除。
- **关键约束**：超过 3 条时静默忽略（见优化建议 UX-04）；删除同时尝试云端删除并提示本地结果。

### 2.5 认证与角色

| 角色     | 可做                                            | 不可做                   | 权限强制方                             |
| :------- | :---------------------------------------------- | :----------------------- | :------------------------------------- |
| 游客     | 配置、算价、本地草稿、分享、快照、最多 3 条对比 | 云端写入 / 读取他人配置  | 前端降级提示 + Supabase RLS            |
| 登录用户 | 上述全部 + 自己的云端配置 CRUD、跨设备同步      | 读写他人配置（RLS 拒绝） | Supabase RLS（`auth.uid() = user_id`） |

无后台管理员角色；`components` 目录表对所有角色公开只读。

### 2.6 保存与云同步

见下文 [核心流程图](#三核心业务流程图)。

---

## 三、核心业务流程图

### 3.1 保存配置

```mermaid
flowchart TD
    A[用户点击保存 / 按 S] --> B{saveInFlight?}
    B -- 是 --> Z[复用进行中的保存]
    B -- 否 --> C[构建 Configuration<br/>local_ 前缀表示草稿]
    C --> D{zod 校验通过?}
    D -- 否 --> E[toast 错误并终止]
    D -- 是 --> F{云已配置且已登录?}
    F -- 否 --> G[提示已本地保存]
    F -- 是 --> H[insert 草稿 或 update 已有 uuid]
    H --> I{云端返回成功?}
    I -- 否 --> J[按错误码提示<br/>保留本地数据]
    I -- 是 --> K[回写云端 id]
    G --> L[写入 compareStore.myConfigs]
    J --> L
    K --> L
    L --> M[仅回写 configId<br/>finally 释放锁]
```

关键实现：`config-service.ts:56`、`supabase-service.ts:69`、`config-sync.ts:16`。

### 3.2 登录与云端同步

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as AuthModal / supabase-js
    participant S as SyncProvider
    participant C as config-sync
    participant R as Supabase RLS

    U->>A: 邮箱密码登录 / 注册 / 登出
    A->>S: onAuthStateChange(user)
    S->>S: setUserId(uid)
    S->>R: SELECT configurations WHERE user_id=uid
    R-->>S: 仅返回本人记录
    S->>C: mergeConfigurations(local, remote)
    C-->>S: 同 id 取较新，本地独有保留
    S->>U: 配置库合并展示
    Note over S: 加载失败仅记日志，不清空本地
    Note over S: 登出仅清 userId，本地配置保留
```

### 3.3 分享链接生成与还原

```mermaid
flowchart LR
    A[当前配置] --> B[encodeShareableConfig<br/>UTF-8 base64]
    B --> C[encodeURIComponent<br/>拼 /?config=]
    C --> D[用户打开链接]
    D --> E[use-shared-config 读取参数]
    E --> F{长度/base64/JSON/zod 校验}
    F -- 失败 --> G[toast 错误，保留 URL]
    F -- 通过 --> H[loadConfiguration 载入配置]
    H --> I[清除 config 参数<br/>保留其它 query/hash]
    I --> J[成功提示]
```

关键实现：`shareable-config.ts:99`（校验/编码）、`use-shared-config.ts:40`（消费端）。

---

## 四、关键逻辑索引

| 逻辑               | 文件                          | 说明                                            |
| :----------------- | :---------------------------- | :---------------------------------------------- |
| 配置构建与保存编排 | `src/lib/config-service.ts`   | 校验、云端降级、错误码提示、写回 store          |
| 云端 CRUD          | `src/lib/supabase-service.ts` | insert / update / select / delete，0 行视为失败 |
| 合并策略           | `src/lib/config-sync.ts`      | 按 `updatedAt` 取新，本地草稿永不丢             |
| 唯一计算口径       | `src/lib/config-totals.ts`    | 价格 / 重量统一入口                             |
| 分享校验           | `src/lib/shareable-config.ts` | zod 白名单 + 长度限制 + URL 安全编码            |
| 输入校验           | `src/lib/auth-validators.ts`  | 邮箱格式、密码最小长度                          |
| 本地快照           | `src/lib/config-history.ts`   | localStorage，最多 10 条                        |

---

## 相关文档

- [用户操作指南](../user/user-guide.md)
- [API 接口文档](../api/supabase-api.md)
- [优化建议与未来展望](../optimization/improvements.md)
- [数据流设计](../architecture/data-flow.md)

---

**文档路径**: `/docs/product/feature-modules.md`
**最后更新**: 2026-12-30
**版本**: v4.4.16
