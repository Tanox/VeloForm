# 数据模型规范

> **路径**: `/docs/api/data-models.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

本文档定义 Veloform 的数据实体、字段约束、数据库 schema 与三车型默认配置。应用层类型定义以 `src/types/index.ts` 为准，云端 schema 以 `supabase/migrations/` 下的幂等迁移脚本为准；应用层 camelCase 与数据库 snake_case 的映射由 `src/lib/supabase-service.ts`（`rowToConfiguration` / `configurationToRow`）完成。

---

## 一、应用层类型（`src/types/index.ts`）

### 1. BikeType 与 ComponentCategory

```typescript
export type BikeType = 'Road' | 'MTB' | 'Fold';

export type ComponentCategory =
  | 'Frame'
  | 'Drivetrain'
  | 'Wheelset'
  | 'Suspension'
  | 'Cockpit'
  | 'Tires';
```

- `Suspension` 仅用于 MTB 车型。
- 组件分类对应的规格类型：`FrameSpecs` / `DrivetrainSpecs` / `WheelsetSpecs` / `SuspensionSpecs` / `CockpitSpecs` / `TireSpecs`。

### 2. ConfigComponent

```typescript
interface ConfigComponentBase {
  id: string;
  name: string;
  price: number;      // 模拟成本（USD）
  weight: number;     // 克（grams）
  bikeType: BikeType;
  brand?: string;
  model?: string;
  description?: string;
  rating?: number;       // 0–5
  reviewCount?: number;
  imageUrl?: string;
}

export type ConfigComponent<T extends ComponentCategory = ComponentCategory> =
  ConfigComponentBase & {
    category: T;
    specs?: ComponentSpecsMap[T];
  };
```

| 字段          | 类型       | 必填 | 说明                                             |
| :------------ | :--------- | :--- | :----------------------------------------------- |
| `id`          | `string`   | 是   | 组件标识（如 `road-drivetrain-1`、`d1`）         |
| `name`        | `string`   | 是   | 显示名称                                         |
| `price`       | `number`   | 是   | 模拟价格，允许小数，非负                         |
| `weight`      | `number`   | 是   | 重量（克），允许小数，非负                       |
| `bikeType`    | `BikeType` | 是   | 关联车型                                         |
| `category`    | `ComponentCategory` | 是 | 组件分类                                   |
| `brand` / `model` / `description` | `string` | 否 | 品牌、型号、说明                           |
| `rating` / `reviewCount` | `number` | 否 | 评分与评价数                                   |
| `imageUrl`    | `string`   | 否   | 图片地址（站内相对路径或白名单远程域名）         |
| `specs`       | `ComponentSpecsMap[category]` | 否 | 按分类约束的规格对象            |

### 3. Configuration

```typescript
export interface Configuration {
  id: string;          // 云端 uuid，或本地草稿 `local_<timestamp>` / Documented 草稿 id
  userId?: string;
  bikeType: BikeType;
  name: string;
  components: ConfigComponent[];
  totalCost: number;
  estimatedWeight: number; // kg（含基础重量）
  createdAt?: Date;
  updatedAt?: Date;
  description?: string;
  tags?: string[];
}
```

**派生公式**（唯一口径：`src/lib/config-totals.ts`）：

```typescript
// 过滤非有限值，负值钳制为 0
totalCost = Σ Math.max(0, comp.price);
componentWeight = Σ Math.max(0, comp.weight); // grams
estimatedWeight = (APP_CONSTANTS.BASE_WEIGHTS[bikeType] + componentWeight) / 1000;
```

基础重量 `BASE_WEIGHTS`：`Road = 900g`、`MTB = 1800g`、`Fold = 2000g`。

**保存校验**（`src/lib/config-service.ts`）：保存前使用 `ShareableConfigSchema` 校验 `bikeType` / `name`（1–200 字符）/ `components`（≤50 项）及每项结构（见 [分享链接 schema](../architecture/data-flow.md#6-分享链接生成与还原)）。

---

## 二、Supabase / PostgreSQL schema

迁移按文件名顺序执行，均支持重复运行：

| 顺序 | 文件                                                                       | 作用                                                     |
| :--- | :------------------------------------------------------------------------- | :------------------------------------------------------- |
| 1    | `supabase/migrations/20260619000000_initial_schema.sql`                    | 建表、索引、`updated_at` 触发器、RLS 策略                |
| 2    | `supabase/migrations/20260718000000_harden_rls_select_policy.sql`          | SELECT 策略收紧为仅所有者                                |
| 3    | `supabase/migrations/20261110000000_numeric_precision_and_constraints.sql` | `total_cost` / `estimated_weight` 改 numeric、非负约束、策略限定 `authenticated` |

### 1. `public.configurations`（用户配置）

| 列                 | 类型            | 约束 / 默认值                                                         | 应用层字段        |
| :----------------- | :-------------- | :-------------------------------------------------------------------- | :---------------- |
| `id`               | `uuid`          | PK，`DEFAULT uuid_generate_v4()`                                      | `id`              |
| `user_id`          | `uuid`          | `REFERENCES auth.users(id) ON DELETE CASCADE`（可空）                 | `userId`          |
| `bike_type`        | `text`          | `NOT NULL`，`CHECK (bike_type IN ('Road','MTB','Fold'))`              | `bikeType`        |
| `name`             | `text`          | `NOT NULL`，`CHECK (char_length(name) <= 200)`                        | `name`            |
| `components`       | `jsonb`         | `NOT NULL DEFAULT '[]'::jsonb`，内嵌组件快照                          | `components`      |
| `total_cost`       | `numeric(12,2)` | `NOT NULL DEFAULT 0`，`CHECK (total_cost >= 0)`                       | `totalCost`       |
| `estimated_weight` | `numeric(10,2)` | `NOT NULL DEFAULT 0`，`CHECK (estimated_weight >= 0)`                 | `estimatedWeight` |
| `description`      | `text`          | 可空                                                                  | `description`     |
| `tags`             | `text[]`        | `DEFAULT '{}'`                                                        | `tags`            |
| `created_at`       | `timestamptz`   | `NOT NULL DEFAULT now()`                                              | `createdAt`       |
| `updated_at`       | `timestamptz`   | `NOT NULL DEFAULT now()`，由 `set_configurations_updated_at` 触发器刷新 | `updatedAt`     |

索引：`idx_configurations_user_id`、`idx_configurations_bike_type`、`idx_configurations_updated_at (updated_at DESC)`。

**RLS（仅 `authenticated`）**：SELECT / UPDATE / DELETE `USING (auth.uid() = user_id)`；INSERT `WITH CHECK (auth.uid() IS NOT NULL AND auth.uid() = user_id)`。游客（anon）无权读写。

### 2. `public.components`（预留组件目录表）

| 列           | 类型        | 约束 / 默认值                     |
| :----------- | :---------- | :-------------------------------- |
| `id`         | `text`      | PK                                |
| `category`   | `text`      | `NOT NULL`                        |
| `bike_type`  | `text`      | `NOT NULL`                        |
| `name`       | `text`      | `NOT NULL`                        |
| `brand` / `model` / `description` / `image_url` | `text` | 可空           |
| `price`      | `integer`   | `NOT NULL DEFAULT 0`              |
| `weight`     | `integer`   | `NOT NULL DEFAULT 0`              |
| `specs`      | `jsonb`     | `DEFAULT '{}'::jsonb`             |
| `created_at` / `updated_at` | `timestamptz` | `NOT NULL DEFAULT now()` |

索引：`idx_components_category`、`idx_components_bike_type`。RLS：仅 SELECT 公开只读（`USING (true)`），无公开写入策略。

> 当前应用版本的组件数据来自 `src/lib/constants/defaults.ts` 与 `src/lib/data/` 静态模块，尚未读写 `components` 表；该表为后续云端组件目录预留。

### 3. ER 关系

```mermaid
erDiagram
    AUTH_USERS ||--o{ CONFIGURATIONS : owns

    AUTH_USERS {
        uuid id PK "auth.uid()"
        string email "auth.users.email"
    }

    CONFIGURATIONS {
        uuid id PK "uuid_generate_v4()"
        uuid user_id FK "auth.users(id), RLS auth.uid() = user_id"
        text bike_type "Road | MTB | Fold"
        text name "<= 200 chars"
        jsonb components "组件快照数组"
        numeric total_cost "numeric(12,2) >= 0"
        numeric estimated_weight "numeric(10,2) >= 0"
        text description
        text_array tags
        timestamptz created_at
        timestamptz updated_at
    }

    COMPONENTS {
        text id PK
        text category
        text bike_type
        text name
        integer price
        integer weight
        jsonb specs
    }
```

`components` 表与 `configurations` 无外键关系，属于独立的公开只读字典。

---

## 三、默认配置数据（`src/lib/constants/defaults.ts`）

### Road 默认组件（基础重量 900g）

| ID                 | Category   | Name                                      | Price | Weight |
| ------------------ | ---------- | ----------------------------------------- | ----: | -----: |
| `road-drivetrain-1` | Drivetrain | Shimano Dura-Ace Di2 R9200               | $4200 |  2430g |
| `road-wheelset-1`   | Wheelset   | Roval Rapide CLX II                      | $2800 |  1520g |
| `road-cockpit-1`    | Cockpit    | Roval Rapide Cockpit                     |  $600 |   310g |
| `road-tires-1`      | Tires      | Specialized S-Works Turbo 2Bliss Ready 28c |  $180 |   480g |

### MTB 默认组件（基础重量 1800g）

| ID               | Category   | Name                           | Price | Weight |
| ---------------- | ---------- | ------------------------------ | ----: | -----: |
| `mtb-drivetrain-1` | Drivetrain | Shimano XTR Di2 M9100        | $3800 |  1920g |
| `mtb-suspension-1` | Suspension | Fox 34 Float Factory GRIP2   | $1050 |  1738g |
| `mtb-wheelset-1`   | Wheelset   | Roval Traverse SL II 29      | $1500 |  1720g |
| `mtb-tires-1`      | Tires      | Maxxis Minion DHR II 3C MaxxTerra |  $140 |   790g |

### Fold 默认组件（基础重量 2000g）

| ID                | Category   | Name                                    | Price | Weight |
| ----------------- | ---------- | --------------------------------------- | ----: | -----: |
| `fold-frame-1`     | Frame      | Brompton Superlight Main Frame          | $1400 |  1800g |
| `fold-drivetrain-1` | Drivetrain | Shimano Alfine Di2 SG-S7051-11         | $1200 |  1765g |
| `fold-wheelset-1`  | Wheelset   | Brompton Superlight Wheelset            |  $450 |  1240g |
| `fold-cockpit-1`   | Cockpit    | Brompton M-Type Handlebar               |  $120 |   310g |
| `fold-tires-1`     | Tires      | Schwalbe Marathon Racer 16x1-1/3        |   $65 |   370g |

> 修改默认数据须同步更新本表与 `src/lib/constants.test.ts` 相关断言。

---

## 数据验证规则

| 层级         | 实现位置                                   | 规则                                                                 |
| :----------- | :----------------------------------------- | :------------------------------------------------------------------- |
| 保存前校验   | `config-service.ts` + `shareable-config.ts` | `ShareableConfigSchema`：车型枚举、名称 1–200、组件 0–50 项及字段范围 |
| 分享链接解析 | `shareable-config.ts`                      | 长度 ≤10000 → base64 解码 → JSON → zod 校验；拒绝危险图片协议       |
| 认证输入     | `auth-validators.ts`                       | 邮箱格式、密码最小长度                                               |
| 价格 / 重量  | `config-totals.ts`                         | 过滤 `NaN` / `Infinity`，负值按 0 计                                 |
| 数据库约束   | `supabase/migrations/`                     | NOT NULL / CHECK / 外键 / 触发器 / RLS                               |

---

## 相关文档

- [API 接口文档](./supabase-api.md)
- [架构概览](../architecture/overview.md)
- [功能模块说明](../product/feature-modules.md)

---

**文档路径**: `/docs/api/data-models.md`
**最后更新**: 2026-12-30
**版本**: v4.4.16
