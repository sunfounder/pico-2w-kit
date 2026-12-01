.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_motor:

3.5 控制小风扇（直流电机）
=========================================


本课我们将学习如何使用 Raspberry Pi Pico 2 W 和 **TA6586 电机驱动** 来控制 **直流电机** （例如小风扇）。TA6586 可以让我们控制电机的旋转方向——顺时针和逆时针。由于直流电机需要较大的电流，为了安全起见，这里我们使用电源模块为电机供电。

* :ref:`cpn_motor`
* :ref:`cpn_ta6586`
* :ref:`cpn_power_module`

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
        - :ref:`cpn_ta6586`
        - 1
        - 
    *   - 6
        - :ref:`cpn_motor`
        - 1
        - |link_motor_buy| 
    *   - 7
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 8
        - 电池盒
        - 1
        -   



**原理图**

|sch_motor|



**接线**

.. note::

    * 由于直流电机需要较大的电流，为了安全起见，这里我们使用锂电池充电模块为电机供电。
    * 请确保锂电池充电模块按图示连接。否则短路很可能损坏你的电源组件和电路。


|wiring_motor|


**代码**

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``3.5_small_fan.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime

    motor1A = machine.Pin(14, machine.Pin.OUT)
    motor2A = machine.Pin(15, machine.Pin.OUT)

    def clockwise():
        motor1A.high()
        motor2A.low()

    def anticlockwise():
        motor1A.low()
        motor2A.high()

    def stopMotor():
        motor1A.low()
        motor2A.low()

    while True:
        clockwise()
        utime.sleep(1)
        stopMotor()
        utime.sleep(1)
        anticlockwise()
        utime.sleep(1)
        stopMotor()
        utime.sleep(1)


程序运行后，电机会按固定规律来回转动。


**代码解析**

#. 初始化引脚：

   ``motor1A`` 和 ``motor2A`` 分别连接到 GP14 和 GP15，用于控制电机的方向。

   .. code-block:: python

     motor1A = machine.Pin(14, machine.Pin.OUT)
     motor2A = machine.Pin(15, machine.Pin.OUT)

#. 定义函数：

   * ``rotate_clockwise()``：将 ``motor1A`` 置高、``motor2A`` 置低，使电机顺时针转动。
   * ``rotate_counterclockwise()``：将 ``motor1A`` 置低、``motor2A`` 置高，使电机逆时针转动。
   * ``stop_motor()``：将 ``motor1A`` 和 ``motor2A`` 都置低，使电机停止。

#. 主循环：

   电机会顺时针转动、停止、逆时针转动、再停止，每一步持续一秒，如此反复。

   .. code-block:: python

    while True:
        clockwise()
        utime.sleep(1)
        stopMotor()
        utime.sleep(1)
        anticlockwise()
        utime.sleep(1)
        stopMotor()
        utime.sleep(1)

**故障排除提示**

* 停止脚本后电机仍在转动：

  如果停止程序后电机仍在运转，可能需要复位 Pico。用一根导线或按键将 RUN 引脚短暂连接到 GND，即可复位 Pico。

  |wiring_run_reset|

* Pico 断开连接或无响应：

  电机可能消耗过多电流，导致电压波动。请确保为电机使用独立的电源，并确保所有地线都已连接。

**小结**

本课你学习了如何使用 TA6586 电机驱动和 Raspberry Pi Pico 2 W 控制直流电机。现在你可以控制电机的转动方向，并制作小风扇或电动装置等项目。

**下一步**

* **速度控制**：尝试使用 PWM（脉宽调制）控制电机转速，将 EN1 引脚连接到一个支持 PWM 的 GPIO 引脚。
* **控制多个电机**：使用 TA6586 的其他通道控制更多电机。
* **集成传感器**：接入传感器，根据输入（例如温度、光照）控制电机。
