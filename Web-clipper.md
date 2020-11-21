<img align="right" src="https://raw.githubusercontent.com/wiki/zadam/trilium/images/chrome-trilium-web-clipper.png">

Trilium Web Clipper是一个Web浏览器扩展，它允许用户剪辑文本，屏幕截图，整个页面和简短笔记，并将其直接保存到Trilium笔记中。

项目托管在[这里](https://github.com/zadam/trilium-web-clipper)。支持Firefox和Chrome浏览器，chrome版本也可以在其他基于chrome内核的浏览器上运行。

## 功能

* 选择文本并使用上下文菜单对其进行剪辑（右键单击）
* 单击图像或链接并通过上下文菜单将其保存
* 从弹出菜单或上下文菜单中保存整个页面
* 从弹出菜单或上下文菜单中保存屏幕截图（使用裁剪工具）
* 从弹出窗口创建简短的文本笔记

Trilium会将这些剪裁另存为新的子笔记，并将其保存在"clipper inbox"笔记下。Clipper收件箱为：

* 如果有一个带有`clipperInbox`[[标签|属性]]的笔记，则该笔记将用作剪切笔记的父项
* 否则，[[日志]]将用作父节点

如果同一页面（在同一天）有多个剪切笔记，那么它们将被添加到同一笔记中。

## 获取方式

扩展来自：

* [项目发布页面](https://github.com/zadam/trilium-web-clipper/releases) - 用于Firefox的`.xpi`和用于基于Chromium的浏览器的`.zip`。
* [Chrome网上应用商店](https://chrome.google.com/webstore/detail/trilium-web-clipper/dfhgmnfclbebfobmblelddiejjcijbjm?hl=en&authuser=0)

## 配置

该扩展程序需要连接到正在运行的Trilium实例。默认情况下，它扫描本地计算机上的端口范围以找到桌面Trilium实例。

对于桌面应用程序当前未运行的情况，也可以配置[[服务器|服务器安装]]地址。

========================================

<img align="right" src="https://raw.githubusercontent.com/wiki/zadam/trilium/images/chrome-trilium-web-clipper.png">
Trilium Web Clipper is a web browser extension which allows user to clip text, screenshots, whole pages and short notes and save them directly to Trilium Notes.

Project is hosted [here](https://github.com/zadam/trilium-web-clipper). Firefox and Chrome are supported browsers, but the chrome build should work on other chromium based browsers as well.

# Functionality

* select text and clip it with context menu (right click)
* click on an image or link and save it through context menu
* save whole page from the popup or context menu
* save screenshot (with crop tool) from either popup or context menu
* create short text note from popup

Trilium will save these clippings as a new child note under a "clipper inbox" note. Clipper inbox is:

* if there's a note with [[label|attributes]] `clipperInbox`, then this note is used as parent for the clipped notes
* otherwise [[day note|day notes]] is used as a parent 

If there's multiple clippings from the same page (and on the same day), then they will be added to the same note.

# Get it

Extension is available from: 

* [Project release page](https://github.com/zadam/trilium-web-clipper/releases) - .xpi for Firefox and .zip for Chromium based browsers.
* [Chrome Web Store](https://chrome.google.com/webstore/detail/trilium-web-clipper/dfhgmnfclbebfobmblelddiejjcijbjm?hl=en&authuser=0)

# Configuration

The extension needs to connect to a running Trilium instance. By default it scans a port range on the local computer to find a desktop Trilium instance.

It's also possible to configure [[server|Server installation]] address for cases when the desktop application is not currently running.
