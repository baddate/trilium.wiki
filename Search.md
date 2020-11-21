**本页介绍自0.44版及更高版本开始的搜索。对于0.43及更老版本，请参见[[**旧搜索**]]**。

* 本地搜索-在当前显示的笔记中搜索。按`CTRL-F`打开搜索对话框。在服务器版本中，这是由浏览器处理的；在桌面版本（electron）中，有一个单独的对话框。
* 笔记搜索-您可以通过在标题，笔记的内容或笔记的[[attributes]]中搜索文本来查找笔记。您还可以[[保存搜索]]。
    * 您可以通过单击左侧的放大镜图标或按`CTRL-S`键盘[[快捷键|键盘快捷键]]来激活笔记搜索。

## 简单的笔记搜索示例

`rings tolkien` - 全文搜索，这将尝试查找在任何地方带有单词"rings"和"tolkien"的音符

`"The Lord of the Rings" Tolkien` - 与上述相同，但"The Lord of the Rings"必须完全匹配

`towers #book` - 全文搜索与属性搜索的结合-查找在任何地方包含"towers"的笔记，并且它们还需要带有"book"标签

`towers #book or #author` - 在任何位置搜索包含"towers"字的笔记，并且匹配的笔记必须带有"book"或"author"标签

`towers #!book`-在任何地方搜索包含"towers"的笔记，并且**没有**"book"标签

`#book #publicationYear = 1954` - 将找到带有"book"标签和带有该特定值的"publicationYear"标签的笔记

`#genre *=* fan`-匹配带有"genre"标签的笔记，其值包含"fan"子字符串。除了`*=*`是"包含"之外，还有`=*`是"以...开头"，`*=`是"以...结尾"，`!=`是"不等于"

`#book #publicationYear >= 1950 #publicationYear < 1960` - 您也可以使用数字运算符-这将查找1950年代出版的所有书籍笔记

`#dateNote >= TODAY-30`-特殊的"智能搜索"将查找标签为" dateNote"且具有对应于最近30天的日期的笔记。智能值的完整列表：现在+-秒，今天+-天，每周+-周，月份+-月，年份+-年

`~author.title *=* Tolkien` - 查找具有"author"关系并且指向标题中包含单词"Tolkien"的笔记

## 高级用例

`~author.relations.son.title = 'Christopher Tolkien'` - 这将搜索具有"author"关系的笔记，该笔记与"Christopher Tolkien"笔记具有"son"关系。这种情况可以通过以下笔记结构来建模：

* Books
    * Lord of the Rings
        * label: "book"
        * relation: "author" points to "J. R. R. Tolkien" note
* People
    * J. R. R. Tolkien
        * relation "son" points to "Christopher Tolkien" note
    * Christoper Tolkien

`~author.title *= Tolkien OR (#publicationDate >= 1954 AND #publicationDate <= 1960)` - 您也可以使用布尔表达式和括号将表达式分组

`note.parents.title = 'Books'` 将查找所有具有（至少一个）名称为" Books"的父笔记。

`note.parents.parents.title = 'Books'` 这又可以传递使用，因此可以找到其父节点的父节点名称为" Books"的笔记。

`note.ancestors.title = 'Books'`这是父母的一种扩展-会在其笔记路径中的任何地方找到祖先的笔记（例如，父母，祖父母，祖父母或外祖父母…），其标题为"Books"。这是一种将搜索范围缩小到特定子树的好方法。

`note.children.title = 'sub-note'` 因此，这将在另一个方向上起作用，并将找到具有（至少一个）子级的被称为"sub-note"的笔记。

### 搜索笔记属性

注意具有某些可用于搜索的属性：

* noteId
* dateModified - local dates are in the format "2019-05-19 16:39:47.003+0200"
* dateCreated
* utcDateModified - UTC dates are in the format "2019-05-19 14:39:47.003Z"
* utcDateCreated
* isProtected (true, false)
* type (text, code, search, relation-map, book)
* title (when you want to search specifically the title)
* text - search through note title and content
* labelCount
* relationCount
* attributeCount - labelCount + relationCount
* parentCount
* childrenCount
* isArchived (true, false)

这些可通过`note.`访问，例如：

```
note.type = code AND note.mime = 'application/json'
```

### 排序和限制

```
author=Tolkien orderBy #publicationDate desc, note.title limit 10
```

上面的示例将按以下顺序执行以下操作：

1.  查找作者标签为"Tolkien"的笔记
2.  按PublicationDate的降序排列结果（最新的在最前面）
3.  如果发布日期相等，请使用`note.title`的升序作为第二顺序（`asc`默认设置，因此可以省略）
4.  只取前10个结果

## 内部原理 Under the hood

### 标签和关系快捷方式

用于按标签搜索的"完整"语法如下：

`note.labels.publicationYear = 1954` 或者 `note.relations.author.title *=* Tolkien`

但是考虑到按标签和关系进行搜索非常普遍，因此也存在一种快捷语法：

`#publicationYear = 1954`或`#author.title *=* Tolkien`。

### 分隔全文部分和属性部分

从上面的示例中您可能已经注意到，搜索语法允许将全文搜索与基于属性的搜索无缝组合。怎么做？

以`tolkien #book`作为一个例子。它包含了：

1. 全文token - `tolkien`
2. 属性表达式 - `#book`

棘手的部分是找出全文在哪里结束以及属性表达式在哪里开始。这是通过检测某些停止字符/单词来完成的-在遇到`#`、`~`、或`note.`前缀之一之前，所有令牌都被视为全文。之后，所有字符/token都被理解为属性表达。

如果你想使用`#`，`~`或`note.`作为全文的一部分，你需要排除他们，详见下文。

在某些极端情况下，这还不够，例如：

```
tolkien (#publicationYear >= 1950 AND #publicationYear < 1960) OR #book`
``` 

这里以`(`的表达式开头不是（有意）停止字符，因此上面的查询实际上不会按预期运行。相反，在这些特殊情况下，我们需要添加一个单独的额外停止符`#`或`~`，所以固定查询应如下所示：

```
tolkien # (#publicationYear >= 1950 AND #publicationYear < 1960) OR #book`
``` 

额外的终止符除了将全文部分与属性表达部分分开之外没有其他作用。

### 转义特殊字符

符号或值有时具有特殊含义，这可能不是您想要的。可以通过以下方式解决此问题：将包含特殊字符的字符串括在引号中，或者使用反斜杠转义各个字符：

`"note.txt"` - "note." 通常是停止前缀(stop-prefix)，但是在这里它将用于全文搜索

`\#hash` - `#`通常是停止字符(stop-character)，但此处以反斜杠转义，因此再次用于全文

`#myLabel = 'Say "Hello World"'` - 支持三种类型的引号：单引号，双引号和反引号。

### 类型强制转换

重要的是要认识到标签值在技术上始终是字符串，即使它包含逻辑上不同的值也是如此。然后，您可以执行以下操作：

```
note.dateCreated =* '2019-05'
``` 

这将找到在2019年5月创建的笔记，只需在日期上执行字符串"以...开头"即可。

尽管此方法不适用于数字，所以每当检测到数字运算符时，标签值就会从其常规字符串形式强制转换为数字值以进行比较。然后，这允许例如`#publicationYear >= 1960`正确工作。

## 从URL自动触发搜索

像下面的示例一样，打开Trilium将打开搜索窗格并自动触发搜索" abc"：

```
http://localhost:8080/#search=abc
```

==================================

**This page describes search as of version 0.44 and newer. For 0.43 and older, see [[Old Search]].**

* local search - searches within currently displayed note. Press `CTRL-F` to open the search dialog. In server version this is handled by the browser, in desktop (electron) version there's a separate dialog.

* note search - you can find notes by search for text in the title, note's content or note's [attributes]. You can also [[save search|saved search]].
  * You can activate note search by clicking on magnifier icon on the left or pressing `CTRL-S` keyboard [[shortcut|keyboard shortcuts]].

## Simple note search examples

`rings tolkien` - fulltext search, this will try to find notes which have anywhere words "rings" and "tolkien"

`"The Lord of the Rings" Tolkien` - same as above but "The Lord of the Rings" must be exact match

`towers #book` - combination of fulltext search with attribute search - this looks for notes containing "towers" word anywhere and they also need to have "book" label

`towers #book or #author` - searches notes containing "towers" word anywhere and matching note must have either "book" or "author" label

`towers #!book` - searches notes containing "towers" word anywhere and which do **not** have "book" label

`#book #publicationYear = 1954` - will find notes with "book" label and label "publicationYear" containing this specific value

`#genre *=* fan` - matches notes with "genre" label which has value which contains "fan" substring. Besides `*=*` for "contains", there's also `=*` for "starts with", `*=` for "ends with", `!=` for "is not equal to" 

`#book #publicationYear >= 1950 #publicationYear < 1960` - you can also use numeric operators - this will find all books published in 1950s

`#dateNote >= TODAY-30` - special "smart search" will find notes with label "dateNote" with date corresponding to last 30 days. Complete list of smart values: NOW +- seconds, TODAY +- days, WEEK +- weeks, MONTH +- months, YEAR +- years

`~author.title *=* Tolkien` - find notes which have relation "author" which points to a note with title containing word "Tolkien"

## Advanced use cases

`~author.relations.son.title = 'Christopher Tolkien'` - This will search for notes which have “author” relation to a note which has a “son” relation to “Christopher Tolkien” note. This situation can be modeled by this note structure:

* Books
  * Lord of the Rings
     * label: “book”
     * relation: “author” points to “J. R. R. Tolkien” note
* People
  * J. R. R. Tolkien
    * relation “son” points to "Christopher Tolkien" note
  * Christoper Tolkien

`~author.title *= Tolkien OR (#publicationDate >= 1954 AND #publicationDate <= 1960)` - you can also use boolean expressions and parenthesis to group expressions

`note.parents.title = 'Books'` will find all notes which have (at least one) parent note with name “Book”.

`note.parents.parents.title = 'Books'` This again works transitively so this will find notes whose parent of parent is named ‘Book’.

`note.ancestors.title = 'Books'` This is sort of extension of parents - this will find notes which have an ancestor anywhere in their note path (so parent, grand-parent, grand-grand-parent …) with title ‘Book’. This is a nice way how to reduce scope of the search to a particular sub-tree.
                                 
`note.children.title = 'sub-note'` So this works in the other direction and will find notes which have (at least one) child called “sub-note”.

### Search with note properties

Note has certain properties which can be also used for searching:

* noteId
* dateModified - local dates are in the format "2019-05-19 16:39:47.003+0200" 
* dateCreated
* utcDateModified - UTC dates are in the format "2019-05-19 14:39:47.003Z"
* utcDateCreated
* isProtected (true, false)
* type (text, code, search, relation-map, book)
* title (when you want to search specifically the title)
* text - search through note title and content
* labelCount
* relationCount
* attributeCount - labelCount + relationCount
* parentCount
* childrenCount
* isArchived (true, false)

These are accessed through `note.`, e.g.:

```
note.type = code AND note.mime = 'application/json'
```

### Order by and limit

```
#author=Tolkien orderBy #publicationDate desc, note.title limit 10
```

Example above will do the following things (in this sequence):

1. find notes with label author having value “Tolkien”
2. order the results by publicationDate in descending order (so newest first)
  1. in case publication date is equal, use note.title as secondary ordering in ascending order (`asc` is the default and thus can be ommitted)
3. take only the first 10 results

## Under the hood

### Label and relation shortcuts

"Full" syntax for searching by labels is the following:

`note.labels.publicationYear = 1954` or `note.relations.author.title *=* Tolkien`

But given that searching by labels and relations is pretty common, there exists also a shortcut syntax:

`#publicationYear = 1954` or `#author.title *=* Tolkien` respectively.

### Separating fulltext and attribute parts

As you may have noticed from the examples above, search syntax allows seamlessly combining fulltext search with attribute-based search. How is this done?

Take `tolkien #book` as an example. It contains:

1. fulltext tokens - `tolkien`
2. attribute expressions - `#book`

The tricky part is to find out where does the fulltext end and where the attribute expression begins. This is done by detecting certain stop-characters/words - all tokens are considered as fulltext before one of `#`, `~` or `note.` prefixes are encountered. After that all characters/tokens are understood as attribute expression.

If you want to use `#`, `~` or `note.` as part of fulltext, you need to escape them, see below for details.

There are certain corner cases where this is not sufficient, e.g:

```
tolkien (#publicationYear >= 1950 AND #publicationYear < 1960) OR #book`
``` 

Here the expression starts with `(` which isn't (intentionally) a stop-character so the query above will not actually work as intended. Instead in these corner cases we need to add a separate extra stop character - `#` or `~` so the fixed query should look like:

```
tolkien # (#publicationYear >= 1950 AND #publicationYear < 1960) OR #book`
``` 

The extra stop character has no other effect other than separating the fulltext part from the attribute expression part.

### Escaping special characters

Symbols or values sometimes have special meaning which might be not what you intend. This can be fixed by either enclosing the strings containing special characters into quotes or escaping individual characters with backslash:

`"note.txt"` - "note." is normally stop-prefix, but here it will be used for fulltext search

`\#hash` - `#` is normally stop-character, but here it's escaped with backslash so it's again used for fulltext

`#myLabel = 'Say "Hello World"'`

There are three supported types of quotes - single, double and backtick.

### Type coercion

It's important to realize that label value is always technically a string even if it contains logically different value. This then allows you to do things like:

```
note.dateCreated =* '2019-05'
```

This will find notes created in May 2019 by simply doing string "starts with" operation on the date.

This approach does not work well with numbers though so whenever there is a numeric operator detected, the label values will be coerced from their normal string form into numeric value for comparison. This then allows for e.g. `#publicationYear >= 1960` work correctly. 

## Auto trigger search from URL

Opening Trilium like in the example below will open search pane and automatically trigger search for "abc":

```
http://localhost:8080/#search=abc
```
