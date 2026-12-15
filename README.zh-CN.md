# Véra

**语言 / Language：** [繁體中文（台灣）](./README.md) | **简体中文** | [English](./vera.md)

> 我们寻找的从来不是别的，而是人。我们不需要别的世界，我们需要的是镜子。  
> —— 斯坦尼斯瓦夫・莱姆（Stanisław Lem）

Véra 是一款由 [Ava](https://ko-fi.com/yubaix) 和 [sparklerfish](https://ko-fi.com/sparklerfish) 于 10/08/26 发布的 Kindle 越狱工具。

> [!IMPORTANT]
> 本文档为 [Kindle Modding Wiki — Véra](https://kindlemodding.org/jailbreaking/Vera/) 的**非官方简体中文翻译与本地 Markdown 备份版**（英文原版见 [vera.md](./vera.md)，繁体中文版见 [README.md](./README.md)）。
> - **抓取日期**：2026-12-16（最新支持列表与步骤请以[原网站](https://kindlemodding.org/jailbreaking/Vera/)为准）
> - **许可协议**：沿用原项目 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans) 协议（仅限非商业用途），详见文末[许可说明](#许可说明)与 [LICENSE](./LICENSE)。

## 准备工作

- 一台 Kindle 设备
- 支持的型号与固件版本（你应当是通过 **[越狱向导（Jailbreaking Wizard）](https://kindlemodding.org/jailbreak-wizard.html)** 引导至此页面的）。
- 已阅读[这篇总览说明](https://kindlemodding.org/jailbreaking/)，且在适用的情况下已[将设备存储空间填满](https://kindlemodding.org/jailbreaking/prevent-auto-update/)。
- 可用的 Wi-Fi 网络连接。

> [!NOTE]
> 如果在按本教程操作时遇到任何问题，请先查看下方的[故障排除](#故障排除)章节，或在 KindleModding 的 Discord 支持论坛提交工单／前往 Reddit 社区发帖求助。

## 安装教程

你也可以跟着本教程的[视频版本](https://youtu.be/2Q2YrYeWJ-s)一步步操作。

### 步骤 1：越狱之前……

> [!CAUTION]
> **警告！**
>
> 越狱过程通常需要连接互联网。
> 在开始**任何**越狱流程之前，请务必先[填满你的 Kindle 存储空间](https://kindlemodding.org/jailbreaking/prevent-auto-update/)，以防设备中途自动升级固件导致越狱失败。此外，开始前也请确认**你已经阅读过[这篇说明](https://kindlemodding.org/jailbreaking/)**。

完成上述准备后，即可进入下一步。

### 步骤 2：记下设备的固件版本

在 Kindle 上打开“设备信息”菜单（`右上角三个点（⋮） → 设置（Settings） → 设备选项（Device options） → 设备信息（Device info）`）。

记下你确切的固件版本号，稍后会用到。对应的数值位于“Kindle”字样后面，是一串由多个小数点分隔的数字。

> [!NOTE]
> 对应的数值位于“Kindle”字样后面，是一串由多个小数点分隔的数字。

![设备固件版本界面](./images/firmware.png)

记下后，点击右上角的“X”退出该菜单。

### 步骤 3：打开 Kindle 的网页浏览器

在 Kindle 上打开**网页浏览器（Web Browser）**（`右上角三个点（⋮） → 网页浏览器（Web Browser）`）。

然后访问以下网址：

`https://kindlemodding.org/vera`

![Kindle 网页浏览器界面](./images/browser.png)

### 步骤 4：选择型号并输入固件版本

进入网页后，如果出现提示，请从选项中选择你的 Kindle 型号。

接着，在下拉菜单中选择你的固件版本。

> [!NOTE]
> 如果你的固件版本未出现在下拉菜单中，但版本高于 5.17 且低于 5.19.6，建议尝试选择列表中最接近（略低或略高于）你当前版本的固件。这并不保证一定成功，如果遇到这种情况，建议加入 Discord 服务器寻求帮助。

![选择型号与固件版本](./images/firmwareselect.png)

### 步骤 5：下载两本电子书并退出浏览器

> [!WARNING]
> 关闭浏览器后请先等待 2-3 秒，确保下一步不会点错电子书。

如果上一步操作无误，页面上会出现两个下载链接。

点击“Font Calibration”电子书链接，再点击“Ok”确认下载。

点击对应你设备的“Véra”电子书链接，再点击“Ok”确认下载。

![下载确认弹窗](./images/downloadconfirm.png)

下载完成后，点击浏览器右上角的“X”退出浏览器。

> [!WARNING]
> 此时**切勿**关闭 Wi-Fi。在越狱的最后一步完成之前，必须保持 Wi-Fi 连接。

### 步骤 6：进入“Aa”显示设置菜单

关闭浏览器后，在图书馆中点击打开“Font Calibration”这本书。

轻触屏幕顶部调出顶部工具栏，在工具栏中点击“Aa”。

![Aa 菜单工具栏](./images/overlay.png)

### 步骤 7：修改字体参数

点击底部的“字体（Font）”菜单。

将“字体（Font Family）”设为 **Bookerly**，将“加粗（Bold）”设为 **0**，并将“字号（Size）”调至**最大值**。

修改完成后，你的屏幕显示应与下图一致。

![字体参数设置](./images/fvalues.png)

### 步骤 8：修改行间距参数

点击顶部的“布局（Layout）”菜单；如果界面上显示有“间距（Spacing）”选项，则点击该选项。

如果你点击的是顶部的“布局（Layout）”菜单，请为“间距（Spacing）”选择**中等（中间项）**（见左图）。

如果你点击的是底部的“间距（Spacing）”选项，请将“行间距（Line Spacing）”设为 **2**（见右图），然后点击间距菜单左上角的返回箭头。

![行间距设置界面](./images/split.png)

### 步骤 9：创建主题

点击顶部的“主题（Themes）”菜单；如果界面上显示有“间距（Spacing）”选项，则点击该选项。

点击“保存当前设置（Save current settings）”，然后再点击一次“保存（Save）”将其保存为主题。

完成后，连续点击屏幕左上角 3 次（“主页（Home）”或“图书馆（Library）”按钮位置）以退出该电子书。

![创建主题界面](./images/split2.png)

### 步骤 10：开始越狱！

退出电子书后，在图书馆中点击打开“Véra”这本书。

几秒钟后，屏幕左上角会出现滚动文字，随后应弹出“RESTARTING GUI”界面。

待图形界面（GUI）重启完成后，即可删除前面下载的两本电子书（“Véra”和“Font Calibration”）。

> [!NOTE]
> 如果弹出任何“应用程序错误（application error）”提示框，直接忽略即可，无关紧要。

> [!NOTE]
> 如果在此过程中或之后卡在任何界面，可以直接长按电源键安全重启设备。

![RESTARTING GUI 界面](./images/restarting.png)

### 步骤 11：越狱完成之后……

> [!TIP]
> **接下来做什么？**
>
> 请前往 [What's Next（后续步骤）](https://kindlemodding.org/jailbreaking/whats-next/) 章节，了解如何安装脚本程序（scriptlets）、自制软件（homebrew）以及 KOReader。
> 请务必**通读整个章节**。

> [!CAUTION]
> 你现在可以**删除**之前用于占满空间的占位文件了，系统已自动为你屏蔽固件更新。
>
> 在删除占位文件之前，请先检查 Kindle 根目录，若存在**任何后缀名为 `.bin` 的已有更新文件，请一并删除**。

玩得开心！:)

> [!NOTE]
> **译者补充（竖排中文版 KOReader）**：
> 越狱完成后，如果你需要阅读竖排电子书，也可以参考安装支持竖排显示的 KOReader 分支版本：[aminztw/koreader-tategumi](https://github.com/aminztw/koreader-tategumi)。

## 故障排除

### 常见问题

- 首次打开电子书后没有任何反应
  - 请确认步骤 6 至步骤 9 均完全按要求操作。如果依然无效，请加入 Discord 服务器寻求支持。
- 打开任一本电子书时，提示“If you have bought this item from amazon, delete it and download again with the cloud.”（如果你是从亚马逊购买的此项目，请删除后从云端重新下载）。
  - 请将两本电子书全部删除，重启 Kindle 后再重试一次。如果仍然无法解决，请加入 Discord 服务器寻求支持。

## 特别鸣谢

- Perplexity：在开发本越狱工具的过程中提供了大量工具方面的建议，并激励我着手制作这一越狱方案。
- [sparklerfish](https://give.thetrevorproject.org/give/63307#!/donation/checkout)：搭建了本次越狱所使用的网站，并与我合作发现了初始漏洞。
- [scam.net](https://ko-fi.com/scamdotnet1)：提出了搭建该网站的最初想法。
- Lastcandy：作为出色的 Beta 测试人员，帮忙发现了一个原本极易被忽略的 Bug，大幅加快了发布进度。
- 全体 Beta 测试人员：MEFJU、scriptologist、.the.mail.man、chiikawacheeks、leemonoid、kaspar、mefju、lastcandy、init0、jyutgeisi

## 许可说明

本文档原文及所有配图均源自 [Kindle Modding Wiki](https://kindlemodding.org/jailbreaking/Vera/)（[KindleModding/kindlemodding.github.io](https://github.com/KindleModding/kindlemodding.github.io)），原项目采用 **[知识共享 署名-非商业性使用 4.0 国际许可协议（CC BY-NC 4.0）](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)**。

- **修改与衍生说明**：本项目将原网页内容转换为 Markdown 格式、将对应配图保存至本地 `./images/` 目录，并翻译为简体中文。
- **协议全文**：请查看本仓库根目录下的 [LICENSE](./LICENSE) 文件。
- **使用限制**：本教程内容与配图仅限非商业用途分享与学习，禁止用于任何商业盈利行为。
