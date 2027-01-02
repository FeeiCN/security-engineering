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

以查会议室为例，模型给出日期、时间和人数，宿主程序先检查参数和访问权限，再把请求发给日历服务。服务返回空闲房间，模型据此回答用户。

工具要说清楚哪些参数必填、成功时返回什么、失败时怎么处理。比如预订请求超时，先用原请求编号查结果。若已经订好，直接返回预订号，避免再订一次。

## MCP 连接了哪些对象

在这个例子里，聊天应用是 **Host（宿主）**，日历服务是 **Server（服务端）**。宿主通过一个 **Client（客户端）** 和日历服务保持连接。如果还要查公司通讯录，宿主会为另一个服务建立独立连接。见[MCP 官方架构](https://modelcontextprotocol.io/specification/2025-06-18/architecture)。

查询会议室只需要时段和人数等信息，日历服务无需收到整段对话。宿主负责决定哪些工具可以用，以及每次调用能带走哪些信息。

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

以下载账单为例，页面上有标明“下载”的按钮时，可以用 [Playwright MCP](https://github.com/microsoft/playwright-mcp) 按名称定位。如果按钮画在图里，页面结构里找不到它，再用截图确认位置。

浏览器也可以通过 [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) 读取页面和发送操作。Windows 桌面应用可以通过 [Windows UI Automation](https://learn.microsoft.com/en-us/windows/win32/winauto/uiauto-controlpatternsoverview) 读取或操作控件。

能用供应商提供的 API 直接取账单，就省掉操作网页这一步。必须登录时，让用户接手登录，给任务单独的浏览器环境。下载后先核对账单月份和公司名称。若还要发给别人，发送前把收件人和附件列给用户确认。

来源：[Dejavu Moe《AI 是如何操作电脑和浏览器的？》](https://blog.dejavu.moe/posts/how-does-ai-operate-computers-and-browsers/)（[Issue #1126](https://github.com/FeeiCN/FEEI.CN/issues/1126)）。

## 接入后怎么验收

- 只问有没有空房，日历里有没有多出一条预订？
- 选中的房间刚被别人订走，用户能看到冲突提示吗？
- 预订成功但响应中断，恢复后能查到原来的那一笔吗？

理解 MCP 后，再回到[Agent 与工具工程](/ai-agent-practice)学习循环、Harness、计划、验证和恢复；涉及提示注入、工具越权和现实副作用时，进入 [AI 系统安全](/ai-system-security)。
