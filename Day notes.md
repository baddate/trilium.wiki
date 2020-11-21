记笔记的一种常见方式是，许多笔记将集中在某个日期附近-例如，您有某些任务需要在某个日期完成，您需要在特定日期开会，您有自己的想法等等。他们都围绕各自发生的日期。因此，创建某些"每日工作区"是有意义的，该工作区将集中与特定日期相关的所有笔记。

为此，Trilium提供了"日志"的概念。Trilium每天自动自动生成一个笔记。在此笔记下，您可以保存所有这些相关笔记。

由于具有[[克隆]]功能，此模式也能很好地起作用-笔记可以出现在笔记树中的多个位置，因此，除了出现在日志下之外，还可以将其分类为其他笔记。

## 演示

[[images/day-notes.png]]

您会看到日志的结构出现在"Journal"笔记下-有一个2017年的笔记，在其下有"12 - December"，然后包含"18 - Monday"。这是我们的"日志"，其中包含一些内容，还包含一些子笔记（其中一些来自[[任务管理器]]）。

您还可以注意到该日志如何[[提升属性]]"weight"，您可以在其中跟踪每日体重。然后，此数据将在[[体重跟踪器]]中使用。

## 模板

Trilium提供了[[模板]]功能，可以与日志一起使用。

您可以在Journal的根目录上定义以下关系之一（由`@calendarRoot`标签标识）：

* yearTemplate
* monthTemplate
* dateTemplate

所有这些都是关系。当Trilium为年，月或日创建新笔记时，它将查看根目录并将相应的`@template`关系附加到新创建的角色。使用此功能，您可以例如创建带有日常事务复选框的日常模板等。

## 实现

Trilium以[后端脚本API](https://zadam.github.io/trilium/backend_api/BackendScriptApi.html)的形式对日志有一些特殊的支持-参见例如getDateNote()函数。

用标签创建日（年，月，日）志笔记-例如`@dateNote=2018-08-16`，其他脚本可使用此标签将新笔记添加到日志等。

Journal还具有关系`child:child:child:template=Day template`（请参阅[[属性继承]]），该关系有效地将[[模板]]添加到日志（日志的子节点的子节点的子节点）中。

============================

A common pattern in note taking is that a lot of notes will be centered around certain date - e.g. you have some tasks which needs to be done on certain date, you have meeting minutes from certain date, you have your thoughts etc. and it all revolves around a date on which they occurred. For this reason it makes sense to create certain "day workspace" which will centralize all those notes relevant for certain date.

For this, Trilium provides a concept of "day note". Trilium semi-automatically generates a single note for each day. Under this note you can save all those relevant notes.

This pattern works well also because of [[cloning|Cloning notes]] functionality - note can appear in multiple places in the note tree so besides appearing under day note, it can also be categorized into other notes.

## Demo
[[images/day-notes.png]]

You can see structure of day notes appearing under "Journal" note - there's a note for the whole year 2017, under it you have "12 - December" which then contains "18 - Monday". This is our "day note" which contains some text in its content and also has some child notes (some of them are from [[Task manager]]).

You can also notice how this day note has [[promoted attribute|Promoted attributes]] "weight" where you can track your daily weight. This data is then used in [[Weight tracker]].

## Templates
Trilium provides [[template]] functionality and it could be used together with day notes.

You can define one of the following relations on the root of the journal (identified by `@calendarRoot` label):

* yearTemplate
* monthTemplate
* dateTemplate

All of these are relations. When Trilium creates a new note for year or month or date it will take a look to the root and attach a corresponding `@template` relation to the newly created role. Using this you can e.g. create your daily template with e.g. checkboxes for daily routine etc.

## Implementation

Trilium has some special support for day notes in the form of [backend Script API](https://zadam.github.io/trilium/backend_api/BackendScriptApi.html) - see e.g. getDateNote() function.

Day (and year, month) notes are created with a label - e.g. `@dateNote=2018-08-16` this can then be used by other scripts to add new notes to day note etc.

Journal also has relation `child:child:child:template=Day template` (see [[attribute inheritance]]) which effectively adds [[template]] to day notes (grand-grand-grand children of Journal).
