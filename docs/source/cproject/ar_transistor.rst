.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_transistor:

2.15 两种三极管：NPN 与 PNP
=============================================

本节课我们将认识两种三极管：**S8050（NPN）** 和 **S8550（PNP）**。三极管常用作电子开关，我们也会看到如何用这两种三极管配合按键控制 LED。

|img_NPN&PNP|

* **NPN（S8050）**：当 **基极** 施加高电平时，这类三极管允许电流从 **集电极** 流向 **发射极**。
* **PNP（S8550）**：对于 PNP 三极管，当 **基极** 施加低电平时，电流从 **发射极** 流向 **集电极**。


虽然两种三极管的用途相似，但在信号控制上表现相反。接下来我们就用这两种三极管，根据按键输入来控制 LED。

:ref:`cpn_transistor`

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
        - 3（220Ω、1KΩ、10KΩ）
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|
    *   - 7
        - :ref:`cpn_button`
        - 1
        - |link_button_buy|
    *   - 8
        - :ref:`cpn_transistor`
        - 1（S8050/S8550）
        - |link_transistor_buy|

**NPN（S8050）三极管的接线方式**

|sch_s8050|

在本电路中，按下按键会向 GP14 引脚发送 **高电平信号**。当 GP15 输出高电平时，NPN 三极管导通，电流流过 LED，使其点亮。


|wiring_s8050|

.. 1. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Connect the anode lead of the LED to the positive power bus via a 220Ω resistor.
.. #. Connect the cathode lead of the LED to the **collector** lead of the transistor.
.. #. Connect the base lead of the transistor to the GP15 pin through a 1kΩ resistor.
.. #. Connect the **emitter** lead of the transistor to the negative power bus.
.. #. Connect one side of the button to the GP14 pin, and use a 10kΩ resistor connect the same side and negative power bus. The other side to the positive power bus.

..     * The color ring of 220Ω resistor is red, red, black, black and brown.
..     * The color ring of the 1kΩ resistor is brown, black, black, brown and brown.
..     * The color ring of the 10kΩ resistor is brown, black, black, red and brown.

**PNP（S8550）三极管的接线方式**

|sch_s8550|

在 PNP 三极管电路中，按键未按下时 GP14 为低电平，按下后变为高电平。当 GP15 输出 **低电平** 时，PNP 三极管导通，电流流过并使 LED 点亮。

|wiring_s8550|

.. 1. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Connect the anode lead of the LED to the positive power bus via a 220Ω resistor.
.. #. Connect the cathode lead of the LED to the **emitter** lead of the transistor.
.. #. Connect the base lead of the transistor to the GP15 pin through a 1kΩ resistor.
.. #. Connect the **collector** lead of the transistor to the negative power bus.
.. #. Connect o

**编写代码**

.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/2.15_transistor`` 路径下的 ``2.15_transistor.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: arduino

    // Define the pins
    const int buttonPin = 14;  // Button connected to GP14
    const int transistorPin = 15;  // Transistor base connected to GP15

    int buttonState = 0;  // Variable to hold the button state

    void setup() {
      pinMode(buttonPin, INPUT);
      pinMode(transistorPin, OUTPUT);
    }

    void loop() {
      // Read the state of the button
      buttonState = digitalRead(buttonPin);

      // control the transistor
      digitalWrite(transistorPin, buttonState);

      delay(10);  // Small delay for debouncing
    }

**结果**

* NPN 三极管（S8050）：

  按下按键时，LED 应点亮；松开按键时，LED 应熄灭。

* PNP 三极管（S8550）：

  按下按键时，LED 应熄灭；松开按键时，LED 应点亮。

**代码解析**

#. 读取按键状态：

   读取按键的当前状态。

   .. code-block:: arduino

        buttonState = digitalRead(buttonPin);

#. 控制三极管：

   * **对于 NPN 三极管**：按下按键时（``buttonState`` 为 HIGH），三极管导通，电流流过并使 LED 点亮。
   * **对于 PNP 三极管**：按下按键时（``buttonState`` 为 HIGH），三极管关断（LOW）；未按下按键时，三极管导通。

   .. code-block:: arduino

        digitalWrite(transistorPin, buttonState);


**进一步探索**

* 控制更大的负载：

  使用三极管控制需要比 Pico 直接提供的电流更大的器件，例如电机或继电器。

* 三极管用作放大器：

  探索如何用三极管放大信号。

* 尝试达林顿对（Darlington Pair）：

  使用两个三极管构成达林顿对，以获得更高的电流增益。

**小结**

本节课你学习了如何使用 NPN 和 PNP 三极管，通过 Raspberry Pi Pico 和按键控制 LED。理解 NPN 与 PNP 三极管的差异，对于设计需要开关或放大的电路至关重要。






