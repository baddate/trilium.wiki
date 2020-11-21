每个[[属性]]都有一个名为`isInheritable`的标志。如果为真，则此属性（键值）也将应用于其所有子笔记，子笔记的子笔记等。

`archived`标签在Jump to / Add link 对话框中隐藏其笔记的示例，这可能很有用。通常，您想归档某些特定的子树，可以通过使`archived`标签可继承来实现。

## 复制继承

使用`child:`属性名称前缀可以实现不同种类的继承。如果我们在具有`child:exampleAttribute`属性的笔记中创建子笔记，则子笔记将创建`exampleAttribute`属性。这甚至可以链接在一起，例如`child:child:exampleAttribute`，在这种情况下，`exampleAttribute`将在孩子的孩子中创建。

应该使用哪种类型的属性继承（或根本没有继承）取决于特定的用例。

## 模板继承

[[属性模板|模板]]也可以看作是一种继承形式。

==============================

Every [[attribute|attributes]] has a flag called `isInheritable`. If this is true, then this attribute (key-value) is also applied to all its children notes, children's children notes etc. 

Example how this might be useful is `archived` label which hides its note from Jump to / Add link dialogs. Often times you want to archive some specific subtree, you can do this by making the `archived` label inheritable.

## Copying inheritance

Different kind of inheritance is achieved using `child:` attribute name prefix. If we create a child note in a note with `child:exampleAttribute` attribute, then child note will have `exampleAttribute` created. This can be even chained, e.g. `child:child:exampleAttribute`, in this case `exampleAttribute` will be created in the child of the child.

Which kind of attribute inheritance (or if any at all) should be used depends on specific use case.

## Template inheritance

[[Attribute template|template]] could be also seen as a form of inheritance.
