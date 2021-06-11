# 第3课：RoverC的好朋友（一）

## 课程目标

通过本节课的学习，我们将学会如何将`JoyC`操纵杆的操作显示在`M5StickC`的屏幕上

```{note}
JoyC操作时屏幕数字的变化
```

## 知识图谱

```{note}
插入知识图谱
```

## 物料清单

|名称|数量|单价|图片|功能描述|
|---|---|---|---|---|
|JoyC|1|119|![joyc](images/joyc-sm.jpg)|RoverC的好朋友|
|M5StickC (PLUS)|1|110|![m5stickc](images/m5stickc-sm.jpg)|JoyC的大脑|

## 开始上课

### 在M5StickC显示文字

在开始使用`JoyC`之前，我们先学习如何用`M5StickC`显示文字信息。首先用`Type-C`数据线将`M5StickC`与电脑相连。

![step1](images/step1.png) 在`UIFlow`最左侧的列表，将`Label`拖拽到`UI模拟器`的屏幕上，它将变成`Text`字样。再点一下`Text`，将弹出它的属性编辑器，记住它的名称`name`为`label0`

![label](images/uiflow-label.png)

![step2](images/step2.png) 找到`UI`->`Label`，将第一个程序块拖拽到`编程区域`，连接到`Setup`

![hello](images/uiflow-label-hello.png)

![step3](images/step3.png) 运行程序，查看`M5StickC`屏幕上的文字

![step4](images/step4.png) 将`编程区域`中的`Hello M5`改成其他文字，重新运行程序并观察变化

通过上面的操作，我们知道了如何在`M5StickC`的屏幕显示任何自己设定的文字。

### 显示JoyC的读数

`JoyC`手柄由左右两个操纵杆组成。为了解每个操纵杆的移动范围，我们将应用上一步学到的方法，在`M5StickC`的屏幕显示操纵杆读数。

![step1](images/step1.png) 在`编程区域`暂时把`Label`模块与`Setup`分离，再从`程序块列表`找到`Event`->`Loop`，添加到`编程区域`与`Setup`相连，最后把`Label`模块放入`Loop`内部

![step2](images/step2.png) 在`模块拓展`区域的`Hat`类别添加`JoyC`模块

![step3](images/step3.png) 找到`C-HAT`->`JoyC`，将`Get left stick X value`程序块拖拽到`编程区域`，放入`Label`模块的`show`右面的插槽中

![leftx](images/uiflow-label-joyc-left.png)

![step4](images/step4.png) 把`M5StickC`插入`JoyC`手柄的插槽，然后运行程序。左右扭动`JoyC`的左侧操纵杆，并观察`M5StickC`屏幕上的数字变化。将观察到的数字填入下面表格：

|操作|读数|
|---|---|
|操纵杆在原位||
|操纵杆掰到最左侧||
|操纵杆掰到最右侧||

### JoyC操纵杆与坐标轴的关系

通过上面的操作，我们建立了左侧操纵杆左右移动和`X`坐标的关系。接下来我们将用同样的方法，建立操纵杆上下左右的移动和`X-Y`坐标轴的关系。

![step1](images/step1.png) 在上一步的基础上，再将3个`Label`拖拽到`UI模拟器`的屏幕上，与上一个`Label`一起竖向排列，形成一共4个`Text`字样。依次点击`Text`，确认他们的`name`为`label0`~`label3`

![labels](images/uiflow-4-labels.png)

![step2](images/step2.png) 在`编程区域`的`Loop`模块内再添加3个`Label`程序块，把它们的第1个参数分别改成`label1`，`label2`，`label3`。

![step3](images/step3.png) 按下列步骤，从`C-HAT`->`JoyC`将4个程序块与`Label`相连：

- 将`Get left stick Y value`程序块加入到`label1`的`show`插槽内
- 将`Get left stick X value`程序块加入到`label2`的`show`插槽内，并将程序块的参数改为`right`
- 将`Get left stick Y value`程序块加入到`label3`的`show`插槽内，并将程序块的参数改为`right`

最终程序如下图：

![label-value](images/uiflow-label-value.png)

![step4](images/step4.png) 运行程序，并从前后左右四个方向操作`JoyC`的两个操纵杆，观察操纵杆与显示数字的关系

|操纵杆|方向|label0|label1|label2|label3|
|---|---|---|---|---|---|
|左、右|原位||||
|左侧|左|||||
|左侧|右|||||
|左侧|上|||||
|左侧|下|||||
|右侧|左|||||
|右侧|右|||||
|右侧|上|||||
|右侧|下|||||

## 课后作业

- 尝试给`UI模拟器`添加更多`Label`，让人可以更容易看到变化的数字来自哪个操纵杆的`X`或`Y`值
