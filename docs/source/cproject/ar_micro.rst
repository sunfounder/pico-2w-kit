.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_micro:

2.8 - 轻轻一按
==========================

|img_micro_switch|

本课中，我们将学习如何将 **微动开关** （也称限位开关）与 Raspberry Pi Pico 2 W 配合使用，检测它何时被按下或松开。微动开关常用于微波炉门、打印机盖板等设备，或作为 3D 打印机的限位开关，因为它可靠且能承受频繁触发。

* :ref:`cpn_micro_switch`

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
        - 1(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_capacitor`
        - 1(104)
        - |link_capacitor_buy|
    *   - 7
        - :ref:`cpn_micro_switch`
        - 1
        - 

**认识微动开关**

微动开关通常有三个引脚：

|img_micro_switch|

- **公共端（C）**：中间的引脚。
- **常开端（NO）**：开关 **被按下** 时与公共端连通。
- **常闭端（NC）**：开关 **未被按下** 时与公共端连通。

合理连接开关后，我们就可以通过读取 GPIO 引脚上的电压电平来检测它是否被按下。

**原理图**

|sch_limit_sw|

默认情况下 GP14 为低电平，按下时 GP14 变为高电平。

10K 电阻的作用是在按下期间让 GP14 保持低电平。

按下机械开关时，触点可能发生抖动，导致在断开与闭合状态之间快速多次切换。连接在 GP14 与 GND 之间的电容有助于滤除这种噪声。

* **开关未被按下**：

  * **公共端（C）** 与 **NC** 引脚连通，而 **NC** 引脚连接到 **GND**。
  * **GP14** 读到 **低电平** （0V）。

* **开关被按下**：

  * **公共端（C）** 与 **NO** 引脚连通，而 **NO** 引脚连接到 **3.3V**。
  * **GP14** 读到 **高电平** （3.3V）。

**接线**

|wiring_limit_sw|


**编写代码**

我们将编写一个简单程序，检测微动开关何时被按下，并向串口监视器打印消息。

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.8_press_gently`` 下的文件 ``2.8_press_gently.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: Arduino

   const int switchPin = 14;   // GPIO pin connected to the micro switch
   int switchState = 0;

   void setup() {
     Serial.begin(115200);       // Initialize Serial Monitor at 115200 baud
     pinMode(switchPin, INPUT);  // Set the switch pin as input
   }

   void loop() {
     switchState = digitalRead(switchPin);  // Read the state of the switch

     if (switchState == HIGH) {
       Serial.println("The switch is pressed!");
     } else {
       Serial.println("The switch is not pressed.");
     }
     delay(200);  // Small delay to avoid flooding the Serial Monitor
   }

运行代码并打开串口监视器后，按下再松开微动开关。按下开关时串口监视器显示 "The switch is pressed!"，松开时显示 "The switch is not pressed."。

**代码解析**

#. 初始化串口通信：

   以 115200 的波特率启动串口通信。这样我们就能向串口监视器打印信息。

   .. code-block:: Arduino

        Serial.begin(115200);

#. 设置开关引脚：

   将 switchPin（GP14）配置为输入，以读取开关状态。

   .. code-block:: Arduino

        pinMode(switchPin, INPUT);

#. 读取开关状态：

   读取开关的当前状态。按下时为高电平，未按下时为低电平。

   .. code-block:: Arduino

        switchState = digitalRead(switchPin);

#. 响应开关按下：

   根据开关是否被按下打印相应消息。

   .. code-block:: Arduino

        if (switchState == HIGH) {
          Serial.println("The switch is pressed!");
        } else {
          Serial.println("The switch is not pressed.");
        }


**替代方案：使用内部上拉电阻**

如果希望简化电路、减少器件数量，可以使用 Pico 的内部上拉电阻。

* 开关被按下时 GP14 连接到 GND，因此读到低电平（0）。
* 在内部上拉电阻的作用下，开关未按下时 GP14 读到高电平。

* 电路修改：

  去掉外部的 10KΩ 电阻和电容。

* 微动开关连接：

  * **公共端（C）**：连接到 Pico 的 GP14。
  * **常开端（NO）**：连接到 Pico 的 GND。
  * **常闭端（NC）**：保持悬空不接。

* 代码修改：

  .. code-block:: Arduino

        const int switchPin = 14;   // GPIO pin connected to the micro switch
        int switchState = 0;

        void setup() {
          Serial.begin(115200);          // Initialize Serial Monitor at 115200 baud
          pinMode(switchPin, INPUT_PULLUP);  // Enable internal pull-up resistor
        }

        void loop() {
          switchState = digitalRead(switchPin);  // Read the state of the switch

          if (switchState == LOW) {
            Serial.println("The switch is pressed!");
          } else {
            Serial.println("The switch is not pressed.");
          }
          delay(200);  // Small delay to avoid flooding the Serial Monitor
        }

**为开关消抖**

机械开关因触点抖动会产生噪声。为了提高读数的可靠性，可以在软件中实现消抖。


.. code-block:: Arduino

    const int switchPin = 14;   // GPIO pin connected to the micro switch
    int switchState = 0;        // Current state of the switch
    int lastSwitchState = HIGH; // Previous state of the switch
    unsigned long lastDebounceTime = 0;  // Time of the last state change
    unsigned long debounceDelay = 50;    // Debounce time in milliseconds

    void setup() {
      Serial.begin(115200);
      pinMode(switchPin, INPUT_PULLUP);
    }

    void loop() {
      int reading = digitalRead(switchPin);

      if (reading != lastSwitchState) {
        lastDebounceTime = millis();
      }

      if ((millis() - lastDebounceTime) > debounceDelay) {
        if (reading != switchState) {
          switchState = reading;

          if (switchState == LOW) {
            Serial.println("The switch is pressed!");
          } else {
            Serial.println("The switch is not pressed.");
          }
        }
      }

      lastSwitchState = reading;
    }

* 检查读数是否与上一次的状态不同。
* 如果不同，则重置 ``lastDebounceTime``。
* 如果读数在消抖延时之后仍保持稳定，就把新状态视为有效。

**小结**

本课中，你学会了如何使用微动开关配合 Raspberry Pi Pico 检测它被按下或松开。你还了解了如何在电路中加入下拉电阻以确保读数可靠，以及如何使用内部上拉电阻来简化电路。此外，你还学习了用消抖处理机械开关噪声。

**进一步探索**

* **控制 LED**：修改代码，让开关被按下时点亮一个 LED。
* **多个开关**：试着添加更多微动开关，检测不同的输入。
* **制作计数器**：统计开关被按下的次数并显示出来。
