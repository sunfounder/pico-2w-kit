.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_tilt:

倾斜开关
=============================

|img_tilt| 

这里使用的倾斜开关是滚珠式开关，内部装有一颗金属球，用于检测微小的角度倾斜。

**工作原理**

倾斜开关的工作方式很简单：
- 当开关倾斜到一定角度时，内部的金属球滚动并与两个端子接触，接通电路，触发相连的系统。
- 当开关未倾斜时，金属球远离触点，电路断开，开关保持不动作。

这种简单而有效的机制使倾斜开关非常适合检测方向或倾角的变化。 |img_tilt_symbol|

* `SW520D 倾斜开关数据手册 <https://www.tme.com/Document/f1e6cedd8cb7feeb250b353b6213ec6c/SW-520D.pdf>`_

.. * :ref:`Reading Button Value`


**示例**

* :ref:`py_tilt` （适用于 MicroPython 用户）
* :ref:`py_10_second` （适用于 MicroPython 用户）
* :ref:`ar_tilt` （适用于 Arduino 用户）

.. * :ref:`per_flowing_leds` (For Piper Make User)
