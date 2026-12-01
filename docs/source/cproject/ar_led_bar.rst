.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_led_bar:

2.2 - 显示电平
=============================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 控制 LED 光柱。LED 光柱由 10 个排成一列的 LED 组成，通常用于显示音量、信号强度或其他测量值的等级。我们将让 LED 依次点亮，形成电平显示效果。

|img_led_bar_pin|

* :ref:`cpn_led_bar`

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
        - 10(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led_bar`
        - 1
        - 

**原理图**

|sch_ledbar|

LED 光柱包含 10 个 LED，每个都可以单独控制。这里 10 个 LED 的正极（阳极）分别连接到 GP6~GP15，负极（阴极）连接到 220Ω 电阻，再接到 GND。


**接线**

|wiring_ledbar|

**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.2_display_the_level`` 下的文件 ``2.2_display_the_level.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: Arduino

    // Define the GPIO pins connected to the LED Bar Graph
    const int ledPins[] = {6, 7, 8, 9, 10, 11, 12, 13, 14, 15};

    void setup() {
      // Initialize each pin as an output
      for (int i = 0; i < 10; i++) {
        pinMode(ledPins[i], OUTPUT);
      }
    }

    void loop() {
      // Turn on LEDs sequentially
      for (int i = 0; i < 10; i++) {
        digitalWrite(ledPins[i], HIGH); // Turn on LED
        delay(500);                     // Wait 500 milliseconds
        digitalWrite(ledPins[i], LOW);  // Turn off LED
        delay(500);                     // Wait 500 milliseconds
      }
    }    

上传代码后，光柱上的 LED 应依次点亮，形成电平显示效果。每个 LED 点亮半秒后熄灭，然后下一个才点亮。

**代码解析**

#. 定义 LED 引脚：

   创建一个数组 ``ledPins``，保存光柱上每个 LED 所连接的 GPIO 引脚编号。

   .. code-block:: Arduino

      const int ledPins[] = {6, 7, 8, 9, 10, 11, 12, 13, 14, 15};

#. 初始化引脚：

   在 ``setup()`` 函数中，我们把 ``ledPins`` 数组中的每个引脚都设为输出。

   .. code-block:: Arduino

      void setup() {
        for (int i = 0; i < 10; i++) {
          pinMode(ledPins[i], OUTPUT);
        }
      }

#. 控制 LED：

   在 ``loop()`` 函数中，我们用 ``for`` 循环遍历每个 LED：先点亮，等待 500 毫秒，再熄灭，然后等待 500 毫秒，再处理下一个 LED。

   .. code-block:: Arduino

      void loop() {
        for (int i = 0; i < 10; i++) {
          digitalWrite(ledPins[i], HIGH);
          delay(500);
          digitalWrite(ledPins[i], LOW);
          delay(500);
        }
      }

**拓展实验**

* **颠倒顺序**：修改代码，让 LED 按相反的顺序点亮。

* **制作往复效果**：到达最后一个 LED 后，让序列反向回到第一个 LED。

  .. code-block:: Arduino
    
      void loop() {
        // Ascending sequence
        for (int i = 0; i < 10; i++) {
          digitalWrite(ledPins[i], HIGH);
          delay(200);
          digitalWrite(ledPins[i], LOW);
        }
        // Descending sequence
        for (int i = 8; i >= 0; i--) {
          digitalWrite(ledPins[i], HIGH);
          delay(200);
          digitalWrite(ledPins[i], LOW);
        }
      }

* **调节速度**：更改延时时间，让 LED 点亮得更快或更慢。

**小结**

本课中，你学会了如何使用 Raspberry Pi Pico 控制多个 LED，以及如何用循环和延时等简单编程结构制作视觉效果。这些基础知识对于涉及 LED 显示与指示的更进阶项目是必需的。