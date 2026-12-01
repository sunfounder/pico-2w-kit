.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第35课：带 RGB LED 温度指示的远程气象站
=============================================================================
本教程介绍如何集成 RGB LED，使用 Raspberry Pi Pico W 在气象站上显示温度数据：

* **项目概述**：用 Raspberry Pi Pico W、OLED 显示屏和 RGB LED 搭建一个远程气象站，以可视化方式表示温度。
* **HSV 到 RGB 的转换**：将 -20°F（紫色）到 120°F（红色）的温度映射到 HSV 色轮上的角度。
* **电路搭建**：将 OLED 显示屏和 RGB LED 连接到 Raspberry Pi Pico W，并配置 GPIO 和 PWM。
* **编写代码**：获取温度数据、计算色调、转换为 RGB，并使用 HSV 转 RGB 转换库控制 RGB LED。
* **演示**：在 OLED 和 RGB LED 上显示温度，并使用电池盒供电运行。
* **小结**：用不同的颜色映射和温度范围自定义项目，并鼓励与本教程互动。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/c9tQHyQWIYk?si=ORHsIXt8eBGeXDdp" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
