.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第 69 课：程序终止时干净地退出 MicroPython 线程
===================================================================================

本教程介绍如何使用两个核心，通过 Raspberry Pi Pico W 控制舵机和 LED：

* **接线准备**：将红色 LED 连接到 GPIO 15，绿色 LED 连接到 GPIO 14，舵机连接到 GPIO 17，电源连接到引脚 40，接地连接到引脚 38。
* **代码实现**：导入 ``machine``、``time``、``_thread`` 和 ``Servo``。为 LED 和舵机设置引脚。定义 ``other_core``，根据舵机运动使 LED 闪烁。创建循环来控制舵机和 LED。
* **课后作业**：修改代码，使舵机顺时针转动时红色 LED 闪烁，逆时针转动时绿色 LED 闪烁。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/mcXxqx0lZYo?si=tIek_zJ4EMuZ3bC4" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
