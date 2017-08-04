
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