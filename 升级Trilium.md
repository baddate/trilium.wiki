此页面的主题是将Trilium从一个版本升级到另一个版本。

## 如何升级

Trilium没有内置的自动升级 - 所有升级都必须手动完成。如何执行此操作取决于安装方法：

* 用于[[docker安装服务器]] - 拉取较新版本的映像并重新启动
* 对于所有其他版本，您需要从[发布页面](https://github.com/zadam/trilium/releases/latest)下载您选择的发布工件的新版本，并替换应用程序的现有版本 - 即重命名/删除旧目录并提取新版本的归档文件

## 文档兼容性和迁移

在Trilium启动过程中，将检查[[文档]]是否符合应用程序支持的版本。如果文档为旧版本，Trilium将自动将其迁移到新版本。这将意味着旧版本的Trilium将不再可读该文档。如果您想返回到文档和Trilium的旧版本，则可以还原在每次迁移之前创建的[[备份]]`backup-before-migration.db`。

## 同步兼容性

[[同步]]协议已版本化，并且同步集群的所有成员都需要使用相同的协议版本进行通话。因此，从一个版本升级到另一个版本时，可能有必要升级集群中的所有实例。

协议版本的更改通常在发行页面上显示。

=============================

Topic of this page is upgrading Trilium from one version to another.

# How to upgrade

Trilium does not have a built-in auto upgrade - all upgrades have to be done manually. How to do this depends on the installation method:

* for [[docker server installation]] - pull the image of the newer version and restart
* for all others you need to download new version of the release artifact of your choice from the [release page](https://github.com/zadam/trilium/releases/latest) and replace existing version of the application - i.e. rename/delete the old directory and extract the archive of the new version

# Document compatibility and migration

During Trilium startup, [[document]] will be checked whether it conforms to the version supported by the application. In case the document is in the old version, Trilium will automatically migrate it to the new version. This will then mean that the document will not be readable anymore by the older versions of Trilium. In case you want to go back to the old version of the document and Trilium, you can restore the [[backed up|backup]] `backup-before-migration.db` which is created before every migration.

# Sync compatibility

[[Synchronization]] protocol is versioned and all members of the sync cluster need to talk in the same protocol version. Therefore when you are upgrading from one version to another, it might be necessary to upgrade all instances in the cluster.

Change in protocol version is usually indicated on a release page. 