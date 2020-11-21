Trilium当前是Beta版的软件，因此可以肯定会有一些bug。

## 通用快速修复

您猜对了-它被重新启用。

如果出现UI问题，通常意味着Trilium前端进入不一致状态工作。修复它的最简单方法是重新加载应用程序-只需按一下即可`CTRL-R`将前端重新加载。

如果仍然不能解决问题，或者您怀疑这实际上是后端问题，则可以重新启动整个应用程序-如果是桌面版（Electron）构建，则只需关闭窗口并再次将其重新打开即可。

## 忘记用户名/密码

如果您忘记了密码，这意味着：

* 您受保护的笔记将永远丢失-没有密码就无法解密
* 普通（未保护的）笔记是可恢复的。请阅读下面的内容以了解操作方法。

为了能够更改用户名/密码，从而恢复未受保护的笔记，您需要访问[[数据目录]]中的[[文档]]文件。然后，您需要使用SQLite客户端（命令行或[DB Browser](https://sqlitebrowser.org/)）打开文件并执行以下查询：`document.db`

```sql
UPDATE options SET value = 'your_username' WHERE name = 'username'; -- feel free to change 'your_username' to your desired username
UPDATE options SET value = '77/twC5O00cuQgNC63VK32qOKKYwj21ev3jZDXoytVU=' WHERE name = 'passwordVerificationSalt';
UPDATE options SET value = '710BMasZCAgibzIc07X4P9Q4TeBd4ONnqJOho+pWcBM=' WHERE name = 'passwordDerivedKeySalt';
UPDATE options SET value = 'Eb8af1/T57b89lCRuS97tPEl4CwxsAWAU7YNJ77oY+s=' WHERE name = 'passwordVerificationHash';
UPDATE options SET value = 'QpC8XoiYYeqHPtHKRtbNxfTHsk+pEBqVBODYp0FkPBa22tlBBKBMigdLu5GNX8Uu' WHERE name = 'encryptedDataKey';
```

执行更改后，不要忘记提交/写入更改！

这会将密码设置为"password"。您可以使用它再次登录到该应用程序。

如果您已经有受保护的笔记（不是不可恢复的），建议您删除它们或导出不受保护的笔记，删除document.db并重新开始。

如果您决定继续使用现有的文档文件，请不要忘记更改密码（Options -> Change password）。

## 同步和一致性检查

Trilium会定期检查数据库的逻辑一致性（例如，每个笔记都应有一个父项）。如果检测到一些不一致，则在UI上通知用户有关不一致的信息。

在这种情况下，建议提交错误报告并附加匿名数据库（请参见下文）。

## 脚本损坏会阻止应用程序启动

参见[https://github.com/zadam/trilium/wiki/Document#restoring-demo-document](https://github.com/zadam/trilium/wiki/Document#restoring-demo-document)

## 报告错误

发送错误报告非常有帮助。以下是一些可以查看的提示：

Trilium使用GitHub Issues - 因此请在此处发送报告：[https://github.com/zadam/trilium/issues](https://github.com/zadam/trilium/issues)

**需要明确的是，并非每个错误报告都需要遵循以下条件，但可能会根据每个问题要求其执行。**

### 浏览器控制台

如果Trilium UI正在运行，请通过按打开开发人员控制台`CTRL-SHIFT-I`，可能存在一些相关的错误或警告。

所有JavaScript错误也应记录到后端日志中，但是有可能遗漏了某些内容。

### 后端日志

Trilium将重要事件和错误记录到`logs`目录（在[数据目录](https://github.com/zadam/trilium/wiki/Data-directory)内部）中。这些日志对于调试问题非常有用，因此请在错误报告中附加最新的日志。您不必担心，它们不包含有关笔记的任何敏感信息。

### 匿名数据库

在某些情况下，必须查看数据库结构才能调试问题。当然，我们不能要求您将您的[[数据库文档|文档]]和笔记发送给我们。

为此，Trilium支持数据库匿名化-您可以在`Options -> Advanced`选项卡中应用它。

这将创建文档的副本，并删除所有敏感数据（当前笔记标题，内容，修订，历史记录和某些选项以及非系统属性），同时保留所有结构和元数据（例如，上次更改日期）。完成此操作后，将对数据库进行[真空处理](https://sqlite.org/lang_vacuum.html)，以确保文档文件中没有过时的敏感数据。结果文件存储在`anonymized`目录中（放在[[数据目录]]中）。您可以安全地将其与错误报告一起附加。

#### 命令行匿名

如果数据库损坏导致Trilium无法启动，则您将无法从UI触发匿名化。对于这种情况，也可以从命令行使用匿名化：

```
node src/anonymize.js
```

这需要在带有Trilium源文件的目录中执行，以便桌面版在`resources/app`目录中进行构建。

==========================================

Trilium is currently beta quality software so it's quite expected there will be some bugs.

## General quickfix

You guessed it - it's restart.

If there's a UI problem, it usually means that the Trilium frontend got into inconsistent state and is acting up. Easiest way to fix it is to reload the application - just press `CTRL-R` and frontend will be reloaded.

If this still doesn't help or you suspect it's actually backend issue, you can restart the whole application - in case of desktop (Electron) build, you just close the window and re-open it again.

## Forgotten username/password

In case you forgot your password, this means that:

* your protected notes are forever lost - they cannot be decrypted without the password
* normal (unprotected) notes are recoverable. Read below to see how.

To be able to change username/password and thus recover your unprotected notes, you need to get access to the [[document]] file in a [[data directory]]. You then need to open the `document.db` file with SQLite client (command line or e.g. [DB Browser](https://sqlitebrowser.org/)) and execute following queries:

```sql
UPDATE options SET value = 'your_username' WHERE name = 'username'; -- feel free to change 'your_username' to your desired username
UPDATE options SET value = '77/twC5O00cuQgNC63VK32qOKKYwj21ev3jZDXoytVU=' WHERE name = 'passwordVerificationSalt';
UPDATE options SET value = '710BMasZCAgibzIc07X4P9Q4TeBd4ONnqJOho+pWcBM=' WHERE name = 'passwordDerivedKeySalt';
UPDATE options SET value = 'Eb8af1/T57b89lCRuS97tPEl4CwxsAWAU7YNJ77oY+s=' WHERE name = 'passwordVerificationHash';
UPDATE options SET value = 'QpC8XoiYYeqHPtHKRtbNxfTHsk+pEBqVBODYp0FkPBa22tlBBKBMigdLu5GNX8Uu' WHERE name = 'encryptedDataKey';
```

After executing the changes, don't forget to commit/write the changes!

This will set the password to "password". You can use that to login to the application again.

If you already had protected notes (which are not unrecoverable), I recommend deleting them or alternatively export the unprotected notes, delete the document.db and start anew.

If you decide to continue using the existing document file, don't forget to change your password (Options -> Change password).

## Sync and consistency checks

Trilium periodically checks logical consistency of the database (e.g. that every note should have a parent). If some inconsistency is detected, user is notified on the UI about the inconsistency.

In such case, it is recommended to file a bug report and attach anonymized database (see below).

## Broken script prevents application startup

See https://github.com/zadam/trilium/wiki/Document#restoring-demo-document

## Reporting bugs

It's a great help to send bug reports. Here are some tips where to look at:

Trilium uses GitHub issues - so please send your reports here: https://github.com/zadam/trilium/issues

**To be clear, following are not required for each and every bug report, but may be asked for on per-issue basis.**

### Browser console

If Trilium UI is acting up, open developer console by pressing `CTRL-SHIFT-I`, there might be some relevant errors or warnings.

All JavaScript errors should be also logged to backend logs, but it's possible something was missed.

### Backend logs

Trilium logs important events and errors into `logs` directory (inside [[data directory]]). These logs are very helpful in debugging problems so please attach the latest ones with your bug report. You don't have to worry, they don't contain any sensitive information about your notes.

### Anonymized database

In some cases it's necessary to see the database structure to be able to debug the problem. Of course we can't ask you to send us your [[document|Document]] file with your notes.

For this Trilium supports anonymization of the database - you can trigger this in Options -> Advanced tab.

This will create a copy of your document and remove all sensitive data (currently note titles, contents, revisions, history and some of the options, and non-system attributes) while leaving all structure and metadata (e.g. date of last change). After this is done, database is [VACUUMed](https://sqlite.org/lang_vacuum.html) to make sure there's no stale sensitive data in the document file. Resulting file is stored in `anonymized` directory (placed in the [[data directory]]). You can safely attach it with your bug report.

#### Command line anonymization

If the database is corrupted in a way which prevents Trilium to start up, you won't be able to trigger the anonymization from the UI. For such a case, anonymization is also available from command line:

```
node src/anonymize.js
```

This needs to be executed in the directory with Trilium source files, for desktop builds this in in `resources/app` directory.