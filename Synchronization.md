Trilium是本地优先笔记应用程序-使用桌面应用程序时，所有数据都存储在本地，但是您还可以选择设置与服务器实例的同步。当添加另一个桌面客户端时，您可以进入星形拓扑：

[[images/star-topology.png]]

这意味着有一个中央服务器（我们将其称为*同步服务器*）和多个*客户端*（有时称为*桌面*）实例，它们均指向该同步服务器并与其同步。

设置好同步后，同步将自动持续进行-您无需手动触发。它应该“正常工作”。

## 如何设置同步

### 设置从桌面实例到同步服务器的同步

当您已经拥有Trilium的桌面实例并且想要[[在Web主机上设置同步服务器|服务器安装]]时，可以使用这种方法。

因此，假设您的服务器实例已经部署，但是尚未初始化（没有数据）。然后打开您的桌面实例，单击`Options -> Sync tab -> Sync configuration`，并将"Server instance address"设置为指向您的同步服务器。单击Save。

[[images/sync-config.png]]

现在单击"Test sync"按钮，它将告诉您与同步服务器的握手是否成功。如果是，则与同步服务器启动同步 - 客户端开始将所有数据推向服务器实例。这可能需要一些时间才能完成，但是您可以关闭"Options"对话框并继续使用Trilium。

您还可以定期检查服务器实例，以查看同步是否完成。完成后，您应该会看到登录屏幕。

### 从同步服务器执行安装程序同步执行桌面实例

当您已经有同步服务器并且想要设置桌面实例以与其进行同步时，将使用此方法。

在这里，我们假设您下载了平台的[最新版本](https://github.com/zadam/trilium/releases/latest)，并将其解压缩并运行。

由于桌面实例完全是空的，它将首先询问您是要创建初始文档还是要设置与同步服务器的同步-您需要选择第二个选项。

[[images/sync-init.png]]

您将需要配置Trilium服务器地址，并且重要的是还要正确的用户名/密码（同步设置需要身份验证）。

点击"Finish setup"按钮，如果一切顺利，您将看到以下屏幕：

[[images/sync-in-progress.png]]

同步完成后，您将自动重定向到Trilium应用程序。

## 代理设置

支持两种不同的设置：

* 您可以在"Options / Sync"中显式设置要使用的代理服务器。当前仅支持未经身份验证的代理服务器。
* 如果未明确配置代理服务器，则Trilium将使用系统代理设置

## 冲突解决方案

有时您会遇到这样的情况：在同步笔记更改之前，您需要在多个实例中编辑同一笔记。

Trilium通过仅接收较新的更改并丢弃较旧的更改来处理这种情况。较早的更改在[[笔记修订]]中仍然应该可见，因此应该有可能恢复在解决冲突中丢失的所有数据。

## 哈希检查

每次完成同步后，Trilium都会计算客户端和同步服务器上所有同步数据的哈希值。如果存在差异，则出现问题，Trilium将运行自动恢复机制。

==================================

Trilium is offline-first note taking application - when you use the desktop application, all the data is stored locally, but you also have an option to set up synchronization to the server instance. When you add another desktop client, you can get to star-shaped topology:

[[images/star-topology.png]]

This means that there's one central server (we'll call this instance _sync server_) and several _client_ (sometimes called _desktop_) instances which all point to this sync server and synchronize against it.

Once sync is set up, synchronization is automatic and ongoing - you don't need to trigger it manually. It should "just work".

## How to set up synchronization

### Setup synchronization from desktop instance to sync server

This approach is used when you already have a desktop instance of Trilium and you want to [[setup sync server on your web host|Server installation]]. 

So let's assume your server instance is already deployed but it's uninitialized (no data). Then open your desktop instance, click on Options -> Sync tab -> Sync configuration and set "Server instance address" to point to your sync server. Click Save.

[[images/sync-config.png]]

Now click on "Test sync" button which will tell you if the handshake with sync server succeeded. If yes, sync with sync server started - client started pushing all the data towards the server instance. This might take some time to finish, but you can close the Options dialog and keep using Trilium.

You can also check the server instance periodically to see if the sync finished. Once it's finished you should see the login screen.

### Setup synchronization from sync server do desktop instance

This is used when you already have sync server and you want to set up desktop instance to sync with (from) it.

Here we assume that you downloaded [the most recent release](https://github.com/zadam/trilium/releases/latest) for your platform, unzipped it and ran it.

Since the desktop instance is completely empty, it will first ask if you want to create initial document or you want to set up sync with sync server - you need to choose the second option.

[[images/sync-init.png]]

You'll need to configure Trilium server address and importantly also correct username / password (sync setup requires authentication).

Click on "Finish setup" button and if everything went fine, you'll see this screen:

[[images/sync-in-progress.png]]

Once the sync is finished, you'll be automatically redirected to the Trilium application.

## Proxy setup

Two different setups are supported:

* you can explicitly set proxy server to be used in Options / Sync. Only unauthenticated proxy servers are currently supported.
* if no proxy server is explicitly configured, then Trilium will use system proxy settings 

## Conflict resolution

You can sometimes encounter a situation where you edit same note in multiple instances before the note changes are synchronized.

Trilium handles this situation by just picking up the newer change and discarding the older change. The older change should still be visible in [[note revisions]] so it should be possible to recover any data lost in conflict resolution.

## Hash check

After each completed sync, Trilium computes hash of all synced data on both client and sync server. If there's a difference, something went wrong and Trilium will run automatic recovery mechanism.