---
slug: /remotely-control-the-home-computer
title: 在外面怎么远程操作家里的 Mac
icon: home-icon
description: 先在家里试通 Mac 屏幕共享，再用家庭 VPN 从外网连接。连不上或画面卡顿时，按症状排查。
---

在家时，先用另一台 Mac 连上家里这台 Mac 的屏幕。出门后多做一步，先接入家庭 VPN，再用同一个内网地址连接。下面假设你已经有能访问家庭局域网的 VPN。

<!-- truncate -->

## 在家先连一次

在家里的 Mac 上按 [Apple 屏幕共享说明](https://support.apple.com/guide/mac-help/turn-screen-sharing-on-or-off-mh11848/mac)启用服务，只允许指定用户访问。先用局域网里的另一台设备验证连接和退出。

![](/media/remotely-control-the-home-computer/image.jpg)
![](/media/remotely-control-the-home-computer/image-1.jpg)

记下家里这台 Mac 的局域网地址。在另一台 Mac 上打开“屏幕共享”，新建连接，输入刚才记下的地址，用获准的账号登录。能看到桌面、移动鼠标，再断开连接。

![](/media/remotely-control-the-home-computer/screen-sharing.jpg)
![](/media/remotely-control-the-home-computer/screen-sharing-username-and-password.jpg)

## 换到外网再试

让另一台 Mac 断开家里的 Wi-Fi，连手机热点，接入家庭 VPN。重新打开“屏幕共享”，输入家里那台 Mac 的内网地址。上面的截图是旧界面，连接时用自己的内网地址。

- **在家就连不上**，先看家里那台 Mac 是否醒着、地址有没有变、当前账号是否在允许访问的名单里。
- **在家正常，出门就连不上**，检查 VPN 是否允许访问 Mac 所在的家庭网段。酒店网络和家里用了同一段地址时，可以换手机热点对比。
- **能看到登录窗口，却进不了桌面**，先核对家里那台 Mac 上的用户名和共享权限。

如果以前做过端口映射，检查光猫和路由器，别把屏幕共享、数据库或 NAS 管理端口留在公网上。退出 VPN 后，外网设备应无法再通过这条专用路径连接。

## 能连上，但画面卡

先用相同分辨率滚动同一份文档。在家也卡，就把电脑挪近路由器，或者接上网线再试。只有出门才卡，再看家庭宽带的上传速度和连接延迟。

我家当时办的是千兆宽带，实测下载能到 75 MB/s，上传只有 5.8 MB/s。远程看桌面，家里的 Mac 要把画面发出来，这时得看上传那一项。

![](/media/remotely-control-the-home-computer/image.png)

调整路由器和电脑的位置后，我用 NetSpot 看了看电脑所在位置的 Wi-Fi 信号。

![](/media/remotely-control-the-home-computer/wifi-netspot.jpg)

如果两台 Mac 都支持 [Apple 的高性能模式](https://support.apple.com/zh-cn/guide/remote-desktop/apdf8e09f5a9/mac)，可以在“屏幕共享”里把连接类型改成“高性能”。我试下来，动画更流畅，色彩也好一些。

![](/media/remotely-control-the-home-computer/Screen-Sharing-with-High-Performance.jpg)

## 以前的公网访问实验

早期我还试过公网 IPv4、端口映射和动态域名解析（DDNS）。上面的屏幕共享用家庭 VPN 就行，这些步骤可以跳过。

<details>
<summary>光猫地址和端口映射的测试记录</summary>

先在家庭网关的状态页查看运营商分配的地址。按 [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)，运营商共享地址段是 `100.64.0.0/10`，仅凭地址以 `100.` 开头无法判断。需要公网地址时，先向运营商核实本地套餐和接入方式。

![](/media/remotely-control-the-home-computer/光猫公网IP.jpg)

当时我用下面的命令查看宽带出口地址，和光猫显示的公网地址一致。

```bash
feei@Feeis-Work-Macbook ~ % curl -4 ip.sb
122.xxx.xxx.xxx
```

当时光猫没有回应 `ping`，我改用临时网页测试。如果光猫和路由器都做地址转换，端口映射就涉及两层。把路由器改成中继，可以让电脑和光猫处在同一网段。截图里映射的 7788 是当时的测试端口。

![](/media/remotely-control-the-home-computer/光猫端口映射.jpg)

下面是旧日志。临时服务会列出启动目录里的文件，重做局域网测试时要用空目录，限制监听地址和访问范围，不向公网开放。

```bash
➜  ~ python3 -m http.server --bind 0.0.0.0 7788
Serving HTTP on 0.0.0.0 port 7788 (http://0.0.0.0:7788/) ...
127.0.0.1 - - [01/Nov/2024 20:21:24] "GET / HTTP/1.1" 200 -
192.168.1.25 - - [01/Nov/2024 20:21:35] "GET / HTTP/1.1" 200 -
122.xxx.xxx.xxx - - [01/Nov/2024 20:23:28] "GET / HTTP/1.1" 200 -
```

三条记录分别来自本机、局域网设备和外网。当时用家里的 Wi-Fi 访问公网地址不通，换成 4G 却能访问。要验证外网体验，最好直接换到外网测试。

</details>

<details>
<summary>宽带地址变化时，怎样更新 DNS 记录</summary>

宽带重新拨号后，公网 IPv4 地址可能变化。下面是我当时用的 Python 脚本，定期读取出口地址，发现变化就更新 DNSPod 里的 A 记录。域名解决的是地址变化问题，访问权限还得单独控制。

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

"""
    DDNS
    ~~~~

    获取互联网IP并自动更新到DNSPod域名记录
    Get Internet IP and Automatically Update to DNSPod Domain Record

    :author:    Feei <feei@feei.cn>
    :homepage:  https://github.com/FeeiCN/DDNS
    :license:   GPL, see LICENSE for more details.
    :copyright: Copyright (c) 2024 Feei. All rights reserved
"""
import json
from tencentcloud.common import credential
from tencentcloud.common.profile.client_profile import ClientProfile
from tencentcloud.common.profile.http_profile import HttpProfile
from tencentcloud.common.exception.tencent_cloud_sdk_exception import TencentCloudSDKException
from tencentcloud.dnspod.v20210323 import dnspod_client, models

import subprocess
from datetime import datetime

def get_public_ip():
    try:
        result = subprocess.run(["curl", "-4", "ip.sb"], capture_output=True, text=True, check=True)
        return result.stdout.strip()
    except subprocess.CalledProcessError as e:
        return f"Error: {e}"

def modify_a_record(ipv4):
    try:
        # 实例化一个认证对象，入参需要传入腾讯云账户 SecretId 和 SecretKey，此处还需注意密钥对的保密
        # 代码泄露可能会导致 SecretId 和 SecretKey 泄露，并威胁账号下所有资源的安全性。以下代码示例仅供参考，建议采用更安全的方式来使用密钥，请参见：https://cloud.tencent.com/document/product/1278/85305
        # 密钥可前往官网控制台 https://console.cloud.tencent.com/cam/capi 进行获取
        cred = credential.Credential("AKIDZAgtest", "test2")
        # 实例化一个http选项，可选的，没有特殊需求可以跳过
        httpProfile = HttpProfile()
        httpProfile.endpoint = "dnspod.tencentcloudapi.com"

        # 实例化一个client选项，可选的，没有特殊需求可以跳过
        clientProfile = ClientProfile()
        clientProfile.httpProfile = httpProfile
        # 实例化要请求产品的client对象,clientProfile是可选的
        client = dnspod_client.DnspodClient(cred, "", clientProfile)

        # 实例化一个请求对象,每个接口都会对应一个request对象
        # # https://console.cloud.tencent.com/api/explorer?Product=dnspod&Version=2021-03-23&Action=ModifyRecord
        req = models.ModifyRecordRequest()

        params = {
            "Domain": "feei.cn",
            "RecordType": "A",
            "RecordLine": "默认",
            "Value": ipv4,
            "RecordId": 1879287601,
            "SubDomain": "ddns"
        }
        req.from_json_string(json.dumps(params))

        # 返回的resp是一个ModifyRecordResponse的实例，与请求对象对应
        resp = client.ModifyRecord(req)
        # 输出json格式的字符串回包
        return resp.to_json_string()
    except TencentCloudSDKException as err:
        return err

def last_record(content=None):
    filename = '/tmp/.last_record'
    try:
        if content is None:
            # 参数为空时，读取文件内容
            with open(filename, "r") as file:
                file_content = file.read()
            return file_content
        else:
            # 参数有值时，写入文件
            with open(filename, "w+") as file:
                file.write(content)
            return True
    except Exception as e:
        return None

if __name__ == '__main__':
    ipv4 = get_public_ip()
    current_time = datetime.now()
    if len(ipv4.split('.')) == 4:
        last_record_ip = last_record()
        if ipv4 == last_record_ip:
            print(f'{current_time} IP NOT Change ({last_record_ip} : {ipv4})')
        elif last_record_ip is None or len(last_record_ip.split('.')) == 4:
            modify_a_record(ipv4)
            last_record(ipv4)
            print(f'{current_time} IP Changed ({last_record_ip} -> {ipv4})')
        else:
            print(f'{current_time} error: last record format error ({last_record_ip})')
    else:
        print(f'{current_time} error: get public ip failed ({ipv4})')
```

当时用 cron 每分钟检查一次，运行结果写入日志。

```bash
crontab -e
* * * * * /Path to you project/.venv/bin/python3.9 /Path to you project/ddns.py >> /Path to you project/ddns.log 2>&1
```

</details>
