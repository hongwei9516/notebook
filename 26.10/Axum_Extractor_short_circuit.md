# Axum：基于 Extractor 的 JWT 鉴权全时序

## 1. 核心架构认知

在 Axum 中，鉴权不是传统的全局或路由拦截中间件，而是通过 **类型安全的提取器（Extractor）** 实现的。
如果 Handler 的参数列表中声明了 `AuthUser`，Axum 会在
**进入 Handler 函数体之前**强制执行参数解析。一旦校验失败，会立即
**短路（Short-circuit）** 并直接返回错误响应。

---

## 2. 详细执行流程

### 对应handler代码

```rust
pub async fn create_article(
    user: AuthUser,                        // 步骤 3：触发鉴权提取器
    State(state): State<AppState>,         // 步骤 4：提取全局状态
    Json(payload): Json<CreateArticleDto>, // 步骤 4：反序列化请求 Body
) -> Result<(StatusCode, Json<Article>), AppError> {
    // 步骤 5：所有提取器通过后，才正式执行此处的业务代码！
    println!("当前登录用户 ID: {}", user.id);
    // ...
}

```

### 逐步执行流程

```text
客户端 HTTP 请求
    │ (Header: "Authorization: Bearer <TOKEN>")
    ▼
1. 路由匹配成功: 命中了 /api/articles 的 POST 方法
    ▼
2. Axum 解析 Handler 参数列表（按签名从左到右解析 Extractor）
    ▼
3. 发现参数 user 类型为 AuthUser
    │ 自动调用 AuthUser 实现的 `from_request_parts(parts, state)`
    │ 
    ├── 步骤 3.1: 检查请求头有没有 `Authorization`
    ├── 步骤 3.2: 检查前缀是不是 `Bearer `
    └── 步骤 3.3: 执行 `verify_jwt(token, secret)` 解密并验证签名与过期时间
    │
    ├──【鉴权失败】: 
    │     立即触发短路 (Short-circuit)！
    │     返回 Err(AppError::Unauthorized)
    │     --> 自动调用 AppError::into_response 转换成 401 JSON
    │     --> 流程终止，create_article 函数体【根本不会被执行】
    │
    └──【鉴权成功】:
          解析出 Claims.sub (用户 UUID)
          构造 AuthUser 实例并注入到 handler 参数 `user` 中
    ▼
4. 继续解析下一个 Extractor：State(state)、Json(payload)
    ▼
5. 所有 Extractor 均通过后，正式执行 create_article 函数体
```

---

## 3. 鉴权执行全时序图 (Mermaid)

> 注：若笔记工具支持 Mermaid，此图会自动渲染为可视化交互流程图。

```mermaid
sequenceDiagram
    autonumber
    actor Client as 客户端
    participant Router as Axum Router
    participant Extractor as AuthUser Extractor<br/>(from_request_parts)
    participant Handler as 业务 Handler<br/>(create_article)

    Client->>Router: POST /api/articles (携带 Bearer Token)
    Router->>Router: 路由匹配成功，开始解析入参

    rect rgb(240, 248, 255)
    Note over Router,Extractor: 步骤 1：解析参数 1 (AuthUser)
    Router->>Extractor: 自动调用 AuthUser::from_request_parts()
    Extractor->>Extractor: 检查 Authorization 请求头是否存在
    Extractor->>Extractor: 检查是否具有 "Bearer " 前缀
    Extractor->>Extractor: 执行 verify_jwt 验证签名与过期时间 (exp)
    end

    alt 校验失败 (Token 缺失 / 伪造 / 已过期)
        Extractor-->>Client: 触发短路！返回 401 Unauthorized (Handler 不会被执行)
    else 校验成功
        Extractor->>Router: 解析成功，返回 Ok(AuthUser { id })
    end

    rect rgb(245, 245, 245)
    Note over Router: 步骤 2：解析后续参数
    Router->>Router: 解析 State(state)
    Router->>Router: 解析 Json(payload)
    end

    Router->>Handler: 参数全部准备就绪，正式执行业务逻辑
    Handler-->>Client: 返回 201 Created
```

---

## 4. 核心优势与开发避坑指南

### 核心优势

- **类型安全，彻底杜绝接口“裸奔”**：
  开发接口时，无需在路由上层层排查是否挂载了 `Auth` 中间件。只要参数里声明了 `user: AuthUser`，类型系统就会在**编译期**与**请求入口处**双重拦截，确保该接口绝对受保护。
- **上下文零成本透传**：
  无需在中间件中将用户数据存入 `Request Extensions`（这是一种类型擦除的弱类型 Map）。
提取器解析完毕后，直接以强类型结构体 `AuthUser` 注入处理函数，开箱即用。

什么是 `Request Extensions`

```rust
pub struct Extensions {
    // 底层本质上是一个：HashMap<TypeId, Box<dyn Any + Send + Sync>>
}

它利用 Rust 的 Any 特征擦除了数据的具体类型（Type Erasure）。
只要你往里面存入一个类型 T，它就以 TypeId::of::<T>() 作为 Key，
把数据当成堆上的抽象指针存进去。

```

---

### 避坑要点：Extractor 参数顺序原则（Axum 规范）

在 Axum 中，路由处理函数的参数顺序受到提取器类型的严格限制：

1. **`FromRequestParts` 必须靠前**：仅依赖 Header、Path、State、Query 的提取器
（如 `AuthUser`、`Path`、`State`）必须放在提取 Body 的提取器前面。
2. **`FromRequest` 必须靠后**：会消耗 HTTP 请求体 Body 的提取器（如 `Json`、`String`、`Bytes`）**必须放在参数列表的最后一位**。

#### ❌ 错误示范

会触发编译报错，或在运行时导致 Body 提前被消耗：

```rust
async fn handle(Json(data): Json<T>, user: AuthUser) {
    // 错误：Json 提取器消耗了 Body，导致后面的 AuthUser 无法读取请求上下文
}
```

#### 正确示范

```rust
async fn handle(
    user: AuthUser, 
    State(state): State<S>, 
    Json(data): Json<T>, // 正确：消耗 Body 的 Json 放在最后
) {
    // 正常工作
}
```
