# 状态管理

> **路径**: `/docs/architecture/state-management.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

Veloform 的状态层基于 **Zustand + persist 中间件**，按领域拆分为 4 个独立 store，全部位于 `src/lib/stores/`：

- 所有持久化 store 配置 `skipHydration: true`，由 `src/components/layout/SyncProvider.tsx` 在客户端挂载后统一调用 `rehydrate()`，避免 Next.js SSR 水合不一致。
- 统一使用 `src/lib/storage.ts` 的 `safeJSONStorage` 作为存储适配器（读写异常降级，不抛出）。
- 派生值（总价、总重）不落存储，按需通过 `calculateTotals()` 计算。

## Store 一览

| Store | 文件 | 持久化 key | 是否落盘 | 职责 |
|---|---|---|---|---|
| `useConfigStore` | `src/lib/stores/config-store.ts` | `veloform-config-storage` | 是 | 当前配置（车型、组件、配置 ID、手动名称） |
| `useCompareStore` | `src/lib/stores/compare-store.ts` | `veloform-compare-storage` | 是 | 我的配置列表与对比选择（最多 3 个） |
| `useUserStore` | `src/lib/stores/user-store.ts` | `veloform-user-storage` | 是 | 当前用户 ID |
| `useConfigUIStore` | `src/lib/stores/config-ui-store.ts` | `veloform-config-ui-storage` | 否 | 组件选择器、编辑目标、保存中标记 |

## 各 Store 详情

### useConfigStore

| State | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `activeType` | `BikeType`（`'Road' \| 'MTB' \| 'Fold'`） | `'Road'` | 当前车型 |
| `components` | `ConfigComponent[]` | `getDefaultsForType('Road')` | 当前选中的组件清单 |
| `configId` | `string \| null` | `null` | 对应云端 / 本地配置的 ID |
| `manualConfigName` | `string \| null` | `null` | 用户手动命名的配置名 |

| Action | 说明 |
|---|---|
| `setActiveType(type)` | 切换车型，同时重置为对应默认组件，并清空 `configId` 与 `manualConfigName` |
| `replaceComponent(newComponent)` | 按 `category` 替换组件，其余保持不变 |
| `setComponents(components)` | 直接覆盖组件清单 |
| `loadConfiguration(config)` | 载入配置（车型、组件、可选 `configId` / `manualConfigName`），用于保存恢复与分享链接 |
| `resetToDefaults()` | 保留当前车型，重置组件为默认值并清空 `configId` / `manualConfigName` |
| `getTotalCost()` / `getTotalWeight()` | 通过 `calculateTotals()` 即时计算总价与估算重量 |

细粒度选择器（减少无关重渲染）：
`useActiveType`、`useComponents`、`useConfigId`、`useManualConfigName`、`useTotalCost`、`useTotalWeight`。

### useCompareStore

| State | 类型 | 说明 |
|---|---|---|
| `comparingConfigIds` | `string[]` | 参与对比的配置 ID，常量 `MAX_COMPARE = 3` |
| `myConfigs` | `Configuration[]` | 本地保存的配置列表（同时承载云端合并结果） |

| Action | 说明 |
|---|---|
| `toggleCompare(configId)` | 已选则移除；未选且未达上限则加入；达到 3 个时**新增请求被忽略**（不弹提示） |
| `clearCompare()` | 清空对比列表 |
| `getComparingConfigs()` | 按 `comparingConfigIds` 顺序返回对应配置（过滤缺失项） |
| `setMyConfigs(configs)` | 覆写配置列表（登录合并、云端加载后写回） |
| `addMyConfig(config)` | 新增单条配置 |
| `updateMyConfig(config)` | 按 `id` 替换单条配置 |
| `deleteConfiguration(configId)` | 从配置列表与对比列表中同时移除该配置 |

选择器：`useMyConfigs`、`useComparingConfigIds`、`useComparingConfigs`。

### useUserStore

| State | 类型 | 说明 |
|---|---|---|
| `userId` | `string \| null` | 仅保存当前登录用户 ID |

Actions：`setUserId(userId)`、`clearUser()`；选择器：`useUserId`。

认证会话本身由 Supabase Auth 管理（`src/lib/auth.ts`），此 store 只缓存用户 ID 供组件与同步逻辑使用。

### useConfigUIStore

| State | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `showComponentSelector` | `boolean` | `false` | 组件选择面板是否打开 |
| `editingComponentId` | `string` | `''` | 正在编辑的组件 ID |
| `isSaving` | `boolean` | `false` | 保存请求进行中 |

Actions：`toggleComponentSelector(componentId?)`、`openComponentSelector(componentId?)`、`closeComponentSelector()`、`setEditingComponentId(componentId)`、`setSaving(saving)`。
选择器：`useShowComponentSelector`、`useEditingComponentId`、`useIsSaving`。

该 store 声明持久化 key 但配置了 `partialize: () => ({})`，因此**不写入任何字段**，避免刷新后停留在「保存中」或弹窗残留。

## 非 Store 的 localStorage 键

| key | 读写位置 | 内容 |
|---|---|---|
| `veloform-config-history` | `src/lib/config-history.ts` | 当前配置的历史快照（最多保留 10 条），供版本历史面板展示与恢复 |
| `veloform-language` | `src/lib/i18n/index.ts` | 语言偏好（`en` / `zh-CN` / `ja`） |
| `veloform_onboarding_v2` | `src/components/onboarding/OnboardingGuide.tsx` | 新手引导已读标记（`'true'`） |

## 状态更新约定

1. 只通过 store action 修改状态，不在组件内直接改写 store 对象。
2. 总价与总重始终由 `calculateTotals(components, activeType)` 派生（见 `src/lib/config-totals.ts`），不写入 store。
3. 切换车型通过 `setActiveType` 整体替换默认组件，不做跨车型局部混合。
4. 云端读写统一由服务层完成后写回 store：`config-service.ts` → `useCompareStore` / `useConfigStore`；登录合并由 `SyncProvider` 调用 `mergeConfigurations()` 后 `setMyConfigs()`。
5. 云端加载失败时保留本地数据，不以空数组覆盖。
6. 新增持久化字段须同步确认 `skipHydration` + `SyncProvider` 的 rehydrate 流程，以及 `partialize` 是否需要排除瞬时字段。

## 数据流向

```mermaid
flowchart LR
  A[用户交互] --> B[Store Action]
  B --> C[persist 写 localStorage]
  B --> D[细粒度选择器触发重渲染]
  E[SyncProvider rehydrate] --> B
  F[config-service / Supabase] --> B
  B --> G[calculateTotals 派生总价/总重]
```

## 相关文档

- [架构概览](./overview.md)
- [数据流](./data-flow.md)
- [数据模型](../api/data-models.md)
- [组件设计](./component-design.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
