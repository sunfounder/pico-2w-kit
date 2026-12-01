.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第51课：用 MPU6050 打造终极俯仰角与横滚角小工具
=============================================================================
本教程介绍如何使用 MPU6050 传感器和 Raspberry Pi Pico W 制作精确的倾角仪：

* **设置**：将 MPU6050 和 OLED 1306 连接到 Raspberry Pi Pico W。
* **难点**：加速度计数据噪声较大，陀螺仪数据会随时间漂移。
* **解决方案**：使用互补滤波器融合加速度计和陀螺仪数据，并针对稳态误差进行误差校正。
* **实现**：初始化传感器和 OLED。采集并滤波数据，在 OLED 上以气泡水平仪和角度数值两种方式显示倾角。
* **演示**：测试俯仰角和横滚角读数是否稳定，并以电池盒供电实现便携运行。
* **进一步改进**：可以考虑无线监测，或制作 3D 打印外壳以便携带。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/afQyZl2hkd0?si=4Dg4Uvr5yVC4f60Y" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
