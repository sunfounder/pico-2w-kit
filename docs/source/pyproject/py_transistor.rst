.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_transistor:

2.15 两种三极管
==========================================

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
        - 链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件
        - 数量
        - 链接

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

**PNP（S8550）三极管的连接方式**

|sch_s8550|

在 PNP 三极管电路中，按键未按下时 GP14 为低电平，按下后变为高电平。当 GP15 输出 **低电平** 时，PNP 三极管导通，电流流过并使 LED 点亮。

|wiring_s8550|



**编写代码**

NPN 和 PNP 三极管都可以用同一份代码控制。程序读取按键状态，并根据按键是否按下，由 Pico 向 GP15 输出高电平或低电平信号。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.15_transistor.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine

    # Initialize the button and signal pins
    button = machine.Pin(14, machine.Pin.IN)
    signal = machine.Pin(15, machine.Pin.OUT)

    while True:
        button_status = button.value()
        if button_status == 1:
            signal.value(1)  # Send high signal to the transistor
        else:
            signal.value(0)  # Send low signal to the transistor


**结果**

* NPN 电路（S8050）：

  按下按键时 LED 点亮，因为 NPN 三极管在基极施加高电平信号时导通。

* PNP 电路（S8550）：

  松开按键时 LED 点亮，因为 PNP 三极管在基极施加低电平信号时导通。

这两个电路都演示了如何用三极管根据不同类型的信号控制电流通断。

**小结**

通过动手实验这两种三极管，你能更好地理解 NPN 与 PNP 三极管的工作原理，以及如何在电路中用它们控制电子器件。

