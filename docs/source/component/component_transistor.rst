.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_transistor:

三极管
============

|img_NPN&PNP|

三极管是一种用电流控制电流的半导体器件。它的作用是把微弱信号放大为幅度更大的信号，也常用作无触点开关。

三极管是由 P 型和 N 型半导体构成的三层结构，内部形成三个区域。中间较薄的是基区；另外两个同为 N 型或同为 P 型，其中多数载流子浓度较高、面积较小的区域是发射区，另一个则是集电区。这种结构使三极管能够作为放大器使用。这三个区域分别引出三个电极，即基极（b）、发射极（e）和集电极（c）。它们构成两个 P-N 结，即发射结和集电结。三极管电路符号中箭头的方向表示发射结的方向。

* `PN 结 - 维基百科 <https://en.wikipedia.org/wiki/P-n_junction>`_

按半导体类型，三极管可分为 NPN 和 PNP 两组。从缩写就能看出，前者由两个 N 型半导体和一个 P 型半导体构成，后者正好相反。见下图。

.. note::
    s8550 是 PNP 三极管，s8050 是 NPN 三极管。两者外形非常相似，需要仔细查看它们的标识。

|img_transistor_symbol|

NPN 三极管在通过高电平信号时导通，而 PNP 三极管需要低电平信号才能控制。两类三极管都常用于无触点开关，就像本实验一样。


* `S8050 三极管数据手册 <https://components101.com/asset/sites/default/files/component_datasheet/S8050%20Transistor%20Datasheet.pdf>`_
* `S8550 三极管数据手册 <https://www.mouser.com/datasheet/2/149/SS8550-118608.pdf>`_

把标识面朝向自己、引脚朝下，从左到右的引脚依次是发射极（e）、基极（b）和集电极（c）。

|img_ebc|

.. note::
    * 基极是较大电源回路的控制端。
    * 在 NPN 三极管中，集电极接入较大的电源，发射极是该电源的出口；PNP 三极管则正好相反。


.. Example
.. -------------------

.. :ref:`Two Kinds of Transistors`


**示例**

* :ref:`py_transistor` （适用于 MicroPython 用户）
* :ref:`py_relay` （适用于 MicroPython 用户）
* :ref:`py_ac_buz` （适用于 MicroPython 用户）
* :ref:`py_pa_buz` （适用于 MicroPython 用户）
* :ref:`py_light_theremin` （适用于 MicroPython 用户）
* :ref:`py_alarm_lamp` （适用于 MicroPython 用户）
* :ref:`py_music_player` （适用于 MicroPython 用户）
* :ref:`py_fruit_piano` （适用于 MicroPython 用户）
* :ref:`py_reversing_aid` （适用于 MicroPython 用户）
* :ref:`ar_ac_buz` （适用于 Arduino 用户）
* :ref:`ar_pa_buz` （适用于 Arduino 用户）
* :ref:`ar_transistor` （适用于 Arduino 用户）
* :ref:`ar_relay` （适用于 Arduino 用户）

.. * :ref:`per_service_bell` (For Piper Make User)
.. * :ref:`per_reversing_system` (For Piper Make User)
.. * :ref:`per_reaction_game` (For Piper Make User)
