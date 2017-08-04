关于版本，Deepin自带的Qt运行库是5.6版本，所以推荐用5.6版本进行开发，这样发布的时候也不用带上动态链接库了。
[官方下载地址](https://download.qt.io/official_releases/qt/5.6/5.6.2/qt-opensource-linux-x64-android-5.6.2.run)
下载后，运行是图形界面的安装，一直下一步就行  
完成安装后，在开始菜单里找到Qt Creator，这个是Qt的集成开发环境  
下载[监视悬浮框](https://github.com/myml/qml-monitor)的源代码  
用Qt Creator打开项目编译运行或执行"Qt安装目录/5.6/gcc_64/bin/qml/qmlscene",选择源代码里的main.qml运行