.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_slide:

2.7 左右拨动
============================

本课中，我们将学习如何使用 **拨动开关** 配合 Raspberry Pi Pico 2 W 检测其位置（左或右），并据此执行相应动作。拨动开关是一种简单的机械器件，它会根据位置将公共（中间）引脚连接到两个外侧引脚之一。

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
        - :ref:`cpn_slide_switch`
        - 1
        - 

**了解拨动开关**

|img_slide|

拨动开关有三个引脚：

- **引脚 1**：开关拨向一侧（例如左侧）时接通
- **引脚 2**：公共引脚（中间引脚）
- **引脚 3**：开关拨向另一侧（例如右侧）时接通

通过读取公共引脚上的电压，我们可以判断开关的位置。

**原理图**

|sch_slide|

当你将拨动开关拨到右侧或左侧时，GP14 会得到不同的电平。

10K 电阻的作用是在拨动过程中（未拨到最左端也未拨到最右端时）让 GP14 保持低电平。

拨动开关时，机械触点会产生快速抖动的噪声信号，称为“抖动”。连接在 GP14 与 GND 之间的电容有助于滤除这些快速波动，提供更干净的电平信号。

* 开关拨到右侧：

  * 引脚 2（GP14）通过引脚 1 连接到 **3.3V**。
  * GPIO 引脚读取到 **高电平** （1）。

* 开关拨到左侧：

  * 引脚 2（GP14）通过引脚 3 连接到 **GND**。
  * GPIO 引脚读取到 **低电平** （0）。

* 开关处于中间位置：

  * 引脚 2（GP14）既未连接 **3.3V**，也未连接 **GND**。
  * 下拉电阻使 GPIO 引脚保持 **低电平** （0）。
  * 电容有助于减少开关抖动（机械动作引起的噪声）。



**接线**

|wiring_slide|

**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.7_toggle_left_right`` 下的文件 ``2.7_toggle_left_right.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: Arduino

   const int switchPin = 14;   // GPIO pin connected to the slide switch
   int switchState = 0;

   void setup() {
     Serial.begin(115200);       // Initialize Serial Monitor at 115200 baud
     pinMode(switchPin, INPUT);  // Set the switch pin as input
   }

   void loop() {
     switchState = digitalRead(switchPin);  // Read the state of the switch

     if (switchState == HIGH) {
       Serial.println("ON");   // Switch toggled to the left
     } else {
       Serial.println("OFF");  // Switch toggled to the right
     }
     delay(200);  // Small delay to avoid flooding the Serial Monitor
   }

运行代码并打开串口监视器后：

当开关拨到左侧时打印 “ON”，拨到右侧时打印 “OFF”。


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

   读取开关的当前状态。拨到右侧时为 HIGH；拨到左侧或处于中间位置时，由于下拉电阻的作用为 LOW。

   .. code-block:: Arduino

        switchState = digitalRead(switchPin);


#. 响应开关位置：

   当开关拨到左侧（GP14 读到 HIGH）时打印 “ON”，拨到右侧（GP14 读到 LOW）时打印 “OFF”。

   .. code-block:: Arduino

        if (switchState == HIGH) {
          Serial.println("ON");
        } else {
          Serial.println("OFF");
        }

**替代方案：使用内部上拉电阻**

如果你想简化电路、减少元件数量，可以使用 Pico 的内部上拉电阻。但请注意，传统 Arduino 开发板不支持内部下拉电阻，只支持内部上拉电阻。Raspberry Pi Pico 确实支持 INPUT_PULLDOWN，但在 Arduino 环境中，其支持情况可能有所不同。本示例中我们使用 INPUT_PULLUP。

* 电路修改：

  * 移除外部的 10KΩ 电阻和电容。
  * 拨动开关的连接：

    * 引脚 1：连接到 Pico 的 GND。
    * 引脚 2：连接到 Pico 的 GP14。
    * 引脚 3：悬空或连接到 GND（因为我们使用内部上拉）。

* 代码修改：

  .. code-block:: Arduino

        const int switchPin = 14;   // GPIO pin connected to the slide switch
        int switchState = 0;

        void setup() {
          Serial.begin(115200);          // Initialize Serial Monitor at 115200 baud
          pinMode(switchPin, INPUT_PULLUP);  // Enable internal pull-up resistor
        }

        void loop() {
          switchState = digitalRead(switchPin);  // Read the state of the switch

          if (switchState == LOW) {
            Serial.println("ON");    // Switch connected to GND, toggled to the right
          } else {
            Serial.println("OFF");   // Switch not connected, reads HIGH due to pull-up
          }
          delay(200);  // Small delay to avoid flooding the Serial Monitor
        }

**小结**

本课中，你学习了如何使用拨动开关配合 Raspberry Pi Pico 检测其位置并据此执行相应动作。你还了解了如何在电路中加入下拉电阻以确保读数可靠，以及如何使用内部上拉电阻简化电路。

**进一步探索**

* **控制 LED**：修改代码，根据开关位置打开或关闭 LED。
* **多个开关**：尝试添加更多开关来控制不同的动作。
* **消抖**：实现软件消抖，处理残留的开关抖动。
