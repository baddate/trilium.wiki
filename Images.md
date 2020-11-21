Trilium支持存储和显示图像。支持的格式为JPEG，PNG和GIF。

图像实际上是放置在注释树中的[[note|Tree concepts#note]]的类型。可以将其引用复制到文本笔记中，以便将其显示在文本本身中。

## 上传图片

要将图像添加到笔记，只需将其从文件资源管理器中拖到Trilium内的笔记编辑器中，便会上传图像。

[[gifs/upload-image.gif]]

或者，您可以单击块工具栏，然后单击"Insert image"：

[[images/block-toolbar-insert-image.png]]

您也可以从网络复制粘贴图像
- 版本0.41.5及更高版本：将下载并嵌入图片
- 0.41.5版之前的版本：仅复制参考，图像副本不会保存在Trilium中。如果图片已从其原始位置删除或移动（或者您处于离线状态），则该图片将不可用。解决方法是先将图像保存到计算机，然后使用上述方法之一将其添加到Trilium。

## 压缩

由于Trilium并不是真正用作图像数据的主要存储，因此它尝试在将上传的图像存储到数据库之前，先对其进行压缩和调整大小（使用相当激进的设置）。然后，您可能会注意到质量下降。基本质量设置在Options -> Other中可用。

如果要以原始分辨率保存图像，建议将它们另存为笔记附件（右上方的"Note actions -> Upload file"）。

=================

Trilium supports storing and displaying images. Supported formats are JPEG, PNG and GIF.

Image is actually type of [[note|Tree concepts#note]] placed into the note tree. It's reference can be copied into text note so it is displayed in the text itself.

## Uploading images
To add image to the note, simply drag it from file explorer onto the note editor inside Trilium and image will be uploaded.

[[gifs/upload-image.gif]]

Alternatively you can click on block toolbar and then on "Insert image":

[[images/block-toolbar-insert-image.png]]

You can also copy paste image from web
- Version 0.41.5 and onwards: image will be downloaded and embedded
- Pre version 0.41.5: only the reference is copied and image copy won't be saved in Trilium. Image will not be available if it's deleted or moved from its original location (or you're offline). The workaround is to first save the image to your computer and then add it to Trilium with one of the methods mentioned above.

## Compression

Since Trilium isn't really meant to be primary storage for image data, it attempts to compress and resize (with pretty aggressive settings) uploaded images before storing them to the database. You may then notice some quality degradation. Basic quality settings is available in Options -> Other.

If you want to save images in their original resolution, it is recommended to save them as attachment to note (top-right "Note actions -> Upload file").