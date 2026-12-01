.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第 29 课：控制 RGB LED 的简单客户端-服务器项目
=============================================================================

本教程介绍使用 Raspberry Pi Pico W 和 PC 通过 Wi-Fi 搭建可远程控制的 RGB LED：

* **简介**：目标是使用 Wi-Fi 远程控制 Raspberry Pi Pico W 上的 RGB LED。
* **接线图与设置**：将 RGB LED 连接到 GPIO 引脚 16、17、18，将 OLED 连接到 GPIO 引脚 2（SDA）和 3（SCL）。
* **服务器端设置**：导入库、初始化 GPIO 引脚、连接 Wi-Fi、创建 UDP 服务器，并在 OLED 上显示 IP。
* **客户端设置**：在 PC 上创建 UDP 客户端，向服务器发送颜色命令。
* **实际演示**：演示通过 PC 发送的命令改变 RGB LED 颜色，并由 OLED 显示命令和 IP。
* **最终设置与测试**：用电池盒为 Raspberry Pi Pico W 供电，将代码保存为 ``main.py``，并演示无线运行。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/eZTETVkX-N8?si=TtZ6B4-Ljm75rhPB" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
