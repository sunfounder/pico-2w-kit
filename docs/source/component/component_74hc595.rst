.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_74hc595:

74HC595
===========

|img_74hc595|

74HC595 是一款集成电路，内部包含 8 位移位寄存器和带三态并行输出的存储寄存器。它能将串行输入转换为并行输出，从而节省 MCU 的 I/O 引脚。

* 当 MR（10 号引脚）为高电平、OE（13 号引脚）为低电平时，数据在 SHcp 的上升沿被时钟打入移位寄存器，并在 STcp 的上升沿传送到存储寄存器。
* 若将两个时钟信号连接在一起，移位寄存器的工作节奏将始终比存储寄存器提前一个时钟脉冲。
* 移位寄存器包含串行输入引脚（Ds）、串行输出引脚（Q7'）以及异步复位端（低电平有效）。
* 存储寄存器以三态方式输出 8 位并行总线。
* 当 OE 使能（低电平）时，存储寄存器中保存的数据输出到并行总线（Q0 ~ Q7）。

* `74HC595 数据手册 <https://www.ti.com/lit/ds/symlink/cd74hc595.pdf?ts=1617341564801>`_

|img_74jc595_pin|

74HC595 的引脚及其功能：

* **Q0-Q7**：8 位并行数据输出引脚，可直接控制 8 个 LED 或七段数码管的 8 个引脚。
* **Q7'**：级联输出引脚，连接到另一片 74HC595 的 DS，可将多片 74HC595 级联起来
* **MR**：复位引脚，低电平有效；
* **SHcp**：移位寄存器的时钟脉冲输入端。在上升沿，移位寄存器中的数据依次移一位，即 Q1 的数据移到 Q2，依此类推；在下降沿，移位寄存器中的数据保持不变。
* **STcp**：存储寄存器的时钟脉冲输入端。在上升沿，移位寄存器中的数据被移入存储寄存器。
* **CE**：输出使能引脚，低电平有效。
* **DS**：串行数据输入引脚
* **VCC**：电源正极。
* **GND**：接地。

.. Example
.. -------------------

.. :ref:`Microchip - :ref:`cpn_74hc595``

**示例**

* :ref:`py_74hc_led` （适用于 MicroPython 用户）
* :ref:`py_74hc_7seg` （适用于 MicroPython 用户）
* :ref:`py_74hc_4dig` （适用于 MicroPython 用户）
* :ref:`py_74hc_788bs` （适用于 MicroPython 用户）
* :ref:`py_passage_counter` （适用于 MicroPython 用户）
* :ref:`py_10_second` （适用于 MicroPython 用户）
* :ref:`py_traffic_light` （适用于 MicroPython 用户）
* :ref:`py_bubble_level` （适用于 MicroPython 用户）
* :ref:`ar_74hc_led` （适用于 Arduino 用户）
* :ref:`ar_74hc_7seg` （适用于 Arduino 用户）
* :ref:`ar_74hc_4dig` （适用于 Arduino 用户）
* :ref:`ar_74hc_788bs` （适用于 Arduino 用户）