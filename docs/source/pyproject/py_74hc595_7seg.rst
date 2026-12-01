.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_74hc_7seg:

5.2 显示数字
========================

本节课我们将学习如何使用 **七段数码管**，配合 Raspberry Pi Pico 2 W 和 **74HC595 移位寄存器** 显示数字。七段数码管是一种常见的电子元件，用于在数字时钟、计算器和家电等设备中显示数字信息。

把 74HC595 移位寄存器与七段数码管结合，只需 Pico 上少数几个 GPIO 引脚就能控制所有段，从而为其他元件节省宝贵的 I/O 资源。

* :ref:`cpn_7_segment`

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
        - 1(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_7_segment`
        - 1
        - |link_7segment_buy|
    *   - 7
        - :ref:`cpn_74hc595`
        - 1
        - |link_74hc595_buy|

**认识七段数码管**

七段数码管由 7 颗按“8”字形排列的 LED（段）组成，用于显示 0 到 9 的数字。此外还有第八颗 LED 用于小数点。各段分别标记为 **a** 到 **g**，小数点标记为 **dp**。

各段的标记如下：

|img_7seg_cathode|

在 **共阴极** 七段数码管中，所有 LED 的阴极（负极）都连在一起接到公共地。


**原理图**

|sch_74hc_7seg|

这里的接线原理与 :ref:`py_74hc_led` 基本相同，唯一区别是 Q0-Q7 连接到七段数码管的 a ~ g 引脚。

.. list-table:: 接线图
    :widths: 15 25
    :header-rows: 1

    *   - :ref:`cpn_74hc595`
        - :ref:`cpn_led` 数码管
    *   - Q0
        - a
    *   - Q1
        - b
    *   - Q2
        - c
    *   - Q3
        - d
    *   - Q4
        - e
    *   - Q5
        - f
    *   - Q6
        - g
    *   - Q7
        - dp

**接线**

.. 1. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Insert 74HC595 across the middle gap into the breadboard.
.. #. Connect the GP0 pin of Pico 2 W to the DS pin (pin 14) of 74HC595 with a jumper wire.
.. #. Connect the GP1 pin of Pico 2 W to the STcp pin (12-pin) of 74HC595.
.. #. Connect the GP2 pin of Pico 2 W to the SHcp pin (pin 11) of 74HC595.
.. #. Connect the VCC pin (16 pin) and MR pin (10 pin) on the 74HC595 to the positive power bus.
.. #. Connect the GND pin (8-pin) and CE pin (13-pin) on the 74HC595 to the negative power bus.
.. #. Insert the LED Segment Display into the breadboard, and connect a 220Ω resistor in series with the GND pin to the negative power bus.
.. #. Follow the table below to connect the 74hc595 and LED Segment Display.

|wiring_74hc_7seg|



**编写代码**

让我们编写一个 MicroPython 程序，在七段数码管上显示 0 到 9 的数字。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``5.2_number_display.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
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
    SDI = machine.Pin(0, machine.Pin.OUT)   # Serial Data Input (DS)
    RCLK = machine.Pin(1, machine.Pin.OUT)  # Register Clock (STCP)
    SRCLK = machine.Pin(2, machine.Pin.OUT) # Shift Register Clock (SHCP)

    # Function to send data to 74HC595
    def shift_out(data):
        RCLK.low()
        for bit in range(7, -1, -1):
            SRCLK.low()
            bit_val = (data >> bit) & 0x01
            SDI.value(bit_val)
            SRCLK.high()
        RCLK.high()

    # Main loop to display numbers 0-9
    while True:
        for num in range(10):
            shift_out(SEGMENT_CODES[num])
            utime.sleep(0.5)

运行这段代码后，七段数码管将依次显示 0 到 9 的数字，每 0.5 秒变化一次。这会产生循环计数的效果，数字逐个递增，到达 9 之后显示回到 0 并不断重复。

**代码解析**

#. 导入模块：

   * ``machine``：提供对 GPIO 引脚和硬件功能的访问。
   * ``utime``：包含用于延时的与时间相关的函数。

#. 定义段码：

   每个条目对应显示一个数字需要点亮的段。为了便于阅读，这些值采用十六进制格式。
   
   .. code-block:: python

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

   假设七段数码管要显示数字“1”，我们需要给 b、c 写高电平，给 a、d、e、f、g 和 dg 写低电平。

   |img_1_segment|

   也就是说，需要写入二进制数“00000110”。为了便于阅读，我们使用十六进制写法“0x06”。


#. 初始化控制引脚：

   分配 Pico 的 GPIO 引脚来控制 74HC595。

   .. code-block:: python

      SDI = machine.Pin(0, machine.Pin.OUT)
      RCLK = machine.Pin(1, machine.Pin.OUT)
      SRCLK = machine.Pin(2, machine.Pin.OUT)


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

#. 显示数字的主循环：

   * 遍历 0 到 9 的数字。
   * 使用相应的段码调用 shift_out。
   * 在每个数字之间添加 0.5 秒的延时。

   .. code-block:: python

        while True:
            for num in range(10):
                shift_out(SEGMENT_CODES[num])
                utime.sleep(0.5)


**理解段码**

每个段码对应显示某个数字时需要点亮的段。各数字与段的对应关系如下：

* **0**：段 a、b、c、d、e、f（编码 0x3F）
* **1**：段 b、c（编码 0x06）
* **2**：段 a、b、g、e、d（编码 0x5B）
* **3**：段 a、b、c、d、g（编码 0x4F）
* **4**：段 b、c、f、g（编码 0x66）
* **5**：段 a、c、d、f、g（编码 0x6D）
* **6**：段 a、c、d、e、f、g（编码 0x7D）
* **7**：段 a、b、c（编码 0x07）
* **8**：段 a、b、c、d、e、f、g（编码 0x7F）
* **9**：段 a、b、c、d、f、g（编码 0x6F）

**拓展实验**

* 显示十六进制字符：

  扩展 ``SEGMENT_CODES`` 列表以包含字母 A-F，用于十六进制表示。例如，要显示 'A'，段码为 0x77。

* 创建计数器：

  修改代码以创建加法计数器或减法计数器。使用按键输入递增或递减显示的数字。

* 控制多个数码管：

  使用额外的 74HC595 移位寄存器控制多个七段数码管。实现多路复用，以最少的 GPIO 占用管理多个数码管。

**小结**

本课中，你学习了如何使用七段数码管配合 74HC595 移位寄存器，基于 Raspberry Pi Pico 2 W 显示数字。通过理解如何用二进制代码控制每一段，并利用移位寄存器，你可以在有限的 GPIO 引脚下高效地管理多个输出。

