.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_rgb:


2.4 彩色灯光
====================

本课中，我们将探索如何使用 RGB LED 和 Raspberry Pi Pico 2 W 产生各种颜色。通过调整红、绿、蓝三色的强度，我们可以混合光线，产生丰富的颜色。这一概念基于加色法混色原理。

**什么是加色法混色？**

加色法混色就是将不同颜色的光组合起来产生新的颜色。当红、绿、蓝三色光以不同强度组合时，可以产生可见光谱中的任何颜色。例如：

* **红 + 绿 = 黄**
* **红 + 蓝 = 品红**
* **绿 + 蓝 = 青**
* **红 + 绿 + 蓝 = 白**

|img_rgb_mix|

* :ref:`cpn_rgb`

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
        - 3(1-330Ω, 2-220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_rgb`
        - 1
        - |link_rgb_led_buy|

**原理图**

|sch_rgb|

PWM 引脚 GP13、GP14 和 GP15 分别控制 RGB LED 的红色、绿色和蓝色引脚，公共阴极引脚连接到 GND。通过在这些引脚上以不同的 PWM 值叠加光线，RGB LED 就能显示出特定的颜色。



**接线**

|img_rgb_pin|

RGB LED 有 4 个引脚：长脚是公共阴极，通常连接到 GND；紧邻最长脚左侧的引脚是红色；右侧的两个引脚分别是绿色和蓝色。

红色 LED 使用更大的阻值，因为在相同电流下它通常比绿色和蓝色 LED 更亮。


|wiring_rgb|


**编写代码**

在这里，我们可以在绘图软件（如画图）中选择喜欢的颜色，并用 RGB LED 显示出来。

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.4_colorful_light`` 下的文件 ``2.4_colorful_light.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。




.. code-block:: Arduino

   // Define the GPIO pins connected to the RGB LED
   const int redPin = 13;   // Red pin
   const int greenPin = 14; // Green pin
   const int bluePin = 15;  // Blue pin

   void setup() {
     // Initialize each RGB LED pin as an output
     pinMode(redPin, OUTPUT);
     pinMode(greenPin, OUTPUT);
     pinMode(bluePin, OUTPUT);
   }

   // Function to set the color
   void setColor(unsigned char red, unsigned char green, unsigned char blue) {
     analogWrite(redPin, red);
     analogWrite(greenPin, green);
     analogWrite(bluePin, blue);
   }

   void loop() {
     // Red color
     setColor(255, 0, 0);
     delay(1000);

     // Green color
     setColor(0, 255, 0);
     delay(1000);

     // Blue color
     setColor(0, 0, 255);
     delay(1000);

     // Yellow color (Red + Green)
     setColor(255, 255, 0);
     delay(1000);

     // Cyan color (Green + Blue)
     setColor(0, 255, 255);
     delay(1000);

     // Magenta color (Red + Blue)
     setColor(255, 0, 255);
     delay(1000);

     // White color (Red + Green + Blue)
     setColor(255, 255, 255);
     delay(1000);

     // Turn off
     setColor(0, 0, 0);
     delay(1000);
   }

上传代码后，RGB LED 应依次循环显示红、绿、蓝、黄、青、品红、白，然后熄灭，每种颜色显示一秒。

**代码解析**

#. 定义引脚：

   指定连接到 RGB LED 各颜色分量的 GPIO 引脚。

   .. code-block:: Arduino

        const int redPin = 13;
        const int greenPin = 14;
        const int bluePin = 15;

#. 初始化引脚：

   将 RGB LED 的引脚设置为输出。

   .. code-block:: Arduino

        void setup() {
          pinMode(redPin, OUTPUT);
          pinMode(greenPin, OUTPUT);
          pinMode(bluePin, OUTPUT);
        }

#. 设置颜色：

   ``setColor`` 函数使用 PWM（脉宽调制）调节每种颜色分量的亮度。

   .. code-block:: Arduino

        void setColor(unsigned char red, unsigned char green, unsigned char blue) {
          analogWrite(redPin, red);
          analogWrite(greenPin, green);
          analogWrite(bluePin, blue);
        }

#. 循环显示颜色：

   在 ``loop()`` 函数中，我们用不同的值调用 ``setColor()`` 来显示各种颜色，每次调用后延时 1 秒。


   .. code-block:: Arduino

        void loop() {
          // Red color
          setColor(255, 0, 0);
          delay(1000);
          ...

          // Turn off
          setColor(0, 0, 0);
          delay(1000);
        }


**尝试不同的颜色**

你可以通过调整传给 ``setColor()`` 的数值来调配自己的颜色。取值范围从 0（熄灭）到 255（最亮）。例如：

* 橙色：setColor(255, 165, 0);
* 紫色：setColor(128, 0, 128);

要查找特定颜色的 RGB 值，可以使用取色工具或 **画图** 之类的软件。

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 控制 RGB LED，以及如何通过混合红、绿、蓝三色光产生各种颜色。这些知识是 LED 显示、氛围灯或任何需要色彩控制的项目的基础。

