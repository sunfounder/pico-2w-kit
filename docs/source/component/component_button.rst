.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_button:

按键
==========

|img_button|

按键是常用于控制电子设备的元件，通常作为开关来接通或断开电路。按键有各种尺寸和形状，这里使用的是 6mm 迷你轻触按键，如下图所示。

该按键内部 1 号引脚与 2 号引脚相连，3 号引脚与 4 号引脚相连。要接通电路，只需将 1 号或 2 号引脚中的任意一个，与 3 号或 4 号引脚中的任意一个相连即可。

下图为按键的内部结构。右下方的符号在电路中通常用来表示按键。

|img_button_symbol|

由于 1 号引脚与 2 号引脚相连、3 号引脚与 4 号引脚相连，当按键被按下时，4 个引脚连通，从而接通电路。

|img_button2|

.. Examples
.. -------------------

.. :ref:`Reading Button Value`

**示例**

* :ref:`py_button` （适用于 MicroPython 用户）
* :ref:`py_iot_mqtt_publish` （适用于 MicroPython 用户）
* :ref:`ar_button` （适用于 Arduino 用户）

.. * :ref:`per_button` (For Piper Make User)
.. * :ref:`per_rainbow_light` (For Piper Make User)
.. * :ref:`per_drum_kit` (For Piper Make User)
.. * :ref:`per_reaction_game` (For Piper Make User)