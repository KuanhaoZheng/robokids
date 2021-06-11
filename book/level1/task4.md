# 第4课：RoverC的好朋友（二）

## 课程目标

通过本节课的学习，我们将学会如何将`JoyC`的指令发送给`RoverC`

```{note}
JoyC控制RoverC的视频
```

## 知识图谱

```{note}
插入知识图谱
```

## 物料清单

|名称|数量|单价|图片|功能描述|
|---|---|---|---|---|
|RoverC|1|375|![roverc](images/roverc-sm.jpg)|全向移动机器人|
|JoyC|1|119|![joyc](images/joyc-sm.jpg)|RoverC的好朋友|
|M5StickC (PLUS)|2|110|![m5stickc](images/m5stickc-sm.jpg)|JoyC的大脑|

## 开始上课

### 理解变量

在进入下一阶段前，我们先学习一个编程中的重要概念——**变量**。变量可以看作是一个瓶子，它有一个名字，例如`A`。

可以往`变量`里存放一些数值或者是字符串：

![v1](images/task4/variable-1.png)

当我们往`变量`里放置新的数据，旧的数据会被覆盖：

![v2](images/task4/variable-2.png)

可以把一个变量的值赋给另一个变量，相当于把瓶子里的东西复制了一份，原来瓶子里的东西不会变：

![v3](images/task4/variable-3.png)

我们可以随时读取瓶子里的值，只要说出变量的名字。

### 使用变量

我们做一个小实验，用变量在`M5StickC`的屏幕显示自己的名字：

![step1](images/step1.png) 在程序块列表找到`Variables`，并点击`Create variable...`，在弹出的窗口给变量取一个名字，例如`A`

![step2](images/step2.png) 此时`Variables`列表中会出现三个程序块，把`Set A to`拖拽到`编程区域`，连接到`Setup`

![step3](images/step3.png) `Set A to`程序块用于给变量`A`赋值。我们给它一个字符串类型的值，把`Text`列表中的第一个程序块放到`Set A to`的右边，并在`“”`中填入任意字符串，比如自己的英文名：

![vset](images/task4/variable-set.png)

![step4](images/step4.png) 在`UI模拟器`添加一个`Label`，并把`UI`->`Label`->`Label label0 show`程序块添加到`编程区域`，再从`Variables`列表找到最后一个程序块`A`，放入`Label label0 show`的插槽，替换原来的`Hello M5`。运行程序并观察`M5StickC`的屏幕显示

![vlabel](images/task4/variable-label.png)

通过这个程序，我们学会了如何创建`变量`，给`变量`赋值，以及如何读出`变量`中存放的值。

`变量`就像一个临时的笔记本，可以往里面写东西，并随时修改或者读出之前记录的数据。

### 让两个“大脑”互相通信

我们将用两个`M5StickC`通过无线网络相连，并收发消息。

无线网络就像我们日常打电话，需要一个`发送端`和一个`接收端`。我们的任务中，将使用`JoyC`的大脑作为`发送端`，`RoverC`的大脑作为`接收端`。

#### 接收端程序

![step1](images/step1.png) 在`UIFlow`新建一个程序，在左上方给`Project`命名为`RoverC`

![step2](images/step2.png) 将一个`Label`放入`UI模拟器`，并把`rotation`设为90

![step3](images/step3.png) 找到程序块列表中的`Advanced`->`EspNow`，并把`Get mac addr`放入`Label label0 show`的插槽

![mac](images/task4/mac-addr.png)

![step4](images/step4.png) 运行程序，此时`M5StickC`的屏幕上会显示一长串以`:`隔开的字符。



这串字符就是接收端的地址。下一小节的发送端程序会通过这个地址连接到接收端。

#### 发送端程序

![step1](images/step1.png) 在`UIFlow`新建一个程序，在左上方给`Project`命名为`JoyC`

### 发送端给接收端发送消息



## 课后作业
