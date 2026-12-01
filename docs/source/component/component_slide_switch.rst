.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_slide_switch:

拨动开关
==============

|img_slide|

顾名思义，拨动开关通过滑动开关拨杆来接通或断开电路，从而在不同电路之间切换。常见类型有 SPDT、SPTT、DPDT 和 DPTT。拨动开关灵活、稳定，广泛用于电子仪器和玩具，因此常用于低压电路。

**工作原理**

中间的引脚是固定连接点。当拨杆向左移动时，左侧的两个引脚接通；同理，拨杆向右移动时，右侧的两个引脚接通。这一机制使开关能够在电路之间建立或断开连接。直观图示请参考下图。

|img_slide_prin|

拨动开关的电路符号如下所示。图中的 pin2 指的是中间的引脚。

|img_slide_symbol|

.. **Example**

.. * :ref:`Reading Button Value` (For MicroPython User)
.. * :ref:`Warning Light` (For C/C++(Arduino) User)


**示例**

* :ref:`py_slide` （适用于 MicroPython 用户）
* :ref:`py_alarm_lamp` （适用于 MicroPython 用户）
* :ref:`ar_slide` （适用于 Arduino 用户）

.. * :ref:`per_drum_kit` (For Piper Make User)
