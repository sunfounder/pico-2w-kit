.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第37课：在 MicroPython 中用电位器控制舵机
=============================================================================
本教程介绍如何使用 Raspberry Pi Pico W 配合电位器控制舵机：

* **舵机控制**：将 SG90 舵机连接到 Raspberry Pi Pico W，接地、电源（5V）和控制信号分别接在 GPIO15 引脚。
* **接线设置**：将电位器接到 3.3V 和接地，信号接 GPIO26 引脚。
* **PWM 基础**：使用 50Hz 的 PWM 控制舵机位置。
* **代码解析**：在 GPIO15 上设置 PWM，并将电位器输入转换为舵机角度。
* **实际操作演示**：运行代码用电位器控制舵机，避免手动转动舵机舵盘。
* **应用思路**：使用外部电源控制更大的舵机，用于进阶项目。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/iiJasGsLTrQ?si=f-avwQIJNypRuh4t" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
