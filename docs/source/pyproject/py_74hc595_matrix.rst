.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_74hc_788bs:

5.4 8x8 像素图形
=============================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 和两个 **74HC595 移位寄存器** 控制 **8x8 LED 点阵**。我们将通过控制点阵上的单个 LED 来显示图案和简单的图形。

* :ref:`cpn_dot_matrix`
* :ref:`cpn_74hc595`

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
        - :ref:`cpn_dot_matrix`
        - 1
        -
    *   - 6
        - :ref:`cpn_74hc595`
        - 2
        - |link_74hc595_buy|

**认识 8x8 LED 点阵**

8x8 LED 点阵由两个 **74HC595** 移位寄存器控制：一个控制行，另一个控制列。这两个芯片共用 Pico 的 GPIO 引脚 **GP18**、**GP19** 和 **GP20**，大大节省了 Pico 的 I/O 端口。

Pico 每次输出一个 16 位二进制数。前 8 位发送到控制行的 74HC595，后 8 位发送到控制列的 74HC595。这样点阵就能显示特定的图案。

**Q7'（引脚 9）**：第一个 74HC595 的串行数据输出引脚，连接到第二个 74HC595 的 **DS（引脚 14）**，从而可以将多个 74HC595 芯片级联起来。

**原理图**

|sch_ledmatrix|

8x8 点阵由两片 **74HC595** 芯片控制，一片控制行，一片控制列，而这两片芯片共用 G18~G20，可以大大节省 Pico 2 W 板的 I/O 端口。

Pico 2 W 需要一次输出一个 16 位二进制数，前 8 位发送给控制行的 74HC595，后 8 位发送给控制列的 75HC595，这样点阵就能显示特定的图案。

Q7'：级联输出引脚，连接到另一片 74HC595 的 DS，用于将多片 74HC595 级联。

**接线**

搭建电路可能比较复杂，让我们一步一步来。

**步骤 1：** 首先，将 Pico 2 W、LED 点阵和两个 74HC595 芯片插入面包板。将 Pico 2 W 的 3.3V 和 GND 接到面包板两侧的孔上，然后把两个 74HC595 芯片的引脚 16 和 10 接到 VCC，引脚 13 和引脚 8 接到 GND。

.. note::
   在上面的 Fritzing 图中，带标签的一侧位于下方。

|wiring_ledmatrix_4|

**步骤 2：** 将两个 74HC595 的引脚 11 连在一起，然后接到 GP20；再把两个芯片的引脚 12 连在一起，接到 GP19；接着，将左侧 74HC595 的引脚 14 接到 GP18，引脚 9 接到第二个 74HC595 的引脚 14。

|wiring_ledmatrix_3|

**步骤 3：** 右侧的 74HC595 用于控制 LED 点阵的列。映射关系见下表。因此，74HC595 的 Q0-Q7 引脚分别对应引脚 13、3、4、10、6、11、15 和 16。

.. list-table::
    :header-rows: 1

    *   - 74HC595
        - Q0
        - Q1
        - Q2
        - Q3
        - Q4
        - Q5
        - Q6
        - Q7
    *   - LED 点阵
        - 13
        - 3
        - 4
        - 10
        - 6
        - 11
        - 15
        - 16

|wiring_ledmatrix_2|

**步骤 4：** 现在连接 LED 点阵的行（ROW）。左侧的 74HC595 控制 LED 点阵的行，映射关系见下表。可以看到，左侧 74HC595 的 Q0-Q7 分别对应引脚 9、14、8、12、1、7、2 和 5。

.. list-table::
    :header-rows: 1

    *   - 74HC595
        - Q0
        - Q1
        - Q2
        - Q3
        - Q4
        - Q5
        - Q6
        - Q7
    *   - LED 点阵
        - 9
        - 14
        - 8
        - 12
        - 1
        - 7
        - 2
        - 5

|wiring_ledmatrix_1|

**编写代码**

我们将编写一个 MicroPython 程序在 LED 点阵上显示图案。

.. note::

    * 打开 ``5.4_8x8_pixel_graphics.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。


.. code-block:: python

    import machine
    import time

    # Define the pins connected to the 74HC595 shift register
    sdi = machine.Pin(18, machine.Pin.OUT)   # Serial Data Input
    rclk = machine.Pin(19, machine.Pin.OUT)  # Storage Register Clock (RCLK)
    srclk = machine.Pin(20, machine.Pin.OUT) # Shift Register Clock (SRCLK)

    # Define the glyph data for the letter 'X' with lit pixels and background off
    glyph = [0x7E, 0xBD, 0xDB, 0xE7, 0xE7, 0xDB, 0xBD, 0x7E]

    def hc595_in(dat):
        """
        Shifts 8 bits of data into the 74HC595 shift register.
        """
        for bit in range(7, -1, -1):
            srclk.low()
            sdi.value((dat >> bit) & 1)  # Output data bit by bit
            srclk.high()
            time.sleep_us(1)  # Short delay to ensure proper timing

    def hc595_out():
        """
        Latches the data from the shift register to the storage register,
        updating the outputs.
        """
        rclk.high()
        rclk.low()

    while True:
        for i in range(8):
            hc595_in(glyph[i])       # Send the column data for the current row
            hc595_in(1 << i)         # Activate the current row
            hc595_out()              # Update the display
            time.sleep_ms(1)         # Delay for visual persistence



运行这段代码后，8x8 LED 点阵将显示一个 “X” 形状，LED 点亮后在点阵上形成字母 “X” 的图案。

**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件相关功能的访问，例如控制 GPIO 引脚。
   * ``time``：用于添加延时以控制时序。

#. 定义引脚：

   * ``sdi``：向移位寄存器发送串行数据。
   * ``rclk``：将移位后的数据锁存到输出引脚。
   * ``srclk``：在每个上升沿将数据移入寄存器。

#. 定义 “X” 的字形：

   * 每个元素代表 LED 点阵中的一行。
   * 十六进制值对应每一行中应该点亮（0）或熄灭（1）的 LED。
   * 该图案在整个点阵上形成对称的“X”形状。

   .. code-block:: python

        glyph = [0x7E, 0xBD, 0xDB, 0xE7, 0xE7, 0xDB, 0xBD, 0x7E]

#. 函数 ``hc595_in(dat)``：

   * 该函数将 8 位数据（``dat``）串行发送到移位寄存器。
   * 它从最高有效位遍历到最低有效位。
   * 翻转 ``srclk`` 引脚，将每一位数据移入寄存器。
   * ``sdi`` 引脚根据当前位将数据线置为高电平或低电平。


   .. code-block:: python

        def hc595_in(dat):
            """
            Shifts 8 bits of data into the 74HC595 shift register.
            """
            for bit in range(7, -1, -1):
                srclk.low()
                sdi.value((dat >> bit) & 1)  # Output data bit by bit
                srclk.high()
                time.sleep_us(1)  # Short delay to ensure proper timing


#. 函数 ``hc595_out()``：

   * 该函数将移位寄存器中的数据锁存到输出寄存器。
   * ``rclk`` 引脚上的上升沿将数据传送到输出引脚，从而更新 LED。

   .. code-block:: python

        def hc595_out():

            rclk.high()
            rclk.low()

#. 主循环：

   * 循环不断刷新显示，形成字母 “X” 的稳定图像。
   * ``for`` 循环遍历从 0 到 7 的每个行索引。
   * ``hc595_in(1 << i)`` 通过将单个位置为高电平，一次激活一行。
   * ``hc595_in(glyph[i])`` 发送当前行的列数据，决定该行中哪些 LED 应该点亮。
   * ``hc595_out()`` 锁存数据，更新 LED 点阵显示。
   * ``time.sleep_ms(1)`` 提供短暂延时，确保每一行显示的时间足够长，以便人眼能够感知。
   * 这种快速扫描营造出整个 “X” 同时显示的效果。

   .. code-block:: python

        while True:
            for i in range(8):
                hc595_in(glyph[i])       # Send the column data for the current row
                hc595_in(1 << i)         # Activate the current row
                hc595_out()              # Update the display
                time.sleep_ms(1)         # Delay for visual persistence


**拓展实验**

* 更改图案

  尝试将图案列表替换为以下数组，以显示不同的图形。将代码中的图案替换为 ``pattern_heart`` 或 ``pattern_smile``，即可看到不同的图像。

  .. code-block:: python

        # Heart shape
        pattern_heart = [
            0b11111111,
            0b10011001,
            0b00000000,
            0b00000000,
            0b00000000,
            0b10000001,
            0b11000011,
            0b11100111
        ]

        # Smile face
        pattern_smile = [
            0b11000011,  # Row 0
            0b10111101,  # Row 1
            0b01011010,  # Row 2
            0b01111110,  # Row 3
            0b01011010,  # Row 4
            0b01100110,  # Row 5
            0b10111101,  # Row 6
            0b11000011   # Row 7
        ]


* 让显示动起来

  创建多个图案并循环切换，即可形成动画：

  .. code-block:: python

        import machine
        import time

        # Define pins connected to the 74HC595 shift registers
        sdi = machine.Pin(18, machine.Pin.OUT)   # Serial Data Input
        rclk = machine.Pin(19, machine.Pin.OUT)  # Register Clock (Latch)
        srclk = machine.Pin(20, machine.Pin.OUT) # Shift Register Clock

        # Heart shape
        pattern_heart = [
            0b11111111,
            0b10011001,
            0b00000000,
            0b00000000,
            0b00000000,
            0b10000001,
            0b11000011,
            0b11100111
        ]

        # Smile face
        pattern_smile = [
            0b11000011,  # Row 0
            0b10111101,  # Row 1
            0b01011010,  # Row 2
            0b01111110,  # Row 3
            0b01011010,  # Row 4
            0b01100110,  # Row 5
            0b10111101,  # Row 6
            0b11000011   # Row 7
        ]

        def hc595_in(dat):
            """
            Shift 8 bits of data into the 74HC595 shift register.
            """
            for bit in range(7, -1, -1):
                srclk.low()                            # Prepare to shift data
                sdi.value((dat >> bit) & 1)            # Set data bit
                srclk.high()                           # Shift data bit into register
                time.sleep_us(1)                       # Short delay for timing

        def hc595_out():
            """
            Latch the shifted data to the output pins of the 74HC595.
            """
            rclk.high()                               # Latch data (rising edge)
            rclk.low()                                # Prepare for next data

        def display_pattern(pattern):
            """
            Display a given 8x8 pattern on the LED matrix.
            """
            for _ in range(500):                      # Display the pattern for a certain duration
                for i in range(8):
                    hc595_in(pattern[i])              # Send column data for current row
                    hc595_in(1 << i)                  # Activate current row
                    hc595_out()                       # Update the output
                    time.sleep_ms(1)                  # Short delay for persistence

        while True:
            display_pattern(pattern_heart)            # Display the heart shape
            display_pattern(pattern_smile)            # Display the smiley face

* 设计你自己的图案

  每个字节代表一行；设置为 0 的位会点亮该列对应的 LED。通过定义自己的图案列表来创建自定义图案。

**小结**

在本课中，你学习了如何使用 Raspberry Pi Pico 2 W 和两片 74HC595 移位寄存器控制 8x8 LED 点阵。理解了如何操作位以及如何使用移位寄存器，你就可以在 LED 点阵上显示图案和图形。