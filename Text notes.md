Trilium使用很棒的[CKEditor 5](https://ckeditor.com/ckeditor-5/)作为其编辑组件。

## 只读与编辑模式

文本笔记通常以编辑模式打开，但是在两种情况下以只读模式打开它们：

*   它们很长，因此需要花费一些时间来加载，因此默认情况下，我们将它们以只读方式打开，这要快得多
*   或笔记上有`readOnly` [[标签|属性]]

在这两种情况下，都可以再次切换到可编辑模式。

## 自动格式化

CKEditor支持类似markdown的编辑体验。它可以识别语法并将其自动转换为富文本格式。实际观看：

[[gifs/autoformat.gif]]
[CKEditor文档](https://ckeditor.com/docs/ckeditor5/latest/features/autoformat.html) 提供了有关此功能的完整文档。

如果自动格式化不适合您刚编写的内容，则可以按`CTRL-Z`，它将取消自动格式化文本为原始格式。

## 数学支持

Trilium在KaTex的帮助下提供了数学支持（自0.45开始可用）：

[[gifs/math.gif]]

## 将选择剪切到子笔记

**从0.39.3版本开始可用**

Trilium中的一种常见情况是编辑文档时，文档变得有些大，因此您开始将其拆分为子笔记-过程本质上是这样的：

*   选择所需的文本并将其剪切到剪贴板
*   创建新的子笔记并命名
*   将剪贴板中的内容粘贴到子笔记中

Trilium提供了一种自动执行此操作的方法：

[[gifs/cut-to-subnote.gif]]

您会注意到如何自动检测到标题“格式”，并且新的子注释名为“格式”。

也可以为此操作分配键盘快捷键。

## 包含笔记

文本笔记可以"include"另一个笔记作为只读窗口小部件。这对于例如包含动态生成的图表（来自脚本和"render HTML"笔记）或其他更高级的用例很有用。

工具栏图标中提供了此功能。

==============================

Trilium uses awesome [CKEditor 5](https://ckeditor.com/ckeditor-5/) as its editing component.

## Read only vs. editing mode

Text notes are normally opened in edit mode, however there are two cases when they are open in read only mode:

* they are long and thus would take time to load so by default we open them as read only which is much quicker
* or the note has `readOnly` [[label|attributes]]

In both cases it is possible to switch to editable mode again.
 
## Autoformat

CKEditor supports markdown-like editing experience. It recognizes syntax and automatically converts it to rich text. See it in action:

[[gifs/autoformat.gif]]
Complete documentation for this feature is available in [CKEditor documentation](https://ckeditor.com/docs/ckeditor5/latest/features/autoformat.html).

If the autoformat is not desirable for what you just wrote, you can press `CTRL-Z` which will un-autoformat the text to its original form.

## Math support

Trilium provides Math support with the help of KaTex (available since 0.45):

[[gifs/math.gif]]

## Cut selection to sub-note

**This feature is available since 0.39.3**

One of the common situations in Trilium is when you're editing a document and it gets somewhat large so you start splitting it up into subnotes - the process is essentially like this:

* select the desired piece of text and cut it into clipboard
* create new subnote & give it name
* paste the content from clipboard into subnote

Trilium provides a way to automate this:

[[gifs/cut-to-subnote.gif]]

You can notice how heading "Formatting" is automatically detected and new subnote is named "Formatting".

It is also possible to assign a keyboard shortcut for this action.

## Include note

Text notes can "include" another note as a read only widget. This can be useful for e.g. including a dynamically generated chart (from scripts & "render HTML" note) or other more advanced use cases.

This functionality is available in the block toolbar icon.
