.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_pir:

2.10 检测人体移动
========================================

本课中，我们将学习如何使用人体红外传感器（PIR）配合 Raspberry Pi Pico 2 W 检测人体移动。PIR 传感器常用于安防系统、自动照明，以及其他需要检测移动的场合。它们可以检测视野内人体或动物等温暖物体发出的红外辐射。

:ref:`cpn_pir`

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
        - :ref:`cpn_pir`
        - 1
        - |link_pir_buy|


**原理图**

|sch_pir|

当 PIR 模块检测到有人经过时，GP14 为高电平，否则为低电平。

.. note::

    PIR 传感器上有两个电位器：

    * **灵敏度调节**：控制检测范围。
    * **延时调节**：控制检测到移动后输出保持高电平的时间。

    初次测试时，将两个电位器都逆时针旋到最小位置。这样传感器处于最高灵敏度和最短延时状态，便于观察到即时响应。

    |img_PIR_TTE|

**接线**

|wiring_pir|

**编写代码**

我们将编写一个 MicroPython 程序，使用中断检测人体移动，并在检测到移动时打印一条消息。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.10_detect_human_movement.py``，或把代码复制到 Thonny 中，然后点击 "Run" 或按 F5 运行。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

    

.. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input pin
    pir_sensor = machine.Pin(14, machine.Pin.IN)

    def motion_detected(pin):
        print("Motion detected!")

    # Set up an interrupt on the rising edge
    pir_sensor.irq(trigger=machine.Pin.IRQ_RISING, handler=motion_detected)

    # Main loop does nothing, interrupt handles motion detection
    while True:
        utime.sleep(1)

运行代码后，你将观察到以下现象：

* 在人体红外传感器（PIR）前方移动。
* 检测到移动时，控制台应显示 "Motion detected!"。

**代码解析**

#. 导入模块：

   * ``import machine``：访问硬件功能。
   * ``import utime``：与时间相关的函数。

#. 初始化 PIR 传感器引脚：

   * ``pir_sensor = machine.Pin(14, machine.Pin.IN)``：将 GP14 设置为输入引脚。

#. 定义中断处理函数：

   * ``def motion_detected(pin)``：检测到移动时被调用的函数。
   * ``print("Motion detected!")``：向控制台打印一条消息。

#. 设置中断：

   * ``pir_sensor.irq(trigger=machine.Pin.IRQ_RISING, handler=motion_detected)``：配置一个在 PIR 传感器信号上升沿触发的中断。

#. 主循环：

   * ``while True``：一个无限循环。
   * ``utime.sleep(1)``：循环在每次迭代中休眠 1 秒。主循环无需做任何事，因为移动检测由中断处理。

**测量持续时间的示例代码**

你可以修改代码，测量移动检测的持续时间以及两次检测之间的间隔。

.. code-block:: python

    import machine
    import utime

    pir_sensor = machine.Pin(14, machine.Pin.IN)

    last_trigger_time = utime.ticks_ms()

    def pir_triggered(pin):
        global last_trigger_time
        current_time = utime.ticks_ms()
        duration = utime.ticks_diff(current_time, last_trigger_time)
        last_trigger_time = current_time

        if pir_sensor.value():
            print("Motion detected! Duration since last detection: {} ms".format(duration))
        else:
            print("Motion ended. Duration of motion: {} ms".format(duration))

    # Set up interrupts for both rising and falling edges
    pir_sensor.irq(trigger=machine.Pin.IRQ_RISING | machine.Pin.IRQ_FALLING, handler=pir_triggered)

    while True:
        utime.sleep(1)

* 双边沿中断：使用 ``machine.Pin.IRQ_RISING`` | ``machine.Pin.IRQ_FALLING`` 设置中断，使其在上升沿和下降沿都触发。
* 记录时间：

  * 使用 ``utime.ticks_ms()`` 获取当前时间（毫秒）。
  * 计算两次触发之间的时长，以测量 PIR 传感器输出保持 ``HIGH`` 或 ``LOW`` 的时间。

**实际应用**

* **安防系统**：检测入侵者或未经授权的移动。
* **自动照明**：检测到移动时打开灯光。
* **节能**：在一段时间内未检测到移动时关闭设备电源。

**故障排除提示**

* 误触发：

  * PIR 传感器可能对温度变化或阳光等环境因素比较敏感。
  * 避免将传感器直接对准热源或窗户。

* 传感器检测不到移动：

  * 确认传感器已有足够的初始化时间（某些传感器最多需要 60 秒）。
  * 调节灵敏度电位器。

* 干扰：

  * 让传感器远离可能产生电磁干扰的电子设备。

**小结**

通过将人体红外传感器（PIR）与 Raspberry Pi Pico 2 W 结合，你为项目增加了移动检测能力。理解如何读取传感器输入并处理中断，让你能够编写响应及时、高效的程序。


