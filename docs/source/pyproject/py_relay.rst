.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_relay:

2.16 控制另一个电路
=================================

本课中，我们将学习如何使用 **继电器** 和 Raspberry Pi Pico 2 W 控制另一个电路。继电器就像一个由低压电路（如 Pico）控制的开关，用来操作高压电路。例如，你可以用继电器打开一盏灯或任何其他设备，从而实现对电器的自动化控制。

.. warning::
    改装电器存在极大危险，请勿轻易尝试，请在专业人员指导下进行。

* :ref:`cpn_relay`

这里我们仅以面包板电源模块供电的简单电路为例，演示如何使用继电器控制它。

* :ref:`cpn_power_module`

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
        - :ref:`cpn_diode`
        - 1
        - 
    *   - 7
        - :ref:`cpn_relay`
        - 1
        - |link_relay_buy|


**接线**

首先搭建一个用于控制继电器的低压电路。驱动继电器需要较大的电流，因此要用到三极管，这里我们使用 S8050。

|sch_relay_1|

* 继电器吸合：

  * 当 Pico 向 GP15 输出 **高电平信号** （3.3V）时，三极管为继电器线圈通电。
  * 三极管让电流流过继电器，使内部的开关动作。
  * 继电器切换时会发出“咔哒”声，表示对负载电路的控制。

* 续流二极管：

  * 二极管并联在继电器线圈两端，保护三极管免受继电器关断时产生的电压尖峰损坏。

**接线图**

|wiring_relay_1|



下面的代码将控制继电器，每两秒把所连接的电路通断一次。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.16_control_another_circuit.py``，或把代码复制到 Thonny 中，然后点击 "Run" 或按 F5 运行。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime

    # Initialize the relay pin on GP15
    relay = machine.Pin(15, machine.Pin.OUT)

    while True:
        relay.value(1)  # Turn the relay on
        utime.sleep(2)  # Wait for 2 seconds
        relay.value(0)  # Turn the relay off
        utime.sleep(2)  # Wait for 2 seconds

运行代码后，你应当每两秒听到继电器发出一次 "click" 声，说明电路正在被通断切换。

**拓展实验**

* **设置定时器**：修改代码，让继电器吸合 10 分钟后自动断开。
* **控制家用电器**：在适当指导下，你可以将高压设备接到继电器上，完成开关灯或风扇等自动化任务。

  * 电路应当是这样的：为了安全地演示如何控制外部电路，我们会加一个锂电池充电模块来给 LED 供电。这模拟了你如何控制更高电压的设备（如家用电器）。修改电路的方法如下：

    |sch_relay_2|
  
    |wiring_relay_2|

  * 控制继电器的代码：

    .. code-block:: python

        import machine
        import utime

        # Initialize the relay pin on GP15
        relay = machine.Pin(15, machine.Pin.OUT)

        while True:
            relay.value(1)  # Turn the relay on
            utime.sleep(2)  # Wait for 2 seconds
            relay.value(0)  # Turn the relay off
            utime.sleep(2)  # Wait for 2 seconds

    当继电器被触发（GP15 输出高电平）时，继电器的常开（NO）引脚与公共（C）引脚接通，外部锂电池充电模块的电流便流过 LED。LED 会点亮，模拟继电器如何控制外部电器。

    当继电器断开（GP15 输出低电平）时，常开（NO）引脚与公共（C）引脚断开，外部电源被切断，LED 熄灭。

**控制真实电器的安全注意事项**

本示例使用一个 LED 和锂电池充电模块来演示继电器的控制。如果你要控制更高电压的设备（如家用电器），请确保：

* **合适的额定电压**：使用额定电压和额定电流适合你所用电器的继电器。
* **隔离**：为了安全，请确保低压控制电路（如 Pico）与高压电器电路之间有良好的隔离。
* **保险丝保护**：考虑加装保险丝或断路器，以防短路或过载。
* **专业指导**：操作高压电路时，务必寻求专业指导以确保安全运行。

本项目可以作为家庭自动化的基础，例如根据定时器或连接到 Raspberry Pi Pico 2 W 的传感器来控制灯、风扇或其他设备。

**使用 NC 端子**

* 如果将受控电路接在 COM 与 NC 之间：

  * 继电器未通电时，电路闭合（开启）。
  * 继电器通电时，电路断开（关闭）。
  * 示例：控制外部设备
  * 警告：在没有相应知识和安全措施的情况下，请勿尝试控制高压设备。

* 如果你想控制一个小型直流电机或其他设备：

  * 用你想控制的设备替换 LED。
  * 确保设备的电压和电流要求相互匹配。
  * 为该设备提供合适的电源。
  * 将设备与继电器的 COM 和 NO（或 NC）端子串联。


**小结**

通过使用继电器控制外部电路，你学会了如何开关外部设备，例如 LED，甚至更高电压的电器。这为制作可通过代码控制的自动化智能设备打开了大门，为家居自动化和其他项目带来无限可能。
