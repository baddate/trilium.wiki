## 目的

Trilium的核心功能是将笔记构造为分层树状结构的能力。

可以预期，您将拥有详尽而深入的笔记层次结构-每个子树将代表您的知识库的更精致，更专业的视图。

这是一种非常强大的方法，但是它也隐含着一个假设，即每个"子主题"都被一个父主题"拥有"。我将在一个示例中对此进行说明-假设我的基本结构是这样的：

* Technology
  * Programming
    * Kotlin
    * JavaScript
  * Operating systems
    * Linux
    * Windows

现在，我开始学习[Bash，](https://en.wikipedia.org/wiki/Bash_(Unix_shell))并想创建与此主题相关的笔记。但是现在，我面临着在哪里将其"分类"的问题。这里的问题是Bash既是编程语言又是与Linux紧密联系的工具（shell）。似乎它属于这两者，我不能（也不想）选择一个。

## 解决方案

解决上面显示的问题的方法是允许笔记具有多个父节点。

我称这些为"克隆"，但这有点误导-没有原始和克隆的笔记-父母双方完全平等。

关于"克隆"的另一个令人误解的事情是，它表明已将其复制为笔记的副本-并非真的如此-笔记本身仅留在一个副本中，只是在层次结构中的多个位置引用了它们。因此，一个地方的变化当然会影响其他所有地方。可能更好的思考方法是将单个笔记（及其子树）_放置_ 在树中的多个位置。

这是克隆的最终结构：

* Technology
  * Programming
    * Kotlin
    * JavaScript
    * Bash
      * some subnotes ...
  * Operating systems
    * Linux
      * Bash
        * some subnotes ...
    * Windows

因此，现在“ Bash”子树出现在层次结构中的多个位置上。

### 演示

[[gifs/create-clone.gif]]

在演示中，您可以看到如何使用上下文菜单创建克隆。也可以使用"Add Link"对话框或CTRL+C和CTRL+V[[快捷键|键盘快捷键]]来执行此操作。

您还可以注意到创建克隆后如何突出显示所有克隆笔记。这样一来，您可以轻松查看将哪些笔记克隆到层次结构中的其他位置。

请注意：在较新的版本中，树视图中注明的克隆标题的右侧带有星号。此外，"Paths"下拉菜单已更改为树视图顶部的下拉菜单。作为记录在[这里](https://github.com/zadam/trilium/issues/1139#issuecomment-651582746)。

## 前缀

由于笔记可以分为多个位置，因此选择适合两个（所有）位置的名称很重要。在某些情况下，这是不可能的，因此Trilium提供了"分支前缀"，该前缀在树中笔记名称之前显示，因此提供了某种上下文。前缀是特定位置的，因此仅在树窗格中显示。

## 删除笔记/克隆笔记

对于克隆笔记，删除的工作原理可能不是很明显。

如果您尝试删除笔记，则它的工作方式如下：

1. 如果笔记具有多个克隆，则仅删除此克隆，并保留实际笔记（以及其他克隆笔记）。
2. 如果此笔记没有其他克隆，请删除该笔记
    * 从1.开始在所有笔记的子笔记上运行整个过程

=====================

## Motivation
Trilium's core feature is the ability to structure your notes into hierarchical tree-like structure.

It is expected then that you'll have elaborate and deep note hierarchy - each sub-tree will represent more refined and specialized view of your knowledge base.

This is pretty powerful approach, but it also carries a hidden assumption that each "subtopic" is "owned" by one parent. I'll illustrate this on an example - let's say my basic structure is this:

* Technology
  * Programming
    * Kotlin
    * JavaScript
  * Operating systems
    * Linux
    * Windows
    
Now, I'm starting to learn about [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) and would like to create notes related to this topic. 
But now I'm facing a problem of where to "categorize" this.
The issue here is that Bash is both programming language and tool (shell) very much tied into Linux. It seems it belongs to both of these, I can't (and don't want to) choose one over the other.

## Solution
Solution to the problem shown above is to allow notes to have multiple parents. 

I call these "clones", but it is a bit misleading - there's no original and cloned note - both of the parents are completely equal. 

Another misleading thing about "cloning" is that it suggests that has been made a copy of the note - that's not really true - note itself stays in just one copy, they are just referenced in multiple places in the hierarchy. So of course change in one place affects all other. Possibly better way how to think about it is the idea that a single note (and its subtree) is *placed* into multiple places in the tree.

Here's the final structure with cloning:

* Technology
  * Programming
    * Kotlin
    * JavaScript
    * Bash
      * some subnotes ...
  * Operating systems
    * Linux
      * Bash
        * some subnotes ...
    * Windows
    
So now the "Bash" subtree appears on multiple locations in the hierarchy.

### Demo
[[gifs/create-clone.gif]]

In the demo, you can see how clone can be created using context menu. It's possible to do this also using Add Link dialog or with CTRL+C and CTRL+V [[shortcuts|keyboard shortcuts]].

You can also notice how after creating the clone, all clones are highlighted. This is so you can easily see which notes are cloned into other locations in the hierarchy.

Please note: In more recent versions, titles of cloned noted in the tree view have an asterisk to the right. Also, the "Paths" dropdown has been changed to a dropdown at the top of the tree view. As documented [here](https://github.com/zadam/trilium/issues/1139#issuecomment-651582746).

## Prefix

Since notes can be categorized into multiple places, it's important to choose name which fits into both (all) locations. 
In some cases this isn't possible so Trilium provides "branch prefix" which is shown before the note name in the tree and as such provides kind of context. 
Prefix is location specific so it's displayed only in the tree pane.

## Deleting notes/clones

With clones it might not be immediately obvious how deleting works.

If you try to delete a note, it works like this:

1. if the note has multiple clones, delete just this clone and leave the actual note (and its other clones) as it is.
2. if this note doesn't have any other clones, delete the note
   * Run the whole process starting with 1. on all note's children notes 
