.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第46课：用 MPU6050 制作带显示屏的双轴倾角仪
=============================================================================
本教程介绍如何使用 MPU6050 传感器配合 Raspberry Pi Pico W 制作双轴倾角仪：

* **设置**：将 MPU6050 和 OLED 1306 连接到 Raspberry Pi Pico W。
* **概念**：使用俯仰角和横滚角测量倾角，并在 OLED 上显示气泡水平仪。
* **公式**：
   - 俯仰角：\(\arctan\left(\frac{Y}{Z}\right)\)
   - 横滚角：\(\arctan\left(\frac{X}{Z}\right)\)
   - 将弧度转换为角度。
* **代码**：设置库，测量 X、Y、Z 轴加速度，计算角度并显示在 OLED 上。
* **演示**：测试倾角，调整气泡移动的灵敏度。
* **进阶**：稳定倾角读数，避免加速度或振动带来的误差。

**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/wYv39RMwXvU?si=6gJoFFIa1HSdGIFt" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
