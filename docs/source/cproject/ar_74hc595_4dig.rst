.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_74hc_4dig:

5.3 用四位数码管制作计时器
==============================================================

本节课我们将学习如何使用 Raspberry Pi Pico 2 W 和 **四位数码管** 制作一个简单的时间计数器。数码管每秒加一，以秒为单位显示已经过的时间。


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

这里的接线原理与 :ref:`ar_74hc_led` 基本相同，唯一区别是 Q0-Q7 连接到四位数码管的 a ~ g 引脚。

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

.. note::

    * 可以打开 ``pico-2w-kit-main/arduino/5.3_time_counter`` 路径下的文件 ``5.3_time_counter.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: arduino

    // Define the connection pins for the shift register
    #define DATA_PIN 18   // DS (Serial Data Input)
    #define LATCH_PIN 19  // STCP (Storage Register Clock)
    #define CLOCK_PIN 20  // SHCP (Shift Register Clock)

    // Define the digit control pins for the 4-digit 7-segment display
    const int digitPins[4] = { 10, 11, 12, 13 };  // DIG1, DIG2, DIG3, DIG4

    // Segment byte maps for numbers 0-9
    const byte digitCodes[10] = {
      // Pgfedcba
      0b00111111,  // 0
      0b00000110,  // 1
      0b01011011,  // 2
      0b01001111,  // 3
      0b01100110,  // 4
      0b01101101,  // 5
      0b01111101,  // 6
      0b00000111,  // 7
      0b01111111,  // 8
      0b01101111   // 9
    };

    unsigned long previousMillis = 0;  // Stores the last time the display was updated
    unsigned int counter = 0;          // Counter value

    void setup() {
      // Initialize the shift register pins
      pinMode(DATA_PIN, OUTPUT);
      pinMode(LATCH_PIN, OUTPUT);
      pinMode(CLOCK_PIN, OUTPUT);

      // Initialize the digit control pins
      for (int i = 0; i < 4; i++) {
        pinMode(digitPins[i], OUTPUT);
        digitalWrite(digitPins[i], HIGH);  // Turn off all digits
      }
    }

    void loop() {
      unsigned long currentMillis = millis();

      // Update the counter every 1000 milliseconds (1 second)
      if (currentMillis - previousMillis >= 1000) {
        previousMillis = currentMillis;
        counter++;  // Increment the counter
        if (counter > 9999) {
          counter = 0;  // Reset counter after 9999
        }
      }

      // Display the counter value
      displayNumber(counter);
    }

    void displayNumber(int num) {
      // Break the number into digits
      int digits[4];
      digits[0] = num / 1000;        // Thousands
      digits[1] = (num / 100) % 10;  // Hundreds
      digits[2] = (num / 10) % 10;   // Tens
      digits[3] = num % 10;          // Units

      // Display each digit
      for (int i = 0; i < 4; i++) {
        digitalWrite(digitPins[i], LOW);  // Activate digit
        shiftOutDigit(digitCodes[digits[i]]);
        delay(5);                          // Small delay for multiplexing
        digitalWrite(digitPins[i], HIGH);  // Deactivate digit
      }
    }

    void shiftOutDigit(byte data) {
      // Send data to the shift register
      digitalWrite(LATCH_PIN, LOW);
      shiftOut(DATA_PIN, CLOCK_PIN, MSBFIRST, data);
      digitalWrite(LATCH_PIN, HIGH);
    }

上传代码后，四位数码管应从 0000 开始向上计数，每秒加 1，依次显示 0000、0001、0002、……、9999，然后复位为 0000。

**代码解析**

#. 定义控制引脚：

   * ``DATA_PIN (DS)``：接收要移入 74HC595 的串行数据。
   * ``LATCH_PIN (STCP)``：控制把移位寄存器中的数据锁存到输出引脚。
   * ``CLOCK_PIN (SHCP)``：控制把数据移入移位寄存器。

   .. code-block:: arduino

      #define DATA_PIN   18  // DS (Serial Data Input)
      #define LATCH_PIN  19  // STCP (Storage Register Clock)
      #define CLOCK_PIN  20  // SHCP (Shift Register Clock)
  
#. 定义数位控制引脚：

   * 每个数字的共阴极都连接到单独的 GPIO 引脚。
   * 将某一位的数位引脚置为 LOW 会激活该位，置为 HIGH 则关闭该位。

   .. code-block:: arduino

      const int digitPins[4] = {10, 11, 12, 13}; // DIG1, DIG2, DIG3, DIG4
  
#. 创建段字节映射表：

   * 每个字节表示在共阴极七段数码管上显示 0 到 9 时需要点亮的段。
   * 各位对应 a 到 g 段以及 dp 段：

   .. code-block:: arduino

      const byte digitCodes[10] = {
        0b00111111, // 0
        0b00000110, // 1
        0b01011011, // 2
        0b01001111, // 3
        0b01100110, // 4
        0b01101101, // 5
        0b01111101, // 6
        0b00000111, // 7
        0b01111111, // 8
        0b01101111  // 9
      };

#. Setup 函数：

   * 将 ``DATA_PIN``、``LATCH_PIN`` 和 ``CLOCK_PIN`` 设为输出。
   * 将所有数位控制引脚设为 ``HIGH``，使启动时所有数位都关闭。

   .. code-block:: arduino

      void setup() {
        // Initialize the shift register pins
        pinMode(DATA_PIN, OUTPUT);
        pinMode(LATCH_PIN, OUTPUT);
        pinMode(CLOCK_PIN, OUTPUT);

        // Initialize the digit control pins
        for (int i = 0; i < 4; i++) {
          pinMode(digitPins[i], OUTPUT);
          digitalWrite(digitPins[i], HIGH); // Turn off all digits initially
        }
      }

#. Loop 函数：

   * 使用 ``millis()`` 函数跟踪已经过的时间，且不会阻塞程序。
   * 每秒将 ``counter`` 加 1，达到 9999 后复位。

   .. code-block:: arduino

      void loop() {
        unsigned long currentMillis = millis();

        // Update the counter every 1000 milliseconds (1 second)
        if (currentMillis - previousMillis >= 1000) {
          previousMillis = currentMillis;
          counter++; // Increment the counter
          if (counter > 9999) {
            counter = 0; // Reset counter after 9999
          }
        }

        // Display the counter value
        displayNumber(counter);
      }

#. 显示数字：

   * 把 ``counter`` 的值拆分为千位、百位、十位和个位。
   * 依次激活每一位，发送对应的段数据，然后关闭该位。
   * 数位之间快速循环，造成所有数字同时点亮的错觉。

   .. code-block:: arduino

      void displayNumber(int num) {
        // Break the number into individual digits
        int digits[4];
        digits[0] = num / 1000;         // Thousands
        digits[1] = (num / 100) % 10;   // Hundreds
        digits[2] = (num / 10) % 10;    // Tens
        digits[3] = num % 10;           // Units

        // Display each digit one by one
        for (int i = 0; i < 4; i++) {
          digitalWrite(digitPins[i], LOW); // Activate current digit

          // Shift out the segment data for the current digit
          shiftOutDigit(digitCodes[digits[i]]);

          delay(5);                        // Small delay for multiplexing
          digitalWrite(digitPins[i], HIGH); // Deactivate current digit
        }
      }

#. 移出段数据：

   * 把段数据发送到 74HC595 移位寄存器。
   * ``shiftOut()`` 一次发送一位数据，从最高位开始（``MSBFIRST``）。
   * 通过翻转 ``LATCH_PIN`` 把数据锁存到输出引脚。

   .. code-block:: arduino

      void shiftOutDigit(byte data) {
        // Send data to the shift register
        digitalWrite(LATCH_PIN, LOW);
        shiftOut(DATA_PIN, CLOCK_PIN, MSBFIRST, data);
        digitalWrite(LATCH_PIN, HIGH);
      }
  
**拓展实验**

* 添加复位按键：

  把一个按键连接到 Pico，按下时复位计数器。

* 显示不同的数据：

  修改代码以显示传感器读数，例如温度或光照强度。

* 制作秒表：

  实现启动、停止和复位功能，把数码管用作秒表。

**小结**

本项目演示了如何用移位寄存器和多路复用技术控制四位数码管。通过用 ``millis()`` 高效管理时序，我们实现了一个响应及时、计时准确的计数器，同时不影响数码管的显示效果。