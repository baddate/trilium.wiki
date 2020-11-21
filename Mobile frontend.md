Trilium（[[服务器版|服务器安装]]）具有一个移动Web前端，该前端针对基于触摸的设备（智能手机和平板电脑）进行了优化。它会在登录过程中基于浏览器检测自动激活。

与完整的桌面前端相比，移动前端的功能受到限制。有关更多详细信息，请参见下文。

请注意，这不是Android / iOS应用，这只是[[服务器版|服务器安装]]上提供的移动友好的网页。

## 屏幕截图

### 移动电话

[[images/mobile-smartphone.png]]

### 平板电脑

[[images/mobile-tablet.png]]

## 局限性

移动前端仅提供完整桌面前端的某些功能：

*   可以浏览整个笔记树，阅读和编​​辑所有类型的笔记，但是您只能创建文本笔记
*   可以阅读和编辑[[隐私笔记]]，但不支持创建隐私笔记
*   不支持编辑选项
*   不支持克隆笔记
*   不支持上传文件附件

## 强制使用移动/桌面前端

Trilium自动决定是使用移动前端还是桌面前端。如果不合适，则可以在**登录**页面上使用`?mobile`或`?desktop`查询参数（即，可能需要注销）。

==========================================

Trilium ([[server edition|Server installation]]) has a mobile web frontend which is optimized for touch based devices - smartphones and tablets. It is activated automatically during login process based on browser detection.

Mobile frontend is limited in features compared to full desktop frontend. See below for more details on this.

Note that this is not an Android/iOS app, this is just mobile friendly web page served on the [[server edition|Server installation]].

## Screenshots

### Mobile phone

[[images/mobile-smartphone.png]]

### Tablet

[[images/mobile-tablet.png]]

## Limitations

Mobile frontend provides only some of the features of the full desktop frontend:

* it is possible to browse the whole note tree, read and edit all types of notes, but you can create only text notes
* reading and editing [[protected notes]] is possible, but creating them is not supported
* editing options is not supported
* cloning notes is not supported
* uploading file attachments is not supported

## Forcing mobile/desktop frontend

Trilium decides automatically whether to use mobile or desktop frontend. If this is not appropriate, you can use `?mobile` or `?desktop` query param on **login** page (i.e. you might need to log out).
