.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第 64 课：在 MicroPython 中使用 LED 的面向对象编程示例
===================================================================================

本教程介绍 Raspberry Pi Pico W 上的面向对象编程（OOP），重点讲解如何控制 LED：


* **接线准备**：将红色 LED 连接到 GPIO 15，绿色 LED 连接到 GPIO 14，并通过 330 欧姆电阻接地。
* **类与方法**：

   1. 定义一个 ``LED`` 类。
   2. 使用 ``__init__`` 设置引脚。
   3. 实现 ``blink`` 方法来控制 LED。

* **代码实现**：

   1. 导入 ``machine`` 和 ``time``。
   2. 创建包含 ``__init__`` 和 ``blink`` 的 ``LED`` 类。
   3. 实例化红色和绿色 LED。
  

**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/3wyCL9QK_uY?si=G0GXEHqdo2jQ_F-5" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
