.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_ultrasonic:

6.1 测量距离
======================================

本节课我们将学习如何配合 Raspberry Pi Pico 2 W 使用 **超声波模块**，测量到物体的距离。超声波传感器常用于机器人和自动化系统中，进行物体检测和距离测量。

* :ref:`cpn_ultrasonic`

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
        - :ref:`cpn_ultrasonic`
        - 1
        - |link_ultrasonic_buy|

**认识超声波传感器**

超声波传感器的工作原理是：从 **Trig** 引脚发出一个短的超声波脉冲，并在 **Echo** 引脚上等待回波。通过测量回波返回所需的时间，再利用声速即可计算出到物体的距离。

|ultrasonic_prin|

* **触发脉冲**：在 Trig 引脚上给出一个 10 微秒的高电平脉冲，启动测量。
* **超声波脉冲串**：传感器发出 8 个周期、频率为 40 kHz 的超声波脉冲串。
* **回波接收**：Echo 引脚变为高电平，并保持高电平，直到接收到回波。
* **时间测量**：通过测量 Echo 引脚保持高电平的时间，即可计算出距离。

**原理图**

|sch_ultrasonic|

**接线**

|wiring_ultrasonic|

**编写代码**

让我们编写一个 MicroPython 程序，用超声波传感器测量距离。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``6.1_measuring_distance.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
     

.. code-block:: python

    import machine
    import utime

    # Define the pins connected to the sensor
    TRIG = machine.Pin(17, machine.Pin.OUT)
    ECHO = machine.Pin(16, machine.Pin.IN)

    def measure_distance():
        # Ensure the trigger pin is low
        TRIG.low()
        utime.sleep_us(2)
        # Send a 10µs pulse to trigger the measurement
        TRIG.high()
        utime.sleep_us(10)
        TRIG.low()
        
        # Wait for the echo pin to go high (start of echo pulse)
        while ECHO.value() == 0:
            pass
        start_time = utime.ticks_us()
        
        # Wait for the echo pin to go low (end of echo pulse)
        while ECHO.value() == 1:
            pass
        end_time = utime.ticks_us()
        
        # Calculate the duration of the echo pulse
        duration = utime.ticks_diff(end_time, start_time)
        
        # Calculate the distance (speed of sound is 34300 cm/s)
        distance = (duration * 0.0343) / 2
        return distance

    while True:
        dist = measure_distance()
        print("Distance: {:.2f} cm".format(dist))
        utime.sleep(0.5)

代码运行后，Thonny 的 Shell 应显示以厘米为单位的距离读数。让物体靠近或远离传感器，可以看到读数变化。

**代码解析**

#. 导入必要的模块并设置触发引脚与回波引脚：

   .. code-block:: python
   
       import machine
       import utime
   
       TRIG = machine.Pin(17, machine.Pin.OUT)
       ECHO = machine.Pin(16, machine.Pin.IN)


#. 测量距离：

   * 发送触发脉冲以启动测量。
   * 等待回波响应。
   * 计算回波脉冲的持续时间。
   * 用声速计算距离。

   .. code-block:: python

       def measure_distance():
           # Ensure trigger is low
           TRIG.low()
           utime.sleep_us(2)
           # Trigger a 10µs pulse
           TRIG.high()
           utime.sleep_us(10)
           TRIG.low()
           
           # Wait for echo to start
           while ECHO.value() == 0:
               pass
           start_time = utime.ticks_us()
           
           # Wait for echo to end
           while ECHO.value() == 1:
               pass
           end_time = utime.ticks_us()
           
           # Calculate duration
           duration = utime.ticks_diff(end_time, start_time)
           # Calculate distance
           distance = (duration * 0.0343) / 2
           return distance


#. 主循环：

   * 持续测量并打印距离。
   * 两次测量之间暂停半秒。

   .. code-block:: python
   
       while True:
           dist = measure_distance()
           print("Distance: {:.2f} cm".format(dist))
           utime.sleep(0.5)

**了解局限性**

* 阻塞式代码：

  * 用于等待回波的 while 循环会阻塞其他代码的运行。
  * 对于更高级的应用，可考虑使用中断或异步编程来避免阻塞。

* 测量范围：

  * HC-SR04 传感器的量程通常为 2 cm 到 400 cm。
  * 距离小于 2 cm 或大于 400 cm 的物体可能无法准确检测。

* 环境因素：

  * 温度和湿度会影响声速。
  * 若需精确测量，请根据环境条件调整声速。

**小结**

你已成功用超声波传感器配合 Raspberry Pi Pico 2 W 测量距离。这项基础技能在机器人技术、自动化和互动项目中都有广泛应用。