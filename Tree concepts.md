本页描述了与Trilium中的笔记的树结构有关的一些基本概念。

## 笔记

笔记是Trilium中的中心实体。有关详细信息，请参见[[笔记]]。

## 分支

分支描述了笔记树中的笔记放置-本质上，它是parentNoteId和noteId的元组，它表示将给定的笔记作为子元素放置在此父笔记中。

每个笔记可以具有多个这样的分支，换句话说，任何笔记可以在树中具有多个位置。由于缺乏更好的词汇，我们将其称为"[[克隆|克隆笔记]]"。

## 前缀

前缀是笔记的分支（放置）特定标题前缀。假设您将笔记放置在树中的两个不同位置，但是您想在其中一个位置中稍微更改标题。为此，您可以使用前缀。

要编辑前缀，请右键单击树窗格中的注释，然后选择“Edit branch prefix”。

## 子树

子树是一组由特定笔记（子树根）及其所有子代、子代的子代（=其所有后代）组成的笔记。一些操作在子树上进行（例如导出）。

=========================

This page describes some basic concepts related to the tree structure of notes in Trilium.

## Note

Note is a central entity in Trilium. See [[Note]] for details.

## Branch

Branch describes note placement in the note tree - in essence it's a tuple of parentNoteId and noteId which says that given note is placed as a child into this parent note.

Each note can have more than one such branches, in other words any note can have multiple placements in the tree. For lack of better word we call this "[[cloning|Cloning notes]]".

## Prefix

Prefix is branch (placement) specific title prefix for the note. Let's say you have your note placed into two different places in the tree, but you want to change the title a bit in one of the placements. For this you can use prefix.

To edit prefix, right click on a note in the tree pane and choose "Edit branch prefix".

## Subtree

Subtree is a set of notes consisting of a particular note (subtree root) and all its children, children of these children (= all its descendants). Some operations work on subtrees (e.g. export).