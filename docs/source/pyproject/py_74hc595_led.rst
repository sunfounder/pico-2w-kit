.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_74hc_led:

5.1 使用 74HC595 移位寄存器
=======================================

本课中，我们将学习如何使用 **74HC595 移位寄存器**，仅用 Raspberry Pi Pico 2 W 上少量 GPIO 引脚控制多个 LED。74HC595 是一款集成电路（IC），可以通过串行输入扩展数字输出的数量。当你需要控制很多输出但可用 GPIO 引脚有限时，这非常有用。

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
        - :ref:`cpn_resistor`
        - 8(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led`
        - 8
        - |link_led_buy|
    *   - 7
        - :ref:`cpn_74hc595`
        - 1
        - |link_74hc595_buy|

**认识 74HC595 移位寄存器**

**74HC595** 是一款带输出锁存器的 8 位串入并出移位寄存器。它能够接收串行数据输入并将其转换为并行输出，因此你只需使用 Pico 的 3 个 GPIO 引脚就能控制 8 路输出。

**74HC595 的关键引脚：**

|img_74jc595_pin|

* **DS（引脚 14）**：串行数据输入
* **SHCP（引脚 11）**：移位寄存器时钟输入
* **STCP（引脚 12）**：存储寄存器时钟输入（锁存引脚）
* **OE（引脚 13）**：输出使能（低电平有效，接 GND）
* **MR（引脚 10）**：主复位（低电平有效，接 3.3V）
* **Q0-Q7（引脚 15、1-7）**：并行输出
* **VCC（引脚 16）**：接 3.3V
* **GND（引脚 8）**：接 GND

**原理图**

|sch_74hc_led|



**接线**

.. The 74HC595 is a 16-pin IC with a semi-circular notch on one side (usually the left side of the label). With the notch facing upwards, its pins are shown in the diagram below.


.. Refer to the figure below to build the circuit.


|wiring_74hc_led|

.. 1. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Insert 74HC595 across the middle gap into the breadboard.
.. #. Connect the GP0 pin of Pico 2 W to the DS pin (pin 14) of 74HC595 with a jumper wire.
.. #. Connect the GP1 pin of Pico 2 W to the STcp pin (12-pin) of 74HC595.
.. #. Connect the GP2 pin of Pico 2 W to the SHcp pin (pin 11) of 74HC595.
.. #. Connect the VCC pin (16 pin) and MR pin (10 pin) on the 74HC595 to the positive power bus.
.. #. Connect the GND pin (8-pin) and CE pin (13-pin) on the 74HC595 to the negative power bus.
.. #. Insert 8 LEDs on the breadboard, and their anode leads are respectively connected to the Q0~Q1 pins (15, 1, 2, 3, 4, 5, 6, 7) of 74HC595.
.. #. Connect the cathode leads of the LEDs with a 220Ω resistor in series to the negative power bus.



**编写代码**

现在，让我们编写一个 MicroPython 程序，通过 74HC595 移位寄存器控制 LED。

.. note::

    * 打开 ``5.1_microchip_74hc595.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

    

.. code-block:: python

    import machine
    import utime

    # Define the pins connected to the 74HC595
    SDI = machine.Pin(0, machine.Pin.OUT)   # Serial Data Input (DS)
    RCLK = machine.Pin(1, machine.Pin.OUT)  # Register Clock (STCP)
    SRCLK = machine.Pin(2, machine.Pin.OUT) # Shift Register Clock (SHCP)

    # Function to send data to 74HC595
    def shift_out(data):
        for bit in range(8):
            # Extract the highest bit and send it first
            bit_val = (data & 0x80) >> 7
            SDI.value(bit_val)
            # Pulse the Shift Register Clock
            SRCLK.high()
            utime.sleep_us(1)
            SRCLK.low()
            utime.sleep_us(1)
            # Shift data left by 1 for the next bit
            data = data << 1
        # Pulse the Register Clock to latch the data
        RCLK.high()
        utime.sleep_us(1)
        RCLK.low()
        utime.sleep_us(1)

    # Main loop to demonstrate shifting patterns
    while True:
        # Light up LEDs one by one from Q0 to Q7
        for i in range(8):
            data = 1 << i
            shift_out(data)
            utime.sleep(0.2)
        # Light up LEDs one by one from Q7 to Q0
        for i in range(7, -1, -1):
            data = 1 << i
            shift_out(data)
            utime.sleep(0.2)
        # Create a moving bar effect
        for i in range(9):
            data = (1 << i) - 1
            shift_out(data)
            utime.sleep(0.2)
        # Turn off all LEDs
        shift_out(0x00)
        utime.sleep(0.5)

运行代码后，连接到 74HC595 移位寄存器的 LED 将显示动态灯光图案：

* **第一段序列**：LED 从左到右依次点亮。每个 LED 依次亮起，形成灯光在整行中移动的效果。
* **第二段序列**：LED 从右到左依次点亮，改变灯光移动的方向。
* **第三段序列**：LED 形成逐渐增长的光柱效果，LED 从左到右累积点亮，直到所有 LED 全部点亮。
* **最后一步**：所有 LED 短暂熄灭，然后整个序列重复。

这样就能呈现出灯光来回移动、光柱逐渐增长并持续循环的醒目效果。

**代码解析**

#. 导入模块：

   * ``machine``：提供对 GPIO 引脚的控制。
   * ``utime``：包含与时间相关的函数。

#. 定义控制引脚：

   我们定义了连接到 74HC595 的 GPIO 引脚。

   .. code-block:: python

      SDI = machine.Pin(0, machine.Pin.OUT)   # Data Input
      RCLK = machine.Pin(1, machine.Pin.OUT)  # Latch Clock
      SRCLK = machine.Pin(2, machine.Pin.OUT) # Shift Clock

#. 移位输出函数：

   * 该函数向移位寄存器发送 8 位数据。
   * 它先发送最高有效位（MSB）。
   * 脉冲触发移位寄存器时钟（SRCLK），以移入每一位数据。
   * 所有位都移入后，脉冲触发寄存器时钟（RCLK），将数据锁存到输出端。

   .. code-block:: python

      def shift_out(data):
          for bit in range(8):
              bit_val = (data & 0x80) >> 7
              SDI.value(bit_val)
              SRCLK.high()
              utime.sleep_us(1)
              SRCLK.low()
              utime.sleep_us(1)
              data = data << 1
          RCLK.high()
          utime.sleep_us(1)
          RCLK.low()
          utime.sleep_us(1)
    
#. 主循环：

   * 从 Q0 到 Q7 逐个点亮每个 LED。

   .. code-block:: python

      for i in range(8):
          data = 1 << i
          shift_out(data)
          utime.sleep(0.2)


   * 从 Q7 到 Q0 逐个点亮每个 LED。

   .. code-block:: python

      for i in range(7, -1, -1):
          data = 1 << i
          shift_out(data)
          utime.sleep(0.2)

   * 逐渐点亮 LED，形成从 Q0 到 Q7 逐段增长的光柱。

   .. code-block:: python

      for i in range(9):
          data = (1 << i) - 1
          shift_out(data)
          utime.sleep(0.2)

   * 发送 0x00 关闭所有 LED。

   .. code-block:: python

     shift_out(0x00)
     utime.sleep(0.5)

**拓展实验**

* 创建自定义图案：

  修改发送的数据以创建不同的 LED 图案。例如，要交替点亮 LED：
 
  .. code-block:: python

    shift_out(0b10101010)

* 控制更多 LED：

  将多个 74HC595 芯片串联以控制更多输出。将第一个芯片的 Q7'（引脚 9）连接到第二个芯片的 DS（引脚 14）。

* 与传感器结合：

  使用传感器或按键的输入来动态改变 LED 图案。

**小结**

在本课中，你学习了如何使用 74HC595 移位寄存器扩展 Raspberry Pi Pico 2 W 的输出能力。当你需要用有限的 GPIO 引脚控制大量输出时，这项技术非常有用。

