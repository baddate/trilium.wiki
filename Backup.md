Trilium支持简单的备份方案，该方案可在以下情况下保存[[文档]]副本：

* 一天一次
* 每周一次
* 每月一次
* 在将数据库迁移到较新版本之前

因此，总共您最多可以从不同的时间点获得4个备份，这可以保护您免受各种问题的影响。这些备份默认情况下存储在[[数据目录]]中的`backup`目录中。

这只是一个非常基本的备份解决方案，建议您添加一些更好的备份解决方案-例如，将[[文档]]备份到云/其他计算机等。

请注意，[[同步]]还通过将数据分发到其他计算机的性质而提供了一些备份功能。

## 恢复备份

假设您要还原每周备份，请按以下步骤操作：

* 查找Trilium使用的[数据目录](https://github.com/zadam/trilium/wiki/Data-directory) - 简单的方法是从左上角的"Menu"中打开"About Trilium Notes"，然后查看"data directory"
    * 从现在开始我将`~/trilium-data`称为数据目录
* 查找`~/trilium-data/backup/backup-weekly.db`w文件 - 这是[[文档]]备份
* 此时停止/杀死Trilium
* 复制并将`~/trilium-data/backup/backup-weekly.db`重命名为`~/trilium-data/document.db` - 这将删除[[文档]]的当前状态，因此您可能需要将其备份到其他位置
* 再次启动Trilium

如果已配置同步，则需要在同步集群的所有成员之间进行同步，否则将检测到文档的旧版本（还原的备份）并将其同步到新版本。

===========================

Trilium supports simple backup scheme where it saves copy of the [[document]] on these events:

* once a day
* once a week
* once a month
* before DB migration to newer version

So in total you'll have at most 4 backups from different points in time which should protect you from various problems. These backups are stored by default in `backup` directory placed in the [[data directory]].

This is only very basic backup solution and you're encouraged to add some better backup solution - e.g. backing up the [[document]] to cloud / different computer etc.

Note that [[synchronization]] provides also some backup capabilities by its nature of distributing the data to other computers.

# Restoring backup

Let's assume you want to restore the weekly backup, here's how to do it:

* find [[data directory]] Trilium uses - easy way is to open "About Trilium Notes" from "Menu" in upper left corner and looking at "data directory"
  * I'll refer to `~/trilium-data` as data directory from now on
* find `~/trilium-data/backup/backup-weekly.db` - this is the [[document]] backup
* at this point stop/kill Trilium
* copy and rename this `~/trilium-data/backup/backup-weekly.db` to `~/trilium-data/document.db` - this will delete the current state of the [[document]] so you might want to back it up somewhere else
* start Trilium again

If you have configured sync then you need to do it across all members of the sync cluster, otherwise older version (restored backup) of the document will be detected and synced to the newer version.
