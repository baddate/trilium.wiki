本质上，这是Trilium source+节点模块 + node.js runtime，打包到一个7z文件中。

## 步骤

* 使用SSH连接到您的服务器
* 使用`wget`（或`curl`其他方式）在您的服务器上下载最新的[
trilium-linux-x64-server-[VERSION].xz](https://github.com/zadam/trilium/releases/latest)（注意-server后缀）
* 解压压缩包，例如使用 `tar -xf -d trilium-linux-x64-server-[VERSION].tar.xz`
* `cd trilium-linux-x64-server`
* `./trilium.sh`
* 您可以打开浏览器并打开http://[your-server-hostname]:8080，然后应该看到Trilium初始化页面

上述步骤的问题在于，一旦关闭SSH连接，Trilium进程就会终止。为了避免这种情况，请先终止它（例如使用`CTRL-C`），然后再次运行，如下所示：
```bash
nohup ./trilium &
```

======

译者注

可以使用`nohup ./trilium.sh > log 2&>1 &`来重定向输出流和错误流方便定位问题。

## 常见问题

### 过时的glibc库

```
Error: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found (required by /var/www/virtual/.../node_modules/@mlink/scrypt/build/Release/scrypt.node)
    at Object.Module._extensions..node (module.js:681:18)
    at Module.load (module.js:565:32)
    
```

如果出现这样的错误，则需要升级glibc（通常通过升级到最新的发行版）或使用其他[[服务器安装]]方法。

## TLS

不要忘记[[配置TLS|TLS配置]]，这是安全使用所必需的！

==============================

This is essentially Trilium sources + node modules + node.js runtime packaged into one 7z file.

## Steps

* ssh into your server
* use `wget` (or `curl` or whatever) to download latest [
trilium-linux-x64-server-[VERSION].xz](https://github.com/zadam/trilium/releases/latest) (notice -server suffix) on your server
* unpack the archive, e.g. using `tar -xf -d trilium-linux-x64-server-[VERSION].tar.xz`
* `cd trilium-linux-x64-server`
* `./trilium.sh`
* you can open the browser and open http://[your-server-hostname]:8080 and you should see Trilium initialization page

The problem with above steps is that once you close the SSH connection, trilium process is terminated. To avoid that, kill it (with e.g. `CTRL-C`) and run again like this: `nohup ./trilium &`

## Common issues

### Outdated glibc

```
Error: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21' not found (required by /var/www/virtual/.../node_modules/@mlink/scrypt/build/Release/scrypt.node)
    at Object.Module._extensions..node (module.js:681:18)
    at Module.load (module.js:565:32)
    at tryModuleLoad (module.js:505:12)
```

If you get an error like this, you need to either upgrade your glibc (typically by upgrading to up to date distribution version) or use some other [[server installation]] method.

## TLS

Don't forget to [[configure TLS|TLS configuration]], which is required for secure usage!
