.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_led:



2.1 - 你好，LED！
=======================================

欢迎来到你的第一个 Raspberry Pi Pico 2 W 硬件项目！本课中，我们将学习如何使用 MicroPython 让 LED 闪烁。这个简单的项目是入门物理计算、理解如何用代码控制硬件的绝佳起点。


* :ref:`cpn_led`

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

**原理图**

|sch_led|

通过把 GPIO 引脚置为高电平或低电平，你就在控制该引脚的电压输出。引脚为高电平时，电流（经电阻限制后）流过 LED，使其点亮；引脚为低电平时，没有电流流过，LED 熄灭。

**接线**

|wiring_led|


**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.1_hello_led`` 下的文件 ``2.1_hello_led.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: Arduino

    const int ledPin = 15;  // GPIO pin connected to the LED

    void setup() {
      pinMode(ledPin, OUTPUT);  // Initialize the GPIO pin as an output
    }

    void loop() {
      digitalWrite(ledPin, HIGH);  // Turn the LED on
      delay(1000);                 // Wait for 1 second
      digitalWrite(ledPin, LOW);   // Turn the LED off
      delay(1000);                 // Wait for 1 second
    }

上传代码后，应能看到 LED 亮 1 秒、灭 1 秒。

**代码解析**

#. 变量声明：

   声明一个整型常量 ``ledPin``，并将其赋值为 15，对应 LED 所连接的 GPIO 15 引脚。

   .. code-block:: Arduino

        const int ledPin = 15;

#. Setup 函数：

   ``setup()`` 函数在上电或复位时只运行一次。这里我们用 ``pinMode()`` 将 ``ledPin`` 初始化为输出引脚。

   .. code-block:: Arduino

        void setup() {
          pinMode(ledPin, OUTPUT);
        }

#. Loop 函数：

   * ``loop()`` 函数在 ``setup()`` 之后反复运行。
   * 用 ``digitalWrite()`` 设置 ``ledPin`` 的电压。设为 ``HIGH`` 时输出 3.3V，LED 点亮；设为 ``LOW`` 时电压降为 0V，LED 熄灭。
   * ``delay(1000)`` 函数在亮与灭两种状态之间产生 1 秒的暂停。

   .. code-block:: Arduino

        void loop() {
          digitalWrite(ledPin, HIGH);
          delay(1000);
          digitalWrite(ledPin, LOW);
          delay(1000);
        }

**补充提示**

* **理解电阻的作用**：220Ω 电阻限制流过 LED 的电流，防止 LED 烧毁。
* **注意极性**：确保 LED 连接正确。较长的一脚是正极（阳极），应连接到通往 GPIO 引脚的电阻上。
* **试一试**：试着更改 ``delay(1000)`` 的数值，让 LED 闪得更快或更慢。

**小结**

恭喜！你已经完成了第一个 Raspberry Pi Pico 2 W 硬件项目。这个简单的 LED 闪烁项目是进入物理计算世界的基础一步。接下来，你可以通过添加按键、传感器和其他器件来探索更复杂的项目。
