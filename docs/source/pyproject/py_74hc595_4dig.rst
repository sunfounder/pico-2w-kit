.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_74hc_4dig:

5.3 计时器
================================


本节课我们将学习如何使用 Raspberry Pi Pico 2 W 和 **四位数码管** 制作一个简单的时间计数器。数码管每秒加一，以秒为单位显示已经过的时间。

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
        - :ref:`cpn_resistor`
        - 4(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_4_dit_7_segment`
        - 1
        - 
    *   - 7
        - :ref:`cpn_74hc595`
        - 1
        - |link_74hc595_buy|

**认识四位数码管**

四位数码管由四个独立的七段数码管组合成一个模块。每个数字共用相同的段控制线（**a** 至 **g** 和 **dp**），但每个数字都有各自的 **共阴极** 控制，因此我们可以控制任意时刻点亮哪一位。

要通过共用的段线在每个数字上显示不同数字，我们使用一种称为 **多路复用** 的技术：快速在各个数字之间切换，一次只更新一个数字，但切换速度快到由于视觉暂留，看起来就像所有数字同时显示。

|4digit_control_pins|

**原理图**

|sch_4dig|

这里的接线原理与 :ref:`py_74hc_led` 基本相同，唯一区别是 Q0-Q7 连接到四位数码管的 a ~ g 引脚。

然后由 G10 ~ G13 选择让哪个七段数码管工作。

**接线**

|wiring_4dig|

* **段连接（经 220 Ω 电阻）：**

  * **Q0** → 段 **a**
  * **Q1** → 段 **b**
  * **Q2** → 段 **c**
  * **Q3** → 段 **d**
  * **Q4** → 段 **e**
  * **Q5** → 段 **f**
  * **Q6** → 段 **g**
  * **Q7** → 段 **dp** （小数点）

* **共阴极连接（数位选择引脚）：**

  * **第 1 位（最左侧数字）：** 连接到 Pico 上的 **GP10**
  * **第 2 位：** 连接到 **GP11**
  * **第 3 位：** 连接到 **GP12**
  * **第 4 位（最右侧数字）：** 连接到 **GP13**

**编写代码**

让我们编写一个 MicroPython 程序，创建一个每秒递增的计时器，并在四位数码管上显示计数。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``5.3_time_counter.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine
    import utime

    # Define the binary codes for each digit (0-9)
    SEGMENT_CODES = [
        0x3F,  # 0
        0x06,  # 1
        0x5B,  # 2
        0x4F,  # 3
        0x66,  # 4
        0x6D,  # 5
        0x7D,  # 6
        0x07,  # 7
        0x7F,  # 8
        0x6F   # 9
    ]

    # Initialize the control pins for 74HC595
    SDI = machine.Pin(18, machine.Pin.OUT)   # Serial Data Input (DS)
    RCLK = machine.Pin(19, machine.Pin.OUT)  # Register Clock (STCP)
    SRCLK = machine.Pin(20, machine.Pin.OUT) # Shift Register Clock (SHCP)

    # Initialize digit select pins (common cathodes)
    digit_pins = [
        machine.Pin(10, machine.Pin.OUT),  # Digit 1
        machine.Pin(11, machine.Pin.OUT),  # Digit 2
        machine.Pin(12, machine.Pin.OUT),  # Digit 3
        machine.Pin(13, machine.Pin.OUT)   # Digit 4
    ]

    # Function to send data to 74HC595
    def shift_out(data):
        RCLK.low()
        for bit in range(7, -1, -1):
            SRCLK.low()
            bit_val = (data >> bit) & 0x01
            SDI.value(bit_val)
            SRCLK.high()
        RCLK.high()

    # Function to display a digit at a specific position
    def display_digit(position, digit):
        # Turn off all digits
        for dp in digit_pins:
            dp.high()
        # Send segment data
        shift_out(SEGMENT_CODES[digit])
        # Activate the selected digit (common cathode is active low)
        digit_pins[position].low()
        # Small delay to allow the digit to be visible
        utime.sleep_ms(5)
        # Turn off the digit
        digit_pins[position].high()

    # Function to display a number on the 4-digit display
    def display_number(number):
        # Extract individual digits
        digits = [
            (number // 1000) % 10,
            (number // 100) % 10,
            (number // 10) % 10,
            number % 10
        ]
        # Display each digit rapidly
        for i in range(4):
            display_digit(i, digits[i])

    # Main loop
    counter = 0
    last_update = utime.ticks_ms()

    while True:
        # Update the counter every 1000 ms (1 second)
        current_time = utime.ticks_ms()
        if utime.ticks_diff(current_time, last_update) >= 1000:
            counter += 1
            if counter > 9999:
                counter = 0
            last_update = current_time

        # Continuously refresh the display
        display_number(counter)

运行这段代码后，四位数码管将作为计数器工作，每秒将显示的数字加 1，从 0 一直计到 9999，然后重置为 0 并不断循环。

**代码解析**

#. 导入模块：

   * ``machine``：提供对 GPIO 引脚和硬件功能的访问。
   * ``utime``：包含用于延时和计时的与时间相关的函数。

#. 定义段码：

   每个条目对应显示一个数字需要点亮的段。这些值是十六进制格式。

   .. code-block:: python

        # Define the binary codes for each digit (0-9)
        SEGMENT_CODES = [
            0x3F,  # 0
            0x06,  # 1
            0x5B,  # 2
            0x4F,  # 3
            0x66,  # 4
            0x6D,  # 5
            0x7D,  # 6
            0x07,  # 7
            0x7F,  # 8
            0x6F   # 9
        ]

#. 初始化控制引脚：
   
   分配 Pico 的 GPIO 引脚来控制 74HC595。

   .. code-block:: python

        SDI = machine.Pin(18, machine.Pin.OUT)
        RCLK = machine.Pin(19, machine.Pin.OUT)
        SRCLK = machine.Pin(20, machine.Pin.OUT)


#. 初始化位选引脚：

   控制哪一位数字处于活动状态。低电平有效（共阴极）。

   .. code-block:: python

        digit_pins = [
            machine.Pin(10, machine.Pin.OUT),
            machine.Pin(11, machine.Pin.OUT),
            machine.Pin(12, machine.Pin.OUT),
            machine.Pin(13, machine.Pin.OUT)
        ]

#. 定义 ``shift_out`` 函数：

   * 向 74HC595 发送 8 位数据。
   * 从最高有效位（MSB）开始移出数据。
   * 适当地产生移位时钟和寄存器时钟脉冲。

   .. code-block:: python

        def shift_out(data):
            RCLK.low()
            for bit in range(7, -1, -1):
                SRCLK.low()
                bit_val = (data >> bit) & 0x01
                SDI.value(bit_val)
                SRCLK.high()
            RCLK.high()

#. 定义 ``display_digit`` 函数：

   * 关闭所有位。
   * 发送该数字的段码。
   * 通过将指定位的引脚拉低来激活该位。
   * 添加一小段延时，使该位可见。
   * 显示完成后关闭该位。

   .. code-block:: python

        def display_digit(position, digit):
            for dp in digit_pins:
                dp.high()
            shift_out(SEGMENT_CODES[digit])
            digit_pins[position].low()
            utime.sleep_ms(5)
            digit_pins[position].high()


#. 定义 ``display_number`` 函数：

   * 从数字中提取每一位。
   * 快速对每一位调用 ``display_digit``，以产生多路复用效果。

   .. code-block:: python

        def display_number(number):
            # Extract individual digits
            digits = [
                (number // 1000) % 10,
                (number // 100) % 10,
                (number // 10) % 10,
                number % 10
            ]
            # Display each digit rapidly
            for i in range(4):
                display_digit(i, digits[i])

#. 主循环：

   * 每秒递增计数器。
   * 达到 9999 后重置计数器。
   * 持续调用 ``display_number`` 刷新显示。

   .. code-block:: python

        counter = 0
        last_update = utime.ticks_ms()

        while True:
            current_time = utime.ticks_ms()
            if utime.ticks_diff(current_time, last_update) >= 1000:
                counter += 1
                if counter > 9999:
                    counter = 0
                last_update = current_time

            display_number(counter)


**拓展实验**

* 添加复位按键：

  把一个按键连接到 Pico，按下时复位计数器。

* 显示不同的数据：

  修改代码以显示传感器读数，例如温度或光照强度。

* 调整显示亮度：

  修改 ``display_digit`` 函数中的 ``utime.sleep_ms(5)`` 延时，可调整每一位的显示时长，从而影响亮度。

* 制作秒表：

  实现启动、停止和复位功能，把数码管用作秒表。

**小结**

本课中，你学习了如何使用四位数码管配合 74HC595 移位寄存器，基于 Raspberry Pi Pico 2 W 制作计时器。通过理解多路复用和高效的定时，你可以用最少的 GPIO 引脚在多位数码管上显示动态信息。