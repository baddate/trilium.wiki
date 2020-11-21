Trilium可以使用docker映像运行。推荐作为在服务器上部署Trilium的方法。

**AMD64**版本的官方docker映像已发布在docker hub上：[https://hub.docker.com/r/zadam/trilium/](https://hub.docker.com/r/zadam/trilium/)

感谢霍华德（Howard）为**ARMv7**和**ARMv8**提供的非官方docker镜像：[https://hub.docker.com/r/hlince/trilium](https://hub.docker.com/r/hlince/trilium) ([build scripts](https://gitea.e9g.rocks/howard/trilium-daily-build))

## 拉取映像

```
docker pull zadam/trilium:[VERSION]
```

将[VERSION]替换为实际的最新版本，或使用"series"标签-例如`0.39-latest`。

**不推荐使用"latest"标签，因为它可能会将您的Trilium实例升级到新的次要版本(minor version)，这可能会破坏您的同步设置或引起其他问题。**

## 运行映像

```
sudo docker run -t -i -p 127.0.0.1:8080:8080 -v ~/trilium-data:/root/trilium-data zadam/trilium:[VERSION]
```

上面的命令是将硬盘挂载到主机系统上，以便存储Trilium的数据（最重要的是[[文档]]），并且在容器停止后不会清除。

====================================

Trilium can be run as docker image. This is recommended way to deploy Trilium on servers.

Official docker images are published on docker hub for **AMD64**: https://hub.docker.com/r/zadam/trilium/

Unofficial docker images for **ARMv7** and **ARMv8** provided by Howard (thanks!): https://hub.docker.com/r/hlince/trilium ([build scripts](https://gitea.e9g.rocks/howard/trilium-daily-build))

## Pull image

~~~~
docker pull zadam/trilium:[VERSION]
~~~~

Replace [VERSION] for actual latest version or use "series" tag - e.g. `0.39-latest`.

**It's not recommended to use "latest" tag since it may upgrade your Trilium instance to new minor version which may potentially break your sync setup or cause other issues.**

## Run image

~~~~
sudo docker run -t -i -p 127.0.0.1:8080:8080 -v ~/trilium-data:/root/trilium-data zadam/trilium:[VERSION]
~~~~

Command above is mounting volume to the host system so that trilium's data (most importantly [[document]]) is persisted and not cleared after container stops.