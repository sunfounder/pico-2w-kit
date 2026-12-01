.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第50课：消除传感器数据中的长期稳态误差
=============================================================================
本教程介绍如何使用 MPU6050 传感器和 Raspberry Pi Pico W 提高倾角测量精度：

* **设置**：将 MPU6050 连接到 Raspberry Pi Pico W。
* **难点**：加速度计噪声较大，陀螺仪会随时间漂移。
* **解决方案**：使用互补滤波器融合加速度计和陀螺仪数据，并配合低通滤波器和误差校正。
* **结果**：实现准确、快速且低噪声的倾角测量。
* **作业**：实现滤波器和误差校正，并在 OLED 屏幕上显示倾角数据。




**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/VdTBBUKH43k?si=oJ64AlVvQejBBR2R" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
