# Supabase API 接口规范 (v3.8.0)

## 概述

Veloform 使用 **Supabase** 作为后端数据库和认证服务，通过 `@supabase/supabase-js` SDK 进行数据操作。本文档定义所有数据库表结构、RLS 安全策略、环境变量配置和 API 契约。

Supabase 提供：
- **Postgres 数据库**：关系型数据库，支持完整 SQL
- **Row Level Security (RLS)**：精细的行列级权限控制
- **Firebase Auth**：邮箱/密码 + Google OAuth 登录
- **自动 API**：通过 PostgREST 自动生成 RESTful API

---

## 客户端初始化

### 环境检查

**函数**: `isSupabaseConfigured()`

**位置**: `src/lib/supabase.ts`

**返回值**: `boolean`

**行为**：检查 Supabase 是否已正确配置（环境变量存在且不为默认值）

```typescript
// src/lib/supabase.ts
export function isSupabaseConfigured(): boolean {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL;
  return !!(url && url !== 'YOUR_SUPABASE_URL');
}
```

### 获取客户端实例

**函数**: `getSupabaseClient()`

**位置**: `src/lib/supabase.ts`

**返回值**: `SupabaseClient | null`

**行为**：
- 浏览器环境：单例模式，首次调用时创建并缓存
- SSR 环境：每次创建新实例
- 未配置时返回 `null`

```typescript
// src/lib/supabase.ts
export function getSupabaseClient(): SupabaseClient | null {
  if (!isSupabaseConfigured()) {
    return null;
  }

  // SSR 环境
  if (typeof window === 'undefined') {
    return createClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL!,
      process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
    );
  }

  // 浏览器环境：单例
  if (clientSingleton) {
    return clientSingleton;
  }

  clientSingleton = createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      auth: {
        persistSession: true,
        autoRefreshToken: true,
        detectSessionInUrl: true,
      },
    }
  );

  return clientSingleton;
}
```

---

## 认证服务

### 获取当前用户

**函数**: `getCurrentUser()`

**位置**: `src/lib/auth.ts`

**返回值**: `Promise<SupabaseUser | null>`

**行为**：通过 `client.auth.getUser()` 获取当前登录用户

```typescript
export const getCurrentUser = async (): Promise<SupabaseUser | null> => {
  const client = getSupabaseClient();
  if (!client) return null;

  const { data: { user }, error } = await client.auth.getUser();
  if (error || !user) return null;

  return {
    uid: user.id,
    email: user.email ?? null,
  };
};
```

### 邮箱密码登录

**函数**: `loginWithEmail(email, password)`

**位置**: `src/lib/auth.ts`

**返回值**: `Promise<SupabaseUser>`

```typescript
export const loginWithEmail = async (
  email: string,
  password: string
): Promise<SupabaseUser> => {
  const client = getSupabaseClient();
  if (!client) throw new Error('Supabase not configured');

  const { data, error } = await client.auth.signInWithPassword({
    email,
    password,
  });

  if (error || !data.user) throw error || new Error('Login failed');

  return {
    uid: data.user.id,
    email: data.user.email ?? null,
  };
};
```

### Google OAuth 登录

**函数**: `loginWithGoogle()`

**位置**: `src/lib/auth.ts`

**返回值**: `Promise<void>`

**行为**：触发 Google OAuth 弹窗，成功后在 URL 中返回 session

```typescript
export const loginWithGoogle = async (): Promise<void> => {
  const client = getSupabaseClient();
  if (!client) throw new Error('Supabase not configured');

  const { error } = await client.auth.signInWithOAuth({
    provider: 'google',
  });

  if (error) throw error;
};
```

### 登出

**函数**: `logout()`

**位置**: `src/lib/auth.ts`

**返回值**: `Promise<void>`

```typescript
export const logout = async (): Promise<void> => {
  const client = getSupabaseClient();
  if (!client) return;
  await client.auth.signOut();
};
```

### 订阅认证状态变化

**函数**: `subscribeToAuthChanges(callback)`

**位置**: `src/lib/auth.ts`

**参数**：
- `callback`: `(user: SupabaseUser | null) => void`

**返回值**: `() => void`（取消订阅函数）

```typescript
export const subscribeToAuthChanges = (
  callback: (user: SupabaseUser | null) => void
): (() => void) => {
  const client = getSupabaseClient();
  if (!client) return () => {};

  const { data: { subscription } } = client.auth.onAuthStateChange(
    (_event, session) => {
      if (session?.user) {
        callback({
          uid: session.user.id,
          email: session.user.email ?? null,
        });
      } else {
        callback(null);
      }
    }
  );

  return () => { subscription.unsubscribe(); };
};
```

---

## 配置管理 API

### 1. 保存配置

**函数**: `saveConfigurationToSupabase(config, userId?)`

**位置**: `src/lib/supabase-service.ts`

**参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `config` | `Configuration` | Yes | 配置对象 |
| `userId` | `string` | No | 用户 ID（未提供时跳过 userId 字段） |

**返回值**: `Promise<string>` — 返回新建或更新后的配置 ID

**行为**：
- 如果 `config.id` 存在且不以 `local_` 开头：执行 `update`
- 如果 `config.id` 不存在或以 `local_` 开头：执行 `insert`，返回新 ID
- 自动设置 `updated_at` 为服务端时间戳
- 首次保存时设置 `created_at`

**示例**：

```typescript
import { saveConfigurationToSupabase } from '@/lib/supabase-service';

const config: Configuration = {
  bikeType: 'Road',
  name: 'My Custom Build',
  components: [...],
  totalCost: 8500,
  estimatedWeight: 6.8,
};

const configId = await saveConfigurationToSupabase(config, userId);
// configId: 'abc123...' (UUID)
```

**错误处理**：

| 错误场景 | 处理方式 |
|---------|---------|
| Supabase 未配置 | 返回 `config.id || local_${Date.now()}`，静默降级到 localStorage |
| 网络错误 | 抛出错误，由调用方处理 |
| RLS 拒绝 | 抛出错误，提示用户重新登录 |

**优雅降级**：

当 Supabase 未配置时，系统自动降级到 localStorage：

```typescript
const configId = await saveConfigurationToSupabase(config, userId);
if (configId.startsWith('local_')) {
  console.log('Saved to localStorage (Supabase not configured)');
}
```

---

### 2. 获取用户配置列表

**函数**: `loadConfigurationsFromSupabase(userId?)`

**位置**: `src/lib/supabase-service.ts`

**参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `userId` | `string` | No | 用户 ID（未提供时从 `config.userId` 读取） |

**返回值**: `Promise<Configuration[]>`

**查询条件**：
- Table: `configurations`
- Filter: `user_id == userId`（当 `userId` 提供时）
- Order: `updated_at DESC`

**示例**：

```typescript
import { loadConfigurationsFromSupabase } from '@/lib/supabase-service';

const configs = await loadConfigurationsFromSupabase();
// Returns: [{ id: '...', name: 'My Road Bike', ... }, ...]
```

**错误处理**：

| 错误场景 | 处理方式 |
|---------|---------|
| Supabase 未配置 | 返回空数组 `[]`，静默降级 |
| 网络错误 | 返回空数组，log 错误 |
| RLS 拒绝 | 返回空数组，提示用户重新登录 |

---

### 3. 删除配置

**函数**: `deleteConfigurationFromSupabase(configId)`

**位置**: `src/lib/supabase-service.ts`

**参数**：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `configId` | `string` | Yes | 要删除的配置 ID |

**返回值**: `Promise<void>`

**示例**：

```typescript
import { deleteConfigurationFromSupabase } from '@/lib/supabase-service';

await deleteConfigurationFromSupabase('abc123...');
```

**错误处理**：

| 错误场景 | 处理方式 |
|---------|---------|
| Supabase 未配置 | 静默返回，降级到 localStorage |
| RLS 拒绝（非所有者） | 抛出错误，由调用方处理 |

---

## 数据模型

### configurations 表

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `uuid` | PK | 自动生成 |
| `user_id` | `uuid` | No* | Firebase Auth 用户 ID（匿名用户为 null） |
| `bike_type` | `text` | Yes | `'Road'` \| `'MTB'` \| `'Fold'` |
| `name` | `text` | Yes | 配置名称 |
| `components` | `jsonb` | Yes | 组件列表（序列化 Configuration['components']） |
| `total_cost` | `numeric` | Yes | 总价格 |
| `estimated_weight` | `numeric` | Yes | 预估重量（kg） |
| `description` | `text` | No | 可选描述 |
| `tags` | `text[]` | No | 可选标签 |
| `created_at` | `timestamptz` | Yes | 自动设置 |
| `updated_at` | `timestamptz` | Yes | 自动更新 |

### 类型映射

```typescript
// src/lib/supabase-service.ts

interface SupabaseConfigRow {
  id: string;
  user_id: string | null;
  bike_type: string;
  name: string;
  components: unknown;  // JSONB → Configuration['components']
  total_cost: number;
  estimated_weight: number;
  description: string | null;
  tags: string[] | null;
  created_at: string;
  updated_at: string;
}

// 行 → Configuration
function rowToConfiguration(row: SupabaseConfigRow): Configuration { ... }

// Configuration → 行（写入时）
function configurationToRow(config: Configuration, userId?: string): Record<string, unknown> { ... }
```

---

## Row Level Security (RLS) 策略

Supabase 通过 RLS 控制数据访问权限。需在 SQL Editor 中执行 `supabase/migrations/20260619000000_initial_schema.sql` 来设置。

### 策略规则

| 操作 | 条件 | 说明 |
|------|------|------|
| SELECT | `user_id = auth.uid()` OR `user_id IS NULL` | 用户可读取自己的配置和匿名配置 |
| INSERT | `user_id = auth.uid()` OR `user_id IS NULL` | 登录用户关联 userId；匿名用户为 null |
| UPDATE | `user_id = auth.uid()` | 仅所有者可更新 |
| DELETE | `user_id = auth.uid()` | 仅所有者可删除 |

### 应用层降级

当 RLS 拒绝操作时，Supabase 返回错误。应用层捕获后降级到 localStorage：

```typescript
try {
  await deleteConfigurationFromSupabase(configId);
} catch (error) {
  // RLS 拒绝 → 从 localStorage 删除
  console.warn('Supabase delete failed, using local fallback:', error);
  localStorage.removeItem(`veloform_${configId}`);
}
```

---

## 环境变量配置

### .env 文件

```bash
# Supabase（必填）
NEXT_PUBLIC_SUPABASE_URL=https://abcd projective.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...

# 可选：服务端角色密钥（用于管理员操作）
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
```

### 获取方式

1. 访问 [Supabase Dashboard](https://supabase.com/dashboard)
2. 选择项目 → Project Settings → API
3. 复制 `URL` 和 `anon public` key 到 `.env`

---

## 错误类型

Supabase JS SDK 错误格式：

```typescript
interface SupabaseError {
  message: string;       // 人类可读信息
  details: string | null;
  hint: string | null;
  code: string | null;  // Postgres 错误码（如 '42501' = RLS 拒绝）
}
```

### 常见错误处理

```typescript
import { saveConfigurationToSupabase } from '@/lib/supabase-service';

try {
  const id = await saveConfigurationToSupabase(config, userId);
  console.log('Saved:', id);
} catch (error: any) {
  if (error.code === '42501') {
    alert('Permission denied. Please log in again.');
  } else if (error.message?.includes('Failed to fetch')) {
    alert('Network error. Please check your connection.');
  } else {
    alert('Error: ' + error.message);
  }
}
```

---

## Supabase  vs Supabase 对照

| 功能 | Firebase (旧) | Supabase (新) |
|------|-------------|-------------|
| 数据库 | Firestore（NoSQL） | Postgres（关系型） |
| 安全规则 | Firestore Rules（自定义 DSL） | RLS（SQL 策略） |
| 认证 | Firebase Auth | Firebase Auth（基于 GoTrue） |
| Realtime | Firestore listeners | Supabase Realtime（基于 PostgreSQL 逻辑复制） |
| SDK 导入 | `firebase/app` + 动态导入 | `@supabase/supabase-js`（统一客户端） |
| 自托管 | 不支持 | 支持（开源） |

---

**最后更新**: 2026-06-27  
**版本**: v3.8.0
