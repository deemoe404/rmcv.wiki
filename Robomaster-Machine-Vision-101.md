在 24 赛季的规则修订下，**自动瞄准**系统变得空前重要（步兵单位无法获得自然经验增长）。虽然 RoboBraver 战队的视觉组成立已久，但由于频发的断代问题始终距离强队有着不小的差距。

> 2019 赛季视觉组唯一成员 & 2020 赛季视觉组唯一成员（兼队长）均为嵌入式组成员，大三临危授命接手自瞄任务。

# System Structure & Machine Vision Basics

目前，RoboBraver 的机器人采用 Intel NUC 工控机与 STM32 单片机组合的上下位机分离自动瞄准方案。其中下位机负责运行云台控制算法与传感器数据采集，而上位机则负责通过其搭载的**工业相机**结合下位机发来的**传感器数据**实现打击目标的寻找，最后引导下位机控制云台指向打击目标。

```mermaid
graph TD;
    subgraph Gimbal
        A[IMU]
        G[Motor]
    end
    A[IMU] -->|Read| B[STM32];
    F[Camera] --> C[Intel NUC];
    B -->|Gimbal Orientation| C
    C -->|Orientation Error| B
    B -->|Update| G
```

而在队内口头交流中，又常将自动瞄准任务分为两个部分，即涉及图像处理与目标检测的**前端**，以及涉及打击决策与运动预测的**后端**。