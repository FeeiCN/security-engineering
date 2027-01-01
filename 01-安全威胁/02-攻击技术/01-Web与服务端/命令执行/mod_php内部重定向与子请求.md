---
slug: /mod-php-request-lifetime
title: 2026 年 mod_php CVE-2026-151113 与 CVE-2026-150630：请求中止后可能执行任意代码
sidebar_label: mod_php 请求生命周期漏洞
icon: triangle-alert-icon
description: 比较 PHP 错误页内部重定向与 Apache 子请求中止，解释两种内存破坏的配置条件、权限和补丁。
published_at: '2027-01-01'
---

# 2026 年 mod_php CVE-2026-151113 与 CVE-2026-150630：请求中止后可能执行任意代码

2026 年 12 月 17 日，PHP 披露两项影响 Apache 模块 `mod_php` 的内存安全漏洞。notr1ch、n132 和 aquat1ca 报告的 [CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) 涉及请求重入。未登录用户若能让 Apache 在原 PHP 请求结束前再次启动 PHP 请求，就可能触发漏洞，**仅配置 PHP 错误页不足以判定**。[CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) 则要求嵌套的 PHP 子请求异常中止后，父脚本继续使用受损状态，公告未列报告人。两项均在特定环境验证了以 Apache 工作进程身份执行命令的能力。[公开样例](https://asec.ahnlab.com/en/97277/)分别演示了前者崩溃、后者在测试应用中执行命令，尚未核实在野利用。首批修复版为 **8.2.37、8.3.38、8.4.29、8.5.14、8.6.1**。PHP-FPM 和 PHP-CGI 不走这两条路径。

## 两项漏洞分别验证到了哪一步

| 对照项 | [CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) | [CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) |
|---|---|---|
| 什么时候出错 | 原请求尚未结束，内部重定向启动了另一轮 PHP 请求 | 子脚本异常中止，父脚本仍继续执行 |
| 外层继续使用了什么 | 已被错误页清理的请求内存 | 未恢复的共享变量和虚拟机栈 |
| PHP 公告确认的影响 | 特定环境下以工作进程身份执行命令 | 受控应用中以工作进程身份执行命令 |
| [AhnLab 核对的公开样例](https://asec.ahnlab.com/en/97277/) | Apache 工作进程崩溃 | 在指定测试应用中执行命令 |
| 补丁改变了什么 | 等原请求结束后再处理重定向 | 子脚本未完成清理时终止外层执行 |

第一项的公开样例让工作进程崩溃，能说明该环境触发了内存错误。PHP 公告描述的是另一项验证，研究者在特定条件下还实现了命令执行。两份材料回答的问题不同。不能把崩溃当成已经执行命令的证据，也不能把这个样例的结果当成漏洞的危害上限。

## 先查谁在执行 PHP

按虚拟主机和实际请求路径核对。Nginx 或 Apache 交给 PHP-FPM 的请求不会进入这个模块。同一台 Apache 服务器可以为不同站点选择不同处理器，单看已加载的模块或命令行 PHP 版本都不足以判断。若确认请求由 `mod_php` 执行，再分别查表中两种调用关系。单独访问错误页时没有正在等待的原请求，改用静态错误页也不会改变另一个页面嵌入子脚本的方式。

根据 [PHP 更新记录](https://www.php.net/ChangeLog-8.php)，下表各分支中早于所列版本的上游发行包需要检查。发行版回移补丁时以其安全公告为准。

| PHP 分支 | 两项漏洞的首个修复版 |
|---|---|
| 8.2 | 8.2.37 |
| 8.3 | 8.3.38 |
| 8.4 | 8.4.29 |
| 8.5 | 8.5.14 |
| 8.6 | 8.6.1 |

更早的分支也不能据此排除。PHP 团队通过代码审查将第二项异常返回行为追溯到 4.3.4。这个日期说明代码历史，无法证明每个旧版本都能稳定执行代码。10 月的 [PHP2Shell](/php2shell-ai-vulnerability-research) 补丁也没有覆盖这两项缺陷。

## 同一个工作进程里，谁能结束一次请求

Apache 可以让同一个工作进程连续处理多个请求。每轮 PHP 执行开始时，处理器会准备当前请求的上下文和临时内存，结束时统一清理。处理下一轮请求时，进程还在，上一轮的临时内存已经不能再用。

麻烦在于 Apache 在一轮处理尚未完成时就可能再次调用 PHP。生成错误页是要用一份新响应替换原响应，嵌入页面片段则要让父脚本接着输出。前者必须等旧请求收尾，后者必须保证返回时父脚本的状态仍然有效。两项漏洞分别违反了这两个条件。

## CVE-2026-151113：错误页提前释放了原请求还在用的内存

Apache 可以把错误响应交给站内的 PHP 页面生成。浏览器只发了一次请求，服务器内部却可能再次进入 PHP 处理器。[PHP 公告](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q)中的演示依赖本地 PHP 错误页处理 HTTP 400。原请求仍在解析请求体，应用的登录检查还没有机会运行。

### 旧版的 `parent_req` 同时决定了两件事

看 [PHP 8.5.13 的 `php_handler`](https://github.com/php/php-src/blob/php-8.5.13/sapi/apache2handler/sapi_apache2.c#L630-L698)。把执行和收尾两处相隔十几行的判断放在一起，才能看出问题。

| 旧版进入的分支 | 谁执行这份脚本 | 脚本结束后做什么 |
|---|---|---|
| `parent_req` 保留父请求 | `zend_execute_scripts` 按包含方式执行 | 把 `ctx->r` 指回父请求 |
| `parent_req` 为空 | `php_execute_script` 按独立脚本执行 | `php_apache_request_dtor` 清理请求，随后清除服务器上下文 |

错误页应该生成独立响应，因此旧版在一类内部重定向中把 `parent_req` 置空，转入普通请求分支。问题在于，**不再把错误页当作父页面的一部分，不能证明父请求已经结束。** 外层解析器还在等 Apache 返回。表中第二行的清理动作却已经把它要继续使用的内存释放了。

这也解释了为什么同一个错误页单独访问时可以运行正常。单独访问没有等着恢复的旧解析器。发生重入时，旧解析器再次使用失效引用可能导致崩溃。PHP 团队还在特定内存复用和地址布局条件下验证了命令执行。一次 HTTP 400 响应本身无法证明利用成功。

### `php_handler` 什么时候推迟第二个请求

[PHP 8.5.14 的 Apache 处理器](https://github.com/php/php-src/blob/php-8.5.14/sapi/apache2handler/sapi_apache2.c#L681-L715)先检查当前工作进程是否已有活动请求。进入处理嵌套调用的分支后，下面几种情况只要满足一种，处理器就推迟新请求。以下为等价逻辑摘写。

```text
需要推迟 = 请求已被打断 或 ctx->bailout 已置位
        或 ctx->state 为 PHP_APACHE_STARTING
        或 EG(active) 为假
        或 php_apache_is_include(r, ctx) 为假
若需要推迟，返回 php_apache_defer_request(r, ctx) 的结果
```

在前面的错误页案例中，原请求还处于 `PHP_APACHE_STARTING`，单这一项就足以进入延迟分支。即使原请求已经完成启动，处理器还要判断这是不是允许共享执行状态的包含调用。这里的 `return` 把控制权交还给外层，新的 PHP 请求没有在这个栈帧里启动。

再看[外层收尾代码](https://github.com/php/php-src/blob/php-8.5.14/sapi/apache2handler/sapi_apache2.c#L839-L865)。它先调用 `php_apache_request_dtor(r)`，清除活动请求指针，再检查 `ctx->deferred_request`，有待处理请求才调用 `ap_run_handler(deferred)`。只看前面的条件，容易把延迟误解成丢弃请求。真正保护内存的是这两个调用的先后顺序。

### 同一个错误页，早运行一步有什么不同

```mermaid
sequenceDiagram
  participant A as Apache
  participant P as 原 PHP 请求
  participant E as PHP 错误页
  A->>P: 开始处理请求
  P->>A: 读取请求体时遇到错误
  alt 旧版在原请求结束前调用错误页
    A->>E: 原请求仍在使用临时内存
    E-->>A: 错误页收尾时释放共享状态
    A-->>P: 恢复原请求
    Note over P: 解析器还在使用失效的引用
  else 修复后先让原请求退出
    A-->>P: 通知读取失败
    P-->>A: 丢弃未发送的输出并完成清理
    A->>E: 现在才开始处理错误页
    E-->>A: 独立结束本轮请求
  end
```

图据 [CVE-2026-151113 公告](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q)，只画响应尚未发出时的读入失败。三列表示处理职责，全部发生在同一个工作进程内。观察错误页结束后是否还有旧解析器需要恢复，就能看出两种时序的区别。

## CVE-2026-150630：子脚本中止，父脚本却继续执行

另一条路径不需要错误页。站点通过 `virtual()` 或服务端包含（SSI）把一个 PHP 页面的输出嵌入另一个正在执行的 PHP 页面时，二者可以共享变量。这里的关键是 Apache 子请求，普通 PHP `include` 语句本身不足以证明存在这种调用。

[第二份公告](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)指出，部分致命错误或输出期间的连接中断会使子脚本提前终止。处理器捕获中止后返回父脚本，共享变量和虚拟机栈却没有恢复到可继续使用的状态。父脚本后续访问什么变量、是否继续输出，决定了损害能走多远。若触发条件是客户端断开连接，攻击者无法从同一连接收取余下的响应。

### `zend_catch` 为什么要比较两个栈顶

[同一文件的异常处理分支](https://github.com/php/php-src/blob/php-8.5.14/sapi/apache2handler/sapi_apache2.c#L816-L838)保留了进入子脚本前的栈顶 `vm_stack_top`。发生异常跳转时，`EG(vm_stack_top)` 是引擎此刻的栈顶。下面只摘出决定父脚本能否继续的两个分支。

```c
if (parent_req && EG(vm_stack_top) != vm_stack_top) {
    ctx->bailout = true;
} else if (parent_req) {
    EG(current_execute_data) = current_execute_data;
    /* 其余恢复逻辑略 */
}
```

对照 [8.5.13 的收尾分支](https://github.com/php/php-src/blob/php-8.5.13/sapi/apache2handler/sapi_apache2.c#L670-L698)，旧版只要还认得父请求，就把 `ctx->r` 指回去。这个赋值恢复了 Apache 眼中的当前请求，却没有回答 PHP 虚拟机能不能从原位置继续执行。修复版先看栈顶是否回到了进入子脚本前的位置。若没有回来，直接恢复父脚本的执行指针会让它面对一份尚未清理完的栈。处理器因此记下 `bailout`，待 Apache 完成子请求收尾后再终止外层执行。若栈已恢复，才进入恢复执行上下文的分支。这个判断只针对这里的异常返回路径。

| 子页面如何结束 | 父脚本能否继续 | 原因 |
|---|---|---|
| 正常输出完页面片段 | 可以 | 子调用按正常路径收尾 |
| 按公告所述执行 `exit` 或发生未捕获异常 | 可以 | 这些路径完成了调用栈清理，父脚本仍有可用的执行状态 |
| 发生公告所述未完成清理的中止 | 旧版会继续，修复版终止所属执行 | 父脚本继续运行就可能使用失效变量或栈空间 |

## 为什么只改错误页还不够

静态错误页可以阻断第一份公告演示的路径，却不改变页面片段的嵌入方式。其他模块也可能触发内部重定向。暂时改用 Apache 内置或静态错误页时，要检查继承配置和重写规则。静态网址最终仍交给 PHP，就没有切断重入路径。

第二项补丁让 Apache 先处理完子请求，再由 PHP 终止受影响的外层执行。临时处置要同时覆盖 `virtual()` 和 SSI。仅设置 `ignore_user_abort` 只能排除由断连引起的中止，致命错误仍可能发生。

这两个补丁给异常处理代码提出了同一个审查问题。清理完成后，还有谁会恢复执行？可以用两条正常业务路径检验改动。错误页应该能在原请求收尾后生成响应，正常嵌入的页面片段也应允许父脚本继续输出。若一律禁止内部调用，虽然避开了部分异常，也会破坏这两项功能。

升级后应确认旧 Apache 工作进程已退出，新进程加载了修复后的模块。若此前出现错误响应与工作进程异常退出集中发生的情况，可按请求时间核对崩溃记录和异常子进程。获得工作进程权限后能读取哪些配置、能否访问数据库，取决于该账号已有的授权。已经泄露的凭据需要另行撤销。
