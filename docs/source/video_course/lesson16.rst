.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第 16 课：用 MicroPython 让 RGB LED 依次显示颜色序列
=============================================================================

本教程介绍在 Raspberry Pi Pico W 上使用 MicroPython 的 for 循环控制 RGB LED：

* **简介**：概述如何使用 for 循环和 PWM 控制 RGB LED 的亮度和颜色。
* **电路搭建**：将 RGB LED 连接到 GPIO 引脚 13、14 和 15，使用 330 Ohm 电阻。
* **PWM 设置**：在每个 LED 通道上设置频率为 1000 Hz 的 PWM，以实现平滑过渡。
* **颜色序列输入**：提示用户输入颜色序列，并将输入存储在数组中。
* **颜色控制逻辑**：使用 if 语句为红、绿、蓝、青、品红、黄、橙和关闭等颜色分配 PWM 值。
* **持续循环**：使用带 sleep 语句的 while true 循环循环显示颜色序列。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/VivNlgYg3wY?si=ECUsRAWanIAShyxk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

