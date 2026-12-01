.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_74hc_led:

5.1 使用 74HC595 移位寄存器
===========================================================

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
        - 购买链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件说明
        - 数量
        - 购买链接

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


|wiring_74hc_led|

**编写代码**

我们将编写一个程序，通过从 Pico 发送串行数据来控制连接到 74HC595 移位寄存器的 LED。LED 会依次逐个点亮。

.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/5.1_microchip_74hc595`` 路径下的 ``5.1_microchip_74hc595.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: arduino

  // Define the pins connected to the 74HC595
  const int DS = 0;   // GPIO 0 -> DS (Pin 14)
  const int SHCP = 1; // GPIO 1 -> SHCP (Pin 11)
  const int STCP = 2; // GPIO 2 -> STCP (Pin 12)

  // Array of binary patterns to control LEDs
  int datArray[] = {
    0b00000000, // All LEDs off
    0b00000001, // LED 0 on
    0b00000011, // LEDs 0 and 1 on
    0b00000111, // LEDs 0, 1, and 2 on
    0b00001111, // LEDs 0, 1, 2, and 3 on
    0b00011111, // LEDs 0 to 4 on
    0b00111111, // LEDs 0 to 5 on
    0b01111111, // LEDs 0 to 6 on
    0b11111111  // All LEDs on
  };

  void setup() {
    // Initialize the control pins as outputs
    pinMode(DS, OUTPUT);
    pinMode(SHCP, OUTPUT);
    pinMode(STCP, OUTPUT);
  }

  void loop() {
    // Iterate through each pattern in datArray
    for (int num = 0; num < 9; num++) {
      // Set STCP to LOW to prepare for data
      digitalWrite(STCP, LOW);

      // Shift out the data to the shift register
      shiftOut(DS, SHCP, MSBFIRST, datArray[num]);

      // Set STCP to HIGH to latch the data to the output pins
      digitalWrite(STCP, HIGH);

      delay(500); // Wait for half a second before the next pattern
    }

    // Turn off all LEDs after the sequence
    digitalWrite(STCP, LOW);
    shiftOut(DS, SHCP, MSBFIRST, 0b00000000);
    digitalWrite(STCP, HIGH);
    delay(500);
  }

上传代码后，连接到 74HC595 的 LED 会按照 ``datArray`` 中定义的模式依次逐个点亮。所有 LED 点亮后，它们会依次熄灭。

**代码解析**

#. 定义控制引脚：

   * ``DS (Data Serial Input)``：接收串行数据。
   * ``SHCP (Shift Register Clock Input)``：控制把数据移入寄存器。
   * ``STCP (Storage Register Clock Input)``：控制将数据锁存到输出引脚。

   .. code-block:: arduino

      const int DS = 0;   // GPIO 0 -> DS (Pin 14)
      const int SHCP = 1; // GPIO 1 -> SHCP (Pin 11)
      const int STCP = 2; // GPIO 2 -> STCP (Pin 12)

#. 创建数据模式：

   * 数组 ``datArray`` 保存不同的二进制模式，用于控制 LED。
   * 每一位代表一个 LED 的状态（1 表示点亮，0 表示熄灭）。

   .. code-block:: arduino

      int datArray[] = {
        0b00000000, // All LEDs off
        0b00000001, // LED 0 on
        0b00000011, // LEDs 0 and 1 on
        0b00000111, // LEDs 0, 1, and 2 on
        0b00001111, // LEDs 0, 1, 2, and 3 on
        0b00011111, // LEDs 0 to 4 on
        0b00111111, // LEDs 0 to 5 on
        0b01111111, // LEDs 0 to 6 on
        0b11111111  // All LEDs on
      };
  
#. Setup 函数：

   将 ``DS``、``SHCP`` 和 ``STCP`` 引脚设为输出，以便向移位寄存器发送数据。

   .. code-block:: arduino

      void setup() {
        // Initialize the control pins as outputs
        pinMode(DS, OUTPUT);
        pinMode(SHCP, OUTPUT);
        pinMode(STCP, OUTPUT);
      }

#. 循环函数：``for`` 循环依次遍历 ``datArray`` 数组中的每个模式。

   * 移出数据：

     * ``shiftOut`` 一次发送一位数据。
     * ``MSBFIRST`` 表示先发送最高位。

     .. code-block:: arduino

        shiftOut(DS, SHCP, MSBFIRST, datArray[num]);

   * 锁存数据：

     * 将 ``STCP`` 置为 ``LOW``，使移位寄存器准备好接收新数据。
     * 移出数据后，将 ``STCP`` 置为 ``HIGH`` 可将数据锁存到输出引脚，从而更新 LED 的状态。

     .. code-block:: arduino

        digitalWrite(STCP, LOW);
        // shiftOut(...)
        digitalWrite(STCP, HIGH);

   * 延时：
   
     ``delay(500);`` 在每个模式之间增加半秒的停顿，以便观察。

   * 关闭 LED：
     
     遍历完所有模式后，发送 0b00000000 关闭所有 LED。

     .. code-block:: arduino

        digitalWrite(STCP, LOW);
        shiftOut(DS, SHCP, MSBFIRST, 0b00000000);
        digitalWrite(STCP, HIGH);
        delay(500);

**故障排除**

* LED 都不亮：

  * 检查所有接线连接。
  * 确认 74HC595 已正确供电。
  * 确认 Pico 上的 GPIO 引脚与移位寄存器连接正确。

* LED 显示异常：

  * 仔细检查 ``datArray`` 中的二进制模式。
  * 确保电阻放置正确，以限制流过 LED 的电流。

**进一步探索**

* 控制其他设备：

  使用 74HC595 控制继电器、电机或其他大功率设备。

* 级联移位寄存器：

  将多个 74HC595 串联起来，用同样的三个 GPIO 引脚控制更多输出。

* 创建 LED 图案：

  通过修改 datArray 设计并实现更复杂的 LED 动画和图案。

* 与传感器集成：

  将移位寄存器与各种传感器结合，构建可响应、可交互的系统。

* 制作 LED 点阵显示屏：

  使用多个移位寄存器搭建更大的 LED 点阵，用于显示画面或广告牌。

**小结**

本课中，你学习了如何配合 Raspberry Pi Pico 使用 74HC595 移位寄存器，仅用三个 GPIO 引脚控制多个 LED。这项技术可以扩展数字输出的数量，让你无需额外的 GPIO 资源就能实现更复杂、更具交互性的项目。理解了如何发送串行数据并将其锁存为并行输出，你就能在电子项目中高效地管理多个执行器、显示屏或其他外设。
