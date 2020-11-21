关系图是一种[[笔记|树的概念#笔记]]类型，可以可视化笔记及其[[关系|属性]]。看一个例子：

## 开发过程演示

这是一个基本示例，您可以使用关系图创建简单的关系映射：

[[images/relation-map-dev-process.png]]

这是创建它的方法：

[[gifs/relation-map-dev-process-demo.gif]]

我们首先从头创建名为"开发过程"的新笔记，然后将其类型更改为"Relation map"，从头开始。之后，我们一个接一个地创建新笔记，然后单击将其放置。我们还可以拖动笔记之间的[[关系|属性]]并命名它们。就这样！

map上的项-"Specification"，"Development"，"Testing" 和"Demo"实际上是在"开发过程"笔记下创建的笔记-您可以单击它们并写一些内容。笔记之间的连接称为[[关系|属性]]。

## 家庭关系演示

这是使用一些高级概念的更复杂的演示。结果图在这里：

[[images/relation-map-family.png]]

这是您的方法：

[[gifs/relation-map-family-demo.gif]]

这里有几个步骤：

* 我们从空关系图和代表Prince Philip和Queen Elizabeth II的两个现有笔记开始。这两个笔记已经定义了" isPartnerOf"[[关系|属性]]。
    * 实际上有两种"逆"关系（一种是从菲利普到伊丽莎白，另一种是从伊丽莎白到菲利普）
* 我们将两个笔记都拖动到关系图，然后放置到合适的位置。注意如何显示现有的"isPartnerOf"关系。
* 现在我们创建新笔记-我们将其命名为"Prince Charles"，然后通过单击所需位置将其放置在关系图上。默认情况下，笔记是在关系图笔记下创建的（在左侧的笔记树中可见）。
* 我们针对Philip和Elizabeth创建了两个新的关系"isChildOf"
    * 现在出现了一些意外情况-我们还可以看到该关系以显示另一个"hasChild"关系。这是因为存在一个[[关系定义|提升属性]]，该[[关系定义|提升属性]]将"isChildOf"作为"hasChildOf"的"[[逆|提升属性#逆关系]]"关系（反之亦然），因此将自动创建它。
* 我们为Princess Diana创建了另一个笔记，并从Charles创建了"isPartnerOf"关系。再次注意关系如何同时具有双向箭头-这是因为"isPartnerOf"定义再次将其逆关系指定为"isPartnerOf"，因此将自动创建相反的关系。
* 最后一步，我们可以平移和缩放地图以使其更适合窗口尺寸。

上面提到的关系定义来自"Person template"笔记，该笔记分配给"My Family Tree"关系笔记的任何子项。您可以在[[演示文档|文档#演示文档]]中进行整个操作。

## 也可以看看

* [[链接图]]与关系图的概念相似

================================================

Relation map is a type of [[note|Tree concepts#note]] which visualizes notes and their [[relations|Attributes]]. See an example:

## Development process demo

This is a basic example how you can create simple diagram using relation maps:

[[images/relation-map-dev-process.png]]

And this is how you can create it:

[[gifs/relation-map-dev-process-demo.gif]]

We start completely from scratch by first creating new note called "Development process" and changing its type to "Relation map". After that we create new notes one by one and place them by clicking into the map. We also drag [[relations|Attributes]] between notes and name them. That's all!

Items on the map - "Specification", "Development", "Testing" and "Demo" are actually notes which have been created under "Development process" note - you can click on them and write some content. Connections between notes are called "[[relations|Attributes]]".

## Family demo

This is more complicated demo using some advanced concepts. Resulting diagram is here:

[[images/relation-map-family.png]]

This is how you get to it:

[[gifs/relation-map-family-demo.gif]]

There are several steps here:

* we start with empty relation map and two existing notes representing Prince Philip and Queen Elizabeth II. These two notes already have "isPartnerOf" [[relations|attributes]] defined.
  * There are actually two "inverse" relations (one from Philip to Elizabeth and one from Elizabeth to Philip) 
* we drag both notes to relation map and place to suitable position. Notice how the existing "isPartnerOf" relations are displayed.
* now we create new note - we name it "Prince Charles" and place it on the relation map by clicking on the desired position. The note is by default created under the relation map note (visible in the note tree on the left).
* we create two new relations "isChildOf" targeting both Philip and Elizabeth
  * now there's something unexpected - we can also see the relation to display another "hasChild" relation. This is because there's a [[relation definition|Promoted attributes]] which puts "isChildOf" as an "[[inverse|Promoted attributes#Inverse relation]]" relation of "hasChildOf" (and vice versa) and thus it is created automatically.
* we create another note for Princess Diana and create "isPartnerOf" relation from Charles. Again notice how the relation has arrows both ways - this is because "isPartnerOf" definition specifies its inverse relation as again "isPartnerOf" so the opposite relation is created automatically.
* as the last step we pan & zoom the map to fit better to window dimensions.

Relation definitions mentioned above come from "Person template" note which is assigned to any child of "My Family Tree" relation note. You can play with the whole thing in the [[demo document|Document#Demo document]].

## See also

* [[Link map]] is a similar concept to relation maps 