.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_led:

LED
==========

|img_led|

半导体发光二极管是一种通过 PN 结将电能转化为光能的元件。按波长分类，这类二极管可分为激光二极管、红外发光二极管和可见光发光二极管，通常称为 LED。

由于二极管具有单向导电性，电流沿其电路符号中箭头所指的方向流动。要让 LED 工作，正极（阳极）必须接电源正极，负极（阴极）接电源负极，LED 才能发光。

|img_led_symbol|

LED 有两个引脚。较长的一个是正极（阳极），较短的一个是负极（阴极）。注意不要接反。LED 存在固定的正向压降，因此不能直接接入电路，因为电源电压可能超过该压降，导致 LED 烧毁。红色、黄色和绿色 LED 的正向压降为 1.8 V，白色 LED 为 2.6 V。大多数 LED 能承受的最大电流为 20 mA，因此需要串联一个限流电阻。

阻值的计算公式如下：

    R = (Vsupply – VD)/I

**R** 表示限流电阻的阻值，**Vsupply** 表示电源电压，**VD** 表示压降，**I** 表示 LED 的工作电流。

关于 LED 的详细介绍：`LED - 维基百科 <https://en.wikipedia.org/wiki/Light-emitting_diode>`_。

.. **Example**

.. * :ref:`Hello, Breadboard!` (For MicroPython User)
.. * :ref:`fading_led_micropython` (For MicroPython User)
.. * :ref:`fading_led_arduino` (For C/C++(Arduino) User)
.. * :ref:`hello_led_arduino` (For C/C++(Arduino) User)


**示例**

* :ref:`py_led` （适用于 MicroPython 用户）
* :ref:`py_fade` （适用于 MicroPython 用户）
* :ref:`py_alarm_lamp` （适用于 MicroPython 用户）
* :ref:`py_traffic_light` （适用于 MicroPython 用户）
* :ref:`py_reversing_aid` （适用于 MicroPython 用户）
* :ref:`py_iot_read_ble` （适用于 MicroPython 用户）
* :ref:`py_iot_ble_relay` （适用于 MicroPython 用户）
* :ref:`ar_led` （适用于 Arduino 用户）
* :ref:`ar_fade` （适用于 Arduino 用户）

.. * :ref:`per_blink` (For Piper Make User)
.. * :ref:`per_button` (For Piper Make User)
.. * :ref:`per_service_bell` (For Piper Make User)
.. * :ref:`per_reversing_system` (For Piper Make User)
.. * :ref:`per_reaction_game` (For Piper Make User)
