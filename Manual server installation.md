本页介绍如何在服务器上手动安装Trilium。

## 要求

Trilium是一个[node.js](http://nodejs.org/)应用程序。支持（测试）的node.js版本是最新的10.XX（请注意，早于10.5.0的node.js 10存在错误，无法正常工作）。

您可以使用以下命令检查节点版本（需要安装node.js）：

```bash
node --version
```

如果您的Linux发行版仅包含过时的node.js版本，那么您可以查看node.js网站上的[[安装手册|https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions]]，该手册涵盖了最受欢迎的发行版。

### 依赖

需要有一些依赖关系才能编译映像支持。您可以在下面看到Debian及其衍生版本（如Ubuntu）的命令：

```
sudo apt install libpng16-16 libpng-dev pkg-config autoconf libtool build-essential nasm libx11-dev libxkbfile-dev
```

## 安装过程

### 下载

您可以从[最新版本](https://github.com/zadam/trilium/releases/latest)下载源代码zip / tar，也可以从stable分支克隆git仓库，方法如下：`git clone -b stable https://github.com/zadam/trilium.git`

## 安装

```bash
cd trilium

# download all node dependencies
npm install
```

## 执行

```bash
cd trilium

# using nohup to make sure trilium keeps running after user logs out
nohup node src/www &
```

默认情况下，应用程序在端口8080上启动，因此您可以打开浏览器并导航到[http://localhost:8080](http://localhost:8080/)以访问Trilium（将"localhost"替换为主机名）。

## TLS

不要忘记[[配置TLS|TLS配置]]，这是安全使用所必需的！

==================================

This pages describes manually installing Trilium on your server.

## Requirements

Trilium is a [node.js](http://nodejs.org/) application. Supported (tested) version of node.js is latest 10.X.X (note that node.js 10 older than 10.5.0 are buggy and don't work).

You can check your node version with this command (node.js needs to be installed):
~~~~
node --version
~~~~

If your linux distribution has only outdated version of node.js, you can take a look at the [[installation instructions|https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions]] on node.js website which covers most popular distributions.

### Dependencies

There are some dependencies required mainly to compile image support. You can see command for Debian and its derivatives (like Ubuntu) below:

~~~~
sudo apt install libpng16-16 libpng-dev pkg-config autoconf libtool build-essential nasm libx11-dev libxkbfile-dev
~~~~

## Installation 

### Download
You can either download source code zip/tar from [[latest release|https://github.com/zadam/trilium/releases/latest]] or clone git repository from stable branch with ```git clone -b stable https://github.com/zadam/trilium.git```

## Installation
~~~
cd trilium

# download all node dependencies
npm install
~~~~

## Run

~~~~
cd trilium

# using nohup to make sure trilium keeps running after user logs out
nohup node src/www &
~~~~

Application by default starts up on port 8080, so you can open your browser and navigate to http://localhost:8080 to access Trilium (replace "localhost" with your hostname).

## TLS

Don't forget to [[configure TLS|TLS configuration]], which is required for secure usage!