.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_rgb:

RGB LED
=================

|img_rgb|
    
RGB LED 可以发出多种颜色的光。每个 RGB LED 将红、绿、蓝三个独立的 LED 组合在透明或半透明的塑料外壳中。通过调节三个引脚各自的输入电压，可以混合出不同的颜色。事实上，这使 RGB LED 最多可产生 16,777,216 种独特的颜色组合。

|img_rgb_light|

RGB LED 可分为共阳和共阴两种。本套件使用的是后者。 **共阴** （CC）是指将三个 LED 的阴极连接在一起。将其与 GND 连接并插上三个引脚后，LED 就会闪烁相应的颜色。

其电路符号如图所示。

|img_rgb_symbol| 

RGB LED 有 4 个引脚：最长的引脚是共阴极引脚，通常连接到 GND，紧邻最长引脚左侧的引脚是红色，右侧的 2 个引脚分别是绿色和蓝色。

|img_rgb_pin|


**特性**

* 颜色：三色（红/绿/蓝）
* 共阴极
* 5mm 透明圆头
* 正向压降：红色：DC 2.0 - 2.2V；蓝绿：DC 3.0 - 3.2V（IF=20mA）
* 0.06 瓦 DIP RGB LED
* 亮度最高提升 +20%
* 视角：30°


.. Example
.. -------------------

.. :ref:`Colorful Light`


**示例**

* :ref:`py_rgb` （适用于 MicroPython 用户）
* :ref:`py_fruit_piano` （适用于 MicroPython 用户）
* :ref:`py_iot_web_server` （适用于 MicroPython 用户）
* :ref:`ar_rgb` （适用于 Arduino 用户）

.. * :ref:`per_rainbow_light` (For Piper Make User)
