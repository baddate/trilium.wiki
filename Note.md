笔记是Trilium中的中心实体。笔记的主要属性是标题和内容。

重要的是，笔记本身不会携带有关其在Note树中的位置的信息。

笔记的树形结构类似于文件系统-但与Trilium中的笔记相比，它既可以用作文件又可以用作目录-意味着笔记可以既具有自己的内容又具有子代的内容。"叶子笔记"是没有任何子节点的笔记。

### **笔记类型**

*   [文字笔记](https://github.com/zadam/trilium/wiki/Text-notes)\-这是默认的笔记类型，可让您放置富文本，图像等。
*   [代码笔记](https://github.com/zadam/trilium/wiki/Code-notes)\-某种形式的代码，通常是编程语言（例如JavaScript）或数据结构（例如XML）
*   [图片笔记](https://github.com/zadam/trilium/wiki/Images)\-代表单张图片
*   文件笔记-代表上传的文件（例如docx MS Word文档）。
*   render HTML笔记-用作附加[脚本](https://github.com/zadam/trilium/wiki/Scripts)的输出屏幕
*   已保存的搜索记录-包含保存的搜索查询，并动态显示搜索结果作为其子记录
*   [关系映射图](https://github.com/zadam/trilium/wiki/Relation-map)笔记-可视化笔记及其关系
*   [书籍笔记](https://github.com/zadam/trilium/wiki/Book-note)\-显示其子笔记，对于阅读许多简短笔记很有用

请记住，没有"文件夹"笔记类型。任何笔记都可以是文件夹笔记或“叶子”笔记。

### **根笔记(Root note)**

有一个称为"根笔记"的特殊笔记，它是笔记树的根。所有其他笔记均位于root结构中的下方。

### **删除/取消删除笔记**

_以下说明仅自Trilium 0.40版本起有效_

当您在Trilium中删除笔记时，实际上仅将其标记为删除（软删除）-不会删除实际内容，标题，属性等，而只是将其隐藏。

（默认情况下）在7天内，可以取消删除这些已软删除的笔记-打开“最近更改”对话框，您将看到所有已修改笔记的列表，包括已删除的笔记。可以取消删除的笔记具有这样做的链接。这是类似Windows的“回收站”的功能。

单击取消删除将恢复笔记，笔记的内容和属性-笔记应与删除前一样。此操作还将取消删除在同一操作中已删除的笔记的子节点笔记。

为了能够取消删除笔记，必须取消删除已删除笔记的父节点笔记（否则就​​没有地方可以将其取消删除）。当您连续删除更多笔记时，这可能会成为问题-解决方案是按照删除的相反顺序取消删除。

7天（时间是可配置）之后，笔记将被“擦除”-它们的标题，内容，修订和属性将被删除，并且将无法再恢复它们（除非您恢复[备份](https://github.com/zadam/trilium/wiki/Backup)）。

**相关内容**
--------

*   [只读笔记](https://github.com/zadam/trilium/wiki/Read-only-note)

Note is a central entity in Trilium. Main attributes of note are title and content.

Importantly, note itself doesn't carry information on its placement in note tree.

Tree structure of notes can resemble file system - but compared to that notes in Trilium can act as both file and directory - meaning that note can both have its own content and have children. "Leaf note" is a note which doesn't have any children. 

### Note types

* [[text note|Text notes]] - this is default note type which allows you to put rich text, images etc.
* [[code note|Code notes]] - some kind of formal code, typically programming language (e.g. JavaScript) or data structure (e.g. XML)
* [image note](https://github.com/zadam/trilium/wiki/Images) - represents single image
* file note - represents uploaded file (e.g. docx MS Word document).
* render HTML note - this works as an output screen of attached [[scripts]]
* saved search note - contains saved search query and dynamically displays result of the search as its sub-notes
* [[relation map]] note - visualizes notes and their relations
* [[book note]] - displays its children notes, useful for reading many short notes

Remember there's no "folder" note type. Any note can be folder or "leaf" note.

### Root note
There's one special note called "root note" which is root of the note tree. All other notes are placed below it in the structure.

### Deleting / undeleting notes

_Description below is valid only since Trilium 0.40_

When you delete a note in Trilium, it is actually only marked for deletion (soft-delete) - the actual content, title, attributes etc. are not deleted, only hidden.

Within (by default) 7 days, it is possible to undelete these soft-deleted notes - open Recent Changes dialog and you will see a list of all modified notes including the deleted ones. Notes available for undeletion have a link to do so. This is kind of "trash can" functionality known from e.g. Windows.

Clicking an undelete will recover the note, it's content and attributes - note should be just as before being deleted. This action will also undelete note's children which have been deleted in the same action.

To be able to undelete a note, it is necessary that deleted note's parent must be undeleted (otherwise there's no place where we can undelete it to). This might become a problem when you delete more notes in succession - the solution is then undelete in the reverse order of your deletion.

After the 7 days (configurable) the notes will be "erased" - their title, content, revisions and attributes will be erased and it will not be possible anymore to recover them (unless you restore [[backup]]).

## See also

* [[Read-only note]]