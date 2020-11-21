[[文本|文本笔记]]或[[代码|代码笔记]]可以设置为只读。在这种情况下，仅将阅读视图呈现给用户，并在需要时可以选择编辑笔记。

## 设置带有标签的只读视图

您可以通过添加`readOnly`[[标签|属性]]将笔记设置为只读。

## 自动只读状态

如果笔记过大，则Trilium会自动将其设置为"只读"以达到最佳效果-在编辑模式下显示如此长的笔记可能会花费很长时间，即使不必要进行编辑，这也可能不可避免地减慢了操作速度。

如果您想使特定的笔记自动进入编辑状态，可以添加[[标签|属性]] `autoReadOnlyDisabled`。

===========================

[[Text|Text notes]] or [[code|Code notes]] can be set to be read-only. In such case only read view is presented to the user with the option of editing the note if needed.

## Setting read only view with label

You can set the note as read only by adding [[label|attributes]] `readOnly`.

## Auto read only

If the note is too large then Trilium will automatically set the note as readOnly as an optimalization - displaying such long notes can take a long time in editing mode and this might unnecessarily slow down operation even if editing is not necessary.

If you want to keep specific note automatically editable, you can add [[label|attributes]] `autoReadOnlyDisabled`.