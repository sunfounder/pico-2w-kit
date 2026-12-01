.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第47课：用低通滤波器改善传感器数据
=============================================================================
本教程介绍如何使用 MPU6050 传感器配合 Raspberry Pi Pico W，通过实现低通滤波器制作稳定的双轴倾角仪：

* **设置**：将 MPU6050 连接到 Raspberry Pi Pico W。
* **概念**：使用加速度计数据测量倾角，并处理加速度带来的误差。
* **低通滤波器**：使用公式 ``\(\text{new value} = \text{confidence} \times \text{measurement} + (1 - \text{confidence}) \times \text{old value}\)`` 实现数据平滑。
* **代码**：测量 X、Y、Z 轴数据，对俯仰角和横滚角进行滤波，并显示结果。
* **作业**：测试低通滤波器，并尝试不同的置信度取值。

**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/3YqGIg4crEk?si=rwiDFcJ98nlj_Sg3" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
