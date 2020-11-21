模板是一个笔记，可作为其他笔记（我们称其为实例笔记）的"模板"。

将模板关系分配给笔记会带来以下三个效果：

* 模板笔记的所有属性都将[[继承|属性继承]]到实例笔记
* 笔记内容从模板笔记复制到实例笔记（如果在分配模板属性时实例笔记内容为空）
* 模板的所有子笔记均是实例笔记的深拷贝

一个典型的示例是"Book"模板笔记，它将：

* 定义一些[[提升属性]]-例如出版年份，作者等
* 您还可以在笔记文本中创建书评的大纲-例如主题，结论等。
* 您还可以为突出显示，摘要等创建子笔记。

然后，我们有了实例笔记-该笔记与“ Book”模板笔记有[[关系|属性]]，这将导致模板笔记文本用于初始化实例笔记文本，并且模板笔记中的所有属性都将继承到实例笔记。

从视觉角度来看，模板可以定义`iconClass`和`cssClass`属性，以便所有（例如，书籍）都以特定的图标和CSS样式显示。

您可以在[[演示文档|文档#演示文档]]中的[[关系图]]，[[任务管理器]]或[[日志]]中查看概念。

================================

Template is a note which serves as a kind of "template" for other kind of notes (let's call them instance notes). There are two properties:

* all attributes from the template note are [[inherited|attribute inheritance]] to the instance notes
* note content is copied from the template note to the instance note (if the instance note content is empty at the time of template attribute assignment)

A typical example would be a "Book" template note which will define some [[promoted attributes]] - e.g. publication year, author etc, you can also create kind of outline of the book review in the note text - e.g. themes, conclusion etc. .. And then we have instance note - this note has a [[relation|attributes]] to the "Book" template note which will cause that the template note text is used to initialize the instance note text and all attributes from the template note are inherited to the instance note.

From the visual perspective template can define a `iconClass` and `cssClass` attributes so that all e.g. books are shown with a particular icon and CSS style.

You can check out the concept in the [[demo document|Document#demo-document]] in e.g. [[Relation map]], [[Task manager]] or [[Day notes]]. 
