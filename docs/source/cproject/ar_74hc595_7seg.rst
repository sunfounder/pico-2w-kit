.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_74hc_7seg:

5.2 显示数字
===========================================================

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

    *   - 74HC595
        - LED 数码管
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

|wiring_74hc_7seg|


**编写代码**

我们将编写一个程序，通过向 74HC595 移位寄存器发送串行数据来控制七段数码管。数码管将依次循环显示 0 到 9。

.. note::

    * 可以打开 ``pico-2w-kit-main/arduino/5.2_number_display`` 路径下的文件 ``5.2_number_display.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。

.. code-block:: arduino

    // Define the pins connected to the 74HC595
    const int DS = 0;    // GPIO 0 -> DS (Pin 14)
    const int SHCP = 1;  // GPIO 1 -> SHCP (Pin 11)
    const int STCP = 2;  // GPIO 2 -> STCP (Pin 12)

    // Array of hexadecimal codes for digits 0-9 on a common cathode 7-segment display
    const byte numArray[] = {
      0x3F, // 0: 00111111
      0x06, // 1: 00000110
      0x5B, // 2: 01011011
      0x4F, // 3: 01001111
      0x66, // 4: 01100110
      0x6D, // 5: 01101101
      0x7D, // 6: 01111101
      0x07, // 7: 00000111
      0x7F, // 8: 01111111
      0x6F  // 9: 01101111
    };

    void setup() {
      // Initialize the control pins as outputs
      pinMode(DS, OUTPUT);
      pinMode(SHCP, OUTPUT);
      pinMode(STCP, OUTPUT);
    }

    void loop() {
      // Iterate through each number 0-9
      for (int num = 0; num < 10; num++) {
        // Set STCP to LOW to prepare for data
        digitalWrite(STCP, LOW);

        // Shift out the data to the shift register
        shiftOut(DS, SHCP, MSBFIRST, numArray[num]);

        // Set STCP to HIGH to latch the data to the output pins
        digitalWrite(STCP, HIGH);

        delay(1000); // Wait for one second before displaying the next number
      }

      // Turn off all segments after displaying 0-9
      digitalWrite(STCP, LOW);
      shiftOut(DS, SHCP, MSBFIRST, 0x00);
      digitalWrite(STCP, HIGH);
      delay(1000);
    }

上传代码后，数码管应循环显示 0 到 9，每个数字显示一秒。显示到 9 之后，所有段熄灭一秒，然后重新开始循环。

**代码解析**

#. 定义控制引脚：

   * ``DS (Data Serial Input)``：接收要移入寄存器的串行数据。
   * ``SHCP (Shift Register Clock Input)``：控制把数据移入寄存器。
   * ``STCP (Storage Register Clock Input)``：控制把移位寄存器中的数据锁存到输出引脚。

   .. code-block:: arduino

        const int DS = 0;    // GPIO 0 -> DS (Pin 14)
        const int SHCP = 2;  // GPIO 2 -> SHCP (Pin 11)
        const int STCP = 1;  // GPIO 1 -> STCP (Pin 12)

#. 创建数据模式：

   * ``numArray``：一个数组，保存用于在共阴极七段数码管上显示 0-9 的十六进制编码。
   * 每个十六进制值对应显示某个数字时需要点亮的段。

   .. code-block:: arduino

        const byte numArray[] = {
          0x3F, // 0: 00111111
          0x06, // 1: 00000110
          0x5B, // 2: 01011011
          0x4F, // 3: 01001111
          0x66, // 4: 01100110
          0x6D, // 5: 01101101
          0x7D, // 6: 01111101
          0x07, // 7: 00000111
          0x7F, // 8: 01111111
          0x6F  // 9: 01101111
        };

   假设七段数码管要显示数字“1”，我们需要给 b、c 写高电平，给 a、d、e、f、g 和 dg 写低电平。

   |img_1_segment|

   也就是说，需要写入二进制数“00000110”。为了便于阅读，我们使用十六进制写法“0x06”。

#. Setup 函数：

   将 ``DS``、``SHCP`` 和 ``STCP`` 引脚设为输出，以便向移位寄存器发送数据。

   .. code-block:: arduino

        void setup() {
          // Initialize the control pins as outputs
          pinMode(DS, OUTPUT);
          pinMode(SHCP, OUTPUT);
          pinMode(STCP, OUTPUT);
        }

#. Loop 函数：``for`` 循环依次遍历 ``numArray`` 数组中的每个模式。

   * 移出数据：

     * ``shiftOut`` 一次发送一位数据。
     * ``MSBFIRST`` 表示先发送最高位。

     .. code-block:: arduino

        shiftOut(DS, SHCP, MSBFIRST, numArray[num]);

   * 锁存数据：

     * 将 ``STCP`` 置为 ``LOW``，使移位寄存器准备好接收新数据。
     * 移出数据后，将 ``STCP`` 置为 ``HIGH``，把数据锁存到输出引脚，更新七段数码管的显示。

     .. code-block:: arduino

        digitalWrite(STCP, LOW);
        // shiftOut(...)
        digitalWrite(STCP, HIGH);

   * ``delay(500);`` 在每个模式之间加入半秒停顿，便于观察。

   * 关闭所有段：显示完 0-9 后，代码发送 0x00 关闭所有段。数码管熄灭一秒，然后循环重复。

     .. code-block:: arduino

        digitalWrite(STCP, LOW);
        shiftOut(DS, SHCP, MSBFIRST, 0x00);
        digitalWrite(STCP, HIGH);
        delay(1000);

**故障排除**

* 不显示数字：

  * 检查所有接线连接。
  * 确认 74HC595 已正确供电。
  * 确认 Pico 上的 GPIO 引脚与移位寄存器连接正确。
  * 确认七段数码管连接正确，且每一段都经过电阻连接。

* 显示的数字不正确：

  * 仔细核对 numArray 中的十六进制编码。
  * 确认移位寄存器的输出已正确连接到对应的段。

* 显示闪烁或不稳定：

  * 检查电源连接是否稳定。
  * 确认电阻已正确连接，以限制每一段的电流。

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

**进一步探索**

* 控制多个七段数码管：

  级联多个 74HC595 移位寄存器来控制更多七段数码管，实现多位显示。

* 实现 LED 动画：

  通过修改发送到移位寄存器的数据模式，创建动态动画或滚动文字。

* 与传感器集成：

  将七段数码管与传感器（例如温度传感器、光线传感器）结合，实时显示数据。

* 制作数字时钟：

  使用多个七段数码管和实时时钟模块，制作一个可用的数字时钟。

* 添加小数点和指示符：

  利用小数点（dp）和额外的指示符（例如冒号）实现更复杂的显示。


**小结**

本课中，你学习了如何配合 Raspberry Pi Pico 使用 74HC595 移位寄存器控制七段数码管。通过向移位寄存器发送串行数据，你只需少量 GPIO 引脚就能高效地管理多路输出。这项技术不仅能节省宝贵的 I/O 资源，还为你扩展项目（增加更多 LED、显示屏或其他外设）提供了可能。
