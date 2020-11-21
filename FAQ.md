## Mac OS支持

最初，Trilium Notes的桌面版本可用于Windows和Linux，但Mac OS版本的需求却很大。

所以我做了一个，但是我低估了Mac平台的差异和特性，Mac平台似乎需要在多个地方进行特殊处理。由于缺乏知识以及坦诚地学习和编写Mac特定功能的意愿，导致[Trilium目前无法很好地集成到OS中](https://github.com/zadam/trilium/issues/511)。

从现在开始，Mac OS版本被视为"不受支持"。我将努力保持它的基本功能，但我不会致力于Mac特有的特性或集成。注意，这更多是对现有状态的认可，而不是方向的突然改变。

当然，也欢迎PR。

## 为什么使用数据库而不是平面文件？

Trilium将笔记存储在SQLite数据库[[文档]]中。人们经常问为什么Trilium宁愿不使用平面文件来存储笔记-这是一个很合理的问题，因为平面文件易于互操作，可以与SCM/git等一起使用。

简而言之，就是文件系统的功能不足以实现我们希望通过Trilium实现的功能。使用文件系统意味着更少的功能，可能会有更多的问题。

更详细的回答：

* [[克隆|克隆笔记]](https://github.com/zadam/trilium/wiki/Cloning-notes)是在文件系统术语中你可能称为"硬目录链接"的内容，但是在任何文件系统中均未实现此概念
* 文件系统区分目录和文件，而Trilium中故意没有这种区别
* 文件没有特定的存储顺序，用户无法更改
* Trilium允许存储笔记[[属性]]，这些属性可以用扩展的用户属性来表示，但是它们的支持在不同的文件系统/操作系统之间存在很大差异
* Trilium在不同笔记之间建立了链接/关系，可以快速检索/导航（例如[[链接图]]）。文件系统中没有这种支持，这意味着这些文件必须存储在某种形式的side car files（小型数据库）中。
* 文件系统通常不是事务性的。尽管这对于记笔记应用程序不是完全必需的，但是进行事务处理可以更轻松地将笔记及其元数据保持在可预测且一致的状态。

## 多用户支持

常见的许多请求是允许多个用户进行协作，共享笔记等。到目前为止，由于以下原因，我拒绝这样做：

* 这是一个巨大的功能，或者说是潘多拉的合作之盒，例如用户管理，权限，冲突解决，多人实时编辑笔记等。这将是大量的工作。Trilium Notes是一个主要由一个人在空闲时间制作的项目，将来不太可能更改。
* 考虑到它的大小，它可能会把注意力从我的主要注意力转移到个人笔记上
* 假设只有一个人可以访问该应用程序，这简化了很多事情，或者完全使他们成为可能。在多用户应用程序中，我们的[[脚本]]支持将是XSS安全漏洞，而在单用户假设下，这是一个无穷的自定义工具。

**如何在一个Trilium实例中打开多个数据库文档**
----------------------------

通常不支持此功能-一个Trilium进程只能打开一个[[数据库文档|文档]]实例。但是，您可以运行两个Trilium进程（一次安装），每个进程都连接到一个单独的文档。为此，您需要在环境变量中设置[[数据目录]]的位置，并在`TRILIUM_DATA_DIR`环境变量上设置单独的端口`TRILIUM_PORT`。如何做到这一点取决于平台，在基于Unix的系统中，您可以通过运行以下命令来实现：

```shell
TRILIUM_DATA_DIR=/home/me/path/to/data/dir TRILIUM_PORT=12345 trilium 
```
您可以将此命令保存到`.sh`脚本文件中或创建别名。对于具有不同数据目录和端口的第二个实例，像这样执行操作。

==============================

# Mac OS support

Originally, desktop builds of Trilium Notes has been available for Windows & Linux, 
but there has been a considerable demand for Mac OS build. 

So I made one, but I underestimated the differences and specifics of Mac platform which seems 
to require special handling in several places. My lack of knowledge and frankly 
willingness to learn & code Mac specific functionality resulted in a current state 
where [Trilium does not integrate well into the OS](https://github.com/zadam/trilium/issues/511).

Mac OS build is from now on considered "unsupported". I will strive to keep it fundamentally functional, 
but I won't work on Mac specific features or integrations.
Note that this is more of an acknowledgment of an existing state rather than sudden change of direction.

Of course, PRs are welcome.

# Why database instead of flat files?

Trilium stores notes in a [[document]] which is an SQLite database. People often ask why doesn't Trilium rather use flat files
for note storage - it's fair question since flat files are easily interoperable, work with SCM/git etc.

Short answer is that file systems are simply not powerful enough for what we want to achieve with Trilium. Using filesystem would mean less features with probably more problems.

More detailed answer:

* [[clones|cloning notes]] are what you might call "hard directory link" in filesystem lingo, but this concept is not implemented in any filesystem
* filesystems make a distinction between directory and file while there's intentionally no such difference in Trilium
* files are stored in no particular order and user can't change this
* Trilium allows storing note [[attributes]] which could be represented in extended user attributes but their support differs greatly among different filesystems / operating systems
* Trilium makes links / relations between different notes which can be quickly retrieved / navigated (e.g. for [[link map]]). There's no such support in file systems which means these would have to be stored in some kind of side car files (mini-databases).
* Filesystems are generally not transactional. While this is not completely required for a note taking application, having transactions make it way easier to keep notes and their metadata in predictable and consistent state.

# Multi user support

Common request is to allow multiple users collaborate, share notes etc. So far I'm resisting this because of these reasons:

* it's a huge feature, or rather a Pandora's box of collaboration features like user management, permissions, conflict resolution, real-time editing of a note by multiple people etc. This would be a huge amount of work. Trilium Notes is project made mostly by one person in free time and that's unlikely to change in the future.
* given its size it would probably pivot the attention away from my main focus which is a personal note taking
* the assumption that only single person has access to the app simplifies many things, or just outright makes them possible. In multi-user app, our [[scripting|scripts]] support would be a XSS security hole, while with the single user assumption it's an endless customizability tool. 

# How to open multiple documents in one Trilium instance

This is normally not supported - one Trilium process can open only a single instance of a [[document]]. However you can run two Trilium processes (from one installation), each connected to a separate document. To achieve this, you need to set a location for the [[data directory]] in the `TRILIUM_DATA_DIR` environment variable and separate port on `TRILIUM_PORT` environment variable. How to do that depends on the platform, in Unix-based systems you can achieve that by running command such as this:

```shell
TRILIUM_DATA_DIR=/home/me/path/to/data/dir TRILIUM_PORT=12345 trilium 
```

You can save this command into a `.sh` script file or make an alias. Do this similarly for a second instance with different data directory and port.