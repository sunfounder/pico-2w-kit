.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_passage_counter:


7.4 制作客流计数器
=======================================================

本课我们将使用 Raspberry Pi Pico 2 W、PIR（被动红外）运动传感器和四位数码管制作一个 **客流计数器**。该装置会统计 PIR 传感器检测到运动的次数，并将计数显示在数码管上。这模拟了公共场所中此类计数器用于监测人流量的方式。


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
    *   - 8
        - :ref:`cpn_pir`
        - 1
        - |link_pir_buy|

**了解各器件**

* **人体红外传感器（PIR）**：通过测量视野内物体辐射的红外线（IR）来检测运动。检测到运动时，它会输出高电平信号。
* **四位数码管**：可显示 0000 到 9999 的数字。我们将使用移位寄存器，以更少的 GPIO 引脚控制显示。
* **74HC595 移位寄存器**：这是一个 8 位串入并出移位寄存器，带有输出锁存器。它让我们只需少量 GPIO 引脚就能控制多个输出。

**原理图**

|sch_passager_counter| 

* 本电路基于 :ref:`py_74hc_4dig`，并增加了一个 PIR 模块。
* 有人经过时，PIR 会发出约 2.8s 长的高电平信号。
* PIR 模块上有两个电位器：一个调节灵敏度，另一个调节探测距离。为了让 PIR 模块工作得更好，需要将两者都逆时针拧到底。

    |img_PIR_TTE|


**接线**


|wiring_passager_counter| 


**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 使用 PIR 传感器检测运动。
* 每次检测到运动时，计数器加一。
* 用当前计数更新四位数码管。
* 使用多路复用方式控制显示。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``7.4_passager_counter.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    from machine import Pin
    import utime

    # Define the PIR sensor pin
    pir_sensor = Pin(16, Pin.IN)

    # Initialize the counter
    count = 0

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

    # Interrupt handler for PIR sensor
    def pir_handler(pin):
        global count
        count += 1
        if count > 9999:
            count = 0

    # Set up PIR sensor interrupt
    pir_sensor.irq(trigger=Pin.IRQ_RISING, handler=pir_handler)

    # Main loop
    while True:
        # Continuously refresh the display
        display_number(count)

代码运行时，数码管应初始化并显示 0000。在 PIR 传感器前方走动，每次检测到运动时显示的计数应加一。如果计数达到 9999，将重置为 0000。

**代码解析**

#. 导入与引脚定义：

   * ``machine.Pin``：用于控制 GPIO 引脚。
   * ``utime``：用于计时功能。
   * 定义用于控制移位寄存器的 SDI、SRCLK 和 RCLK 引脚。
   * 在 GP16 上定义 ``pir_sensor``，作为 PIR 传感器的输入引脚。

#. 段码：

   * ``SEGMENT_CODES``：一个列表，包含在数码管上显示数字 0-9 的二进制编码。每个字节表示哪些段应当点亮。

   .. code-block:: python

        # 7-segment display segment codes for digits 0-9 (common cathode)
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

#. 计数器初始化：

   * ``count``：一个全局变量，用于记录检测到运动的次数。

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

#. PIR 中断处理函数：

   * ``pir_handler``：当 PIR 传感器检测到运动时，会自动调用该函数。
   * 将计数变量加一。
   * 如果计数超过 9999，则重置为 0。

   .. code-block:: python

        def pir_handler(pin):
            global count
            count += 1
            if count > 9999:
                count = 0

#. PIR 传感器中断设置：

   ``pir_sensor.irq``：设置中断，在 PIR 传感器出现上升沿信号（即检测到运动）时调用 ``pir_handler``。

   .. code-block:: python

        pir_sensor.irq(trigger=Pin.IRQ_RISING, handler=pir_handler)

#. 主循环：

   持续调用 ``display_number(count)``，用当前计数刷新显示。

   .. code-block:: python

        while True:
            display_number(count)

**故障排除**

* 显示问题：

  * 如果数码管显示的数字不正确，请检查段码和接线连接。
  * 确保移位寄存器连接正确，并且数据按正确顺序移出。

* PIR 传感器灵敏度：

  * PIR 传感器上可能有可调节的电位器，用于调节灵敏度和延时。
  * 调节这些电位器，可根据你的环境微调运动检测。
  * 请注意，PIR 传感器在检测到运动后可能有短暂延时，之后才能再次检测。

* 计数准确性：

  * 在人员频繁走动的环境中，计数可能会增长得很快。
  * 如有必要，可考虑添加逻辑对 PIR 传感器消抖，或限制计数频率。

**拓展与增强**

* 复位按键：

  添加一个连接到另一个 GPIO 引脚的按键，按下时将计数复位为零。

* 双向计数：

  使用两个合理布置的 PIR 传感器来检测移动方向（进入或离开），并相应地增加或减少计数。

* 数据记录：

  扩展程序以记录一段时间内的计数，可以将数据存储在 Pico 上，也可以发送到计算机进行分析。

* 改进显示：

  使用 LCD 显示屏显示更多信息，例如时间戳、总计数或提示信息。

* 网络连接：

  将 Pico 接入网络（使用 ESP8266 等 Wi-Fi 模块），把数据发送到服务器或云服务，实现远程监控。

**小结**

本课你学习了如何使用 Raspberry Pi Pico 2 W、PIR 运动传感器和四位数码管制作一个实用的客流计数器。本项目展示了微控制器如何与传感器和输出设备交互，实时采集并显示数据。

欢迎自行尝试修改代码和硬件，添加新功能或改进现有功能。本项目可以作为更复杂系统的基础，例如涉及数据分析、远程监控，或与其他传感器和设备集成的系统。


