在 24 赛季的规则修订下，**自动瞄准**系统变得空前重要（步兵单位无法获得自然经验增长）。虽然 RoboBraver 战队的视觉组成立已久，但由于频发的断代问题始终距离强队有着不小的差距。本仓库希望能尽可能通过提高代码与文档质量来减少可能发生的断代，或者帮助队伍从断代中尽快恢复过来。

> 例如 2019 赛季视觉组唯一成员 & 2020 赛季视觉组唯一成员（兼队长）实际上均为嵌入式组成员。

## Why `git`?

除了这点，借助 `git` 还能实现一个很重要的流程——代码检查。

例如在 2024 赛季全国赛瑞士轮 A 组第二轮比赛时，哨兵组发现两个云台其中一个会随机失去响应。在此之前哨兵的 USB 相机由于接触不良会随机重连的现象已经被排查发现，并已经设置 `systemd` 在程序异常退出时无条件重启该程序，该设置理应解决相机接触不良的问题。但在后续检查日志时发现，本应每隔大约 5 毫秒左右打印一次日志的两个自瞄程序最后一次打印相差了将近 4 分钟。

经排查，下面这段代码节选自 2024 赛季全国赛生产环境：

```C++
rm::daheng camera;
bool status = camera.initialize("KE0210010004", true, 5000, 1.0f);

while (status)
{
cv::Mat image = camera.capture(ture, ture);
if (image.empty()) continue; // bam!

// Other application logic
}
```

`bam!` 处的代码会在相机 USB 接口接触不良时让程序陷入死循环！这个故事除了告诉我们 `Erlang`“任其崩溃”思想在不同编程语言之间的泛用性（[拓展阅读](https://en.wikipedia.org/wiki/Erlang_(programming_language)#%22Let_it_crash%22_coding_style)）之外，还告诉我们有些非常小的疏忽可能会导致未来出现问题时难以定位到问题的源头。但这种问题在绝大多数情况下只需要一次 double check 便能发现，所以何乐而不为呢？

## System Structure & Machine Vision Basics

目前，RoboBraver 的机器人采用 Intel NUC 工控机与 STM32 单片机组合的上下位机分离自动瞄准方案。其中下位机负责运行云台控制算法与传感器数据采集，而上位机则负责通过其搭载的**工业相机**结合下位机发来的**传感器数据**实现打击目标的寻找，最后引导下位机控制云台指向打击目标。

```mermaid
graph LR;
    subgraph Gimbal
        A[IMU]
        G[Motor]
    end
    subgraph Client
        B[STM32]
    end
    subgraph Host
        C[Intel NUC]
    end
    A -->|Read| B;
    F[Camera] --> C;
    B -->|Gimbal Orientation| C
    C -->|Orientation Error| B
    B -->|Update| G
```

而在队内口头交流中，又常将自动瞄准任务分为两个部分，即涉及图像处理与目标检测的**前端**，以及涉及打击决策与运动预测的**后端**。前端与后端的界限并不明确，并且很多时候其实由同一人负责，它们大概包含这些部份（排序与执行顺序无关）：

- 前端
    1. 目标检测：从画面中提取出特定目标，常用的方法诸如特征提取、模板匹配、目标检测等等；
    2. 坐标变换：目标检测得到该目标在图像上的位置，该位置会随着相机姿态变化发生改变，因此需要将该坐标映射到某个稳定的参考系内；
    3. 两者衔接：通过定义一个向量std::vector<rm::Armour> armours储存目标，
     ```C++
     if (armours.empty()) {
         if (lostTick == -1) {
             lostTick = cv::getTickCount();
             //put new value for first losing time and "lostTick" was not equals -1 anymore
         } else {
             // If target lost for a few time and more thn 0.07 seconds
             if ((double) (cv::getTickCount() - lostTick) / cv::getTickFrequency() > 0.07) {
                 roi = queue<PPdet::BoxInfo>();
                 lostTick = -1;
             }
         }
     }
     else{
         // To get the target position
     }
     ```
       这样，即可以在目标丢失时进行一下补帧或更新处理，也可以避免程序无法找到目标解算而卡死
- 后端
    1. 运动观测&预测：推测目标在特定时间后（通常为子弹飞行时间）的位置以提高射击精度；
    2. 目标选择：在检测到的多个目标中选择一个最合适的击打目标；
    3. 误差解算：计算当前云台姿态与目标云台姿态间的误差。

```mermaid
graph LR;
    A[Image]
    B[Camera Intrinsics]
    C[Camera Extrinsics]
    A -->|Object<br>Detection| D
    B --> E
    C --> E
    subgraph Front-end
    direction LR
        D["Object Positions<br>(on image)"]
        D -->|Coordinate<br>Transformation| E["Object Positions<br>(relative to base)"]
    end
    subgraph Back-end
    direction LR
        E --> F[Observer] -->|Movement<br>Prediction| G[Target Selector] -->|Gravity<br>Compensation| H["Target Position<br>(relative to base)"]
    end
```

## Host & Client Communication