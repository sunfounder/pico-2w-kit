

.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_reversing_aid:

7.10 制作倒车辅助系统
=================================

在本项目中，我们将使用 Raspberry Pi Pico 2 W、超声波模块、一个 LED 和蜂鸣器制作一个 **倒车辅助系统**。该系统通过检测与障碍物的距离，并根据距离远近提供不断变化的声音和灯光提示，来模拟现实中泊车雷达的工作方式。你可以把这套装置安装到遥控小车上，模拟倒车入库的体验。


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
        - :ref:`cpn_transistor`
        - 1(S8050)
        - |link_transistor_buy|
    *   - 6
        - :ref:`cpn_resistor`
        - 2(1KΩ, 220Ω)
        - |link_resistor_buy|
    *   - 7
        - 有源蜂鸣器 :ref:`cpn_buzzer`
        - 1
        -
    *   - 8
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|
    *   - 9
        - :ref:`cpn_ultrasonic`
        - 1
        - |link_ultrasonic_buy|

**了解各器件**

* **超声波模块（HC-SR04）：** 通过发出超声波并测量回波返回所需的时间，来测量与物体的距离。
* **蜂鸣器：** 提供声音反馈；物体越近，蜂鸣越频繁。
* **LED：** 提供灯光反馈；物体越近，闪烁越快。

**原理图**

|sch_reversing_aid|


**接线**

|wiring_reversing_aid| 

**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 使用超声波模块测量距离。
* 根据距离调整蜂鸣器的鸣叫频率和 LED 的闪烁频率。
* 在物体靠近或远离时持续提供反馈。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``7.10_reversing_aid.py``，或把代码复制到 Thonny 中，然后点击 "Run" 或按 F5 运行。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime

    # Set up pins
    trigger = machine.Pin(17, machine.Pin.OUT)
    echo = machine.Pin(16, machine.Pin.IN)
    buzzer = machine.Pin(15, machine.Pin.OUT)
    led = machine.Pin(14, machine.Pin.OUT)

    # Function to measure distance
    def measure_distance():
        # Ensure trigger is low
        trigger.low()
        utime.sleep_us(2)
        # Send 10us pulse to trigger
        trigger.high()
        utime.sleep_us(10)
        trigger.low()

        # Measure the duration of the echo pulse
        while echo.value() == 0:
            signaloff = utime.ticks_us()
        while echo.value() == 1:
            signalon = utime.ticks_us()

        timepassed = utime.ticks_diff(signalon, signaloff)
        distance = (timepassed * 0.0343) / 2  # Convert to cm
        return distance

    # Function to control buzzer and LED
    def alert(interval):
        buzzer.high()
        led.high()
        utime.sleep(0.1)
        buzzer.low()
        led.low()
        utime.sleep(interval)

    # Main loop
    try:
        while True:
            dist = measure_distance()
            print("Distance: {:.2f} cm".format(dist))
            if dist < 0:
                print("Out of range")
                utime.sleep(1)
            elif dist <= 10:
                alert(0.2)  # Very close, alert rapidly
            elif dist <= 20:
                alert(0.5)  # Close, alert moderately
            elif dist <= 50:
                alert(1)    # Not too close, alert slowly
            else:
                alert(2)    # Far away, alert infrequently
    except KeyboardInterrupt:
        print("Measurement stopped by User")

运行代码后，把物体放在与超声波模块不同距离的位置。观察蜂鸣频率和 LED 闪烁频率的变化。控制台会显示测量到的距离。

**代码解析**

#. 距离测量：

   * ``measure_distance()`` 函数向 TRIG 引脚发送一个 10 微秒的脉冲。
   * 然后测量 ECHO 引脚变为高电平再回到低电平所经历的时间。
   * 根据超声波脉冲返回所需的时间计算出距离。

   .. code-block:: python

        def measure_distance():
            # Ensure trigger is low
            trigger.low()
            utime.sleep_us(2)
            # Send 10us pulse to trigger
            trigger.high()
            utime.sleep_us(10)
            trigger.low()

            # Measure the duration of the echo pulse
            while echo.value() == 0:
                signaloff = utime.ticks_us()
            while echo.value() == 1:
                signalon = utime.ticks_us()

            timepassed = utime.ticks_diff(signalon, signaloff)
            distance = (timepassed * 0.0343) / 2  # Convert to cm
            return distance


#. 报警函数：

   * ``alert(interval)`` 函数让蜂鸣器和 LED 响 0.1 秒后再关闭。
   * interval 参数根据距离调整两次提示之间的暂停时间。

   .. code-block:: python

        def measure_distance():
            # Ensure trigger is low
            trigger.low()
            utime.sleep_us(2)
            # Send 10us pulse to trigger
            trigger.high()
            utime.sleep_us(10)
            trigger.low()

            # Measure the duration of the echo pulse
            while echo.value() == 0:
                signaloff = utime.ticks_us()
            while echo.value() == 1:
                signalon = utime.ticks_us()

            timepassed = utime.ticks_diff(signalon, signaloff)
            distance = (timepassed * 0.0343) / 2  # Convert to cm
            return distance

#. 主循环：

   * 持续测量距离。
   * 根据预设的距离阈值调整提示频率。

   .. code-block:: python

        try:
            while True:
                dist = measure_distance()
                print("Distance: {:.2f} cm".format(dist))
                if dist < 0:
                    print("Out of range")
                    utime.sleep(1)
                elif dist <= 10:
                    alert(0.2)  # Very close, alert rapidly
                elif dist <= 20:
                    alert(0.5)  # Close, alert moderately
                elif dist <= 50:
                    alert(1)    # Not too close, alert slowly
                else:
                    alert(2)    # Far away, alert infrequently
        except KeyboardInterrupt:
            print("Measurement stopped by User")
        
**安全注意事项**

* 电压水平：

  * 如果使用 5V 供电，要注意超声波模块 ECHO 引脚的电压。
  * 使用分压电路或电平转换器来保护 Pico 的 GPIO 引脚。

* 电源：

  确保电源能够满足所有器件的电流需求。

**拓展实验**

* 可视化显示：

  增加一个 LCD 或 OLED 显示屏，以可视化的方式显示距离。

* 多个传感器：

  使用额外的超声波模块，覆盖更多方向。

* 更高级的提示：

  针对不同距离，让蜂鸣器发出不同的音调或节奏。

**小结**

你已经成功用 Raspberry Pi Pico 2 W 制作了一个倒车辅助系统！本项目演示了如何用传感器提供实时反馈，这是机器人和自动化领域的一个基本概念。



