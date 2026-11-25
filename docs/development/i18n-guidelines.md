# 国际化规范

> **路径**: `/docs/development/i18n-guidelines.md`
> **版本**: v4.4.13
> **更新日期**: 2026-11-25

## 概述

本文档定义 Veloform 的国际化的语言范围、词条结构、切换与持久化、格式化及测试要求。适用于所有含用户可见文本的 UI、组件与内容文案。

**约束性质**：本规范为 L4 专题规范；新增语言或改变默认语言属于产品决策，须更新 [`SPEC.md`](../SPEC.md) 与 [`CHANGELOG.md`](../../CHANGELOG.md)。

---

## 语言范围与优先级

| 项目          | 现行值                                                              | 约束                                               |
| :------------ | :------------------------------------------------------------------ | :------------------------------------------------- |
| 支持语言      | `en` / `zh-CN` / `ja`                                               | 三语词条必须齐全，缺词回退 `en`，再缺则返回 key    |
| 默认语言      | `en`                                                                | 既有产品决策；变更需显式评审                       |
| `<html lang>` | 与当前语言同步（`en` / `zh-CN` / `ja`）                             | 由 `syncDocumentLanguage` 维护，禁止硬编码为固定值 |
| 语言扩展      | 新增语言须同步更新枚举校验、`translations` 注册、语言切换 UI 与测试 | 不得只新增词条文件                                 |

用户全局语言偏好为「简体中文 → 繁体中文 → 英文」；本项目现行 `en / zh-CN / ja` 是历史形成的范围，新增语言时应评估是否按该偏好补齐简体中文 / 繁体中文，但不得静默改变现行默认语言。

---

## 词条结构

```
src/lib/i18n/
├── index.ts          # store、t()、回退、持久化、<html lang> 同步
├── types.ts          # Translations 契约（结构由 schema/ 生成）
├── schema/           # 各命名空间类型定义
├── en.ts / zh-CN.ts / ja.ts  # 聚合器（satisfies Translations）
└── locales/
    ├── en/  zh-CN/  ja/     # 按命名空间拆分（nav、configurator、footer…）
```

### 强制要求

1. 聚合器必须用 `satisfies Translations` 做编译期键对齐，缺失键直接构建失败。
2. 同一 key 在三语中必须存在且语义一致；新增 key 时三语同时提交。
3. UI 中**禁止硬编码用户可见文案**（含价格单位、按钮文案、空状态、错误提示）；统一通过 `useTranslation()` 获取。
4. 数组型词条（如页脚链接）用 `readonly string[]`，消费方通过类型断言收窄时须确保词条存在。

---

## 语言切换与持久化

- 切换入口覆盖全部支持语言，当前为三语循环；切换后同步更新 `<html lang>`。
- 偏好写入 `localStorage`（key：`veloform-language`），**读取时做枚举白名单校验**，非法值回退浏览器语言 → `en`。
- 读写须经 `safeLocalStorage()`，兼容 SSR 与隐私模式；禁止裸用 `window.localStorage`。
- SSR 首屏与客户端首次渲染使用相同默认语言，持久化语言在挂载后的 effect 中应用，避免 hydration 不一致。
- 依赖 `t()` 的 `useMemo` / `useCallback` 缓存须将语言或语言相关值纳入依赖数组，否则切换语言后文案不刷新。

---

## 格式化

| 内容     | 函数                                      | 规则                                                                 |
| :------- | :---------------------------------------- | :------------------------------------------------------------------- |
| 货币     | `formatCurrency(value, currency, locale)` | 默认 `zh-CN` / `CNY`；调用方按当前语言注入 locale；非有限数按 0 处理 |
| 重量     | `formatWeight(value, unit)`               | 保留 2 位小数；`undefined` / `NaN` 返回 `— kg`，不得抛错             |
| 日期时间 | `Intl.DateTimeFormat`                     | 按当前语言注入 locale，禁止依赖服务器时区假设                        |

单位换算统一使用 `APP_CONSTANTS.WEIGHT_CONVERSION_FACTOR`，不得在组件中硬编码 `1000`。

---

## 测试要求

- `i18n.test.ts` 覆盖三语键对齐、缺词回退、非法持久化值回退与语言切换。
- 新增语言或命名空间须补充对应运行时用例；仅依赖编译期 `satisfies` 不足以防止运行时缺词。
- 涉及文案的组件测试应至少在一种非默认语言下断言关键文本。

---

## 相关文档

- [编码规范](./coding-standards.md)
- [组件设计规范](../architecture/component-design.md)
- [测试规范](./testing.md)

---

**文档路径**: `/docs/development/i18n-guidelines.md`
**最后更新**: 2026-11-25
**版本**: v4.4.13
