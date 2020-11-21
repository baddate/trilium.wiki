[[脚本]]笔记可以由事件触发。请注意，这些是后端事件，因此关系需要指向"JS backend"代码笔记。

## 全局事件

全局事件通过标签附加到脚本笔记。只需使用其中的一些值创建例如"run"标签，事件发生后便会执行脚本笔记。

* `run`
    * `frontendStartup` - 启动时在前端执行
    * `backendStartup` - 在启动时在后端执行
    * `hourly` - 在后端每小时执行一次
    * `daily` - 在后端每天执行一次

## 实体事件

其他事件绑定到某个实体，这些事件被定义为[[关系|属性]] - 意味着仅当笔记通过关系将脚本附加到事件（或事件可以继承脚本）时，脚本才会被触发。

* `runOnNoteCreation` - 在后端创建笔记时执行
* `runOnNoteTitleChange` - 在笔记标题更改时执行（还包括笔记创建）
* `runOnNoteChange` - 更改笔记时执行（还包括笔记创建）
* `runOnChildNoteCreation` - 在*此*笔记创建子笔记时执行
* `runOnAttributeCreation` - 在*此*笔记创建新属性时执行
* `runOnAttributeChange` -在*此*笔记更改属性时执行

=======================================

[[Script|scripts]] notes can be triggered by events. Note that these are backend events and thus relation need to point to the "JS backend" code note.

## Global events

Global events are attached to the script note via label. Simply create e.g. "run" label with some of these values and script note will be executed once the event occurs.

* `run`
  * `frontendStartup` - executes on frontend upon startup
  * `backendStartup` - executes on backend upon startup
  * `hourly` - executes once an hour on backend 
  * `daily` - executes once a day on backend

## Entity events

Other events are bound to some entity, these are defined as [[relations|Attributes]] - meaning that script is triggered only if note has this script attached to it through relations (or it can inherit it).

* `runOnNoteCreation` - executes when note is created on backend
* `runOnNoteTitleChange` - executes when note title is changed (includes note creation as well)
* `runOnNoteChange`  - executes when note is changed (includes note creation as well)
* `runOnChildNoteCreation`  - executes when new note is created under *this* note
* `runOnAttributeCreation` - executes when new attribute is created under *this* note
* `runOnAttributeChange` - executes when attribute is changed under *this* note
