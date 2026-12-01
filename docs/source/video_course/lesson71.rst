.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第 71 课：在终止前让线程完成任务
===================================================================================

本教程介绍如何在 Raspberry Pi Pico W 上优雅地终止多线程程序：

* **接线准备**：将舵机控制引脚连接到 GPIO 17，电源连接到引脚 40，接地连接到引脚 38。将按键连接到 GPIO 16 和接地。
* **代码实现**：导入 ``machine``、``time``、``_thread``、``Servo``。为按键和舵机设置引脚。实现用于舵机运动的切换开关，并使用线程实现干净退出。
* **处理干净终止**：使用全局 ``running`` 变量管理循环执行。实现一个锁来控制临界区。确保舵机在终止前完成运动。
* **课后作业**：修改程序以处理更多元件或传感器，确保在所有情况下都能干净终止。


**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/Xm3chr1-hkY?si=ITIUvlqKF6UdOsq2" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
