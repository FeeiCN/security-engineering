---
slug: /react2shell
title: 2025 年 React Server Components CVE-2025-55182：未经认证远程代码执行
sidebar_label: React2Shell
icon: triangle-alert-icon
description: 从 React Flight 解码过程解释未经认证的请求怎样影响服务端执行，并区分静态站点、框架依赖与已部署的服务。
published_at: '2027-01-01'
---

# 2025 年 React Server Components CVE-2025-55182：未经认证远程代码执行

2025 年 12 月 3 日，[React 团队](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)披露了 React2Shell。受影响的服务器在还原客户端提交的数据时，可能在业务函数执行前就运行攻击者控制的代码，无需登录。官方当天发布了修复版本。[Google 威胁情报团队](https://cloud.google.com/blog/topics/threat-intelligence/threat-actors-exploit-react2shell-cve-2025-55182)随后观察到多个攻击团伙利用该漏洞投放恶意程序。

## 没写过 Server Function 的项目也要查什么

同一套 React 代码可以在构建阶段生成静态网页，也可以部署成持续接收请求的服务。前者若只向访客提供静态文件，线上就没有运行该解码器的服务进程。后者即使业务没有主动声明 Server Function，框架仍可能启用 React Server Components（RSC）并接收相应协议的请求。

截至 2027 年 1 月 1 日，按 React 公告回查，以下版本范围适用于 `react-server-dom-webpack`、`react-server-dom-parcel` 和 `react-server-dom-turbopack` 三个包。

| 分支 | 受影响版本 | 首次修复 CVE-2025-55182 |
|---|---|---|
| 19.0 | 19.0.0 | 19.0.1 |
| 19.1 | 19.1.0、19.1.1 | 19.1.2 |
| 19.2 | 19.2.0 | 19.2.1 |

框架可能内置这些包。排查时应从实际运行的框架版本、构建产物和路由入手。只在项目顶层查找 `react`，既可能漏掉内置副本，也可能把只在构建机上出现的依赖当作线上暴露。

## 为什么解码参数时会调用方法

假设用户在结算页选择了一个收货地址。账单地址和送货地址指向同一个对象，运费还在计算。把这份数据交给另一端时，既要表达“两处用的是同一个地址”，也要表达“运费稍后才有结果”。这是理解 Flight 的简化例子，省略了协议编码。

**引用解决的是对象身份问题。** 如果只把地址抄两遍，接收方会得到两个内容相同的对象。用引用表示，接收方就知道应该把同一对象放回两个位置。恢复引用时，解码器要按字段找到相应的值。安全边界就在这里，发送方只能选择模型里确实存在的字段。

**等待结果引入了方法调用。** 假设运费已经算好，接收方可以直接拿到数字。如果拿到的是一个承诺稍后交付结果的对象，JavaScript 还得知道结果何时就绪。按照 [Promise 的解析规则](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve)，处理带有可调用 `then` 方法的普通对象时，运行时会调用该方法来接收结果。这解释了为什么恢复数据的过程中会有代码运行。传入一个同名的字符串并不会让字符串变成函数。

## 对象自己的字段和继承来的方法

JavaScript 读取属性时，会先查对象自身，再沿原型链查找。一个地址对象可能只有城市和街道两个字段，程序仍能从它的原型上找到通用方法。正常编程依赖这种行为，但通信协议的字段范围要窄得多。**服务端能从对象上读到某个值，不代表发件人有权引用它。**

旧版解码器在恢复嵌套引用时没有始终守住这条界线。原本只应指向数据的引用可能取得服务端已经存在的可调用对象。后续处理又可能把外部构造的状态当作解码器自己的异步任务，按内部约定调用这些方法。这样，客户端便能影响服务端调用什么方法、用什么数据调用。React 确认最终影响可达任意代码执行，执行身份是运行框架的服务账号。

```mermaid
flowchart TD
  A[客户端传来的模型引用] -->|由服务端还原| B[地址对象]
  B -->|自身字段| C[城市和街道]
  B -.->|旧版查找还可能走向| D[原型上的方法]
  C -->|作为业务数据| E[结算参数]
  F[框架创建的异步任务] -->|提供完成通知| G[异步处理逻辑]
  D -.->|旧版可能误作内部任务的方法| G
  G -->|正常取得运费| E
  G -.->|调用目标和状态受控时| H[可能以服务账号执行代码]
  I[修复后的字段检查] -.->|只读取对象自身字段| B
```

图中实线表示正常数据关系，虚线标出越界引用及修复位置。这里用结算数据示意引用与异步处理的区别，依据 [React 对 FlightReplyServer 的修订](https://github.com/facebook/react/pull/35277)和 [React 安全公告](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)。图中的运费计算只用来解释异步语义，漏洞并不要求网站具备结算功能。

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

这段差异直接证明了属性查找范围的变化。一次读取继承字段并不会自动执行代码。危险在于取回的值还会被后续逻辑使用，包括前面提到的异步对象处理。业务函数收到地址后再校验城市名，已经晚于这段解析。

## 修复要覆盖仍在接收请求的实例

[CISA 已知利用目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search_api_fulltext=CVE-2025-55182)于 2025 年 12 月 5 日收录该漏洞。对曾公开暴露的服务，应同时处理代码版本和历史失陷风险。

选用框架当前受支持的安全版本重新构建部署，核实旧副本、预览环境和可公开访问的旧部署地址是否仍在处理请求。表中的版本只表示这一个漏洞首次得到修复。网关临时过滤可以减少已知异常请求，无法改变后端解码器的行为。

回查暴露期间的请求日志时，重点关联应用进程启动的异常程序、陌生外联和云身份使用记录。业务函数没有留下调用日志，仍可能是解码阶段已经出错或发生执行。若发现失陷证据，应从可信产物重建实例，并撤销该服务身份能够取得的密钥和会话。仅更新依赖不会让已复制的凭据失效。
