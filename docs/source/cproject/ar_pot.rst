.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_pot:

2.11 转动旋钮
==========================

本课中，我们将探索如何使用 Raspberry Pi Pico 2 W 内置的模数转换器（ADC）读取模拟输入，并用该输入控制 LED 的亮度。具体来说，我们使用电位器（一种可变电阻）作为模拟输入器件。转动电位器的旋钮，即可改变 Pico 读取到的电压电平，再通过脉宽调制（PWM）控制 LED 的亮度。


**认识模拟输入**

到目前为止，我们使用的都是数字输入和输出，它们只有开（高电压）和关（低电压）两种状态。然而现实中的许多信号是模拟信号，即可以在一定范围内连续变化，例如光照强度、温度以及声音大小。

Raspberry Pi Pico 2 W 内置 ADC，可以读取模拟电压，并将其转换为可在代码中处理的数字值。

ADC 使用以下公式将电位器的模拟电压转换为数字值：

.. code-block::

  Digital Value = (Analog Voltage/3.3V) * 1023


**Pico 的 ADC 引脚**

|pin_adc|

Pico 有三个可用于模拟输入的 GPIO 引脚：

* **GP26** （ADC0）
* **GP27** （ADC1）
* **GP28** （ADC2）

此外还有第四个 ADC 通道，内部连接到温度传感器（ADC4），我们将在后续课程中探索。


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
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|
    *   - 7
        - :ref:`cpn_potentiometer`
        - 1
        - |link_potentiometer_buy|

**原理图**

|sch_pot|


**接线**

|wiring_pot|

**代码**


.. note::

    * 你可以在 ``pico-2w-kit-main/arduino/2.11_turn_the_knob`` 路径下打开文件 ``2.11_turn_the_knob.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: Arduino

   // Define the pins
   const int potPin = 28;   // Potentiometer connected to GP28 (ADC2)
   const int ledPin = 15;   // LED connected to GP15 (PWM capable)

   void setup() {
     // Initialize serial communication for debugging
     Serial.begin(115200);
     // Set up the LED pin as output
     pinMode(ledPin, OUTPUT);
   }

   void loop() {
     // Read the analog value from the potentiometer (0-1023)
     int sensorValue = analogRead(potPin);
     // Print the sensor value for debugging
     Serial.println(sensorValue);

     // Map the sensor value to a PWM value (0-255)
     int brightness = map(sensorValue, 0, 1023, 0, 255);
     // Set the brightness of the LED
     analogWrite(ledPin, brightness);

     // Small delay for stability
     delay(10);
   }

运行代码并打开串口监视器后：

* 转动电位器旋钮时，LED 的亮度应从暗到亮平滑变化。
* 应能看到打印的模拟值，调节电位器时数值大约在 0 到 1023 之间变化。

**代码解析**

#. 定义引脚：

   指定电位器和 LED 所使用的 GPIO 引脚。

   .. code-block:: Arduino

        const int potPin = 28;   // Potentiometer connected to GP28 (ADC2)
        const int ledPin = 15;   // LED connected to GP15 (PWM capable)

#. 初始化串口通信：

   启动串口通信，从而可以将信息打印到串口监视器。

   .. code-block:: Arduino

        Serial.begin(115200);

#. 读取模拟值：

   读取 potPin（GP28）上的模拟电压，返回 0 到 1023 之间的数值。

   .. code-block:: Arduino

        int sensorValue = analogRead(potPin);

#. 打印传感器数值：

   将当前传感器数值打印到串口监视器，用于调试。

   .. code-block:: Arduino

        Serial.println(sensorValue);

#. 映射传感器数值：

   将传感器数值（0-1023）转换为适合 PWM 输出的亮度值（0-255）。

   .. code-block:: Arduino

        int brightness = map(sensorValue, 0, 1023, 0, 255);

#. 设置 LED 亮度：

   通过设置 ledPin（GP15）上的 PWM 占空比来调节 LED 的亮度。

   .. code-block:: Arduino

        analogWrite(ledPin, brightness);

#. 添加短暂延时：

   短暂延时可以稳定读数，并避免循环运行过快。

   .. code-block:: Arduino

        delay(10);

**进一步探索**

* **显示电压**：修改代码，计算并显示从电位器读取到的实际电压。

  .. code-block:: Arduino

        // Define the pins
        const int potPin = 28;  // Potentiometer connected to GP28 (ADC2)
        const int ledPin = 15;  // LED connected to GP15 (PWM capable)
        
        void setup() {
          // Initialize serial communication for debugging
          Serial.begin(115200);
          // Set up the LED pin as output
          pinMode(ledPin, OUTPUT);
        }
        
        void loop() {
          // Read the analog value from the potentiometer (0-1023)
          int sensorValue = analogRead(potPin);
        
          // Print the sensor value for debugging
          Serial.println(sensorValue);
        
          // Calculate and display the actual voltage
          float voltage = sensorValue * (3.3 / 1023.0);
          Serial.print("Voltage: ");
          Serial.print(voltage);
          Serial.println(" V");
        
          // Map the sensor value to a PWM value (0-255)
          int brightness = map(sensorValue, 0, 1023, 0, 255);
          // Set the brightness of the LED
          analogWrite(ledPin, brightness);
        
          // Small delay for stability
          delay(10);
        }

* **控制多个 LED**：使用多个电位器分别控制不同的 LED，或控制 RGB LED 中的不同颜色。
* **配合其他传感器**：用其他模拟传感器（例如光敏电阻 LDR）替换电位器，根据环境光控制 LED。


**概念解析**

* 模数转换（ADC）：

  * Pico 上的 ADC 将电位器的模拟电压转换为数字值。
  * 0V 到 3.3V 的电压范围被转换为 0 到 1023 之间的数值。

* 脉宽调制（PWM）：

  * PWM 是一种通过让数字引脚在高电平（HIGH）和低电平（LOW）之间快速切换来模拟模拟电压的技术。
  * 通过调节信号处于高电平的时间比例（占空比），可以控制 LED、电机等设备。

* 数值映射：

  * ``map()`` 函数将一个数值范围缩放到另一个范围。
  * 在本例中，我们将电位器的 0-1023 范围映射到 PWM 的 0-255 范围。

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 的 ADC 读取电位器的模拟输入，并通过 PWM 用该输入控制 LED 的亮度。这项基础技能让你能够连接各种模拟传感器，并以成比例的方式控制输出。


