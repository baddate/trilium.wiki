默认情况下，Trilium带有很少的颜色主题，白色是默认主题。要切换为深色主题，您只需转到Options（右上方）->Appearance选项卡并更改主题。

看起来是这样的：

[[images/dark-theme.png]]

## 自定义CSS主题

Trilium提供了自定义用户主题的概念。您可以通过创建CSS[[代码笔记]]并使用`appTheme` [[标签|属性]]对其进行标注来制作自己的主题。

您可以在下面看到一个示例：

```css
@font-face {
  font-family: 'Raleway';
  font-style: normal;
  font-weight: 400;
  src: url('/custom/fonts/raleway.woff2') format('woff2');
}

body.theme-my-theme {
    --main-font-family: 'Raleway' !important;
    --main-font-size: normal;
    --tree-font-family: inherit;
    --tree-font-size: normal;
    --detail-font-family: inherit;
    --detail-font-size: normal;
    --detail-text-font-family: 'Garamond' !important;

    --main-background-color: #404552;
    --main-text-color: #AFB8C6;
    --main-border-color: #AFB8C6;
    --accented-background-color: #383C4A;
    --more-accented-background-color: #2F343F;
    --header-background-color: #383C4A;
    --button-background-color: #2F343F;
    --button-disabled-background-color: #404552;
    --button-border-color: #333;
    --button-text-color: #AFB8C6;
    --button-border-radius: 2px;
    --primary-button-background-color: #6c757d;
    --primary-button-text-color: white;
    --primary-button-border-color: #6c757d;
    --muted-text-color: #86919F;
    --input-text-color: #AFB8C6;
    --input-background-color: #404552;
    --hover-item-text-color: white;
    --hover-item-background-color: #4877B1;
    --active-item-text-color: white;
    --active-item-background-color: #4877B1;
    --menu-text-color: #AFB8C6;
    --menu-background-color: #383C4A;
    --tooltip-background-color: #383C4A;
    --link-color: lightskyblue;
    --modal-background-color: #404552;
    --modal-backdrop-color: black;
    --scrollbar-border-color: rgba(175, 184, 198, 0.5);
}

body.theme-my-theme .note-detail-text {
    font-size: 120%;
}

body.theme-steel-blue .CodeMirror {
    filter: invert(100%) hue-rotate(180deg);
}
```

我们定义一个自定义字体（由[[自定义请求处理程序]]提供），然后只需定义一堆CSS变量。这些变量之后在Trilium的CSS样式表中使用。您还可以使用标准CSS选择器进行进一步的自定义（使用开放式开发工具`CTRL-SHIFT-I`来帮助实现此目的），但请记住，HTML结构在将来的版本中可能会发生变化，这可能会破坏你的CSS选择器。因此，最好尽可能限制自己使用CSS变量。

所有CSS选择器都应加上前缀`body.theme-my-theme`以便仅在选择主题时才应用样式表。此类名称是根据笔记的名称自动创建的，例如，"My theme"将转换为`theme-my-theme`（`theme-`是常用前缀）。如果您想手动指定类名，则将其设置为`appTheme`的值（`theme-`前缀也将添加到最终类的前面）。

要激活您的自定义主题，请转到Options -> Appearance。在选择框中，您应该看到所有标签为`appTheme`的笔记（主题）。

如果对主题进行了更改，则应按来重新加载前端，通过按`CTRL-R`以使更改生效。

CSS主题可以导出到.tar存档中，并共享给其他用户。不建议从不受信任的来源中导入CSS主题，因为存档文件中还可能包含可执行[[脚本]]，这可能是有害的。

您可以在[演示文档|文档#演示文档]中找到示例用户主题*Steel Blue*：

[[images/steel-blue.png]]

## 自定义CSS

Trilium还允许您创建不与主题关联的自定义CSS。这在[[脚本编写|脚本]](https://github.com/zadam/trilium/wiki/Scripts)的环境中很有用，例如，您可能希望更改树中笔记的颜色（如[[任务管理器]]中所使用的）。

为此，只需创建一个CSS类型的[[代码笔记]](https://github.com/zadam/trilium/wiki/Code-notes)，然后将自定义CSS代码放入笔记中并创建"appCss"[[标签|属性]]即可。当Trilium前端启动时，所有带有"appCss"标签的笔记将添加到Trilium HTML页面的style元素中。

进行更改后，可以按CTRL-R重新加载Trilium前端来使更改生效。

[[images/app-css.png]]

## 样式化笔记树

如果要在树中为某些特定的笔记赋予特殊的样式，可以给它们指定`cssClass` [[标签|属性]]，然后将其放入代表树中给定笔记的节点中。

还有一种`iconClass`用法，您可以为树中的笔记定义自定义图标-您可以使用[boxicons](https://boxicons.com/)提供的图标（例如`bx bx-home`），也可以定义自己的CSS类。其中一些东西实际上是不同的。因此，您拥有`bx bxs-piano`而不是`bx bx-piano`。在boxicons网站上，打开文件后，您可以查看字体选项卡来查找文件的命名方式。

当用于[[模板]]时，`iconClass`和`cssClass`特别强大。

您还可以为给定的笔记类型（和mime类型）创建特定的样式。例如，包含PNG图像的文件笔记将在树中具有以下类：`type-image mime-image-png`。

## 用户提供的主题

以下是Trilium用户开发的主题：
* https://github.com/Abourass/TriliumThemes
* https://github.com/ZMonk91/Material-Dark-Trilium
* https://github.com/jaroet/trilium-theme-lightslategray
* https://github.com/raphwriter/trilium-theme-melon
* https://github.com/Engr-AllanG/trilium-theme-Neon_Dark

* [https://github.com/Abourass/TriliumThemes](https://github.com/Abourass/TriliumThemes)
* [https://github.com/ZMonk91/Material-Dark-Trilium](https://github.com/ZMonk91/Material-Dark-Trilium)
* [https://github.com/jaroet/trilium-theme-lightslategray](https://github.com/jaroet/trilium-theme-lightslategray)
* [https://github.com/raphwriter/trilium-theme-melon](https://github.com/raphwriter/trilium-theme-melon)
* [https://github.com/Engr-AllanG/trilium-theme-Neon\_Dark](https://github.com/Engr-AllanG/trilium-theme-Neon_Dark)

=================================

Trilium by default comes with few color themes, with white being the default. To switch to dark theme, you just need to go to Options (top-right) -> Appearance tab and change the theme.

This is what it looks like:

[[images/dark-theme.png]]

## Custom CSS themes

Trilium provides a concept of custom user theme. You can make yourself one by creating a CSS [[code note|code notes]] and annotating it with `appTheme` [[label|attributes]].

You can see an example of what you can put there below:

```css
@font-face {
  font-family: 'Raleway';
  font-style: normal;
  font-weight: 400;
  src: url('/custom/fonts/raleway.woff2') format('woff2');
}

body.theme-my-theme {
    --main-font-family: 'Raleway' !important;
    --main-font-size: normal;
    --tree-font-family: inherit;
    --tree-font-size: normal;
    --detail-font-family: inherit;
    --detail-font-size: normal;
    --detail-text-font-family: 'Garamond' !important;

    --main-background-color: #404552;
    --main-text-color: #AFB8C6;
    --main-border-color: #AFB8C6;
    --accented-background-color: #383C4A;
    --more-accented-background-color: #2F343F;
    --header-background-color: #383C4A;
    --button-background-color: #2F343F;
    --button-disabled-background-color: #404552;
    --button-border-color: #333;
    --button-text-color: #AFB8C6;
    --button-border-radius: 2px;
    --primary-button-background-color: #6c757d;
    --primary-button-text-color: white;
    --primary-button-border-color: #6c757d;
    --muted-text-color: #86919F;
    --input-text-color: #AFB8C6;
    --input-background-color: #404552;
    --hover-item-text-color: white;
    --hover-item-background-color: #4877B1;
    --active-item-text-color: white;
    --active-item-background-color: #4877B1;
    --menu-text-color: #AFB8C6;
    --menu-background-color: #383C4A;
    --tooltip-background-color: #383C4A;
    --link-color: lightskyblue;
    --modal-background-color: #404552;
    --modal-backdrop-color: black;
    --scrollbar-border-color: rgba(175, 184, 198, 0.5);
}

body.theme-my-theme .note-detail-text {
    font-size: 120%;
}

body.theme-steel-blue .CodeMirror {
    filter: invert(100%) hue-rotate(180deg);
}
```

We define a custom font (provided by [[custom request handler]]) and then just define a bunch of CSS variables. These variables are then used in Trilium's CSS stylesheets. You can also use standard CSS selectors for further customization (open dev tools using `CTRL-SHIFT-I` to help with that), but keep in mind that HTML structure can change in future releases which might break your selectors. For that reason it is better to restrict yourself to use CSS variables as much as possible.

All selectors should be prefixed with `body.theme-my-theme` so that the stylesheet is applied only when your theme is selected. This class name is automatically created from note's name - e.g. "My theme" will transform into `theme-my-theme` (`theme-` is a common prefix). If you want to manually specify the class name you set it as a value for `appTheme` (`theme-` prefix is prepended to final class as well).

To activate your custom theme, go to Options -> Appearance. In the select box you should see all notes (themes) labeled with `appTheme`.

If you make a change to your theme, you should reload the frontend by pressing `CTRL-R` so the changes will take effect.

CSS themes can be exported in .tar archive and shared to other users. Importing CSS themes from untrusted sources is not advised since the archive can also contain executable [[scripts]] which could be potentially harmful.

You can find an example user theme *Steel Blue* in the [[demo document|Document#demo-document]]:

[[images/steel-blue.png]]

## Custom CSS

Trilium also allows you to create custom CSS not associated with a theme. This can be useful in the context of [[scripting|scripts]] where you may want to e.g. change colors of notes in the tree (as used in [[Task manager]]).

To do this, just create a [[code note|code notes]] with CSS type, put your custom CSS code into the note's content and create "appCss" [[label|Attributes]]. When Trilium frontend starts, all notes with "appCss" label are appended in the style element of the Trilium HTML page.

Once you made your changes, you can reload the Trilium frontend by pressing CTRL-R after which the changes will take effect.

[[images/app-css.png]]

## Styling the tree

If you want to give some specific notes special styling in the tree, you can give them `cssClass` [[label|attributes]] which is then put into the node representing given note in the tree.

There's also an `iconClass` using which you can define custom icons for notes in the tree - you can either use supplied ones from [boxicons](https://boxicons.com/) (e.g. `bx bx-home`) or you can define your own CSS classes.
Some of those are actually different. So you have `bx bxs-piano`for instance instead of `bx bx-piano`.
On the boxicons site, you can find out, looking at the font tab, after u opened a file, how its called.


`iconClass` and `cssClass` are especially powerful when used with [[template]].

You can also create specific styling for given note types (and mime types). For example, file note containing PNG image will have these classes in the tree: `type-image mime-image-png`.

## User provided themes

Following are themes developed by Trilium users:

* https://github.com/Abourass/TriliumThemes
* https://github.com/ZMonk91/Material-Dark-Trilium
* https://github.com/jaroet/trilium-theme-lightslategray
* https://github.com/raphwriter/trilium-theme-melon
* https://github.com/Engr-AllanG/trilium-theme-Neon_Dark