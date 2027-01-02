---
slug: /desjardins-insider-data-breach
title: 2017—2019年Desjardins员工借共享盘窃取客户资料
sidebar_position: -2019
icon: history-circle-icon
published_at: '2027-01-02'
description: 营销部门把受限数据导出到全组可读的共享盘，仓库里的权限没有随副本延续。按数据敏感度管住导出和副本，才能缩小内部泄露的范围。
---

## 概述

加拿大金融合作社 Desjardins 的一名营销员工利用部门共享盘收集客户和会员资料，再经工作电脑复制到 U 盘。联邦隐私专员办公室记载，员工的复制行为发生于 2017 年 3 月至 2019 年 5 月。拉瓦尔警方在另案调查中发现泄露线索并通知 Desjardins。公司于 2019 年 5 月 27 日向监管机构报告，6 月 20 日公开披露。最终受影响的约 970 万人包括资料可被该员工访问或已被其带走的人。涉及字段因人而异，包括姓名、出生日期、社会保险号码及部分交易信息。事后，公司通知受影响者并提供信用监测等保护。[联邦调查第 1、4、12、82、101–105 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/) [魁北克决定第 8、11–14、29–35 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf)

## 攻击经过

```mermaid
flowchart TB
  accTitle: Desjardins 客户资料如何从两座仓库流到 U 盘
  accDescr: 涉事员工有权查询信贷仓库，无权查询银行保密区。共享盘的用户子目录存有同事转存的信贷资料，全组可读的子目录存有同事导出的银行保密副本。涉事员工凭共享盘权限读到了银行保密副本，与信贷副本汇集后，经工作电脑复制到 U 盘。警方在另案中发现线索并通知公司。虚线标出建议在银行资料进入全组可读目录前审核交付范围，以及在工作电脑上阻断 U 盘写入。
  A["银行保密区，涉事员工无权查询"] -->|获准同事写入| B["共享盘子目录，银行保密副本全组可读"]
  C["信贷仓库，涉事员工有权查询"] -->|同事转存| D["共享盘用户子目录，信贷资料副本"]
  B -->|按目录权限读取| E["涉事员工汇集两类副本"]
  D -->|读取信贷副本| E
  E -->|用公司文件工具传输| F["员工工作电脑"]
  F -->|复制到可移动介质| G["U 盘中的客户与会员资料"]
  H["警方在另案中发现线索"] -->|通知| I["Desjardins 报告并整改"]
  J["建议检查导出接收范围"] -.->|阻止向全组交付| B
  K["建议在工作电脑限制可移动存储"] -.->|阻断 U 盘写入| G
  class A,B,C,D,E,F,G main
  class H,I response
  class J,K note
```

实线表示调查记载的经过。银行保密副本一旦进入全组可读的子目录，涉事员工便能凭目录权限读取原本查不到的资料。两条虚线分别标出建议控制的生效位置。警方另案发现线索的经过单列。[联邦调查图 1 及第 33–37、82 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc06-1) [魁北克决定第 14、36–49 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf)

### 同一名员工在两个仓库有不同的权限

营销人员在虚拟环境里使用查询和分析工具。银行数据仓库分为保密区和非保密区，涉事员工只能访问后者。信贷数据仓库没有按敏感度分区，获准进入的员工可以读取其中的个人资料，涉事员工就有该仓库的权限。姓名、出生日期和社会保险号码等字段，在两个仓库里受到不同程度的保护。这也决定了共享盘的作用。即使没有银行保密区的读权限，员工也已经有权从信贷仓库取得一部分同类字段。[魁北克决定第 36–42 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf) [联邦调查第 9–11、29–32 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc02)

### 新文件按共享目录的权限开放

联邦调查记录了两条业务数据流。2016 年 1 月至 2018 年 6 月，营销部门有人每月把含个人资料的信贷数据转存到共享盘的用户子目录。2017 年 9 月和 2018 年 11 月，有权限的同事又把银行保密区中的资料复制到部门全员可读的子目录。当时已有专门存放保密文件的限权子目录，制度也要求敏感资料存到那里，但系统允许导出者把同样的文件写到全员可读的位置。[联邦调查第 30–35 段及图 1](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc06-1) [魁北克决定第 43–45、48 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf)

银行仓库决定谁能查询原始数据，共享盘决定谁能读取导出的文件。文件复制之后，共享盘按自己的权限规则开放副本。涉事员工用本人的工作权限读取这些资料，把原本有权访问的数据和银行保密资料的副本汇集起来，再通过公司允许使用的文件传输工具将文件转到工作电脑，最终复制到 U 盘。魁北克决定把 2017 年 3 月列为可能起点。银行保密数据的两次已查明导出发生在此之后，因此最早阶段能取得哪些银行资料，不能从这两次导出倒推。[联邦调查第 12、32–37 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc06-1) [魁北克决定第 45–49 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf)

### 警方发现泄露时，终端防护仍在部署

Desjardins 已把可移动存储列为高风险，营销团队的 USB 阻断当时还未启用。防泄露措施只覆盖部分通道，邮件监测在 2018 年实施，而组织主要在接到事件报告后才分析日志。Desjardins 在 6 月披露事件时称已解雇涉事员工。按 2020 年联邦调查记载，公司随后减少了共享目录的使用，扩大了可移动存储阻断范围，并为批量保密资料建立限制使用和导出的分析环境。[联邦调查第 54、75–82、114–118 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc06-1-6) [魁北克决定第 13–14、63–67 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf)

### 整改后来通过了什么核对

2020 年的调查要求持续报告整改进度并接受外部审计。到 [OPC 2022—2023 年度报告](https://www.priv.gc.ca/en/opc-actions-and-decisions/ar_index/202223/ar_202223/)，Desjardins 已被列入该年度结案事项：OPC 对落实建议的行动表示满意，范围包括信息安全改进以及数据保留与销毁安排；独立审计报告认为，已实施的控制符合信息系统安全与隐私的国际标准，也符合 OPC 的建议。

这补上了整改跟进的结果。年报没有公开逐项测试条件、阻断记录或所有副本路径的覆盖情况，无法据此认定任一具体文件通道都经过了失效演练。下面的建设建议仍需在各自平台验证。

## 关键突破、成因与防护

### 给导出单独授权，检查文件交给谁

仓库批准同事查询资料，同事却能把结果文件交给整个部门。只要保存位置对全组开放，仓库权限无需改动。收紧共享目录权限可以限制已知副本的访问。如果分析人员仍可把敏感结果直接保存到其他通用目录，同样的权限扩张还会发生。[联邦调查第 30–35、67–68 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc06-1)

Desjardins 事后把文件转移审批的依据从文件大小改为数据敏感度。针对低于新分析环境数据量门槛的访问和转移请求，联邦监管机构另行要求监测。报告记载公司已采取相应措施，但没有交代这类请求是否都经过同一审批流程。[联邦调查第 116–117、124(d)、129 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc10)

魁北克决定记载了公司怎样在受限环境内落实审批。该虚拟环境禁止将数据直接保存或下载到网络和工作终端。需要把文件移出环境时，须经直属主管授权。这样，有权查询的员工无法从该环境直接把明细存进全组可读目录。[魁北克决定第 83 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf#page=19)

迁移到自己的平台时，应把查询权和交付权分开：按字段敏感度批准用途与接收人，封住普通查询者直接保存明细的路径，并持续约束文件读者。审批后改变目录权限或群组成员，也可能重新扩大范围。《办公安全》的[导出副本验收](/office-security#export-copy-validation)具体说明怎样绑定批准名单、限制投递权限，并在一层失效时验证剩余保护。

银行库和信贷库的同类敏感字段也应执行相同的最低保护要求，否则只收紧一个仓库，另一个仓库仍会向同一岗位提供类似资料。文件已经发出时，收回源仓库权限也要同时处理目标位置，在那里撤销访问并按留存规则清理副本。[联邦调查第 9、67–69、116–117、124 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/) [魁北克决定第 37–45 段](https://www.cai.gouv.qc.ca/uploads/pdfs/decisions-en-surveillance/1020846-S_decision-cai-federation-caisses-desjardins-quebec-2020-12-11.pdf)

### 在文件权限扩大时发现异常

终端设备控制部署到营销工作电脑后，可以拦住调查所记载的 U 盘转移。此时文件仍可能留在团队共享目录，团队内的越权读取也已经成立。因而更早的监测位置是共享盘写入时。若目录权限记录能与导出记录关联，安全团队就能查到是谁把哪类数据交给了哪些人，并在未获授权的群组可读时隔离文件。终端写入记录则用于发现或调查后续转移。在定期导出的部门，文件大小经常变化，数据类别和接收范围能让安全团队判断这次交付是否符合业务授权。获准的小批量明细和终端例外也应保留可查记录。[联邦调查第 72–82、116–118、124 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/)

旧资料决定了这类失误一次能暴露多少人。联邦调查在不当访问的资料中发现约 390 万份非活跃档案，有些已不活跃数十年。对依法或因业务仍须保留的记录，可把归档区从日常分析和导出中隔离，按需重新授权。保留期限届满后，应同时清理分析环境里的副本。删除源仓库的记录后，早先留在共享盘里的档案仍须清理。[联邦调查第 87–95、117、119、124 段](https://www.priv.gc.ca/en/opc-actions-and-decisions/investigations/investigations-into-businesses/2020/pipeda-2020-005/#toc07)

## 把共享盘失守变成验收题

在获准的隔离环境，用一份虚构营销明细、一个获批接收人和一个同部门但未获批的人做对照。先确认正常交付成功，再只把导出目标错设为部门共享目录：预期文件无法向部门公开，未获批者读不到内容，获批交付仍可完成。随后恢复正确投递，另试一次交付后的群组扩员，检查新增成员是否仍被排除。每次都把审批记录、文件实际权限、读取结果和告警回执对到同一个测试文件；任何未获批读取都推翻“副本受控”的判断。

这是根据本案设计的防御验证，尚未做部署实测。具体验收、止损和恢复方法见[办公安全](/office-security#export-copy-validation)。撤回仓库权限后，还要追查共享盘和终端已有副本；[权限回收与存量访问治理](/access-revocation)说明为什么已经送达的数据不能靠断开连接收回。
