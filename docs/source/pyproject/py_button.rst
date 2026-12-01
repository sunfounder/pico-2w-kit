.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_button:

2.5 读取按键值
==============================================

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
        - 1(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_button`
        - 1
        - |link_button_buy|

**电路图**

|sch_button|

只要按键一端接 3.3v，另一端接 GP14，那么按下按键时 GP14 就会变为高电平。然而，按键未按下时，GP14 处于悬空状态，可能是高电平也可能是低电平。为了在按键未按下时获得稳定的低电平，需要通过一个 10K 下拉电阻将 GP14 再次连接到 GND。

* **按键未按下**：GP14 引脚通过电阻连接到 GND，因此读数为 **LOW (0)**。
* **按键按下**：GP14 引脚通过按键连接到 3.3V，因此读数为 **HIGH (1)**。


**接线图**




.. Let's follow the direction of the circuit to build the circuit!

.. 1. Connect the 3V3 pin of Pico 2 W to the positive power bus of the breadboard.
.. #. Insert the button into the breadboard and straddle the central dividing line.

.. note::
    四脚按键的形状像字母 H。它左侧的两个引脚或右侧的两个引脚是相连的，也就是说，当它跨过中间的空隙时，会把同一行号的两半行连接起来。（例如在我的电路中，E23 和 F23 已经相连，E25 和 F25 也是如此。）

    在按键被按下之前，左右两侧的引脚彼此独立，电流无法从一侧流向另一侧。

.. #. Use a jumper wire to connect one of the button pins to the positive bus (mine is the pin on the upper right).
.. #. Connect the other pin (upper left or lower left) to GP14 with a jumper wire.
.. #. Use a 10K resistor to connect the pin on the upper left corner of the button and the negative bus.
.. #. Connect the negative power bus of the breadboard to Pico's GND.

|wiring_button|

**编写代码**

我们将编写一个简单的程序，在按键被按下时打印一条消息。

.. note::

  * 打开 ``2.5_read_button_value.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。
  * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input pin
    button = machine.Pin(14, machine.Pin.IN)

    while True:
        if button.value() == 1:
            print("Button pressed!")
            utime.sleep(0.2)  # Debounce delay

运行代码后，你将观察到以下现象：

* **未按下**：不显示任何消息。
* **已按下**：每次按下开关时，控制台都会显示 "Button pressed!"。



**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件功能的访问。
   * ``utime``：让我们可以使用延时等与时间相关的函数。

#. 设置按键引脚：

   * ``button = machine.Pin(14, machine.Pin.IN)``：将 GPIO 引脚 14 初始化为输入。

#. 主循环：

   * ``while True``：创建一个无限循环。
   * ``if button.value() == 1``：检查按键是否被按下。
   * 当引脚读取到高电平时（按键被按下），``button.value()`` 返回 1。
   * ``print("Button pressed!")``：向控制台打印一条消息。
   * ``utime.sleep(0.2)``：等待 200 毫秒，为按键消抖。

**另一种接线：上拉电阻**

你也可以使用上拉电阻配置来连接按键。

#. 在 GP14 和 3.3V 电源轨之间连接一个 10kΩ 电阻。这样在按键未被按下时，引脚被拉高。

    |sch_button_pullup|

    |wiring_button_pullup|

   * **按键未按下**：GP14 引脚通过电阻连接到 3.3V，因此读取为高电平（1）。
   * **按键按下**：GP14 引脚通过按键连接到 GND，因此读取为低电平（0）。

#. 上拉配置的修改代码。

   .. code-block:: python
   
       import machine
       import utime
   
       # Initialize GP14 as an input pin
       button = machine.Pin(14, machine.Pin.IN)
   
       while True:
           if button.value() == 0:
               print("Button pressed!")
               utime.sleep(0.2)

**使用内部上拉/下拉电阻**

Raspberry Pi Pico 2 W 允许你启用内部上拉或下拉电阻，无需使用外部电阻。

使用内部电阻可以简化接线，并节省面包板上额外外部电阻所占的空间。

* 启用内部下拉电阻：

  .. code-block:: python
  
      import machine
      import utime
  
      # Initialize GP14 as an input with an internal pull-down resistor
      button = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
  
      while True:
          if button.value() == 1:
              print("Button pressed!")
              utime.sleep(0.2)

* 启用内部上拉电阻：

  .. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input with an internal pull-up resistor
    button = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_UP)

    while True:
        if button.value() == 0:
            print("Button pressed!")
            utime.sleep(0.2)

**拓展实验**

* **多个按键**：将更多按键连接到其他 GPIO 引脚，并修改代码以处理多个输入。
* **LED 控制**：将按键输入与 LED 输出结合，在按键被按下时切换 LED 状态。

.. code-block:: python

    import machine
    import utime

    button = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
    led = machine.Pin(15, machine.Pin.OUT)
    led_state = False

    while True:
        if button.value() == 1:
            led_state = not led_state  # Toggle LED state
            led.value(led_state)
            utime.sleep(0.2)

**小结**

读取按键输入是微控制器编程中的一项基本技能。它可以让你制作的项目具有交互性，并能响应用户输入。了解如何使用上拉和下拉电阻，可以确保从输入器件获得可靠、稳定的读数。
