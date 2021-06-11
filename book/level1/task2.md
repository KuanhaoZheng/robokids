# 第2课：奔跑吧，RoverC

## 课程目标

通过本节课的学习，我们将实现`RoverC`四个方向的移动和左右转弯

```{note}
插入RoverC向各方向移动和转弯的视频
```

## 知识图谱

```{note}
插入知识图谱
```

## 物料清单

- 与[第1课](task1.md)相同

## 开始上课

### 认识坐标轴

![step1](images/step1.png) 老师在白板画出`X-Y`坐标轴，并解释坐标的含义

![step2](images/step2.png) 给`RoverC`贴上坐标轴（`Z`轴朝上），并解释各坐标轴的含义

```{note}
插入贴着坐标轴的`RoverC`
```

### RoverC的移动和转弯

![step1](images/step1.png) 使用`Set RoverC speed`程序块填入不同的`X`或`Y`值，使`RoverC`向`前`、`后`、`左`、`右`四个方向移动

![step2](images/step2.png) 在`Set RoverC speed`程序块同时填入`X`和`Y`值，使`RoverC`向`左前`、`右前`、`左后`、`右后`方向移动，并理解为什么

![step3](images/step3.png) 在`Set RoverC speed`程序块同时填入正负`Z`值，观察`RoverC`的转弯方向

### 串联多个指令

用`Set RoverC speed`和`Wait`程序块实现多个指令的串联，例如：

- 向`前`移动1秒
- 向`右`转弯1秒
- 向`左后`移动2秒
- 向`左`转弯2秒

可以指定不同的动作集合，让学生完成

## 课后作业

- 每个学生自己设计一段`RoverC`的动作代码，下一节课给大家展示
