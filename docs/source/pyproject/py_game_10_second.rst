.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_10_second:

7.5 制作“10 秒”游戏
======================================================

在这个有趣的项目中，我们将使用 Raspberry Pi Pico 2 W、倾斜开关和四位数码管制作一个名为 **“10 秒”** 的趣味游戏。游戏的目标是挥动魔法棒（用固定在木棍上的倾斜开关模拟）启动计时器，然后再次挥动，尽量把计时器停在接近 **10.00 秒** 的位置。这是检验你的计时技巧、并与朋友比拼谁才是真正时间巫师的好方法！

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
        - 5(4-220Ω, 1-10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_4_dit_7_segment`
        - 1
        - 
    *   - 7
        - :ref:`cpn_74hc595`
        - 1
        - |link_74hc595_buy|
    *   - 8
        - :ref:`cpn_tilt`
        - 1
        - 

**了解各器件**

* **倾斜开关**：一种检测方向或运动的传感器。倾斜时，它会接通或断开电路，从而让我们检测到晃动或运动。
* **四位数码管**：显示 0000 到 9999 的数字。我们将使用移位寄存器，以更少的 GPIO 引脚控制显示。
* **74HC595 移位寄存器**：8 位串入并出移位寄存器，让我们只需少量 GPIO 引脚即可控制多个输出。

**原理图**


|sch_10_second|


* 本电路基于 :ref:`py_74hc_4dig`，并增加了一个倾斜开关。
* 倾斜开关竖直时 GP16 为高电平；倾斜时为低电平。

**接线**

|wiring_game_10_second| 


**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 使用倾斜开关检测晃动。
* 根据倾斜开关启动和停止计时器。
* 在四位数码管上显示经过的时间。
* 使用多路复用和移位寄存器控制显示。

.. code-block:: python

    from machine import Pin
    import utime

    # Initialize the control pins for 74HC595
    SDI = machine.Pin(18, machine.Pin.OUT)   # Serial Data Input (DS)
    RCLK = machine.Pin(19, machine.Pin.OUT)  # Register Clock (STCP)
    SRCLK = machine.Pin(20, machine.Pin.OUT) # Shift Register Clock (SHCP)

    # 7-segment display segment codes for digits 0-9 (common cathode)
    SEGMENT_CODES = [0x3F,  # 0
                    0x06,  # 1
                    0x5B,  # 2
                    0x4F,  # 3
                    0x66,  # 4
                    0x6D,  # 5
                    0x7D,  # 6
                    0x07,  # 7
                    0x7F,  # 8
                    0x6F]  # 9

    # Initialize digit select pins (common cathodes)
    digit_pins = [
        machine.Pin(10, machine.Pin.OUT),  # Digit 1
        machine.Pin(11, machine.Pin.OUT),  # Digit 2
        machine.Pin(12, machine.Pin.OUT),  # Digit 3
        machine.Pin(13, machine.Pin.OUT)   # Digit 4
    ]


    # Initialize the tilt switch
    tilt_switch = Pin(16, Pin.IN, Pin.PULL_DOWN)

    # Variables for timing
    start_time = 0
    elapsed_time = 0
    counting = False

    # Function to shift out data to the shift registers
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

    # Function to display the elapsed time
    def display_time(time_ms):
        # Convert time to centiseconds (hundredths of a second)
        centiseconds = int(time_ms / 10)
        # Limit to 9999 to fit the display
        if centiseconds > 9999:
            centiseconds = 9999

        # Extract individual digits
        digits = [
            (centiseconds // 1000) % 10,
            (centiseconds // 100) % 10,
            (centiseconds // 10) % 10,
            centiseconds % 10
        ]
        # Display each digit rapidly
        for i in range(4):
            display_digit(i, digits[i])

    # Interrupt handler for the tilt switch
    def tilt_handler(pin):
        global counting, start_time, elapsed_time
        if not counting:
            # Start counting
            counting = True
            start_time = utime.ticks_ms()
        else:
            # Stop counting
            counting = False
            elapsed_time = utime.ticks_diff(utime.ticks_ms(), start_time)

    # Set up tilt switch interrupt
    tilt_switch.irq(trigger=Pin.IRQ_RISING, handler=tilt_handler)

    # Main loop
    while True:
        if counting:
            # Calculate elapsed time
            current_time = utime.ticks_diff(utime.ticks_ms(), start_time)
            display_time(current_time)
        else:
            # Display the final time
            display_time(elapsed_time)



运行代码后，四位数码管应初始化并显示 00.00。

* 启动计时器：

  * 挥动魔法棒或倾斜倾斜开关以触发中断。
  * 计时器将从 00.00 开始向上计数。

* 停止计时器：

  * 再次挥动魔法棒或倾斜开关。
  * 计时器将停止，并显示最终时间。

* 目标：

  * 尽量让计时器停在接近 10.00 秒的位置。
  * 挑战朋友，看谁能最接近！


**代码解析**

#. 导入与引脚定义：

   * ``machine.Pin``：用于控制 GPIO 引脚。
   * ``utime``：用于计时功能。
   * 定义用于控制移位寄存器的 SDI、SRCLK 和 RCLK 引脚。
   * 使用下拉电阻在 GP16 上初始化倾斜开关。

#. 段码与位码：

   * ``SEGMENT_CODES``：包含在七段数码管上显示数字 0-9 的二进制码的列表。
   * ``digit_pins``：用于选择显示各位的码。共阴极数码管为低电平有效。

   .. code-block:: python

        # 7-segment display segment codes for digits 0-9 (common cathode)
        SEGMENT_CODES = [0x3F,  # 0
                        0x06,  # 1
                        0x5B,  # 2
                        0x4F,  # 3
                        0x66,  # 4
                        0x6D,  # 5
                        0x7D,  # 6
                        0x07,  # 7
                        0x7F,  # 8
                        0x6F]  # 9

        # Initialize digit select pins (common cathodes)
        digit_pins = [
            machine.Pin(10, machine.Pin.OUT),  # Digit 1
            machine.Pin(11, machine.Pin.OUT),  # Digit 2
            machine.Pin(12, machine.Pin.OUT),  # Digit 3
            machine.Pin(13, machine.Pin.OUT)   # Digit 4
        ]

#. 计时变量：

   * ``start_time``：记录计时器启动的时间。
   * ``elapsed_time``：存储计时器停止时的总经过时间。
   * ``counting``：表示计时器是否正在运行的布尔标志。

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

#. ``display_time`` 函数：

   * 将经过时间从毫秒转换为厘秒（百分之一秒）。
   * 将时间拆分为单个数字。
   * 使用多路复用快速显示每一位数字。

   .. code-block:: python

        def display_time(time_ms):
            # Convert time to centiseconds (hundredths of a second)
            centiseconds = int(time_ms / 10)
            # Limit to 9999 to fit the display
            if centiseconds > 9999:
                centiseconds = 9999

            # Extract individual digits
            digits = [
                (centiseconds // 1000) % 10,
                (centiseconds // 100) % 10,
                (centiseconds // 10) % 10,
                centiseconds % 10
            ]
            # Display each digit rapidly
            for i in range(4):
                display_digit(i, digits[i])

#. ``tilt_handler`` 函数：

   * 由倾斜开关中断触发。
   * 切换计数状态。
   * 开始计数时记录 ``start_time``。
   * 停止计数时计算 ``elapsed_time``。

   .. code-block:: python

        def tilt_handler(pin):
            global counting, start_time, elapsed_time
            if not counting:
                # Start counting
                counting = True
                start_time = utime.ticks_ms()
            else:
                # Stop counting
                counting = False
                elapsed_time = utime.ticks_diff(utime.ticks_ms(), start_time)

#. 主循环：

   * 如果 counting 为 ``True``，则持续用当前经过时间更新显示。
   * 如果 counting 为 ``False``，则显示最终的 ``elapsed_time``。

   .. code-block:: python

        while True:
            if counting:
                # Calculate elapsed time
                current_time = utime.ticks_diff(utime.ticks_ms(), start_time)
                display_time(current_time)
            else:
                # Display the final time
                display_time(elapsed_time)

**故障排除**

* 显示问题：

  * 如果数码管显示数字不正确，请核对段码和位码，并检查接线。
  * 确保移位寄存器连接正确，并且数据按正确顺序移出。

* 倾斜开关灵敏度：

  * 如果倾斜开关过于灵敏或不够灵敏，可考虑调整其方向或更换其他类型。
  * 确保下拉电阻连接正确，以防止误触发。

* 计时精度：

  * 计时器依赖系统时钟，它相当准确，但可能存在轻微偏差。
  * 如需更高精度，可使用外部实时时钟（RTC）模块。

**拓展与增强**

* 视觉效果：

  * 添加在计时器停止时闪烁或变色的 LED。
  * 使用蜂鸣器，在启动和停止计时器时提供声音反馈。

* 最高分记录：

  * 修改代码，存储取得的最佳（最接近 10.00）时间。
  * 为新的最高分显示祝贺信息或动画。

* 多人模式：

  * 允许多名玩家轮流挑战，并存储每位玩家的时间。
  * 显示玩家编号及各自的时间。

* 难度等级：

  * 引入不同的目标时间（例如 5.00 秒、15.00 秒）以增加挑战性。
  * 随机生成目标时间，并在每轮开始时显示。

* 其他输入方式：

  * 用按键或其他传感器替换倾斜开关，用于启动和停止计时器。
  * 使用运动传感器检测特定手势。

**小结**

你已经使用 Raspberry Pi Pico 2 W 成功制作了“10 秒”游戏！本项目结合传感器输入、计时功能和显示控制，创造出一个充满趣味的互动游戏。这是展示如何用微控制器创造有趣体验的优秀示例。

欢迎自定义并扩展本项目。无论是添加新功能、改进设计，还是集成更多器件，可能性都是无穷的。
