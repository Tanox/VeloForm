# API 接口文档（Supabase）

> **路径**: `/docs/api/supabase-api.md`
> **版本**: v4.4.16
> **更新日期**: 2026-12-30

## 概述

Veloform **没有自建 HTTP API 路由**（`src/app/` 下无 `route.ts` / `app/api/`）。所有服务端能力通过 `@supabase/supabase-js` 间接调用 Supabase 托管 API：

- **PostgREST**：`https://<project-ref>.supabase.co/rest/v1/*`，读写 `configurations` 表。
- **GoTrue（Auth）**：`https://<project-ref>.supabase.co/auth/v1/*`，登录、注册、会话、用户查询。

本文档以 OpenAPI 3.1 描述**项目实际使用的外部接口契约**，供前后端联调、权限验证与故障排查使用。数据模型字段见 [数据模型](./data-models.md)。

---

## 一、通用约定

### Base URL

| 环境                        | URL                                 |
| :-------------------------- | :---------------------------------- |
| 本地 / Staging / Production | `https://<project-ref>.supabase.co` |

项目 ref 来自 `NEXT_PUBLIC_SUPABASE_URL`，由部署环境注入。

### 认证与安全

| 请求头          | 值                              | 说明                               |
| :-------------- | :------------------------------ | :--------------------------------- |
| `apikey`        | `NEXT_PUBLIC_SUPABASE_ANON_KEY` | 所有请求必须携带的公开 anon key    |
| `Authorization` | `Bearer <access_token>`         | 登录用户的会话 JWT；游客请求不携带 |

- **游客**：无 JWT，`configurations` 的 SELECT / INSERT / UPDATE / DELETE 均被 RLS 拒绝；应用强制降级为本地草稿。
- **登录用户**：携带会话 JWT，RLS 以 `auth.uid() = user_id` 限定仅本人记录。
- **禁止**：任何情况下不得在前端或 `NEXT_PUBLIC_*` 变量中使用 `service_role` key。

### 请求 / 响应格式

- 请求体：`application/json`。
- 响应体：`application/json`；PostgREST 返回数组，使用 `.single()` 时返回单个对象。
- Prefer 头：`Prefer: return=representation` 可让写操作返回受影响行；项目保存使用 `.select('id').single()` 达到同等效果。

### 错误码定义

| HTTP | 代码                    | 含义                    | 应用侧处理                     |
| :--- | :---------------------- | :---------------------- | :----------------------------- |
| 400  | `PGRST100` / `PGRST102` | 查询语法或 payload 错误 | 记录日志，提示同步失败         |
| 401  | `PGRST301`              | JWT 缺失 / 过期 / 无效  | 按云端不可用处理：warning 提示并保留本地数据 |
| 403  | `42501`                 | RLS 拒绝（权限不足）    | 提示「请登录」或权限不足       |
| 404  | `PGRST116`              | `.single()` 无匹配行    | update 视为失败，不静默成功    |
| 409  | `23505`                 | 唯一约束冲突            | 提示重试                       |
| 422  | `PGRST204`              | 请求缺少必要列          | 校验配置结构后重试             |
| 5xx  | —                       | 服务端 / 网络异常       | 记录日志、保留本地数据、可重试 |

错误码在 `src/lib/config-service.ts` 中映射为用户提示；`supabase-service.ts` 负责抛错，禁止吞错返回伪 id。

---

## 二、OpenAPI 3.1 规范

```yaml
openapi: 3.1.0
info:
  title: Veloform Supabase API Contract
  version: 4.4.16
  description: >-
    Veloform 前端通过 supabase-js 调用的 Supabase PostgREST 与 GoTrue 接口子集。
    本项目不提供自建 API 路由；RLS 强制用户只能访问自己的 configurations 记录。
servers:
  - url: https://{project_ref}.supabase.co
    variables:
      project_ref:
        default: your-project-ref
        description: Supabase 项目标识，取自 NEXT_PUBLIC_SUPABASE_URL
security:
  - apikeyAuth: []
  - apikeyAuth: []
    bearerAuth: []
paths:
  /rest/v1/configurations:
    get:
      summary: 查询当前用户配置列表
      operationId: listConfigurations
      parameters:
        - name: select
          in: query
          schema: { type: string, default: '*' }
        - name: user_id
          in: query
          schema: { type: string, format: uuid }
          description: 应用显式指定当前用户；RLS 仍会强制 auth.uid() = user_id
        - name: order
          in: query
          schema: { type: string, default: 'updated_at.desc' }
      responses:
        '200':
          description: 配置数组（空数组表示无记录或请求被 RLS 过滤）
          content:
            application/json:
              schema:
                type: array
                items: { $ref: '#/components/schemas/ConfigurationRow' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
    post:
      summary: 新建配置（本地草稿首次上云）
      operationId: createConfiguration
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/ConfigurationWrite' }
      responses:
        '201':
          description: 创建成功
          content:
            application/json:
              schema:
                type: array
                items: { $ref: '#/components/schemas/ConfigurationRow' }
        '400': { $ref: '#/components/responses/BadRequest' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
    patch:
      summary: 更新指定配置
      operationId: updateConfiguration
      parameters:
        - name: id
          in: query
          required: true
          schema: { type: string, format: uuid }
          description: PostgREST 过滤语法 `eq.<uuid>`
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/ConfigurationWrite' }
      responses:
        '200':
          description: 更新成功（0 行视为失败，应用侧报错）
          content:
            application/json:
              schema:
                type: array
                items: { $ref: '#/components/schemas/ConfigurationRow' }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
    delete:
      summary: 删除指定配置
      operationId: deleteConfiguration
      parameters:
        - name: id
          in: query
          required: true
          schema: { type: string, format: uuid }
          description: PostgREST 过滤语法 `id=eq.<uuid>`，非路径参数
        - name: user_id
          in: query
          schema: { type: string, format: uuid }
          description: 纵深防御，显式限定 owner；RLS 仍强制校验
      responses:
        '204': { description: 删除成功 }
        '401': { $ref: '#/components/responses/Unauthorized' }
        '403': { $ref: '#/components/responses/Forbidden' }
  /auth/v1/token:
    post:
      summary: 邮箱密码登录
      operationId: loginWithPassword
      parameters:
        - name: grant_type
          in: query
          required: true
          schema: { type: string, enum: [password] }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email: { type: string, format: email }
                password: { type: string, minLength: 6 }
      responses:
        '200':
          description: 会话令牌与用户
          content:
            application/json:
              schema: { $ref: '#/components/schemas/AuthSession' }
        '400': { $ref: '#/components/responses/BadRequest' }
  /auth/v1/signup:
    post:
      summary: 注册新用户
      operationId: signUp
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email: { type: string, format: email }
                password: { type: string, minLength: 6 }
      responses:
        '200':
          description: 注册结果（可能需要邮箱确认）
        '400': { $ref: '#/components/responses/BadRequest' }
  /auth/v1/user:
    get:
      summary: 获取当前用户
      operationId: getCurrentUser
      responses:
        '200':
          description: 当前用户资料
        '401': { $ref: '#/components/responses/Unauthorized' }
components:
  securitySchemes:
    apikeyAuth:
      type: apiKey
      in: header
      name: apikey
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    ConfigurationWrite:
      type: object
      required: [bike_type, name, components]
      properties:
        user_id: { type: [string, 'null'], format: uuid }
        bike_type: { type: string, enum: [Road, MTB, Fold] }
        name: { type: string, maxLength: 200 }
        components: { type: array, maxItems: 50, items: { type: object } }
        total_cost: { type: number, minimum: 0 }
        estimated_weight: { type: number, minimum: 0 }
        description: { type: [string, 'null'] }
        tags: { type: [array, 'null'], items: { type: string } }
    ConfigurationRow:
      allOf:
        - $ref: '#/components/schemas/ConfigurationWrite'
        - type: object
          required: [id, created_at, updated_at]
          properties:
            id: { type: string, format: uuid }
            created_at: { type: string, format: date-time }
            updated_at: { type: string, format: date-time }
    AuthSession:
      type: object
      properties:
        access_token: { type: string }
        refresh_token: { type: string }
        expires_in: { type: integer }
        user:
          type: object
          properties:
            id: { type: string, format: uuid }
            email: { type: [string, 'null'], format: email }
  responses:
    BadRequest:
      description: 请求格式 / 参数错误
    Unauthorized:
      description: 未认证或 Token 无效（PGRST301）
    Forbidden:
      description: RLS 拒绝（42501）
```

---

## 三、调用示例

### 3.1 supabase-js（项目实际用法）

```typescript
// 保存：草稿 insert，已有记录 update
import { getSupabaseClient } from '@/lib/supabase';

const client = getSupabaseClient();
if (!client) throw new Error('Supabase 未初始化');

const { data, error } = await client
  .from('configurations')
  .insert({
    user_id: uid,
    bike_type: 'Road',
    name: 'Pro Build',
    components: [],
    total_cost: 0,
    estimated_weight: 0,
  })
  .select('id')
  .single();
if (error) throw error; // 403/42501 等错误码交由 config-service 映射提示
console.log(data.id);
```

### 3.2 curl（联调 / 权限验证）

```bash
curl -X GET 'https://<project-ref>.supabase.co/rest/v1/configurations?select=id,name,updated_at&order=updated_at.desc' \
  -H "apikey: $NEXT_PUBLIC_SUPABASE_ANON_KEY" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

游客去掉 `Authorization` 头应返回空数组或 403，不得读到他人记录。

---

## 相关文档

- [数据模型](./data-models.md)
- [安全指南](../security/security-guidelines.md)
- [FAQ 与故障排除](../user/faq-troubleshooting.md)

---

**文档路径**: `/docs/api/supabase-api.md`
**最后更新**: 2026-12-30
**版本**: v4.4.16
