.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第60课：在 MicroPython 中用摇杆控制 NeoPixel 颜色
=============================================================================

本教程介绍如何使用 Raspberry Pi Pico W 通过摇杆控制 LED 灯带：

* **接线设置**：

    - 摇杆接地接 38 号引脚，3.3V 接 36 号引脚，VRX 接 GPIO27 引脚，VRY 接 GPIO26 引脚。
    - NeoPixel 接地接 38 号引脚，5V 接 40 号引脚，数据接 GPIO0 引脚。
    
* **代码实现**：

    - 导入库（``machine``、``time``、``math``、``neopixel``）。
    - 为摇杆和 NeoPixel 设置 ADC。读取摇杆数值，计算角度。
    - 将角度转换为 NeoPixel 的 RGB 值。

* **作业**：编写程序，根据摇杆角度和离中心的距离控制 NeoPixel 的颜色和亮度。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/8UCJHY7uTH4?si=BKJ8lYNz1kF4w9wm" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
