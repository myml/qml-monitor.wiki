# 界面设计
ApplicationWindow里添加一个Row元素，这个元素是不可视化的，它主要用来布局（横向）内部元素  
```
	Row {
		Rectangle {
			id: rcpu
			width: root.width/5
			height: root.height
			color: "red"
			property double ratio: 0
			Text {
				id: cpuTitle
				text: "CPU"
				y: 8
				anchors.horizontalCenter: parent.horizontalCenter
			}
			Text {
				text: (parent.ratio*100).toFixed(1)+"%"
				anchors.top:cpuTitle.bottom
				anchors.horizontalCenter: parent.horizontalCenter
			}
		}
	}
```
效果![CPU视图](img/cpu-1.png)  
在Row里添加多个Rectangle，会自动横向排列。  
Rectangle是矩形元素，有宽、高、颜色等属性,这里自定义ratio属性用来显示利用率  
Rectangle里两个Text，一个是标题，一个是利用率  
它们都使用anchors.horizontalCenter来居中对齐父元素
```
text: (parent.ratio*100).toFixed(1)+"%"
```
将ratio绑定到text，当ratio值发生改变时，text属性自动计算  
# 逻辑处理
CPU利用率的算法参考 [深度系统监视器原理剖析](http://www.jianshu.com/p/deb0ed35c1c2?from=jiantop.com)  
ApplicationWindow里添加一个Timer元素,Timer也是不可见元素，用来定时执行
```
	Timer {
		repeat: true
		running: true
		onTriggered: {
			console.log("timer")
		}
	}
```
repeat属性决定定时器是一次性的还是循环执行  
running属性决定是否程序运行时就开启定时器  
定时器默认一秒一次，可使用interval来自定义  
onTriggered是定时器回调方法，现在会每隔一秒在命令行输出timer 

获取CPU利用率需要读取/proc/stat文件
在QML里可以用XMLHttpRequest读取本地文件，写过js肯定很熟悉了
```
			var xhr = new XMLHttpRequest()
			//CPU
			xhr.open("GET","file:///proc/stat",false)
			xhr.send()
			var cpu=xhr.responseText.split("\n")[0].split(/\s+/)
			var add=function(sum,v){
				return sum+v
			}
			var wtime=cpu.slice(1,4).map(Number).reduce(add)
			var ttime=cpu.slice(1,9).map(Number).reduce(add)
			var c=(wtime-workTime)/(ttime-totalTime)
			console.log("CPU利用率",c)
			rcpu.ratio=c
			workTime=wtime
			totalTime=ttime
```
CPU利用率的计算是通过两次workTime，totalTime来计算，所以定时器需要添加两个属性来记录上次的值  
通过更改rcpu的ratio来实现利用率的刷新

想实现有个颜色来表示利用率百分比类似这样![颜色百分比](img/cpu-2.png)  
只需要在rcpu里再添加一个矩形（矩形放到Text前面，以免掩盖文字显示）
```
			Rectangle{
				anchors.bottom: parent.bottom
				width: parent.width
				height: parent.ratio*parent.height
				color: "blue"
			}
```
这段代码也很简单，只不过高度是用父元素的高度和利用率百分比求出

# 结束
最终可运行代码
```
import QtQuick 2.6
import QtQuick.Controls 1.4

ApplicationWindow {
	id: root
	visible: true
	width: 250
	height: 50
	flags: Qt.FramelessWindowHint

	MouseArea {
		anchors.fill: parent
		property int mx: 0
		property int my: 0
		onPressed: {
			mx=mouseX
			my=mouseY
		}
		onPositionChanged: {
			root.x+=mouseX-mx
			root.y+=mouseY-my
		}
	}
	Row {
		Rectangle {
			id: rcpu
			width: root.width/5
			height: root.height
			color: "red"
			property double ratio: 0
			Rectangle{
				anchors.bottom: parent.bottom
				width: parent.width
				height: parent.ratio*parent.height
				color: "blue"
			}
			Text {
				id: cpuTitle
				text: "CPU"
				y: 8
				anchors.horizontalCenter: parent.horizontalCenter
			}
			Text {
				text: (parent.ratio*100).toFixed(1)+"%"
				anchors.top:cpuTitle.bottom
				anchors.horizontalCenter: parent.horizontalCenter
			}
		}
	}
	Timer {
		repeat: true
		running: true
		property int workTime: 0
		property int totalTime: 0
		onTriggered: {
			var xhr = new XMLHttpRequest()
			//CPU
			xhr.open("GET","file:///proc/stat",false)
			xhr.send()
			var cpu=xhr.responseText.split("\n")[0].split(/\s+/)
			var add=function(sum,v){
				return sum+v
			}
			var wtime=cpu.slice(1,4).map(Number).reduce(add)
			var ttime=cpu.slice(1,9).map(Number).reduce(add)
			var c=(wtime-workTime)/(ttime-totalTime)
			console.log("CPU利用率",c)
			rcpu.ratio=c
			workTime=wtime
			totalTime=ttime
		}
	}
}
```