笔记属性是给定笔记所拥有（分配）的键值记录。

属性有四种类型：

* 标签 - 简单的键值文本记录
* 关系 - 指定到另一个笔记的命名关系（链接）
* 标签和关系定义 - 这些在[[提升的属性]]页面中进行了描述

有时我们在谈论标签和关系 - 请记住，它们都是属性的类型。

[[images/attributes.png]]

## 标签

标签用于几件事：

* 用户可以将它们用作带有可选值的标签 - 例如，在对书籍进行分类时，您可以添加@year=1999，@genre=sci-fi，@author="Neal Stephenson"
* 属性可用于配置一些高级功能/设置 - 参见下文
* 插件/脚本可以使用它们来标记带有某些特殊值/元数据的笔记（例如，[[体重追踪器]]基于可以创建图表的[[日志]]上将具有"weight"属性）。

标签可用于[[搜索]]。

### 标准标签

以下标签用于高级配置：

* `disableVersioning` - 禁用自动版本化。对于大型但不重要的笔记很有用 - 例如用于脚本编写的大型JS库
* `calendarRoot` - 标记用作[[日志]]的根的笔记。只能有一个有这样标记的笔记。
* `archived` - 具有此标签的注释在基于自动完成的搜索中将不可见（跳转，添加链接）。也适用于其所有子节点。
* `excludeFromExport` - 笔记（及其子树）不会包含在任何笔记导出中
* `run` - 定义脚本应在哪些事件上运行。可能的值为：
    * `frontendStartup` - Trilium前端启动（或刷新）时。
    * `backendStartup` - Trilium后端启动时
    * `hourly` - 每小时运行一次
    * `daily` - 每天运行一次
* `disableInclusion` - 具有此标签的脚本不会包含在父脚本执行中。
* `sorted` - 使子笔记按标题按字母顺序排序
* `hidePromotedAttributes`
* `readOnly` - 编辑器处于只读模式。仅适用于文本笔记。[在这里](https://github.com/zadam/trilium/issues/371)查看一些用例。
* `autoReadOnlyDisabled` - 文本/代码笔记过大时，可以自动设置为阅读模式。您可以通过将每个标签添加到笔记中来禁用每个笔记的行为
* `cssClass` - 然后将此标签的值作为CSS类添加到树中表示给定笔记的节点。这对于高级[主题](https://github.com/zadam/trilium/wiki/Themes)很有用。可以在`template`笔记中使用。
* `iconClass` - 该标签的值作为CSS类添加到树上的图标，这有助于在视觉上区分树中的笔记。例如`bx bx-home` - 图标取自[boxicons](https://boxicons.com/)。可以在[[模板]]笔记中使用。
* `bookZoomLevel` - 仅适用于[[书籍笔记]]并设置"缩放级别"（一行中可容纳多少笔记）
* `customRequestHandler`和`customResourceProvider` - 见[[自定义请求处理程序]]

## 关系

关系是两个笔记之间的一种链接。

例如，在保留书籍数据库时，可以使用此关系，可以通过在书本上定义指向作者笔记的"author"关系，来使用关系来保持书（本笔记）与该书的作者（笔记）之间的正式链接。

关系还用于一些高级脚本编写，例如将脚本附加到某些笔记上发生的事件。

### 标准关系

[[事件]]：

* `runOnNoteCreation` - 在后端创建笔记时执行
* `runOnNoteTitleChange` - 在笔记标题更改时执行（还包括笔记创建）
* `runOnNoteChange` - 更改笔记时执行（还包括笔记创建）
* `runOnChildNoteCreation` - 在*此*笔记下创建新笔记时执行
* `runOnAttributeCreation` - 在*此*笔记下创建新属性时执行
* `runOnAttributeChange` - 在*此*笔记下更改属性时执行

其他关系：

* `template` - 即使没有父子关系，附加笔记的属性也会被继承。有关详情，请参见[[模板]]。
* `renderNote` - 类型为"render HTML note"的笔记将使用代码笔记（HTML或脚本）进行渲染，并且需要使用此关系指向应渲染的笔记
* `widget` - 此关系的目标将被执行，并在侧边栏中显示为小部件

## 多重性

属性允许多重性 - 可以有多个具有相同名称的属性。然后，我们将此类属性称为"多值属性"。

## 属性继承

请参阅[[属性继承]]。

====================================

Note attributes are key-value records owned by (assigned to) given note.

There are four types of attributes:

* Labels - simple key-value text record
* Relation - specifies named relation (link) to another note
* Label and relation definition - these are described in [[Promoted attributes]] page

Sometimes we're talking about labels and relations - keep in mind that both of them are types of attributes.

[[images/attributes.png]]

## Labels
Labels are used for several things:

* user can use them as labels with optional value - e.g. when catalogizing books, you might add labels like @year=1999, @genre=sci-fi, @author="Neal Stephenson"
* attributes can be used to configure some advanced features / settings - see below
* plugins / scripts can use these to mark notes with some special values / metadata (e.g. [[Weight Tracker]] will have "weight" attribute on [[day notes]] based on whose it can create chart).

Labels can be used for [[searching|Search]].

### Standard labels

Following labels are used for advanced configuration:

* `disableVersioning` - disables auto-versioning. Useful for e.g. large, but unimportant notes - e.g. large JS libraries used for scripting
* `calendarRoot` - marks note which should be used as root for [[day notes]]. Only one should be marked as such.
* `archived` - notes with this label won't be visible in autocomplete-based search (jump to, add link). Applies also to all its sub-notes.
* `excludeFromExport` - notes (with their sub-tree) won't be included in any note export
* `run` - defines on which events script should run. Possible values are:
   * `frontendStartup` - when Trilium frontend starts up (or is refreshed).
   * `backendStartup` - when Trilium backend starts up
   * `hourly` - run once an hour
   * `daily` - run once a day
* `disableInclusion` - scripts with this label won't be included into parent script execution.
* `sorted` - keeps  child notes sorted by title alphabetically
* `hidePromotedAttributes`
* `readOnly` - editor is in read only mode. Works only for text notes. See some use cases [here](https://github.com/zadam/trilium/issues/371).
* `autoReadOnlyDisabled` - text/code notes can be set automatically into read mode when they are too large. You can disable this behavior on per-note basis by adding this label to the note
* `cssClass` - value of this label is then added as CSS class to the node representing given note in the tree. This can be useful for advanced [[theming|themes]]. Can be used in `template` notes.
* `iconClass` - value of this label is added as a CSS class to the icon on the tree which can help visually distinguish the notes in the tree. Example might be `bx bx-home` - icons are taken from [boxicons](https://boxicons.com/). Can be used in [[template]] notes.
* `bookZoomLevel` - applies only to [[book note]] and sets the "zoom level" (how many notes fit on 1 row)
* `customRequestHandler` and `customResourceProvider` - see [[Custom request handler]]

## Relations
Relation is a kind of link between two notes.

This could be used when you e.g. keep a book database, you can use relations to keep formal links between the book (note) and the book's author (note) by defining an "author" relation on the book note pointing to the author's note.

Relations are used also for some advanced scripting - like attaching scripts to events happening on certain note.

### Standard relations

[[Events]]:
* `runOnNoteCreation` - executes when note is created on backend
* `runOnNoteTitleChange` - executes when note title is changed (includes note creation as well)
* `runOnNoteChange`  - executes when note is changed (includes note creation as well)
* `runOnChildNoteCreation`  - executes when new note is created under *this* note
* `runOnAttributeCreation` - executes when new attribute is created under *this* note
* `runOnAttributeChange` - executes when attribute is changed under *this* note

Other relations:
* `template` - attached note's attributes will be inherited even without parent-child relationship. See [[template]] for details.
* `renderNote` - notes of type "render HTML note" will be rendered using a code note (HTML or script) and it is necessary to point using this relation to which note should be rendered
* `widget` - target of this relation will be executed and rendered as a widget in the sidebar

## Multiplicity

Attributes allow multiplicity - there can be multiple attributes with the same name. We're then calling such attributes "multi valued".

## Attribute inheritance

See [[Attribute inheritance]].
