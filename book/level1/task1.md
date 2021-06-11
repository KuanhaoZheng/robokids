# 第1课：RoverC的大脑

## 课程目标

通过本节课的学习，我们将认识`RoverC`的大脑——`M5StickC`，并使用`UIFlow`编程工具体验编程的乐趣。

```{note}
插入RoverC移动一段距离并停止的视频
```

## 知识图谱

```{note}
插入知识图谱
```

## 物料清单

|名称|数量|单价|图片|功能描述|
|---|---|---|---|---|
|RoverC|1|375|![roverc](images/roverc-sm.jpg)|全向移动机器人|
|M5StickC (PLUS)|1|110|![m5stickc](images/m5stickc-sm.jpg)|RoverC的大脑|
|Type-C数据线|1|0|![typec](images/type-c.png)|连接电脑与M5StickC|

## 课前准备

开始上课前，请准备一台笔记本电脑，并按【待添加】的步骤安装[UIFlow](https://m5stack.com/pages/uiflow) 编程环境

## 开始上课

### 准备编程

![step1](images/step1.png) 在电脑打开`UIFlow`软件，了解它的布局

- 着重了解三个区域：`UI模拟器`，`程序块列表`和`编程区域`

![uiflow](images/ui-flow.png)

![step2](images/step2.png) 用`Type-C`数据线将`M5SticC`与电脑相连，此时`M5SticC`应进入`USB编程模式`。

- 在`UIFlow`中选择相应的`COM`端口与设备。

![connection](images/com-to-m5.png)

### 第1个程序

- 在`程序块列表`的`Hardwares`->`LED`选择`LED ON`，拖拽到`编程区域`连接`Setup`，运行程序查看效果

![led](images/led-on.png)

### 让RoverC动起来

![step1](images/step1.png) 在`模块拓展`区域的`Hat`类别添加`RoverC`模块

![step2](images/step2.png) 在`程序块列表`中找到`C-HAT`->`RoverC`，将`Set RoverC speed`程序块拖拽到`编程区域`，连接到`Setup`

![step3](images/step3.png) 在`Set RoverC speed`程序块中`Y`值设为50，运行程序查看效果

```{admonition} 注意
确保`RoverC`前方有障碍物，或者手拿`RoverC`防止其掉落或损坏`Type-C`数据线
```

### 让RoverC停止

在上一步的程序中`RoverC`会一直保持前进。我们将使用计时器让`RoverC`在前进一段时间后停止。

![step1](images/step1.png) 在`程序块列表`的`Timer`选择`Wait 1s`程序块，放到`Set RoverC speed`程序块下面

![step2](images/step2.png) 将另一个`Set RoverC speed`程序块放到`Wait 1s`程序块下面，并将`Y`值设为0

![step3](images/step3.png) 运行程序查看效果

## 课后作业

可以尝试下面的实验，并观察`RoverC`的动作有什么变化：

- 如果将`Set RoverC speed`程序块中的`Y`值设为其他数字，会有发生什么变化？
- 如果改变`Set RoverC speed`程序块中的`X`和`Z`值，会有发生什么变化？
- 如何让`RoverC`前进后，退回到原来的位置？
