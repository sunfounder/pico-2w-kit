.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_tilt:

2.6 倾斜它！
=======================

本课中，我们将学习如何使用倾斜开关配合 Raspberry Pi Pico 2 W 检测方向变化。倾斜开关是一种简单的器件，可以感知自身是直立还是倾斜，因此适用于运动检测、方向感应，或作为基于位置的触发装置。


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
        - :ref:`cpn_tilt`
        - 1
        - 

**原理图**

|sch_tilt|

* **直立时（开关闭合）**：

  * 倾斜开关将 **3.3V** 直接连接到 **GP14**。
  * GPIO 引脚读取到 **高电平** （1）。

* **倾斜时（开关断开）**：

  * 倾斜开关将 **3.3V** 与 **GP14** 断开。
  * 下拉电阻将 **GP14** 拉向 **GND**。
  * GPIO 引脚读取到 **低电平** （0）。

**接线**

|wiring_tilt|

**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.4_colorful_light`` 下的文件 ``2.6_tilt_it.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: Arduino

   const int tiltPin = 14;  // GPIO pin connected to the tilt switch

   void setup() {
     Serial.begin(115200);       // Initialize Serial Monitor at 115200 baud
     pinMode(tiltPin, INPUT);    // Set the tilt pin as input
   }

   void loop() {
     int tiltState = digitalRead(tiltPin);  // Read the state of the tilt switch

     if (tiltState == HIGH) {
       Serial.println("The switch works!");
     }
     delay(100);  // Small delay to avoid flooding the Serial Monitor
   }

运行代码并打开串口监视器后，倾斜面包板或倾斜开关。每次将开关倾斜到直立位置时，串口监视器都应显示 “The switch works!”。

**代码解析**

#. 初始化串口通信：

   以 115200 的波特率启动串口通信。这样我们就能向串口监视器打印信息。

   .. code-block:: Arduino

        Serial.begin(115200);

#. 设置倾斜开关引脚：

   将 ``tiltPin`` （GP14）配置为输入，以读取倾斜开关的状态。

   .. code-block:: Arduino

        pinMode(tiltPin, INPUT);


#. 读取倾斜开关状态：

   读取倾斜开关的当前状态。直立时为 ``HIGH``，倾斜时为 ``LOW``。

   .. code-block:: Arduino

        int tiltState = digitalRead(tiltPin);

#. 响应倾斜：

   如果倾斜开关处于直立（闭合）状态，就向串口监视器打印一条信息。

   .. code-block:: Arduino

        if (tiltState == HIGH) {
          Serial.println("The switch works!");
        }

**拓展实验**

* **控制 LED**：修改代码，使倾斜开关直立时 LED 点亮，倾斜时熄灭。

  .. code-block:: Arduino

        const int tiltPin = 14;   // GPIO pin connected to the tilt switch
        const int ledPin = 15;    // GPIO pin connected to an LED

        void setup() {
          Serial.begin(115200);
          pinMode(tiltPin, INPUT);
          pinMode(ledPin, OUTPUT);
        }

        void loop() {
          int tiltState = digitalRead(tiltPin);

          if (tiltState == HIGH) {
            Serial.println("The switch works!");
            digitalWrite(ledPin, HIGH);  // Turn on LED
          } else {
            digitalWrite(ledPin, LOW);   // Turn off LED
          }
          delay(100);
        }

* **调整灵敏度**：有些倾斜开关具有不同的灵敏度。试着改变方向，观察开关在多大幅度时触发。

**小结**

本课中，你学习了如何使用倾斜开关配合 Raspberry Pi Pico 检测方向变化。这项基础技能让你能够制作对运动或位置作出响应的项目，例如报警器、自动照明或互动装置。

