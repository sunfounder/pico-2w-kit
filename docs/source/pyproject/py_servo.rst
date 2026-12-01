.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_servo:

3.7 摆动的舵机
===================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 控制 **舵机**。舵机是一种可以旋转到 0° 到 180° 之间特定角度的器件。它广泛用于遥控玩具、机器人以及其他需要精确位置控制的应用中。

让我们开始，让舵机来回摆动吧！

* :ref:`cpn_servo`

**所需器件**

本项目需要以下器件。

购买整套套件会更方便，链接如下：

.. list-table::
    :widths: 20 20 20
    :header-rows: 1

    *   - 名称
        - 套件中的物品
        - 链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。

.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件
        - 数量
        - 链接

    *   - 1
        - :ref:`cpn_pico_2w`
        - 1
        - |link_pico2w_buy|
    *   - 2
        - Micro USB 线
        - 1
        - 
    *   - 3
        - :ref:`cpn_breadboard`
        - 1
        - |link_breadboard_buy|
    *   - 4
        - :ref:`cpn_wire`
        - 若干
        - |link_wires_buy|
    *   - 5
        - :ref:`cpn_servo`
        - 1
        - |link_servo_buy|


**原理图**

|sch_servo|

**接线**

|wiring_servo|

* 橙色线为信号线，连接到 GP15。
* 红色线为 VCC，连接到 VBUS（5V）。
* 棕色线为 GND，连接到 GND。

舵机可能消耗较大电流，尤其是在带负载时。由于我们使用的是小型舵机且负载不重，在这个简单实验中用 Pico 的 VBUS 引脚供电是可以接受的。对于较大的舵机或多个舵机，请使用外部电源。

**安装舵机臂**

* 将舵机臂（也称舵盘）安装到舵机的输出轴上。
* 如有需要，用舵机附带的小螺丝固定。


.. 1. Press the Servo Arm into the Servo output shaft. If necessary, fix it with screws.
.. #. Connect **VBUS** (not 3V3) and GND of Pico 2 W to the power bus of the breadboard.
.. #. Connect the red lead of the servo to the positive power bus with a jumper.
.. #. Connect the yellow lead of the servo to the GP15 pin with a jumper wire.
.. #. Connect the brawn lead of the servo to the negative power bus with a jumper wire.

**编写代码**

我们将编写一个 MicroPython 程序，让舵机在 0° 到 180° 之间来回摆动。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``3.7_swinging_servo.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine
    import utime

    # Initialize PWM on pin GP15
    servo = machine.PWM(machine.Pin(15))
    servo.freq(50)  # Set the frequency to 50Hz

    # Function to map angle to duty cycle
    def angle_to_duty(angle):
        min_duty = 1638  # Corresponds to 0.5ms pulse (0°)
        max_duty = 8192  # Corresponds to 2.5ms pulse (180°)
        duty = int(min_duty + (angle / 180) * (max_duty - min_duty))
        return duty

    while True:
        # Move servo from 0° to 180°
        for angle in range(0, 181, 1):
            servo.duty_u16(angle_to_duty(angle))
            utime.sleep_ms(20)
        # Move servo from 180° back to 0°
        for angle in range(180, -1, -1):
            servo.duty_u16(angle_to_duty(angle))
            utime.sleep_ms(20)

代码运行后，舵机应在 0° 到 180° 之间平滑地来回摆动。


**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件相关功能的访问。
   * ``utime``：包含用于延时的与时间相关的函数。

#. 初始化 PWM：

   我们在 GP15 上设置 PWM，频率设为 50Hz，这是舵机的标准频率。

   .. code-block:: python

      servo = machine.PWM(machine.Pin(15))
      servo.freq(50)

#. 定义 ``angle_to_duty`` 函数：

   * 该函数将角度（0° 到 180°）映射为舵机对应的占空比值。
   * ``min_duty`` 和 ``max_duty`` 分别对应舵机控制信号的最小和最大脉宽。
   * 该计算将角度按比例换算为合适的占空比。

   .. code-block:: python

      def angle_to_duty(angle):
          min_duty = 1638  # 0.5ms pulse width
          max_duty = 8192  # 2.5ms pulse width
          duty = int(min_duty + (angle / 180) * (max_duty - min_duty))
          return duty
    
#. 驱动舵机的主循环：

   * 舵机从 0° 转到 180°，每次将角度增加 1°。
   * 然后从 180° 转回 0°。
   * ``utime.sleep_ms(20)`` 加入一小段延时，使运动更平滑。

   .. code-block:: python

      while True:
          for angle in range(0, 181, 1):
              servo.duty_u16(angle_to_duty(angle))
              utime.sleep_ms(20)
          for angle in range(180, -1, -1):
              servo.duty_u16(angle_to_duty(angle))
              utime.sleep_ms(20)

**代码详解**

舵机通过发送特定脉宽的 PWM 信号来控制。50Hz 的 PWM 信号（周期 20ms）是舵机的标准。每个周期内的脉宽决定舵机的角度：

* 0.5ms 脉宽对应 0°。
* 1.5ms 脉宽对应 90°。
* 2.5ms 脉宽对应 180°。

通过调节 PWM 信号的占空比，就能改变脉宽。

``duty_u16()`` 函数接受 0 到 65535 的取值。要计算某个脉宽对应的占空比：

.. code-block::

  Duty cycle = (Pulse Width / Period) * 65535

例如，对于 0.5ms 的脉宽：

.. code-block::

  Duty cycle = (0.5ms / 20ms) * 65535 ≈ 1638

**拓展实验**

* **改变速度**：调整 ``utime.sleep_ms(20)`` 延时，让舵机转得更快或更慢。
* **指定角度**：修改代码，让舵机转到指定角度。

  .. code-block:: python

    servo.duty_u16(angle_to_duty(90))  # Move to 90°

* **用输入控制**：连接电位器或按键，交互式地控制舵机角度。

**注意事项**

* **电源**：确保舵机供电充足。如果发现抖动或运动异常，可考虑为舵机使用外部 5V 电源。
* **避免超负荷**：不要让舵机超出其物理限位（通常为 0° 到 180°），以免损坏。

**小结**

本课中，你学会了用 Raspberry Pi Pico 2 W 控制舵机。现在你已了解如何生成 PWM 信号来设定舵机角度并让它平滑运动。这项技能是机器人技术和自动化项目中需要精确运动的基础。

