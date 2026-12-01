.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第59课：用摇杆控制舵机
=============================================================================

本教程介绍如何使用 Raspberry Pi Pico W 通过摇杆控制舵机：


* **接线设置**：摇杆接地接 38 号引脚，3.3V 接 36 号引脚，VRX 接 GPIO27，VRY 接 GPIO26。舵机 5V 接 40 号引脚，接地接 38 号引脚，控制信号接 GPIO15。
* **代码实现**：导入 ``machine``、``time``、``math``。为摇杆设置 ADC，为舵机设置 PWM。读取并打印摇杆数值。
* **校准与控制**：将 ADC 值缩放到 -100 到 +100。计算摇杆角度。将角度映射为舵机的 PWM 值。
* **作业**：编写代码，根据摇杆角度（0-180 度）控制舵机。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/ayY2wOJmrUE?si=HKP8qwd4WMC1et2r" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
