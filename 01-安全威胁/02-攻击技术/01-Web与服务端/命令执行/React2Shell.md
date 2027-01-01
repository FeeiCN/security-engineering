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

同一套 React 代码，部署方式不同，风险也不同。只提供构建好的静态文件时，线上没有解码 RSC 请求的服务进程。部署成服务后，即使业务没写 Server Function，框架也可能接收并解码这类请求。

下表根据 React 公告整理，资料截至 2027 年 1 月 1 日，适用于 `react-server-dom-webpack`、`react-server-dom-parcel` 和 `react-server-dom-turbopack` 三个包。

| 分支 | 受影响版本 | 首次修复 CVE-2025-55182 |
|---|---|---|
| 19.0 | 19.0.0 | 19.0.1 |
| 19.1 | 19.1.0、19.1.1 | 19.1.2 |
| 19.2 | 19.2.0 | 19.2.1 |

框架可能自带 RSC 实现。只看顶层的 `react` 版本，可能漏掉内置副本，也分不清哪些依赖只在构建时用到。

### 同样运行 Next.js 15，为什么结论会不同

假设两个站点都部署了 Next.js 15.0.4。甲站只使用 Pages Router。乙站使用 App Router，在 Node.js 服务端接收 RSC 请求。按 [Next.js 官方公告](https://nextjs.org/blog/CVE-2025-66478)，甲站不受这一漏洞影响，乙站需要更新。混用两套路由的项目要逐条查，别只看首页。

| 部署情况 | 针对 React2Shell 的判断 |
|---|---|
| 仅使用 Pages Router，或该路由只在 Edge Runtime 执行 | 不受影响 |
| Next.js 13.x、14.x 稳定版 | 不受影响。14.3.0-canary.77 及之后的 14.x 预览版另查 |
| 使用 App Router 的 15.0 至 15.5 稳定分支 | 各分支首次修复版依次为 15.0.5、15.1.9、15.2.6、15.3.6、15.4.8、15.5.7 |
| 使用 App Router 的 16.0 稳定分支 | 首次修复版为 16.0.7 |

### 升级后，怎么确认交付的是新版本

以 npm 管理的单个 Next.js 应用为例。先对照 [Next.js 后续安全公告](https://nextjs.org/blog/security-update-2025-12-11)核对升级目标，再到 CI 安装依赖的应用根目录运行：

```bash
npm ls next --depth=0 --package-lock-only
npm ls next --depth=0
```

看两次输出中的 `next@版本号`。[第一条读锁文件，第二条读实际安装的依赖](https://docs.npmjs.com/cli/v11/commands/npm-ls/#package-lock-only)。如果锁文件是新版，第二条还是旧版，先核对 CI 的安装目录和依赖缓存。若输出为空或报错，回到实际安装 Next.js 的应用目录检查。

使用 [`output: 'standalone'`](https://nextjs.org/docs/app/api-reference/config/next-config-js/output) 且保留默认目录时，构建完成后再看交付包。仍在应用根目录运行：

```bash
node -p "require('./.next/standalone/node_modules/next/package.json').version"
```

如果安装的是新版，交付包却是旧版，检查打包步骤是否复用了上一次的 `.next` 目录。若发布系统只保存了压缩包，解压后从 `server.js` 所在目录运行下面这条命令：

```bash
node -p "require('./node_modules/next/package.json').version"
```

线上还有两处要核对。

- **部署版本**。在部署平台查看各个接收流量的实例，将制品编号或镜像摘要与本次发布记录逐一比对。
- **业务路由**。混用两套路由时，打开这次发布的 [`next build` 日志](https://nextjs.org/docs/app/api-reference/cli/next#next-build-options)，在 `Route (app)` 和 `Route (pages)` 下分别找业务路径，再对照部署平台的路由配置确认实际由哪个服务处理。比如首页和结算页分属两个服务，就要分别核对两次部署。

## 从一次结算请求看服务端怎样还原参数

用户勾选“账单地址与送货地址相同”后，服务端要从结算参数里读出账单城市。React 用 Flight 协议传递这些数据，地址和订单可以分块到达。

下面是模拟结算请求的 Payload 示意。为便于阅读，用 JSON 展示业务字段，用占位符代替 Flight 引用编码。

```json
{
  "order": {
    "shippingAddress": "[地址块 A]",
    "billingAddress": "[地址块 A]"
  },
  "A": {
    "city": "示例市"
  }
}
```

`shippingAddress` 是送货地址，`billingAddress` 是账单地址。两处的 `[地址块 A]` 代表同一个引用，解码后两个字段指向同一个对象。读账单城市时，解码器先找到 A，再取出它自己的 `city` 字段。

如果订单先到，地址块 A 还没到，解码器必须先记下该把结果填到哪里。等依赖就绪，框架再调用之前登记的处理方法。JavaScript 有相应的[异步结果解析规则](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/resolve)，一个对象若有可调用的 `then` 方法，运行时可以通过它接收结果。单纯写入一个同名字符串不会让字符串变成函数。

## 对象自己的字段和继承来的方法

JavaScript 读取属性时，会先查对象自身，再沿原型链查找。假设地址块 A 的原型提供了默认地区名 `regionLabel`，程序就能读到这个值，尽管请求里只写了 `city`。正常编程依赖这种行为，但通信协议的字段范围要窄得多。**服务端能从对象上读到某个值，不代表发件人有权引用它。**

### 框架如何区分已经到达和仍需等待的数据

[React 19.2.1 的 `getOutlinedModel`](https://github.com/facebook/react/blob/v19.2.1/packages/react-server/src/ReactFlightReplyServer.js#L839-L891)在读取下一段路径前，先判断当前值是否为内部的 `ReactPromise`。如果是，它先处理数据块的状态。

| 当前状态 | 解码器采取的动作 | 账单地址例子 |
|---|---|---|
| `RESOLVED_MODEL` | 先调用 `initializeModelChunk`，再检查新的状态 | 地址数据到了，还要还原其中的引用 |
| `PENDING` 或 `BLOCKED` | 调用 `waitForReference` 保存待填位置和剩余路径，返回等待结果 | 地址还没到，或它引用的其他数据还没准备好 |
| `INITIALIZED` | 取出已还原的值，再继续查找 | 现在可以从地址对象中读取城市 |

把对象里一个普通字段取名为 `status`，并不会让它通过这里的 `instanceof ReactPromise` 判断。前面介绍的 JavaScript 异步约定解释了方法为什么可能被调用，这里的检查则决定 React 何时按自己的内部数据块处理。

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

图中实线表示正常数据关系，虚线标出越界引用及修复位置。图据 [React 对 FlightReplyServer 的修订](https://github.com/facebook/react/pull/35277)和 [React 安全公告](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)。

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

回到结算请求。读 `city` 时，两版都会把 `value` 更新为“示例市”。读 `regionLabel` 时，旧版取到继承值，修复版的 `hasOwnProperty` 返回假，跳过这次赋值。循环仍会继续。

### 这段代码能证明什么

如果旧版读到的只是一个继承来的地区名，结果是多读了一段字符串，不会执行代码。问题在于 JavaScript 对象的属性也可以是方法。超出模型的引用一旦被当作有效结果传给后续处理，原本只该由框架决定的行为就可能受到外部数据影响。这里需要同时区分两项结论。

- **代码对照可以直接验证的变化**是哪些值能进入下一步引用解析。无论城市立即可用还是稍后填回，发送方都不应该借一次字段查找选中原型上的方法。
- **未经认证的远程代码执行**由 [React 官方公告](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)确认。[修复说明](https://github.com/facebook/react/pull/35277)还涉及循环引用和延迟错误处理。

回到结算页，业务代码能检查城市是否在配送范围内，却管不到解码器取值时沿用了哪些对象。审查类似的反序列化逻辑时，可以给地址对象加一个只在原型上存在的普通地区名，分别让地址立即到达和稍后到达。两次都应读到对象自己的城市字段，都不应把继承来的地区名填入账单。

## 修复了服务，还要轮换密钥吗

[Next.js 官方公告](https://nextjs.org/blog/CVE-2025-66478)建议，即使日志里没发现入侵证据，也要在修复并重新部署受影响的应用后轮换全部密钥。如果应用在美国太平洋时间 2025 年 12 月 4 日 13 时（北京时间 12 月 5 日 5 时）仍在线且未修复，应优先轮换最关键的密钥。

先核实生产副本、预览环境和旧部署地址，确保仍接收请求的实例都已更新或下线。否则，旧实例若也能取得新密钥，轮换后仍有泄露风险。以数据库密码为例，轮换后要确认新密码可用、旧密码失效，再检查此前建立的连接是否仍有访问权。

[CISA 于 2025 年 12 月 5 日将该漏洞列入已知遭利用目录](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search_api_fulltext=CVE-2025-55182)。回查暴露期间的请求日志时，重点关联应用进程启动的异常程序、陌生外联和云身份使用记录。业务函数没有留下调用日志，仍可能是解码阶段已经出错或发生执行。若发现失陷证据，应从可信产物重建实例，排查并撤销可疑会话和新增授权。
