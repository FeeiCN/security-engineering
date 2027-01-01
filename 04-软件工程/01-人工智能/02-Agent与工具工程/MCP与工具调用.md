---
slug: /mcp-tool-calling
title: MCP 与工具调用
icon: plug-connected-icon
description: 从模型提出工具请求，到 Host 校验、MCP Client 连接 Server 并返回结果，理解 AI 如何通过协议接入外部能力。
---

# MCP 与工具调用

模型不会直接访问数据库、文件系统或付款接口。它先根据上下文提出一个结构化的工具请求，宿主程序再决定这个请求是否可以执行。理解这条链，是理解 Agent 能力和安全边界的基础。

## 工具调用发生了什么

用户问“明天还有空会议室吗”，模型提出查询空闲时段。即使日历服务还提供预订工具，这句话也没有指定要订哪一间。宿主可以先返回空闲列表，让用户选房间和时段，再根据明确请求决定要不要提交预订。两次调用之间房间可能已被占用，最终答复要以预订服务返回的结果为准。

一次调用通常经过四步：模型选择工具并生成参数，Host 校验工具名称和参数 Schema，权限层检查身份、资源、动作和审批状态，执行器调用真实系统并把结果作为新的观察返回给模型。模型的输出只是行动请求，不具有授权效力；工具执行成功，也只说明这次调用满足了工具契约，不能直接证明整个任务已经完成。

工具描述、参数 Schema、结果 Schema、错误类型和副作用说明共同组成工具契约。契约越清楚，模型越容易提出正确请求，Host 也越容易在模型外拒绝越权或无效操作。删除、发布、付款、发送消息和修改权限等动作，应把审批、幂等、回滚或补偿写进执行层。

## MCP 连接了哪些对象

[MCP 官方架构](https://modelcontextprotocol.io/specification/2025-06-18/architecture)采用 Host、Client、Server 三层结构。Host 是承载 AI 应用和安全策略的容器，可以管理多个 Client；每个 Client 与一个 Server 建立隔离的会话，负责协议协商、能力声明和消息转发；Server 提供专门的 tools、resources 和 prompts，可以是本地进程，也可以是远程服务。

Server 暴露的是能力，Host 决定这些能力是否进入当前任务。Server 不应看到完整对话，也不应直接访问其他 Server 的内容；跨 Server 的组合由 Host 控制。这个隔离让连接方式可以复用，同时保留应用侧的权限、同意和审计责任。

```mermaid
flowchart TD
  subgraph host["Host：AI 应用与安全策略"]
    policy["工具选择与权限校验"] --> clientA["Client A"]
    policy --> clientB["Client B"]
  end
  clientA --> serverA["Server A"]
  clientB --> serverB["Server B"]
```

## MCP 如何传输消息

MCP 使用 JSON-RPC 编码请求、通知和响应。标准传输包括本地进程常用的 stdio，以及面向远程服务的 Streamable HTTP；客户端和服务器在初始化阶段交换协议版本与能力，之后才能使用双方声明过的功能。[官方传输规范](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)还规定了会话、认证、来源校验和消息流的边界。

工具发现通常通过 `tools/list` 完成，调用通过 `tools/call` 发送工具名称和参数。协议负责把请求送到正确的 Server，并把结果带回 Client；工具是否可信、参数是否符合业务规则、调用是否需要人工确认，仍由 Host 和应用执行层负责。[工具规范](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)明确要求实现考虑工具描述和结果的安全含义。

## AI 怎样操作电脑和浏览器

例如，让 Agent 从一个只有网页界面的供应商门户读取本月账单。浏览器驱动先返回页面结构或截图，模型据此请求打开「账单」页。宿主核对操作对象和权限后，由驱动打开页面，再把新界面交回模型。下一步取决于这次观察。即使驱动报告点击成功，宿主仍需要核对页上的账单月份，才能确认读到了目标记录。

读取界面和执行动作可以分别选用不同的办法。

| 环节 | 基于画面或系统输入 | 基于界面结构或应用接口 |
|---|---|---|
| 读取界面 | 截图保留布局、图标和自绘内容，但反复传图会增加开销，缩放或滚动也会改变目标坐标。 | 读取 DOM、无障碍树或系统控件，按「按钮」「输入框」及其名称定位。控件需要提供足够的语义，自绘画布可能只暴露一个容器。 |
| 执行动作 | 模拟鼠标和键盘，可以覆盖缺少控件接口的界面。向系统发送全局输入时，窗口焦点变化可能让操作落到别处。 | 通过控件接口触发动作，或通过浏览器自动化接口在指定页面内操作，通常可以避开系统鼠标。能否在后台完成取决于应用、驱动和具体动作。 |

浏览器有现成的页面自动化接口。Playwright MCP 可以把带角色和名称的无障碍快照交给 Agent，再按元素操作。Chromium 的 CDP 还提供读取页面状态和向页面派发输入事件的能力。桌面驱动则依赖操作系统和应用提供的接口，例如 Windows UI Automation 的 Invoke 和 Value。驱动也可以混用这两条路线，例如先读控件结构，碰到自绘界面时再用截图定位。若回退需要占用前台，宿主应先检查任务是否允许打断用户。[Playwright MCP](https://github.com/microsoft/playwright-mcp) · [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) · [Windows UI Automation](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-controlpatternsoverview)

选工具时先按步骤拆开任务。有受支持的 API 或命令行时，可以直接读取数据、计算和写文件。只有账单必须从门户获取时，才把那一步交给浏览器驱动。驱动可以通过 MCP 暴露，也可以由宿主直接调用。登录时可交给用户接管，同时用独立浏览器配置限定 Agent 能接触的登录会话。网页和截图中的文字属于外部输入。宿主应在执行层限制操作对象和数据去向，并在发送、付款等动作生效前向用户展示具体对象与内容，取得确认后再执行。

来源：[Dejavu Moe《AI 是如何操作电脑和浏览器的？》](https://blog.dejavu.moe/posts/how-does-ai-operate-computers-and-browsers/)（[Issue #1126](https://github.com/FeeiCN/FEEI.CN/issues/1126)）。

## 继续追问三个问题

接入 MCP 时，先确认 Server 能读取什么、能改变什么、凭证由谁注入；再确认每个工具的参数、结果和副作用能否被独立校验；最后确认调用记录、失败恢复和人工接管是否存在。协议让连接更容易，不能替代身份、授权、沙箱、数据流控制和业务审批。

理解 MCP 后，再回到[Agent 与工具工程](/ai-agent-practice)学习循环、Harness、计划、验证和恢复；涉及提示注入、工具越权和现实副作用时，进入 [AI 系统安全](/ai-system-security)。
