.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第34课：在 MicroPython 中将 HSV 转换为 RGB
=============================================================================
本教程介绍如何将 HSV（色调、饱和度、明度）颜色值转换为 RGB（红、绿、蓝）值，并使用 Raspberry Pi Pico W 在 RGB LED 上显示：

* **HSV 色轮简介**：讲解 HSV 色轮及其在平滑颜色过渡中的用途，尤其是用于温度数据可视化。
* **项目设置与目标**：回顾气象站项目，以及添加 RGB LED 以用颜色表示温度的目标。
* **理解 HSV 到 RGB 的转换**：介绍 HSV 色轮的数学表示、分区以及 RGB 转换。
* **算法开发**：创建将 HSV 转换为 RGB 值的函数，并在 Raspberry Pi Pico W 上用 PWM 设置 RGB LED。
* **代码实现**：逐步讲解用于 PWM 控制和 HSV 转 RGB 的 Python 代码，包括一个库函数。
* **实际操作演示**：展示 RGB LED 随 HSV 变化的颜色，并布置将 LED 集成到气象站项目中的任务。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/gg_hYPiCn_U?si=V32plkV0jGdV-4qV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
