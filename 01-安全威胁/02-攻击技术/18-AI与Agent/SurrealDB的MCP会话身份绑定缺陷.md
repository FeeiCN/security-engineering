---
slug: /surrealdb-mcp-session-hijacking
title: MCP 会话为什么会让低权限用户获得管理员权限：SurrealDB 的身份绑定缺陷
sidebar_label: SurrealDB MCP 会话身份绑定
icon: bug-icon
description: MCP 会话必须同时绑定真实用户、有效权限与授权上下文；SurrealDB 的历史漏洞展示了认证正确却复用高权限会话的风险及修复边界。
published_at: '2026-11-04'
---

# MCP 会话为什么会让低权限用户获得管理员权限：SurrealDB 的身份绑定缺陷

## 漏洞概述

2026 年 10 月 19 日首次公开的 CVE-2026-121419 由 Yanhaoxi 报告。SurrealDB 3.1.0 至 3.3.0 之前的 HTTP MCP 服务可能把不同用户视作同一主体。低权限用户还需具备同一认证方式下的有效凭证并获知目标会话标识，才可能沿用他人的数据库权限读写数据。CISA 已将利用状态标为 PoC，尚未核实独立可运行的攻击载荷或在野利用。9 月 28 日发布的 3.3.0 已修复。

## 影响范围与处置优先级

优先检查多个租户共用同一认证方式、允许管理工具写入数据的 MCP 网关。若发现执行主体与请求主体不符，先暂停相关工具并结束可疑会话。只通过其他数据库接口访问、没有开放 HTTP MCP 的实例不经过这条路径。

需要区分几个日期：CVE 记录将 2026 年 10 月 19 日列为首次公开日期；GitHub 官方发布记录显示，SurrealDB 3.3.0 实际发布于 9 月 28 日。因此，这不是 11 月 3 日才出现、尚无补丁的漏洞。11 月 3 日是此次 CVE 记录的正式发布日期。([CVE 原始记录](https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/121xxx/CVE-2026-121419.json))([SurrealDB 3.3.0 官方发布记录](https://github.com/surrealdb/surrealdb/releases/tag/v3.3.0))

2026 年 11 月 9 日，[CVE 记录中的 CISA 评估](https://cveawg.mitre.org/api/cve/CVE-2026-121419)将 `Exploitation` 标为 `poc`。按 [CISA 的分级说明](https://www.cisa.gov/sites/default/files/publications/cisa-ssvc-guide%20508c.pdf)，公开的验证方法就可能满足这一等级。上游回归测试展示了修复后哪些会话应被拒绝，这份评估没有指明对应的独立攻击程序，也没有给出受害实例。

## 自查方法

在服务容器内用 `surreal version` 核对服务端二进制，用部署清单确认它与正在运行的进程一致。逐个检查网关路由、MCP 服务启用状态和认证配置。开发机上的客户端版本无法代表集群。

漏洞成立需要几个条件：目标使用受影响版本的 HTTP MCP 服务；攻击者拥有同一 JWT/Bearer Access Method 签发的有效低权限凭证；攻击者还必须取得另一个高权限用户正在使用的 `mcp-session-id`。

抽查脱敏审计记录，确认能分别识别用户、认证方式、租户和有效角色。两个用户使用同一个认证方式很常见；如果日志只保留了方式名，就无法据此辨别实际用户。

## 漏洞原理与利用条件

MCP Server 通常需要同时处理两种身份：一是当前 HTTP 请求携带的访问凭证，二是 MCP 会话初始化时绑定的用户身份。如果服务器使用长期会话保存数据库连接、权限和上下文，就必须保证后续请求仍然属于原来的用户。

SurrealDB 的 CVE-2026-121419 展示了这条边界失效后的后果：攻击者持有自己的低权限 Token，只要另外获得高权限用户的 MCP Session ID，在特定受影响版本中，就可能借用原会话执行高权限数据库操作。

问题不在 JWT 签名校验，也不在模型是否遵守安全指令，而在于**系统将“使用同一种认证方式”错误地当成了“属于同一个用户”**。

### 漏洞发生在两次正确操作之间

SurrealDB 的 HTTP MCP 服务在初始化时建立会话，将认证后的数据库 `Session` 保存起来，随后通过 `mcp-session-id` 关联请求。

为了避免攻击者使用别人的 Session ID，服务端还会在每次请求时检查当前认证主体是否与会话绑定的主体一致。

看起来已经有了两道控制：HTTP 请求认证和会话身份一致性检查。

这两道检查能否生效，取决于同一认证方式下的不同用户能否得到不同的身份指纹。

我读取并比较了 SurrealDB 官方仓库的 `v3.2.0` 与 `v3.3.0` 固定版本源码。受影响版本中的 `BoundSubject` 结构可以简化为：

```rust
struct BoundSubject {
    level: Level,
    identity: String,
}

fn from_session(session: &Session) -> BoundSubject {
    BoundSubject {
        level: session.au.level().clone(),
        identity: session.au.id().to_string(),
    }
}
```

其中，`level` 描述认证范围，`identity` 来自 `Auth::id()`。

问题出现在生成 `Auth::id()` 的上游逻辑。

在 `v3.2.0` 的 JWT/Bearer 数据库认证路径中，源码使用 Access Method 名称构造 Actor：

```rust
session.au = Arc::new(Auth::new(Actor::new(
    de.name.to_string(),
    roles,
    Level::Database(ns.clone(), db.clone()),
)));
```

`de.name` 记录 Access Method 的名称。同一个认证方式可以签发给多位用户。

这意味着两个不同用户，即使各自的 Token 合法且权限不同，只要通过同一个 Access Method 认证，在这段逻辑下就可能得到相同的 `Auth::id()`。

最终，会话一致性检查比较的是相同的认证范围和相同的 Access Method 名称，而不是两个真正不同的用户。

[SurrealDB v3.2.0 身份绑定源码](https://github.com/surrealdb/surrealdb/blob/v3.2.0/surrealdb/mcp/src/auth.rs)

[SurrealDB v3.2.0 JWT/Bearer 身份构造源码](https://github.com/surrealdb/surrealdb/blob/v3.2.0/surrealdb/core/src/iam/verify.rs)

### 为什么重新认证后仍然会发生越权

假设同一数据库中的两个用户分别拥有管理和只读权限。

管理员 Alice 使用一个高权限 JWT 初始化 MCP 会话。SurrealDB 验证 Token 后，建立包含 Alice 权限的数据库 Session，并向客户端返回对应的 Session ID。

普通用户 Bob 使用同一个 Access Method 签发的低权限 JWT。Bob 本来只能读取有限的数据。

在审计记录中，如果两个请求关联到了同一个会话，就要比较认证层和执行层。旧版用共享的认证方式名比对身份，可能接受本应拒绝的会话复用。

**当前请求的认证结果是 Bob，但真正执行操作的会话仍然保存着 Alice 的权限。**

### 修复为什么需要同时修改身份和权限

SurrealDB 3.3.0 的修复并不是简单增加一次 Token 检查。

首先，项目修改了 JWT/Bearer 认证路径，为不同用户生成不同的 Actor 身份。新实现使用 Access Method 和 Token 的 `sub` 声明共同构造身份。

简化后可以表示为：

```rust
fn access_actor_id(access: &str, claims: &Claims) -> String {
    match claims.sub.as_deref() {
        Some(subject) => {
            format!("{}:{access}/{subject}", access.len())
        }
        None => {
            format!("{}:{access}", access.len())
        }
    }
}
```

代码中的长度前缀还有一个作用：避免不同 Access Method 名称和 Subject 字符串在拼接后产生歧义。

例如，直接拼接时，`access=a, sub=b/c` 和 `access=a/b, sub=c` 可能产生相同的文本。使用可区分边界的编码后，就不会因为字符串表示歧义而错误地认定两个主体相同。

与此同时，`BoundSubject` 增加了权限和会话上下文字段：

```rust
struct BoundSubject {
    level: Level,
    identity: String,
    privilege: Option<Role>,
    data: Option<SessionData>,
}
```

这里实际上解决了三个不同的问题。

**身份一致性。** 即使 Alice 和 Bob 使用同一个 Access Method，也应被识别为不同用户。

**权限一致性。** 同一用户可能持有不同权限的 Token。如果初始化会话使用 Owner 权限，后续请求却只携带 Viewer 权限，不能因为用户名相同就继续复用 Owner 会话。

**授权上下文一致性。** 某些数据库权限还取决于认证时计算的组织、租户或授权条件。即使用户和角色没变，相关授权上下文也可能发生变化。如果服务器继续使用初始化时缓存的旧上下文，就可能忽略已经发生的权限变更。

SurrealDB 的修复将这些因素纳入身份指纹，以便在后续请求重新认证所得的上下文发生变化时拒绝复用旧会话。

[SurrealDB v3.3.0 身份绑定修复](https://github.com/surrealdb/surrealdb/blob/v3.3.0/surrealdb/mcp/src/auth.rs)

[SurrealDB v3.3.0 认证身份构造修复](https://github.com/surrealdb/surrealdb/blob/v3.3.0/surrealdb/core/src/iam/verify.rs)

### 修复后仍然需要满足哪些条件

这次修复还有一个非常值得关注的边界。

`v3.3.0` 的源码明确说明：如果 JWT 没有 `sub` 声明，就无法根据该声明区分同一个 Access Method 下的不同 Token 持有者。

在这种情况下，代码仍然使用 Access Method 名称作为身份表示，并给出运行时警告。

因此，不能把“升级后增加了身份比较”理解为“任何 Token 配置都能可靠实现用户级身份隔离”。

如果业务依赖不同用户的会话隔离，就必须保证用于认证的 Token 能提供可靠、稳定、可验证的用户标识。对于没有此类标识的 Token，不能仅依赖 Access Method 名称实现用户级会话区分。

另一个边界是授权上下文的稳定性。

`v3.3.0` 将认证过程中生成的 `CONTEXT` 数据纳入会话指纹，因此同一用户的授权条件发生变化时，可能触发会话拒绝和重新初始化。

这是有意义的安全设计，但也带来可用性要求：如果某个 `CONTEXT` 表达式依赖每次请求都会变化的值，即使业务授权并未真正改变，也可能导致正常请求无法继续使用既有会话。

源码专门指出了这种情况。

所以，身份指纹并不是字段越多越安全。应该绑定的是能够决定执行权限、并且具有明确变化语义的属性。

最后，身份重新认证也不能解决已经进入执行阶段的所有授权撤销竞态。它阻止的是旧会话被错误复用，并不能自动使跨队列、跨数据库或者第三方系统中已启动的业务操作停止。

## 入侵排查

用首次开放受影响服务至最后一次旧会话失效作为排查窗口。按请求 ID、会话的脱敏标识和时间，关联网关认证主体、会话建立时的权限、数据库实际执行主体及读写对象。不要把完整 Token 或会话标识写进日志。

先排除有审批记录的代理执行。再核对权限变更之后仍成功的写入、跨租户访问和异常导出。身份不一致值得调查，实际返回的数据和落库变更决定损害范围。缺少查询审计时，快照能帮助比对写入，无法还原每次读取。

## 临时止血与正式修复

先撤下受影响的 HTTP MCP 路由，保留必要的独立数据库业务。暂停高权限工具，结束旧会话。升级全部服务副本至包含 3.3.0 修复的受支持版本，确认网关只连接新副本，再让客户端按当前权限重新初始化。

## 失陷后处置与修复验证

保全审计记录和受影响数据快照，撤销可疑授权，核对已经进入队列的操作和第三方工具调用。按确认的写入清单恢复记录，通知相关租户，确认旧会话失效、异常导出停止。

### 权限变更后的验收

| 测试场景 | 预期结果 |
|---|---|
| Alice 初始化会话，Alice 使用相同权限继续调用 | 正常成功 |
| Alice 初始化会话，Bob 使用不同用户凭证请求该会话 | 拒绝 |
| Alice 使用 Owner 初始化，随后使用 Viewer 权限凭证请求同一会话 | 不得继续获得 Owner 权限 |
| 同一用户的有效授权上下文发生变化 | 不得继续沿用不匹配的旧授权上下文 |
| 缺少凭证但提供有效 MCP Session ID | 不得取得已认证用户的执行权限 |
| 合法用户重新初始化会话 | 应能按照当前权限正常完成任务 |

SurrealDB 官方 `v3.3.0` 源码包含针对不同 Subject、不同角色以及授权上下文变化的回归测试。本文依据固定版本源码，未运行上游测试。

## 预防同类漏洞

成员退出项目后仍是公司的合法用户，但此前为该项目建立的执行会话已经失去原先的授权依据。另一种情况是成员仍在项目里，却已从编辑者调整为只读用户。此时应保留合法查询，同时停止旧会话里的写入权限。验收时用测试项目确认，授权范围内的数据仍能读取，降权后被拒绝的修改没有改变项目记录。

因此，工程上至少需要保证三件事。

首先，每次网络请求的凭证都必须被正确验证，并且能关联到明确的实际主体，而不只是一个通用的认证配置名称。

其次，如果复用已经初始化的会话，当前主体、有效权限和影响执行结果的授权上下文必须与原会话的约束保持一致。若无法证明一致，应重新建立会话或拒绝请求，而不是继续使用之前的权限。

最后，真正的业务资源仍然需要执行自身的权限控制。即使 MCP 会话身份绑定正确，也不能让一个持有高权限服务账号的工具绕过当前用户的资源授权。
