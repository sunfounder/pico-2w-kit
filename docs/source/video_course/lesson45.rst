.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第45课：由自由落体物体计算高度
=============================================================================
本教程介绍如何使用 MPU6050 传感器配合 Raspberry Pi Pico W 测量垂直距离：

* **设置**：将 MPU6050 和 OLED 1306 连接到 Raspberry Pi Pico W，确保连接牢固以减少噪声。
* **概念**：通过计算自由落体时间（T_drop）来测量垂直距离，并用它确定跌落高度。
* **公式**：用 \( H = 16 \times (T_{drop})^2 \) 计算高度（H），并将时间从毫秒转换为秒。
* **代码实现**：设置库，测量 Z 轴加速度以检测 0G，在自由落体时启动计时器，并在 OLED 上显示高度和下落时间。
* **实际操作演示**：从已知高度跌落传感器进行测试，并按需调整以提高准确性。

**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/xpHDAcdrTF0?si=NdmV4J5G6DhJ4f6M" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
