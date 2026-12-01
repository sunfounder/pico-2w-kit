.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_ac_buz:

3.1 蜂鸣
==================


本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 让 **蜂鸣器** 发出蜂鸣声。蜂鸣器和 LED 一样是数字输出设备，控制起来非常简单。本项目我们将使用 **有源蜂鸣器**，它接收到信号就会发声。

* :ref:`cpn_buzzer`

**什么是有源蜂鸣器？**

有源蜂鸣器内置振荡器，使用起来更方便。你只需向蜂鸣器发送信号即可让它发声，无需复杂的频率控制。这与 **无源蜂鸣器** 不同，后者需要外部信号才能产生声音。

|img_buzzer|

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
        - :ref:`cpn_transistor`
        - 1(S8050)
        - |link_transistor_buy|
    *   - 6
        - :ref:`cpn_resistor`
        - 1(1KΩ)
        - |link_resistor_buy|
    *   - 7
        - 有源蜂鸣器 :ref:`cpn_buzzer`
        - 1
        - 

**原理图**

|sch_buzzer|

在该电路中，蜂鸣器通过一个三极管（**S8050** NPN）供电。三极管对电流进行放大，使蜂鸣器的声音比直接连接到 Pico 时更响亮。

具体过程如下：

* **GP15** 输出高电平信号，控制三极管。
* 三极管导通后，电流流过蜂鸣器，使其发声。

**1kΩ 电阻** 用于限制电流，保护三极管。

**接线**

请确保使用的是 **有源蜂鸣器**。背面密封的即为正确型号（背面露出 PCB 的是无源蜂鸣器）。

|img_buzzer|

蜂鸣器工作时需要使用三极管，这里我们使用 S8050（NPN 三极管）。


|wiring_beep|


**编写代码**

让我们编写一个简单的 MicroPython 程序来控制蜂鸣器。

.. note::

    * 打开 ``3.1_beep.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine
    import utime

    # Initialize the buzzer pin (GP15)
    buzzer = machine.Pin(15, machine.Pin.OUT)

    while True:
        # Loop to beep the buzzer 4 times
        for i in range(4):
            buzzer.value(1)  # Turn the buzzer on
            utime.sleep(0.3)  # Wait for 0.3 seconds
            buzzer.value(0)  # Turn the buzzer off
            utime.sleep(0.3)  # Wait for 0.3 seconds
        utime.sleep(1)  # Longer pause before the next cycle

运行代码后，你应该会听到：

* 蜂鸣器将连续响 4 次，每次之间间隔 0.3 秒。
* 响 4 次之后，会有 1 秒的较长停顿，然后循环重复。

**代码解析**

#. 蜂鸣器初始化：

   * ``buzzer = machine.Pin(15, machine.Pin.OUT``：将 GP15 初始化为输出引脚，用于控制蜂鸣器。

#. 主循环：

   * ``while True``：循环确保代码无限运行。
   * 在循环中，蜂鸣器被打开（``buzzer.value(1)``）和关闭（``buzzer.value(0)``）四次，每次都有 0.3 秒的延时。
   * 响完四次后，停顿 1 秒，然后循环重复。


**拓展实验**

* **改变蜂鸣时长**：调整 ``utime.sleep(0.3)`` 的值可以让蜂鸣时间变长或变短。
* **改变蜂鸣次数**：修改循环的迭代次数，让蜂鸣器响更多次或更少次。
* **添加按键控制**：尝试将一个按键连接到 GP14，并修改代码，使其仅在按键被按下时才蜂鸣。

**小结**

在本课中，你学习了如何使用三极管和 Raspberry Pi Pico 2 W 控制有源蜂鸣器。你现在已经基本了解如何使用数字输出器件在项目中发出声音。相同的原理也可以应用于其他输出器件，例如 LED、电机等。
