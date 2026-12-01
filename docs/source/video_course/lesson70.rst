.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第 70 课：在 MicroPython 中干净退出双核程序的示例
===================================================================================

本教程介绍如何使用线程在 Raspberry Pi Pico W 上控制舵机和按键：

* **接线准备**：将舵机控制引脚连接到 GPIO 17，电源连接到引脚 40，接地连接到引脚 38。将按键连接到 GPIO 16 和接地。
* **代码实现**：导入 ``machine``、``time``、``_thread``、``Servo``。为按键和舵机设置引脚。实现一个切换开关来控制舵机的位置。使用线程处理舵机运动并干净地退出程序。
* **课后作业**：修改程序，使其即使在舵机运动过程中被中断也能干净退出。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/UHbboCxIOYE?si=eDDi-2mYO0LSWSLJ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
