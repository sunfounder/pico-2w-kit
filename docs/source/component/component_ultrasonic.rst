.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_ultrasonic:

超声波模块
================================

|ultrasonic_pic|

* **TRIG**：触发脉冲输入
* **ECHO**：回响脉冲输出
* **GND**：接地
* **VCC**：5V 供电

HC-SR04 超声波测距传感器可进行非接触测距，量程为 2 cm 至 400 cm，精度可达 3 mm。该模块集成了超声波发射器、接收器和控制电路，可无缝协同工作。

只需连接 4 个引脚：VCC（电源）、Trig（触发）、Echo（接收）和 GND（接地），即可轻松用于你的测距项目。

**特性**

* 工作电压：DC5V
* 工作电流：16mA
* 工作频率：40Hz
* 最大量程：500cm
* 最小量程：2cm
* 触发输入信号：10uS TTL 脉冲
* 回响输出信号：TTL 电平输入信号，输出宽度与量程成比例
* 连接器：XH2.54-4P
* 尺寸：46x20.5x15 mm

**原理**

基本原理如下：

* 通过 IO 触发，给出至少 10us 的高电平信号。

* 模块以 40 kHz 发射 8 个周期的超声波脉冲，并检测是否收到回波脉冲信号。

* 若信号返回，Echo 会输出高电平；高电平的持续时间即为从发射到返回的时间。

* 距离 = (高电平时间 x 声速 (340M/S)) / 2

|ultrasonic_prin|


公式：

* us / 58 = 距离（厘米）
* us / 148 = 距离（英寸）
* 距离 = 高电平时间 x 声速 (340M/S) / 2

.. note::

    请勿在通电状态下连接该模块；如有需要，先连接模块的 GND。否则会影响模块的工作。

    被测物体的面积应至少为 0.5 平方米，并尽量平整，否则会影响测量结果。


**示例**

* :ref:`py_ultrasonic` （适用于 MicroPython 用户）
* :ref:`py_reversing_aid` （适用于 MicroPython 用户）
* :ref:`py_iot_sunfounder_controller` （适用于 MicroPython 用户）
* :ref:`ar_ultrasonic` （适用于 Arduino 用户）

.. * :ref:`per_reversing_system` (For Piper Make User)
