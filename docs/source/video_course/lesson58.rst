.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第58课：在 MicroPython 中确定摇杆的角度位置
=============================================================================

本教程介绍如何在 Raspberry Pi Pico W 上校准摇杆：

* **接线设置**：接地接 38 号引脚，3.3V 接 36 号引脚，VRX 接 GPIO27 引脚，VRY 接 GPIO26 引脚。
* **代码实现**：导入所需库。为摇杆各轴设置 ADC 并读取数值用于校准。
* **校准**：将 ADC 原始值转换为 -100 到 +100 的范围。用三角函数计算摇杆的角度。
* **作业**：编写程序，根据摇杆角度控制舵机，确保在 0 到 180 度之间准确跟随。

**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/KpDIv0i41Tw?si=PUEInyKbRTIUcvCa" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
