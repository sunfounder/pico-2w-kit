.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_74hc_788bs:


5.4 在 8x8 LED 点阵上显示图形
===================================================================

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
        - :ref:`cpn_dot_matrix`
        - 1
        -
    *   - 6
        - :ref:`cpn_74hc595`
        - 2
        - |link_74hc595_buy|


**认识 8x8 LED 点阵**

8x8 LED 点阵由 64 个 LED 组成，排列成 8 行 8 列。每个 LED 都可以通过在其行和列上施加电压来单独控制。通过控制每一对行、列中的电流，我们就能控制每个 LED 显示字符或图案。

在本搭建中，我们将使用两个 74HC595 移位寄存器控制 LED 点阵的行和列，从而在只使用少量 GPIO 引脚的情况下有效扩展 Raspberry Pi Pico 2 的输出数量。

**原理图**

|sch_ledmatrix|

8x8 LED 点阵由两个 **74HC595** 移位寄存器控制：一个控制行，另一个控制列。这两个芯片共用 Pico 的 GPIO 引脚 **GP18**、**GP19** 和 **GP20**，大大节省了 Pico 的 I/O 端口。

Pico 每次输出一个 16 位二进制数。前 8 位发送到控制行的 74HC595，后 8 位发送到控制列的 74HC595。这样点阵就能显示特定的图案。

**Q7'（引脚 9）**：第一个 74HC595 的串行数据输出引脚，连接到第二个 74HC595 的 **DS（引脚 14）**，从而可以将多个 74HC595 芯片级联起来。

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

.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/5.4_8x8_pixel_graphics`` 路径下的 ``5.4_8x8_pixel_graphics.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: arduino

    const int STcp = 19;  // Pin connected to ST_CP (latch pin) of 74HC595
    const int SHcp = 20;  // Pin connected to SH_CP (clock pin) of 74HC595
    const int DS = 18;    // Pin connected to DS (data pin) of 74HC595

    // Data array representing the 'X' shape on an 8x8 LED matrix
    byte datArray[] = {0x7E, 0xBD, 0xDB, 0xE7, 0xE7, 0xDB, 0xBD, 0x7E};

    void setup() {
      // Set pins as outputs
      pinMode(STcp, OUTPUT);
      pinMode(SHcp, OUTPUT);
      pinMode(DS, OUTPUT);
    }

    void loop()
    {
      for(int num = 0; num <8; num++)
      {
        digitalWrite(STcp,LOW); //ground ST_CP and hold low for as long as you are transmitting
        shiftOut(DS,SHcp,MSBFIRST,datArray[num]);
        shiftOut(DS,SHcp,MSBFIRST,0x80>>num);
        //return the latch pin high to signal chip that it
        //no longer needs to listen for information
        digitalWrite(STcp,HIGH); //pull the ST_CPST_CP to save the data
      }
    }



上传代码后，LED 点阵应该通过点亮相应的 LED 显示一个“X”图案。如果看不到图案，请尝试调整时序或检查接线。

**代码解析**

#. 引脚定义：

   * ``STcp (ST_CP)``：用于在上升沿将移位后的数据锁存到输出寄存器。
   * ``SHcp (SH_CP)``：在每个上升沿将数据移入寄存器。
   * ``DS``：移位寄存器的串行数据输入。

   .. code-block:: arduino

      const int STcp = 19;  // Latch pin (ST_CP) of 74HC595
      const int SHcp = 20;  // Clock pin (SH_CP) of 74HC595
      const int DS = 18;    // Data pin (DS) of 74HC595

#. 数据数组（``datArray``）：

   * 每个元素代表 LED 点阵中的一行。
   * 十六进制值对应每一行中应该点亮（0）或熄灭（1）的 LED。
   * 该图案在整个点阵上形成对称的“X”形状。

   .. code-block:: arduino

      byte datArray[] = {0x7E, 0xBD, 0xDB, 0xE7, 0xE7, 0xDB, 0xBD, 0x7E};


#. Setup 函数：

   将控制引脚初始化为输出，以便与移位寄存器通信。

   .. code-block:: arduino

      void setup() {
        // Set pins as outputs
        pinMode(STcp, OUTPUT);
        pinMode(SHcp, OUTPUT);
        pinMode(DS, OUTPUT);
      }

#. Loop 函数：

   * ``num`` 的取值范围为 0 到 7，代表 LED 点阵的每一行。
   * ``0x80>>num`` 一次激活一行。
   * ``shiftOut()`` 将列数据和行数据发送到移位寄存器，从最高位（``MSBFIRST``）开始。
   * 通过翻转 ``STcp`` 将数据锁存到输出引脚。

   .. code-block:: arduino

      void loop()
      {
        for(int num = 0; num <8; num++)
        {
          digitalWrite(STcp,LOW); //ground ST_CP and hold low for as long as you are transmitting
          shiftOut(DS,SHcp,MSBFIRST,datArray[num]);
          shiftOut(DS,SHcp,MSBFIRST,0x80>>num);
          //return the latch pin high to signal chip that it
          //no longer needs to listen for information
          digitalWrite(STcp,HIGH); //pull the ST_CPST_CP to save the data
        }
      }

**故障排除**

* 点阵不亮：

  * 检查所有电源连接。
  * 确保移位寄存器与 Pico 连接正确。

* 图案不正确：

  * 仔细检查图案数组。
  * 确保行和列正确连接到移位寄存器。

* 显示闪烁或不稳定：

  * 调整循环中的延时值，在性能和显示稳定性之间取得平衡。
  * 确保电源稳定，并且足以供给所用 LED 的数量。


**拓展实验**

* 更改图案

  尝试将图案列表替换为以下数组，以显示不同的图形。将代码中的图案替换为 ``pattern_heart`` 或 ``pattern_smile``，即可看到不同的图像。

  .. code-block:: arduino

      // Heart shape pattern
      byte pattern_heart[] = {
        0xFF, // 11111111
        0x99, // 10011001
        0x00, // 00000000
        0x00, // 00000000
        0x00, // 00000000
        0x81, // 10000001
        0xC3, // 11000011
        0xE7  // 11100111
      };

      // Smile face pattern
      byte pattern_smile[] = {
        0xC3, // 11000011
        0xBD, // 10111101
        0x5A, // 01011010
        0x7E, // 01111110
        0x5A, // 01011010
        0x66, // 01100110
        0xBD, // 10111101
        0xC3  // 11000011
      };

* 让显示动起来

  创建多个图案并循环切换，即可形成动画：

  .. code-block:: arduino

      const int STcp = 19;  // Pin connected to ST_CP (latch pin) of 74HC595
      const int SHcp = 20;  // Pin connected to SH_CP (clock pin) of 74HC595
      const int DS = 18;    // Pin connected to DS (data pin) of 74HC595

      // Heart shape pattern
      byte pattern_heart[] = { 0xFF, 0x99, 0x00, 0x00, 0x00, 0x81, 0xC3, 0xE7 };

      // Smile face pattern
      byte pattern_smile[] = { 0xC3, 0xBD, 0x5A, 0x7E, 0x5A, 0x66, 0xBD, 0xC3 };

      void setup() {
        // Set pins as outputs
        pinMode(STcp, OUTPUT);
        pinMode(SHcp, OUTPUT);
        pinMode(DS, OUTPUT);
      }

      void latchData() {
        // Latch the shifted data to the output pins of the 74HC595
        digitalWrite(STcp, HIGH);  // Latch data
        digitalWrite(STcp, LOW);   // Prepare for the next data transmission
      }

      void displayPattern(byte pattern[]) {
        for (int repeat = 0; repeat < 500; repeat++) {  // Display the pattern for a certain duration
          for (int row = 0; row < 8; row++) {
            // Begin data transmission
            digitalWrite(STcp, LOW);  // Prepare to shift data

            // Shift out column data (pattern for the current row)
            shiftOut(DS, SHcp, MSBFIRST, pattern[row]);

            // Shift out row data (activating one row at a time)
            shiftOut(DS, SHcp, MSBFIRST, 1 << row);

            // Latch the data to display
            latchData();

            // Short delay for persistence of vision
            delay(1);
          }
        }
      }

      void loop() {
        // Continuously display patterns: heart and smiley face
        displayPattern(pattern_heart);  // Display the heart shape
        displayPattern(pattern_smile);  // Display the smiley face
      }

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 和两个 74HC595 移位寄存器控制 8x8 LED 点阵。借助移位寄存器，你可以用最少的 GPIO 占用高效管理多个 LED，从而实现更复杂、更具交互性的项目。理解了如何发送串行数据并将其锁存为并行输出，你就能在 LED 点阵上创建动态图案和图形。
