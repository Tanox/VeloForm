# 数据流

> **路径**: `/docs/architecture/data-flow.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

本文档描述 Veloform 运行时的关键数据流：初始化、编辑与计算、保存、登录合并、配置库操作、分享链接、版本历史、主题与国际化、快捷键。所有代码均为客户端逻辑，无自建 API 路由；云端访问经 `@supabase/supabase-js` 直连 Supabase。

## 1. 启动初始化

```mermaid
flowchart TD
  A[浏览器加载页面] --> B[layout.tsx<br/>Providers / ThemeProvider / Toaster]
  B --> C[SyncProvider 挂载]
  C --> D[rehydrate 4 个 persist store]
  D --> E[订阅 Supabase 认证变化]
  B --> F[useI18nInit<br/>读取 veloform-language，设置 html lang]
  B --> G[useSharedConfig<br/>解析 ?config= 分享参数]
  B --> H[OnboardingGuide<br/>检查 veloform_onboarding_v2]
```

- **Store 水合**：`SyncProvider` 在 `useEffect` 中依次调用 `useConfigStore`、`useUserStore`、`useCompareStore`、`useConfigUIStore` 的 `persist.rehydrate()`（所有 store 均 `skipHydration: true`），完成后再建立认证订阅，避免 SSR 水合不一致。
- **国际化初始化**：`useI18nInit` 读取 `veloform-language`（校验为 `en` / `zh-CN` / `ja` 之一，默认 `en`），应用语言并同步 `<html lang>`。
- **分享参数**：`useSharedConfig` 在首次挂载与 `popstate` 时解析 `?config=`，见第 6 节。
- **主题**：`next-themes` 以 `defaultTheme="system"`、`enableSystem`、`disableTransitionOnChange` 初始化，用户可通过 `ThemeToggle` 切换并持久化。

## 2. 配置编辑与实时计算

```
用户点击组件 → ComponentSelector / ComponentDetailModal
  → useConfigStore.replaceComponent(newComponent)
  → components 更新
  → useTotalCost() / useTotalWeight() 等细粒度选择器重算
  → calculateTotals(components, activeType) 返回 { totalCost, estimatedWeight }
```

计算口径（`src/lib/config-totals.ts`）：

- `totalCost = Σ max(0, price)`（负价按 0 处理）
- `estimatedWeight = (BASE_WEIGHTS[type] + Σ max(0, weight)) / 1000`，单位 kg
- `BASE_WEIGHTS`：Road 900、MTB 1800、Fold 2000（克）；`WEIGHT_CONVERSION_FACTOR = 1000`

切换车型（`setActiveType`）会整体替换为该车型默认组件，并清空 `configId` / `manualConfigName`。

## 3. 保存配置

```mermaid
sequenceDiagram
  participant U as 用户（按钮/快捷键 S）
  participant CS as config-service.saveConfiguration
  participant ST as Zustand Stores
  participant SB as Supabase (configurations)
  participant T as toast

  U->>CS: 触发保存
  CS->>CS: saveInFlight 锁（已有进行中请求则复用）
  CS->>ST: buildConfigurationFromStore() + calculateTotals
  CS->>CS: ShareableConfigSchema.safeParse 校验
  alt 校验失败
    CS->>T: error「Configuration data is invalid, cannot save」
  else 未配置 Supabase
    CS->>T: warning「Cloud sync unavailable, saved locally」
  else 未登录
    CS->>T: warning「Please sign in to sync to cloud; saved locally」
  else 已登录且云端可用
    CS->>SB: insert 草稿（local_ 前缀）或 update 已有 uuid
    SB-->>CS: 返回 id / 抛错
    alt 错误码 42501
      CS->>T: error「Permission denied. Please log in.」
    else 错误码 PGRST301
      CS->>T: warning「Cloud service unavailable, saved locally」
    else 其它错误
      CS->>T: error「Failed to sync with cloud, saved locally」
    else 成功
      CS->>T: success「Configuration saved to cloud」
    end
  end
  CS->>ST: 写入 compareStore.myConfigs（按 id 新增或替换）
  CS->>ST: 仅回写 configStore.configId
```

关键实现（`src/lib/config-service.ts`）：

- `buildConfigurationFromStore()`：`id = configId || 'local_' + Date.now()`，`userId = userId || 'anonymous'`，`name = manualConfigName || '<车型> Build'`。
- **模块级 `saveInFlight` 锁**：按钮与快捷键共享，避免并发 insert 生成重复记录。
- **保存前校验**：复用 `ShareableConfigSchema`（zod）校验 `bikeType` / `name` / `components`，失败则中止。
- **云端降级**：未配置 Supabase 或未登录时明确提示并仅保存本地，避免「假云端 ID」造成静默丢数据。
- **回写范围**：只回写 `configStore.configId`，不覆盖 `await` 期间用户的改名或切换车型。
- 云端保存细节（`src/lib/supabase-service.ts`）：`local_` 前缀走 insert 并 `.select('id').single()`；已有 uuid 走 update（0 行视为错误）；失败向上抛出，由 `config-service` 统一提示。

## 4. 登录与云端合并

```mermaid
sequenceDiagram
  participant AU as Supabase Auth
  participant SP as SyncProvider
  participant API as supabase-service
  participant SY as config-sync
  participant ST as Stores

  AU-->>SP: onAuthStateChange(user)
  alt user 为 null（登出）
    SP->>ST: userStore.setUserId(null)
    Note over ST: 本地配置属于设备，不清空
  else 已登录
    SP->>ST: userStore.setUserId(user.uid)
    SP->>API: loadConfigurationsFromSupabase(user.uid)
    alt 加载成功
      API-->>SP: remote[]
      SP->>SY: mergeConfigurations(local, remote)
      SY-->>SP: merged[]（同 id 取 updatedAt 较新者，相同取云端；本地独有草稿保留；按时间倒序）
      SP->>ST: compareStore.setMyConfigs(merged)
    else 加载失败
      SP->>SP: 记录日志并保留本地数据（绝不以空数组覆盖）
    end
  end
```

- 认证由 `AuthModal`（邮箱 / 密码登录、注册、登出）调用 `src/lib/auth.ts` 的 `loginWithEmail` / `signUpWithEmail` / `logout` 完成；`loginWithGoogle` 已在 `auth.ts` 导出但**尚未接入界面**。
- `SyncProvider` 在组件卸载时取消 `subscribeToAuthChanges` 订阅，避免泄漏。

## 5. 配置库操作与删除

- **列表加载**：登录后由 `SyncProvider` 拉取云端配置并与本地合并写入 `compareStore.myConfigs`；未登录时仅展示本地配置。
- **删除**（`config-service.deleteConfiguration(configId)`）：
  - 若 Supabase 已配置且 `configId` 不以 `local_` 开头：调用 `deleteConfigurationFromSupabase(configId, userId)`（删除语句带 `user_id` 双重过滤），成功后提示 `Configuration deleted from cloud`。
  - 云端删除失败：记录 warning，提示 `Deleted locally but may still exist in cloud`，随后仍执行本地删除。
  - 最后调用 `compareStore.deleteConfiguration(configId)`，同时从 `myConfigs` 与 `comparingConfigIds` 中移除。
- **对比**：`toggleCompare(id)` 最多保留 3 个（`MAX_COMPARE`），超出时静默忽略。

## 6. 分享链接与还原

```mermaid
flowchart LR
  A[当前配置] --> B[generateShareableConfigLink<br/>activeType + components + name]
  B --> C[ShareableConfigSchema 校验 + 裁剪字段]
  C --> D[JSON → UTF-8 → base64 分块编码]
  D --> E{"长度 ≤ 10000?"}
  E -- 否 --> F[返回错误，不生成链接]
  E -- 是 --> G["`${origin}/?config=${encodeURIComponent(encoded)}`"]
  G --> H[访问链接]
  H --> I[useSharedConfig 解析 /?config=]
  I --> J[parseShareableConfig: 长度/格式/zod 校验]
  J -- 无效 --> K[toast error 分享链接无效或已损坏]
  J -- 有效 --> L[loadConfiguration 载入车型/组件/名称]
  L --> M[clearConfigParam: 仅删除 config 保留其它 query/hash]
```

- 编码实现在 `src/lib/shareable-config.ts`：`MAX_CONFIG_LENGTH = 10000`；base64 结果再经 `encodeURIComponent` 拼接，消费端 `URLSearchParams.get('config')` 自动解码。
- `clearConfigParam()` 使用 `history.replaceState`，仅移除 `config` 参数，保留其它查询参数与 hash；`useSharedConfig` 同时监听 `popstate`，支持浏览器前进/后退再次载入。
- 分享面板另提供「导出 JSON」：`exportConfiguration()` 输出包含 `name`、`bikeType`、`totalCost`、`estimatedWeight`、精简后的 `components`（`category` / `name` / `price` / `weight`）与 `exportedAt` 的格式化 JSON。

## 7. 版本历史

- 存储：`src/lib/config-history.ts` 以 `veloform-config-history` 键把当前配置快照写入 localStorage，最多保留 10 条。
- 交互：`src/components/configurator/VersionHistory.tsx` 支持手动保存快照、恢复快照（`loadConfiguration`）与删除快照；入口为摘要条上的「历史」按钮。

## 8. 主题与国际化

- **主题**：`next-themes` 以系统主题为默认值（`defaultTheme="system"`、`enableSystem`、`disableTransitionOnChange`），`ThemeToggle` 切换 light/dark/system，偏好由 `next-themes` 持久化。
- **国际化**：`src/lib/i18n/index.ts` 内置 `en` / `zh-CN` / `ja` 词条字典，`t(key)` 按当前语言取值；缺失词条回退英文，仍缺失则返回 key 本身；默认语言 `en`，偏好持久化到 `veloform-language`；语言切换更新 `<html lang>`。

## 9. 键盘快捷键

`src/lib/hooks/useKeyboardShortcuts.ts`（仅配置器页面挂载）：

| 按键 | 行为 |
|---|---|
| `S` | 调用 `saveConfiguration()` 保存配置 |
| `R` | `resetToDefaults()` 重置为当前车型默认配置 |
| `1` / `2` / `3` | 切换公路车 / 山地车 / 折叠车 |

在 `INPUT`、`TEXTAREA`、`contenteditable` 元素内，或按住 `Ctrl` / `Cmd` / `Alt` 时不触发。

## 错误与降级策略

| 场景 | 处理 |
|---|---|
| 组件选择器 / 保存状态 | 仅存在于 `useConfigUIStore`，`partialize: () => ({})` 不落盘 |
| localStorage 读写异常 | `safeJSONStorage` / `safeLocalStorage()` 捕获后降级 |
| 云端保存失败 | 仍写入本地 `myConfigs`，按错误码给出 toast |
| 云端加载失败 | 保留本地配置，不覆盖为空 |
| 分享链接超长或非法 | 拒绝生成 / 拒绝载入并提示 |
| 错误边界 | `ClientErrorBoundary` 包裹应用，具体见 `src/components/ui/error-boundary.tsx` |

## 相关文档

- [架构概览](./overview.md)
- [状态管理](./state-management.md)
- [数据模型](../api/data-models.md)
- [API 文档](../api/supabase-api.md)

---

**最后更新**: 2026-12-30
**版本**: v4.4.16
