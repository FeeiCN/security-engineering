---
slug: /react2shell
title: 2025 年 React Server Components CVE-2025-55182：未经认证远程代码执行
sidebar_label: React2Shell
icon: triangle-alert-icon
description: 从 React Flight 解码过程解释未经认证的请求怎样影响服务端执行，并区分静态站点、框架依赖与已部署的服务。
published_at: '2027-01-01'
---

# 2025 年 React Server Components CVE-2025-55182：未经认证远程代码执行

2025 年 11 月 29 日，Lachlan Davidson 向 Meta 报告了 React Server Components（RSC）的远程代码执行漏洞 React2Shell（CVE-2025-55182）。[React 团队于 12 月 3 日披露并修复](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)。如果服务端用受影响的 `react-server-dom-*` 包解码外部请求，未登录用户就可能以服务账号执行任意代码。即使业务没有编写服务端函数，也要核对框架是否启用了这条路径。**利用代码已公开**，[AWS](https://aws.amazon.com/blogs/security/china-nexus-cyber-threat-groups-rapidly-exploit-react2shell-vulnerability-cve-2025-55182/) 和 [Google](https://cloud.google.com/blog/topics/threat-intelligence/threat-actors-exploit-react2shell-cve-2025-55182) 均观察到在野攻击。三个 React 分支的首次修复版为 **19.0.1、19.1.2、19.2.1**，内置这些包的框架另有修复版本。

## 没写过 Server Function 的项目也要查什么

同一套 React 代码可以在构建阶段生成静态网页，也可以部署成持续接收请求的服务。前者若只向访客提供静态文件，线上就没有运行该解码器的服务进程。后者即使业务没有主动声明 Server Function，框架仍可能启用 React Server Components（RSC）并接收相应协议的请求。

截至 2027 年 1 月 1 日，按 React 公告回查，以下版本范围适用于 `react-server-dom-webpack`、`react-server-dom-parcel` 和 `react-server-dom-turbopack` 三个包。

| 分支 | 受影响版本 | 首次修复 CVE-2025-55182 |
|---|---|---|
| 19.0 | 19.0.0 | 19.0.1 |
| 19.1 | 19.1.0、19.1.1 | 19.1.2 |
| 19.2 | 19.2.0 | 19.2.1 |

框架可能内置这些包。排查时应从实际运行的框架版本、构建产物和路由入手。只在项目顶层查找 `react`，既可能漏掉内置副本，也可能把只在构建机上出现的依赖当作线上暴露。

### 同样运行 Next.js 15，为什么结论会不同

假设两个站点都部署了 Next.js 15.0.4。甲站只使用 Pages Router。乙站使用 App Router，在 Node.js 服务端接收 RSC 请求。按 [Next.js 官方公告](https://nextjs.org/blog/CVE-2025-66478)，甲站不受这一漏洞影响，乙站需要更新。若同一个项目同时使用两套路由，不能因为首页使用 Pages Router 就排除整个项目。

| 部署情况 | 针对 React2Shell 的判断 |
|---|---|
| 仅使用 Pages Router，或该路由只在 Edge Runtime 执行 | 官方列为不受影响。混合部署仍要检查其余路由 |
| Next.js 13.x、14.x 稳定版 | 官方列为不受影响。14.3.0-canary.77 及之后的 14.x 预览版另查 |
| 使用 App Router 的 15.0 至 15.5 稳定分支 | 各分支首次修复版依次为 15.0.5、15.1.9、15.2.6、15.3.6、15.4.8、15.5.7 |
| 使用 App Router 的 16.0 稳定分支 | 首次修复版为 16.0.7 |

表中版本用于回查当时的部署。实际升级还要覆盖[后续披露的其他 RSC 漏洞](https://nextjs.org/blog/security-update-2025-12-11)，不要把首个修复版当作今天的升级目标。

## 从一次结算请求看服务端怎样还原参数

假设用户选了“账单地址与送货地址相同”。客户端把结算参数交给服务端，业务函数最终需要读到账单所在的城市。中间负责传递这些数据的协议叫 Flight，接收端要先把分段到达的数据还原成业务对象。下面用这次请求解释两个动作，省略实际协议编码。

**找到同一个地址。** 如果把地址抄两遍，接收方得到的是两个内容相同的对象。用引用表示，解码器就能把同一个地址对象放回两个位置。读取账单城市时，它需要先找到地址，再从中取出城市字段。

**等地址到齐。** 如果地址所在的数据块还没到，解码器必须先记下该把结果填到哪里。等依赖就绪，框架再调用之前登记的处理方法。JavaScript 有相应的[异步结果解析规则](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve)，一个对象若有可调用的 `then` 方法，运行时可以通过它接收结果。单纯写入一个同名字符串不会让字符串变成函数。

## 对象自己的字段和继承来的方法

JavaScript 读取属性时，会先查对象自身，再沿原型链查找。一个地址对象可能只有城市和街道两个字段，程序仍能从它的原型上找到通用方法。正常编程依赖这种行为，但通信协议的字段范围要窄得多。**服务端能从对象上读到某个值，不代表发件人有权引用它。**

### 框架如何区分已经到达和仍需等待的数据

[React 19.2.1 的 `getOutlinedModel`](https://github.com/facebook/react/blob/v19.2.1/packages/react-server/src/ReactFlightReplyServer.js#L839-L891)在读取下一段路径前，先判断当前值是否为内部的 `ReactPromise`。如果是，它先处理数据块的状态。

| 当前状态 | 解码器采取的动作 | 账单地址例子 |
|---|---|---|
| `RESOLVED_MODEL` | 先调用 `initializeModelChunk`，再检查新的状态 | 地址数据到了，还要还原其中的引用 |
| `PENDING` 或 `BLOCKED` | 调用 `waitForReference` 保存待填位置和剩余路径，返回等待结果 | 地址还没到，或它引用的其他数据还没准备好 |
| `INITIALIZED` | 取出已还原的值，再继续查找 | 现在可以从地址对象中读取城市 |

把对象里一个普通字段取名为 `status`，并不会让它通过这里的 `instanceof ReactPromise` 判断。前面介绍的 JavaScript 异步约定解释了方法为什么可能被调用，这里的检查则决定 React 何时按自己的内部数据块处理。两者不能互相替代。

```mermaid
flowchart TD
  A[账单城市引用送货地址] -->|找到对应数据块| B[检查框架维护的状态]
  B -->|数据未齐| C[记录待填位置和剩余路径]
  C -->|依赖就绪后恢复| D[已还原的地址对象]
  B -->|已经就绪| D
  D -->|读取自身字段| E[把城市填入账单地址]
  D -.->|旧版也能取得继承值| F[超出数据模型的属性]
  G[修复版核对字段归属] -.->|限制这一步可读的值| D
```

图中实线表示正常数据关系，虚线标出越界引用及修复位置。这里用结算数据示意引用与异步处理的区别，依据 [React 对 FlightReplyServer 的修订](https://github.com/facebook/react/pull/35277)和 [React 安全公告](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)。地址示例只说明框架怎样还原参数，漏洞并不要求网站具备结算功能。

### `getOutlinedModel` 读到的究竟是谁的属性

对照 [React 19.2.0 的引用解析循环](https://github.com/facebook/react/blob/v19.2.0/packages/react-server/src/ReactFlightReplyServer.js#L575-L592)和 [19.2.1 的同一分支](https://github.com/facebook/react/blob/v19.2.1/packages/react-server/src/ReactFlightReplyServer.js#L879-L891)。`value` 保存当前解析到的对象，`path[i]` 是这一步要查的字段名。下面只保留更新 `value` 的语句，省略异步等待和错误处理。

```js
// 19.2.0
value = value[path[i]];

// 19.2.1
const name = path[i];
if (typeof value === 'object' && hasOwnProperty.call(value, name)) {
  value = value[name];
}
```

假设地址对象自身有 `city` 字段，所属地区的默认显示名 `regionLabel` 则由原型提供。读 `city` 时，两版都会把 `value` 更新为城市名。读 `regionLabel` 时，旧版会取到继承值，修复版的 `hasOwnProperty` 返回假，这一轮不执行赋值。**代码没有在这里抛错，也没有退出整个循环。** 它阻止的是把继承值当作下一步解析的对象。

### 这段代码能证明什么

如果旧版读到的只是一个继承来的地区名，结果是多读了一段字符串，不会执行代码。问题在于 JavaScript 对象的属性也可以是方法。超出模型的引用一旦被当作有效结果传给后续处理，原本只该由框架决定的行为就可能受到外部数据影响。这里需要同时区分两项结论。

- **代码对照可以直接验证的变化**是哪些值能进入下一步引用解析。无论城市立即可用还是稍后填回，发送方都不应该借一次字段查找选中原型上的方法。
- **未经认证的远程代码执行**由 [React 官方公告](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)确认。[修复说明](https://github.com/facebook/react/pull/35277)还涉及循环引用和延迟错误处理。上面的字段示例只验证其中一处边界，不能单凭一次继承属性读取推出完整影响。

回到结算页，业务代码能检查城市是否在配送范围内，却管不到解码器取值时沿用了哪些对象。审查类似的反序列化逻辑时，可以给地址对象加一个只在原型上存在的普通地区名，分别让地址立即到达和稍后到达。两次都应读到对象自己的城市字段，都不应把继承来的地区名填入账单。这样才能验证等待结束后恢复处理时，字段限制仍然有效。这是对解码边界的回归测试建议。

## 修复了服务，还要轮换密钥吗

**对受影响的 Next.js 应用，要。** [Next.js 官方公告](https://nextjs.org/blog/CVE-2025-66478)建议修复并重新部署后轮换应用使用的全部密钥。公告特别强调，如果应用在美国太平洋时间 2025 年 12 月 4 日 13 时（北京时间 12 月 5 日 5 时）仍在线且未修复，应优先轮换最关键的密钥。即使日志里没有发现入侵证据，这项建议也适用。该时间是厂商特别提醒的时点，不能据此认定更早的暴露没有风险。

先核实生产副本、预览环境和旧部署地址，确保仍接收请求的实例都已更新或下线。否则，旧实例若也能取得新密钥，轮换后仍有泄露风险。以数据库密码为例，新实例能正常连接只能证明新密码可用。还要确认旧密码已经失效，另行检查轮换前建立的连接是否仍有访问权。

[CISA 于 2025 年 12 月 5 日将该漏洞列入已知遭利用目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search_api_fulltext=CVE-2025-55182)。回查暴露期间的请求日志时，重点关联应用进程启动的异常程序、陌生外联和云身份使用记录。业务函数没有留下调用日志，仍可能是解码阶段已经出错或发生执行。若发现失陷证据，应从可信产物重建实例，排查并撤销可疑会话和新增授权。密钥轮换无法自动清除这些访问途径。
