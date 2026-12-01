.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_button:

2.5 读取按键值
=============================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 读取按键的输入。到目前为止，我们主要把 GPIO 引脚用于输出，例如点亮 LED。现在，我们将把一个 GPIO 引脚用作输入，来检测按键是否被按下。这是制作交互式项目的一项基本技能。

* :ref:`cpn_button`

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
        - :ref:`cpn_button`
        - 1
        - |link_button_buy|

**原理图**

|sch_button|

只要按键一端接 3.3v，另一端接 GP14，那么按下按键时 GP14 就会变为高电平。然而，按键未按下时，GP14 处于悬空状态，可能是高电平也可能是低电平。为了在按键未按下时获得稳定的低电平，需要通过一个 10K 下拉电阻将 GP14 再次连接到 GND。

* **按键未按下**：GP14 引脚通过电阻连接到 GND，因此读数为 **LOW (0)**。
* **按键按下**：GP14 引脚通过按键连接到 3.3V，因此读数为 **HIGH (1)**。

**接线**

四脚按键的形状像字母 H。它左侧的两个引脚或右侧的两个引脚是相连的，也就是说，当它跨过中间的空隙时，会把同一行号的两半行连接起来。（例如在我的电路中，E23 和 F23 已经相连，E25 和 F25 也是如此。）

在按键被按下之前，左右两侧的引脚彼此独立，电流无法从一侧流向另一侧。

|wiring_button|

**代码**

.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/2.5_reading_button_value`` 路径下的 ``2.5_reading_button_value.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: Arduino

   const int buttonPin = 14;  // GPIO pin connected to the button

   void setup() {
     Serial.begin(115200);       // Initialize Serial Monitor at 115200 baud
     pinMode(buttonPin, INPUT);  // Set the button pin as input
   }

   void loop() {
     int buttonState = digitalRead(buttonPin);  // Read the state of the button

     if (buttonState == HIGH) {
       Serial.println("You pressed the button!");
     }
     delay(100);  // Small delay to avoid reading the button too frequently
   }


* 上传代码后，点击 Arduino IDE 右上角的放大镜图标（串口监视器）。
* 将波特率设置为 115200，与代码中的 ``Serial.begin(115200);`` 行保持一致。
* 每次按下按键，串口监视器中应显示“You pressed the button!”（你按下了按键！）。

.. image:: ../img/serial_monitor.png

**代码解析**

#. 初始化串口通信：

   以 115200 的波特率启动串口通信。这样我们就能向串口监视器打印信息。

   .. code-block:: Arduino

        Serial.begin(115200);

#. 设置按键引脚：

   将 ``buttonPin`` （GP14）配置为输入，以读取按键状态。

   .. code-block:: Arduino

        pinMode(buttonPin, INPUT);

#. 读取按键状态：

   读取按键的当前状态。按下时为 ``HIGH``，未按下时为 ``LOW``。

   .. code-block:: Arduino

        int buttonState = digitalRead(buttonPin);


#. 响应按键按下：

   如果按键被按下，就向串口监视器打印一条消息。

   .. code-block:: Arduino

        if (buttonState == HIGH) {
          Serial.println("You pressed the button!");
        }


**替代方案：上拉电阻配置**

你也可以使用上拉电阻来接按键。在这种配置下：

* **按键未按下**：由于上拉电阻连接到 3.3V，GP14 读数为 HIGH (1)。
* **按键按下**：按键按下时 GP14 连接到 GND，因此读数为 LOW (0)。

* 接线说明：

  * 将 10KΩ 电阻从 GP14 连接到 3.3V。
  * 将按键的一端连接到 GP14。
  * 将按键的另一端连接到 GND。

* 修改代码：

  修改 ``if`` 语句中的条件：

  .. code-block:: Arduino

        if (buttonState == LOW) {
          Serial.println("You pressed the button!");
        }

**使用内部上拉电阻**

Raspberry Pi Pico 2 允许你启用内部上拉电阻，从而无需外部电阻。

使用内部电阻可以简化接线，并省去面包板上额外的外部电阻，从而节省空间。

* **按键未按下**：由于内部上拉电阻，GP14 读数为 HIGH (1)。
* **按键按下**：按键按下时 GP14 连接到 GND，因此读数为 LOW (0)。

* 接线说明：

  * 移除 10KΩ 电阻。

* 修改代码：

  * 将按键引脚设置为带内部上拉电阻的输入。
  * 修改 ``if`` 语句中的条件。

  .. code-block:: Arduino

     const int buttonPin = 14;  // GPIO pin connected to the button
  
     void setup() {
       Serial.begin(115200);       // Initialize Serial Monitor at 115200 baud
       pinMode(buttonPin, INPUT_PULLUP);  // Set the button pin as input with an internal pull-up resistor
     }
  
     void loop() {
       int buttonState = digitalRead(buttonPin);  // Read the state of the button
  
       if (buttonState == LOW) {
         Serial.println("You pressed the button!");
       }
       delay(100);  // Small delay to avoid reading the button too frequently
     }


**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 读取按键的输入。这项基本技能让你可以制作能响应用户输入的交互式项目。

**进一步探索**

* **控制 LED**：修改代码，使按键按下时点亮 LED。
* **消抖**：编写代码处理按键抖动，获得更可靠的输入。
* **多个按键**：尝试读取多个按键的输入，执行不同的操作。