最近学Qt，受[深度系统监视器原理剖析](http://www.jianshu.com/p/deb0ed35c1c2?from=jiantop.com)启发
写了个系统监视悬浮框，效果如下

![截图](https://github.com/myml/qml-monitor/blob/master/s.png)

右边两个分别是网速监控和磁盘监控，界面是模仿软媒魔方  
把学习的过程写成这个教程，这个教程会分段更新，从安装，界面，逻辑处理

# 安装
关于版本，Deepin自带的Qt运行库是5.6版本，所以推荐用5.6版本进行开发，这样发布的时候也不用带上动态链接库了。
[官方下载地址](https://download.qt.io/official_releases/qt/5.6/5.6.2/qt-opensource-linux-x64-android-5.6.2.run)
下载后，运行是图形界面的安装，一直下一步就行  
完成安装后，在开始菜单里找到Qt Creator，这个是Qt的集成开发环境  
下载[监视悬浮框](https://github.com/myml/qml-monitor)的源代码  
用Qt Creator打开项目编译运行或执行"Qt安装目录/5.6/gcc_64/bin/qml/qmlscene",选择源代码里的main.qml运行


# Hello World
Qt Creator新建Qt Quick Application项目  
运行可以看到Hello World的窗口  
用不惯设计模式，所以我是用代码写的界面,好在QML写起来也很容易  
删除MainForm文件,修改main.qml  
```
import QtQuick 2.6
import QtQuick.Controls 1.4

ApplicationWindow {
	visible: true
	Text {
		text:"hello"
	}
}
```