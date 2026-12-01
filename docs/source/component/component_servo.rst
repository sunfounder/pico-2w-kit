.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_servo:

舵机
===========

|img_servo|

舵机通常由以下部件组成：外壳、输出轴、齿轮组、电位器、直流电机和内置控制板。

**工作原理**
- 微控制器通过信号引脚向舵机发送 PWM 信号。
- 舵机内置的控制板解析这些信号，并相应地调整电机的运行。
- 电机驱动齿轮组，齿轮组降低转速并增大扭矩，最终使输出轴转动。
- 转轴与电位器机械连接。转轴旋转时会带动电位器，从而产生与转轴位置成正比的电压信号。
- 该反馈信号被送到内置控制板，控制板将当前位置与目标位置进行比较。
- 控制板根据比较结果调整电机的转向和转速，使舵机能够准确地停在并保持在目标位置。
- 这种闭环反馈系统保证了舵机运动的精度和稳定性。

|img_servo_i|

角度由施加到控制线上的脉冲持续时间决定，这被称为脉宽调制（PWM）。舵机期望每隔 20 ms 收到一个脉冲。脉冲长度决定电机转动的幅度。例如，1.5ms 的脉冲会使电机转到 90 度位置（中位）。当发送给舵机的脉冲小于 1.5 ms 时，舵机旋转到某个位置，并使输出轴停在中位逆时针方向的若干度处；当脉冲宽度大于 1.5 ms 时，情况正好相反。能让舵机转到有效位置的最小脉冲宽度和最大脉冲宽度因舵机而异。一般来说，最小脉冲宽度约为 0.5 ms，最大脉冲宽度约为 2.5 ms。

|img_servo_duty|


.. Example
.. -------------------

.. :ref:`Swinging Servo`

**示例**

* :ref:`py_servo` （适用于 MicroPython 用户）
* :ref:`py_somato_controller` （适用于 MicroPython 用户）
* :ref:`py_iot_sunfounder_controller` （适用于 MicroPython 用户）
* :ref:`py_iot_ble_lock` （适用于 MicroPython 用户）
* :ref:`ar_servo` （适用于 Arduino 用户）

.. * :ref:`per_water_tank` (For Piper Make User)
.. * :ref:`per_swing_servo` (For Piper Make User)
.. * :ref:`per_lucky_cat` (For Piper Make User)
