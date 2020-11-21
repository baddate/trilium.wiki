文档是[SQLite](https://translate.googleusercontent.com/translate_c?depth=1&hl=zh-CN&pto=aue&rurl=translate.google.com&sl=auto&sp=nmt4&u=https://www.sqlite.org/&usg=ALkJrhjJLUBGOS_FSUW5YEEuT56fZEcYrg)数据库，其中包含所有注释，树结构，元数据和大多数配置。

## 位置

文档存储在[数据目录中](https://translate.googleusercontent.com/translate_c?depth=1&hl=zh-CN&pto=aue&rurl=translate.google.com&sl=auto&sp=nmt4&u=https://github.com/zadam/trilium/wiki/Data-directory&usg=ALkJrhiRd5GrRFQYsvR3MNOUr-g2JWcvTw)。

## 演示文件

首次运行Trilium时，它将为您生成一个演示文档作为起点。这对于演示Trilium的某些功能也非常有用，例如：

*   [[关系图]]
*   [[日志]]
*   [[体重追踪器]]
*   [[任务管理器]]
*   [[自定义CSS主题]] _钢蓝色_

### 恢复演示文件

在某些情况下，您可能希望在删除演示文件后查看它。或者您可能想查看是否添加了某些内容（有时我们会在演示文档中添加一个新功能演示）。在这种情况下，您可以[下载最新文档的.tar存档](https://github.com/zadam/trilium/raw/stable/db/demo.zip)，并将其导入树中的某个位置（右键单击要导入演示文档的注释，然后选择“导入”）。

====

译者注：其实你可以在删除之前把demo先导出到本地，等你需要的时候再导入进来，当然，这样可能没有新特性的演示文件。

## 手动修改文档

Trilium提供了很大的灵活性，但您也可能搬起石头砸自己的脚（例如，使应用程序视图空白的启动脚本）。

在这种情况下，您可以在数据库层上手动修复记录-您可以使用例如[https://sqlitebrowser.org/](https://sqlitebrowser.org/)打开`document.db`文件，查找有问题的记录并手动修复它们。完成后，不要忘记提交/编写（`commit` / `write`）更改。

