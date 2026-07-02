# Supabase API 接口规范 (v3.8.0)

> **路径**: `/openspec/api/supabase-api.md`  
> **版本**: v3.8.0  
> **更新日期**: 2026-07-02

## 概述

Veloform 使用 Supabase 作为后端数据库和认证服务，通过 `@supabase/supabase-js` SDK 进行数据操作。本文档定义所有数据库表的结构、安全规则和 API 契约。

---

## 服务初始化

### 客户端初始化

```typescript
// lib/supabase.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!

export const supabase: SupabaseClient = createClient(supabaseUrl, supabaseAnonKey)
```

### 服务端初始化（可选）

```typescript
// lib/supabase-server.ts
import { createClient, SupabaseClient } from '@supabase/supabase-js'
import { cookies } from 'next/headers'

export function createServerClient() {
  const cookieStore = cookies()
  
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    {
      auth: {
        persistSession: false,
      },
      cookies: {
        get(name: string) {
          return cookieStore.get(name)?.value
        },
      },
    }
  )
}
```

---

## 数据库 Schema

### 1. configurations 表

存储用户保存的自行车配置。

**Schema**:

| 列名 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | `uuid` | PK, default: `gen_random_uuid()` | 配置唯一 ID |
| `user_id` | `uuid` | FK → `auth.users.id`, NOT NULL | 所有者 ID |
| `bike_type` | `text` | NOT NULL | 车型：`Road` / `MTB` / `Fold` |
| `name` | `text` | NOT NULL | 配置名称（最大 200 字符） |
| `components` | `jsonb` | NOT NULL | 组件列表（ConfigComponent[]） |
| `total_cost` | `numeric` | NOT NULL | 总成本（USD） |
| `estimated_weight` | `numeric` | NOT NULL | 估算重量（kg） |
| `created_at` | `timestamptz` | default: `now()` | 创建时间 |
| `updated_at` | `timestamptz` | default: `now()` | 更新时间 |

**示例记录**：

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "user_id": "auth_user_123",
  "bike_type": "Road",
  "name": "周末赛车配置",
  "components": [
    {
      "id": "frame_road_sl8",
      "category": "Frame",
      "name": "S-Works Tarmac SL8 Frame",
      "price": 3500,
      "weight": 795
    }
  ],
  "total_cost": 8500,
  "estimated_weight": 6.8,
  "created_at": "2026-07-02T14:30:00Z",
  "updated_at": "2026-07-02T14:30:00Z"
}
```

### 2. components 表（可选，用于全局组件字典）

存储可用组件列表。

**Schema**:

| 列名 | 类型 | 约束 | 说明 |
|------|------|------|------|
| `id` | `text` | PK | 组件 ID（如 `frame_road_sl8`） |
| `category` | `text` | NOT NULL | 组件类别 |
| `bike_type` | `text` | NOT NULL | 适用车型 |
| `name` | `text` | NOT NULL | 显示名称 |
| `price` | `numeric` | NOT NULL | 价格（USD） |
| `weight` | `numeric` | NOT NULL | 重量（grams） |
| `specs` | `text` | | 规格描述 |

---

## Row Level Security (RLS) 策略

### configurations 表策略

```sql
-- 启用 RLS
alter table configurations enable row level security;

-- 用户只能读取自己的配置
create policy "Users can view own configurations"
  on configurations for select
  using (auth.uid() = user_id);

-- 用户只能插入自己的配置
create policy "Users can insert own configurations"
  on configurations for insert
  with check (auth.uid() = user_id);

-- 用户只能更新自己的配置
create policy "Users can update own configurations"
  on configurations for update
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);

-- 用户只能删除自己的配置
create policy "Users can delete own configurations"
  on configurations for delete
  using (auth.uid() = user_id);
```

---

## API 接口

### 1. 保存配置

**函数**: `saveConfiguration(config: Omit<Configuration, 'id' | 'createdAt'>): Promise<Configuration>`

**行为**：
- 新配置：执行 INSERT
- 已有配置：执行 UPDATE（根据 `id`）

**实现**：

```typescript
// lib/supabase-service.ts
import { supabase } from './supabase'

export async function saveConfiguration(
  config: Partial<Configuration> & { bike_type: string; name: string }
): Promise<Configuration> {
  const { data: userData, error: userError } = await supabase.auth.getUser()
  
  if (userError || !userData.user) {
    throw new Error('User not authenticated')
  }
  
  const userId = userData.user.id
  const now = new Date().toISOString()
  
  // 计算总价格和重量
  const totalCost = config.components?.reduce((sum, c) => sum + c.price, 0) ?? 0
  const baseWeight = { Road: 0.9, MTB: 1.8, Fold: 2.0 }[config.bike_type] ?? 1.0
  const componentWeight = (config.components?.reduce((sum, c) => sum + c.weight, 0) ?? 0) / 1000
  const estimatedWeight = baseWeight + componentWeight
  
  const configData = {
    user_id: userId,
    bike_type: config.bike_type,
    name: config.name,
    components: config.components ?? [],
    total_cost: totalCost,
    estimated_weight: estimatedWeight,
    updated_at: now,
  }
  
  if (config.id) {
    // 更新已有配置
    const { data, error } = await supabase
      .from('configurations')
      .update(configData)
      .eq('id', config.id)
      .eq('user_id', userId)
      .select()
      .single()
      
    if (error) throw error
    return data as unknown as Configuration
  } else {
    // 创建新配置
    const { data, error } = await supabase
      .from('configurations')
      .insert({
        ...configData,
        created_at: now,
      })
      .select()
      .single()
      
    if (error) throw error
    return data as unknown as Configuration
  }
}
```

### 2. 获取用户配置列表

**函数**: `getUserConfigurations(): Promise<Configuration[]>`

**实现**：

```typescript
export async function getUserConfigurations(): Promise<Configuration[]> {
  const { data: userData, error: userError } = await supabase.auth.getUser()
  
  if (userError || !userData.user) {
    return []
  }
  
  const { data, error } = await supabase
    .from('configurations')
    .select('*')
    .eq('user_id', userData.user.id)
    .order('updated_at', { ascending: false })
  
  if (error) {
    console.error('Failed to fetch configurations:', error)
    return []
  }
  
  return data as unknown as Configuration[]
}
```

### 3. 删除配置

**函数**: `deleteConfiguration(id: string): Promise<void>`

**实现**：

```typescript
export async function deleteConfiguration(id: string): Promise<void> {
  const { data: userData, error: userError } = await supabase.auth.getUser()
  
  if (userError || !userData.user) {
    throw new Error('User not authenticated')
  }
  
  const { error } = await supabase
    .from('configurations')
    .delete()
    .eq('id', id)
    .eq('user_id', userData.user.id)
  
  if (error) throw error
}
```

### 4. 获取全局组件字典（可选）

**函数**: `getComponentsFromDB(bikeType?: BikeType): Promise<DatabaseComponent[]>`

**实现**：

```typescript
export async function getComponentsFromDB(
  bikeType?: BikeType
): Promise<DatabaseComponent[]> {
  let query = supabase
    .from('components')
    .select('*')
  
  if (bikeType) {
    query = query.eq('bike_type', bikeType)
  }
  
  const { data, error } = await query.order('category', { ascending: true })
  
  if (error) {
    console.error('Failed to fetch components:', error)
    return []
  }
  
  return data as unknown as DatabaseComponent[]
}
```

---

## 错误处理

### 常见错误

| 错误代码 | 说明 | 处理方式 |
|---------|------|---------|
| `PGRST116` | JWT 过期 | 刷新 token 或重新登录 |
| `23505` | 唯一约束冲突 | 提示用户修改配置名称 |
| `42P01` | 表不存在 | 检查数据库迁移是否运行 |
| `42501` | 权限不足（RLS） | 检查用户认证状态 |

### 重试策略

```typescript
// 指数退避重试
async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries: number = 3
): Promise<T> {
  let lastError: any
  
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn()
    } catch (error) {
      lastError = error
      
      if (i < maxRetries - 1) {
        const delay = Math.pow(2, i) * 1000  // 1s, 2s, 4s
        await new Promise(resolve => setTimeout(resolve, delay))
      }
    }
  }
  
  throw lastError
}
```

---

## 相关文档

- [数据模型规范](../api/data-models.md)
- [架构概览](../architecture/overview.md)
- [开发规范](../development/coding-standards.md)

---

**文档路径**: `/openspec/api/supabase-api.md`  
**最后更新**: 2026-07-02  
**版本**: v3.8.0
