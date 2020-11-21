Trilium旨在存储各种数据-包括可能敏感的数据，例如日志或凭证等。

对于此类敏感数据，Trilium可以保护这些笔记，这实际上意味着：

* 根据您的密码使用加密密钥对笔记进行加密。
    * 这意味着，如果没有密码，隐私笔记是无法解密的，因此即使有人设法窃取了Trilium[[文档|文档]]，也无法读取隐私笔记。
* 有时间限制地访问隐私笔记
    * 要首先访问隐私笔记，您需要输入密码，该密码将解密笔记并允许您读取/写入它们。但是经过一定时间（默认为10分钟）后，该解密笔记便从内存中卸载，要再次读取，您需要再次输入密码。
        * 此时间限制从与受保护会话的最后一次交互开始算起-因此，例如，如果您连续写入隐私笔记，会话将自动扩展后延，您不会被踢出局。一旦你跳转到不隐私笔记后，开始计时，隐私笔记会话在10分钟内结束（除非您再次与隐私笔记进行交互）。
    * 这样可以防止您长时间使计算机处于未锁定状态并且有人可以访问您的Trilium应用程序的情况。
* 隐私笔记仅保护笔记的机密性和部分完整性。受保护会话之外的用户仍然可以例如删除隐私笔记或将其移动到新位置。

## 如何使用隐私笔记

默认情况下，笔记不受保护。如果要保护您的笔记，请单击笔记标题旁边的盾牌图标，如下所示：

[[gifs/protecting-note.gif]]

您还可以注意到笔记树中隐私笔记如何呈灰色，并且在笔记编辑器中具有微妙的屏蔽背景，因此您可以很好地了解受保护的内容和不受保护的内容。

## 什么是加密

原则上Trilium加密数据，但不加密元数据。这具体意味着：

加密：

* 笔记标题
* 笔记内容
* 图片
* 文件附件

未加密：

* 笔记的结构-即您仍然可以看到有隐私笔记。
    * 没有试图掩盖有加密笔记的事实
* 各种元数据-例如上次修改日期
* [[属性]]

## 加密细节

...我们如何从密码获取解密的笔记：

1.  用户输入密码
2.  将密码与“密码验证”[盐](https://en.wikipedia.org/wiki/Salt_(cryptography))一起放入[scrypt](https://en.wikipedia.org/wiki/Scrypt)算法中，以验证密码是否正确
3.  将密码与“加密”盐一起输入到scrypt算法中，该盐会产生哈希
    * 这里我们使用scrypt进行[密钥扩展](https://en.wikipedia.org/wiki/Key_stretching)
4.  最后一步产生的哈希用于解密实际_数据加密密钥_
    * 数据密钥通过使用随机[IV](https://en.wikipedia.org/wiki/Initialization_vector)的[AES-128](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)加密
    * 数据密钥是在[[文档|文档]]的生命周期内保持不变。如果更改密码，则仅重新加密此密钥。
5.  我们使用数据密钥解密实际数据-笔记标题和内容。
    * 再次使用具有[CBC链](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation)的AES-128加密。每次加密操作都会生成唯一IV，并将其与密文一起存储。

## 搜索

由于全文搜索是作为数据库搜索实现的，因此它无法处理受保护笔记中的加密数据。按[[属性]]搜索不会受到影响，并且由于属性未加密，因此可以找到隐私笔记。

作为一种有限的解决方法，您可以使用“Jump-To”对话框（默认情况下是`CTRL-J`），该对话框仅使用标题的内存搜索，如果隐私会话处于活动状态，则将查找隐私笔记。

===============================

Trilium is meant to store all kinds of data - including potentially sensitive data like journals or credentials etc.

For such sensitive data Trilium can protect these notes which essentially means:

* encrypting the note with encryption key based on your password. 
    * This means that without your password, protected notes are not decipherable so even if somebody managed to steal your Trilium [[document|Document]], your protected notes could not be read.
* time-limited access to protected notes
    * To first access protected notes you need to enter your password which will decrypt the note and allow you to read / write them. But after certain time period (by default 10 minutes) this decrypted note is unloaded from memory and to read it again you need to enter your password again.
      * This time limit counts from the last interaction with protected session - so e.g. if you continuously write into a protected note, session is getting extended automatically and you are not kicked out. Once you change to an unprotected note, expiration starts counting and session ends in 10 minutes (unless you again interact with protected notes).
    * This protects against a possible scenario where you leave your computer unlocked for a long time and somebody can access your Trilium application.
* protected notes protect only confidentiality and partially integrity of the notes. User outside of the protected sessions can still e.g. delete the protected notes or move them to a new location.
    
## How to use protected notes

Notes are by default unprotected. If you want your note to be protected, click on shield icon next to the note title as seen here:

[[gifs/protecting-note.gif]]

You can also notice how protected notes are greyed in the note tree and given subtle shield background in the note editor so you have good overview of what's protected and what isn't.

## What is encrypted

In principle Trilium encrypts data, but doesn't encrypt metadata. This specifically means:

Encrypted:
* note title
* note content
* images
* file attachments

Not encrypted:
* structure of the notes - i.e. you can still see that there are protected notes.
   * there's no attempt to hide the fact there are encrypted notes
* various metadata - e.g. date of last modification
* [[attributes]]

## Encryption details

... how we get from password to decrypted note:

1. User enters password
2. Password is put into [scrypt](https://en.wikipedia.org/wiki/Scrypt) algorithm together with "password verification" [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) to verify that password is correct
3. Password is put into scrypt algorithm together with "encryption" salt which produces a hash
    * here we use scrypt for [key stretching](https://en.wikipedia.org/wiki/Key_stretching)
4. Hash produced in the last step is used to decrypt actual _data encryption key_
    * data encryption key is encrypted with [AES-128](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) with random [IV](https://en.wikipedia.org/wiki/Initialization_vector)
    * data encryption key is random key generated at the time of [[document|Document]] initialization and is constant over the lifetime of the document. If we change password, we re-encrypt only this key.
5. We use data encryption key to decrypt actual data - note title and content.
    * encryption used is again AES-128 with [CBC chaining](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation). Unique IV is generated with every encryption operation and stored together with the cipher text.

## Search

Since full text search is implemented as a database search, it cannot work over encrypted data in protected notes. Searching by [[attributes]] is not affected and will find protected notes since attributes are not encrypted.

As a limited work around you can use Jump-To dialog (by default `CTRL-J`) which uses an in-memory search of titles only and will find protected notes if the protected session is active.