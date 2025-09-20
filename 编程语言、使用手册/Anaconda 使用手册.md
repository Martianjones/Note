# conda 使用手册
1、查看conda的版本
conda --version
2、查看conda的环境配置
conda config --show
3、设置镜像
conda config --add channels 网址
4、更新conda
conda update conda
5、更新Anaconda整体
conda create Anaconda
6、查询某个命令的帮助
conda create --help

## 管理环境
Conda允许你创建相互隔离的独立环境，这些环境被称之为虚拟环境，这些环境各自包含属于自己的文件、包以及他们的依存关系，并且不会相互干扰
注意：base环境尽量不要去污染

1、创建虚拟环境
conda create -n \[名称] python = \[版本]
2、创建虚拟环境的同时必须安装必要的包
conda create -n \[名称] \[包名1] \[包名2] python = \[版本]
3、查看有哪些虚拟环境
conda env list
conda info -e
conda info --envs
4、激活虚拟环境
conda activate \[名称]
5、退出虚拟环境
conda activate
conda deactivate
6、删除虚拟环境
删除整个虚拟环境：
conda remove --name \[名称] --all
删除指定虚拟环境中的某个包
conda remove --name \[名称]
7、导出环境
conda env export --name \[名称] > \[输出文件名].yml
conda env create -f \[输出文件名].yml

## 包(Package)的管理
1、查询包的安装情况
conda list
检查当前Anaconda repository中是否有你想安装的包
conda search \[包名]
2、查询是否有安装某个包
conda list \[包名]
conda list \[包名]\*
支持使用\*通配模糊查找
3、包的安装和更新
conda install \[包名]
指定特定channel进行安装
conda install \[包名] -c conda_forge
4、conda卸载包
conda uninstall \[包名]
会将所有依赖于这个包的其它包也全部卸载
conda uninstall \[包名] --force
不会删除依赖于这个包的其他包，不建议使用
5、清理anaconda缓存
conda clean -p       删除没用的包
conda clean -t        删除tar打包
conda clean -y all   删除所有的安装包cache

## Python版本的管理
1、变更版本
conda install python=\[版本号]
2、查看版本
python --version
3、将版本python版本更新到最新版本
conda update python

## conda install与pip install的比较
## 两者的区别
1、conda可以管理非python包，pip只能管理python包
2、conda自己可以用来创建环境，pip不能，需要依赖virtualenv之类的
3、conda安装的包是编译好的二进制文件，安装包文件过程中会自动安装依赖包；pip安装的包是wheel或源码，装过程中不会去支持python语言之外的依赖项。
4、conda安装的包会统一下载到一个目录文件中，当环境B需要下载的包，之前其他环境安装过，就只需要把之间下载的文件复制到环境B中，下载一次多次安装，pip是直接下载到对应环境中。
5、conda只能在conda管理的环境中使用，例如比如conda所创建的虚拟环境中使用，pip可以在任何环境中使用，在conda创建的环境中使用pip命令，需要先安装pip，然后可以环境A中使用pip。conda安装的包，pip可以卸载，但不能卸载依赖包，pip安装的包，只能用pip卸载

## 能否混用
不建议混用

## 安装在哪里
conda：都会放在anaconda3/pkgs目录下
pip：分两种情况：
	1、anaconda3/envs/current_env/lib/python3.x/site-packages
	2、~/.local/lib/python3.x/site-packages

## 如何判断conda中某个包是通过conda还是pip安装的
使用conda list Build为pypi就说明是由pip安装的


# pip 使用手册
## 常用命令
1、显示版本和路径
pip --version
2、获取帮助
pip --help
3、升级pip
pip install -U pip
4、安装包
pip install SomePackage
亦可使用\=\=来指定版本，使用单引号加大于等于号来指定最小版本
5、升级包
pip install --upgrade SomePackage
6、卸载包
pip uninstall SomePackage
7、搜索包
pip search SomePackage
8、显示安装信息
pip show
9、查看指定包的详细信息
pip show -f SomePackage
10、列出已安装的包
pip list
11、查看可升级的包
pip list -o
12、Windows 平台升级pip
python -m pip3 install -U pip
