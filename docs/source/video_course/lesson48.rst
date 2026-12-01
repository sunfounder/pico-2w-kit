.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第48课：用 MPU6050 的陀螺仪测量旋转
=============================================================================

本教程介绍如何使用 MPU6050 传感器配合 Raspberry Pi Pico W，通过融合加速度计和陀螺仪数据制作稳定的倾角仪：

* **设置**：将 MPU6050 连接到 Raspberry Pi Pico W。
* **概念**：使用加速度计和陀螺仪数据测量倾角，并处理噪声和漂移。
* **低通滤波器**：用于平滑加速度计数据并减少噪声。
* **陀螺仪积分**：使用旋转角速度计算并更新俯仰角、横滚角和偏航角。
* **数据融合**：融合加速度计和陀螺仪数据以最小化误差。
* **作业**：实现并微调该方法，以获得稳定的倾角测量。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/XZIJasvCB44?si=hx0Ulyd0pTnro8sd" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
