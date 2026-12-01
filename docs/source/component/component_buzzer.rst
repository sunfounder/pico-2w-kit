.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_buzzer:

蜂鸣器
==========


蜂鸣器是一种一体化结构的电子元件，通常由直流电驱动。它广泛应用于各种设备，包括计算机、打印机、复印机、报警器、电子玩具、汽车电子、电话、定时器以及其他电子产品或音频信号装置。

蜂鸣器分为有源和无源两种（如下图所示）。辨别类型时，可将蜂鸣器翻转使引脚朝上：无源蜂鸣器带有绿色电路板，有源蜂鸣器则用黑色胶带封装。

|img_buzzer|

有源蜂鸣器与无源蜂鸣器的区别：

有源蜂鸣器内部带有振荡源，通电后即可发声。相比之下，无源蜂鸣器没有内部振荡源，用直流信号驱动不会发声，需要 2 kHz 到 5 kHz 的方波才能工作。由于内部多了电路，有源蜂鸣器通常比无源蜂鸣器更贵。

蜂鸣器的电路符号如下。它有两个引脚，一个正极、一个负极。表面标有“+”的引脚为正极，另一个引脚为负极。

|img_buzzer_symbol|

你可以检查蜂鸣器的引脚，较长的一根是正极，较短的一根是负极。连接时请不要接反，否则蜂鸣器不会发声。

`蜂鸣器 - 维基百科 <https://en.wikipedia.org/wiki/Buzzer>`_

.. Example
.. -------------------

.. :ref:`Intruder Alarm`

.. :ref:`Custom Tone`

**示例**

* :ref:`py_ac_buz` （适用于 MicroPython 用户）
* :ref:`py_pa_buz` （适用于 MicroPython 用户）
* :ref:`py_light_theremin` （适用于 MicroPython 用户）
* :ref:`py_alarm_lamp` （适用于 MicroPython 用户）
* :ref:`py_music_player` （适用于 MicroPython 用户）
* :ref:`py_fruit_piano` （适用于 MicroPython 用户）
* :ref:`py_reversing_aid` （适用于 MicroPython 用户）
* :ref:`py_iot_mqtt_subscribe` （适用于 MicroPython 用户）
* :ref:`py_iot_ble_piano` （适用于 MicroPython 用户）
* :ref:`ar_ac_buz` （适用于 Arduino 用户）
* :ref:`ar_pa_buz` （适用于 Arduino 用户）

.. * :ref:`per_service_bell` (For Piper Make User)
.. * :ref:`per_reversing_system` (For Piper Make User)
.. * :ref:`per_reaction_game` (For Piper Make User)
