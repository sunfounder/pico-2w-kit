.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_ta6586:

TA6586 - 电机驱动芯片
=================================

|img_ta6586|

TA6586 是一款用于驱动双向直流电机的单片 IC。它有两个逻辑输入引脚，用来控制正转和反转方向。该电路抗干扰性能好、待机电流小、输出饱和压降低。它内置钳位二极管，可抑制感性负载电流释放时的冲击，使其在驱动继电器、直流电机、步进电机或控制开关电源时安全可靠。TA6586 适用于玩具车、遥控飞机电机驱动、自动阀门电机、电磁锁驱动、精密仪器等电路。

**特性**

* 待机电流低：≦2uA
* 宽电源电压范围
* 内置制动功能
* 过热关断保护
* 过流限制与短路保护功能
* DIP8 无铅封装。

**引脚功能**

|img_ta6586_pin|


**输入真值表**

|img_ta6586_priciple|


**示例**

* :ref:`py_motor` （适用于 MicroPython 用户）
* :ref:`ar_motor` （适用于 Arduino 用户）
* :ref:`py_pump` （适用于 MicroPython 用户）
* :ref:`ar_pump` （适用于 Arduino 用户）
* :ref:`py_iot_sunfounder_controller_plant` （适用于 MicroPython 用户）

.. * :ref:`per_smart_fan` (For Piper Make User)
