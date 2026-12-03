---
title: "第一次用 MPider 下载公众号文章，怎么核对 Windows 便携包？"
description: "从正式发行页下载 ZIP 与摘要清单，核对后完整解压，再监测登记公众号并下载一篇公告。"
pubDate: 2026-12-03
draft: false
---

MPider 免费开源并提供免费导出，用户可以核查采集逻辑和凭证处理。第一次用它下载公众号文章，先核对 Windows 便携包的 SHA-256，再通过公众号监测登记一个号，下载一篇公告。

## 在解压前对照 SHA-256

假设你要在一台 Windows 电脑上保存社区旧书交换活动的公告，准备先试用便携版。从 [v3.0.0 正式发行页](https://github.com/areyoubugcoder/mpider/releases/tag/v3.0.0) 下载 `MPider-v3.0.0-windows-x64.zip`，再从同一页下载 `SHA256SUMS`。

在资源管理器中打开 ZIP 所在的文件夹，在地址栏输入 `powershell` 并按回车。PowerShell 打开后，执行下面的命令。

```powershell
Get-FileHash .\MPider-v3.0.0-windows-x64.zip -Algorithm SHA256
```

打开 `SHA256SUMS`，找到文件名与 ZIP 一致的那行，比较 PowerShell 输出的 `Hash`。两者一致时，说明当前文件与发行清单中的该附件对应。若不一致，先别解压或运行，核对版本和文件名，再从正式发行页重新下载并比较。摘要核对用于确认下载文件，账号风险仍需自行判断。

## 完整解压，再下载一篇公告

1. 将 ZIP 完整解压到可写文件夹，保留 `MPider.exe` 同级的 `runtime` 文件夹。
2. 检查 Windows 的应用列表里是否有「Microsoft Edge WebView2 Runtime」。如果缺少运行时，从[微软 WebView2 下载页](https://developer.microsoft.com/microsoft-edge/webview2/)下载 Evergreen Runtime 安装器。
3. 确认微信已登录，再运行 `MPider.exe`。
4. 在「公众号」页开启「主页识别」监测，到微信里手动打开主办方公众号主页，等它出现在列表里。这里登记的是公众号和采集会话。
5. 点该公众号行的「同步最新文章」取得近期列表。在「文章库」找到活动公告，点击「下载」保存正文和图片。完成后点「阅读」，核对公告里的时间、地点和已保存的配图，也可以导出 Markdown 和 HTML，用于离线查阅。

![MPider 公众号页的监测状态和公众号列表](../../assets/blog/workbench-sources.png)

公众号页演示截图，使用示例数据。监测登记后，可在对应公众号行发起文章列表同步。

## 版本和使用条件

- 本文对应 MPider v3.0.0。换版本时，请看对应发行说明，并使用同一发行页的摘要清单。
- 系统需要 Windows 10/11 x64 和 WebView2。
- 微信需已登录。2026 年 12 月 2 日（UTC）核对的 [v3.0.0 项目说明](https://github.com/areyoubugcoder/mpider/blob/v3.0.0/README.md)列出的验证版本为微信 4.1.15.56 x64。
- 微信账号是用户自己的，使用风险由用户承担。个人微信号可能受限或被封禁，请先评估风险，避免使用重要账号。

## 下载和交流

下列入口于 2026 年 12 月 2 日（UTC）核对，客户端下载当时指向 v3.0.0。小红书视频可能需要登录观看。

- QQ 交流群 <https://qm.qq.com/q/s4JavFxA3e>
- 项目源码 <https://github.com/areyoubugcoder/mpider>
- 操作视频 <https://xhslink.cn/o/8c23uHExcT6>
- 客户端下载 <https://github.com/areyoubugcoder/mpider/releases/latest>
- 官网 <https://mpider.followto.us>

[知乎原文](https://zhuanlan.zhihu.com/p/2111768184076476589)
