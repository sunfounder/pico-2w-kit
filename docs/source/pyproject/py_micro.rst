.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_micro:

2.8 轻轻按下
==========================

|img_micro_switch|

本课中，我们将学习如何将 **微动开关** （也称限位开关）与 Raspberry Pi Pico 2 W 配合使用，检测它何时被按下或松开。微动开关常用于微波炉门、打印机盖板等设备，或作为 3D 打印机的限位开关，因为它可靠且能承受频繁触发。

* :ref:`cpn_micro_switch`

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
        - :ref:`cpn_capacitor`
        - 1(104)
        - |link_capacitor_buy|
    *   - 7
        - :ref:`cpn_micro_switch`
        - 1
        - 

**认识微动开关**

微动开关通常有三个引脚：

|img_micro_switch|

- **公共端（C）**：中间的引脚。
- **常开端（NO）**：开关 **被按下** 时与公共端连通。
- **常闭端（NC）**：开关 **未被按下** 时与公共端连通。

合理连接开关后，我们就可以通过读取 GPIO 引脚上的电压电平来检测它是否被按下。

**原理图**

|sch_limit_sw|

默认情况下 GP14 为低电平，按下时 GP14 变为高电平。

10K 电阻的作用是在按下期间让 GP14 保持低电平。

按下机械开关时，触点可能发生抖动，导致在断开与闭合状态之间快速多次切换。连接在 GP14 与 GND 之间的电容有助于滤除这种噪声。

* **开关未被按下**：

  * **公共端（C）** 与 **NC** 引脚连通，而 **NC** 引脚连接到 **GND**。
  * **GP14** 读到 **低电平** （0V）。

* **开关被按下**：

  * **公共端（C）** 与 **NO** 引脚连通，而 **NO** 引脚连接到 **3.3V**。
  * **GP14** 读到 **高电平** （3.3V）。


**接线**

|wiring_limit_sw|


**编写代码**

我们将编写一个 MicroPython 程序，检测微动开关是否被按下，并相应打印信息。

.. note::

  * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.8_micro_switch.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。

  * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

  

.. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input pin
    switch = machine.Pin(14, machine.Pin.IN)

    while True:
        if switch.value() == 1:
            print("The switch is pressed!")
            utime.sleep(0.5)  # Debounce delay

运行代码后，你将观察到以下现象：

* **未按下**：不显示任何消息。
* **按下**：每次按下开关时，控制台应显示 "The switch is pressed!"。

**代码解析**

#. 导入模块：

   * ``import machine``：访问硬件功能。
   * ``import utime``：与时间相关的函数。

#. 初始化开关引脚：

   * ``switch = machine.Pin(14, machine.Pin.IN)``：将 GP14 设置为输入引脚。

#. 主循环：

   * ``while True``：开始一个无限循环。
   * ``if switch.value() == 1``：检查开关是否被按下（GP14 读到高电平）。
   * ``print("The switch is pressed!")``：向控制台输出一条信息。
   * ``utime.sleep(0.5)``：增加延时对开关消抖，避免一次按下被多次检测。


**另一种接线方式：使用内部下拉电阻**

如果你想进一步简化接线，可以只依靠内部下拉电阻：

* 修改电路：

  * 移除外部的 10 kΩ 电阻和 0.1 µF 电容。
  * 微动开关连接：

    * **公共端（C）**：连接到 Pico 的 GP14。
    * **常开（NO）端子**：连接到 Pico 上的 3.3V。
    * **常闭端（NC）**：保持悬空不接。

* 修改后的代码：

  .. code-block:: python

      import machine
      import utime

      # Initialize GP14 as an input pin with an internal pull-down resistor
      switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)

      while True:
          if switch.value() == 1:
              print("The switch is pressed!")
              utime.sleep(0.5)  # Debounce delay
    

**实际应用**

* **限位检测**：将微动开关用作 CNC 机床或 3D 打印机的限位开关，检测运动极限位置。
* **安全联锁**：确保设备仅在满足特定条件时才运行（例如门已关闭）。
* **用户输入**：用于需要坚固可靠按键的项目。

**拓展实验**

* 控制一个 LED：

  用合适的电阻将 LED 连接到另一个 GPIO 引脚（例如 GP15）。修改代码，使开关被按下时点亮 LED。
  
  .. code-block:: python
    
    import machine
    import utime

    switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
    led = machine.Pin(15, machine.Pin.OUT)

    while True:
        if switch.value() == 1:
            led.value(1)  # Turn on the LED
            print("The switch is pressed!")
            utime.sleep(0.5)
        else:
            led.value(0)  # Turn off the LED

* 统计按下次数：

  修改代码，统计开关被按下的次数。

  * 控制一个 LED：

   .. code-block:: python

      import machine
      import utime

      switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
      count = 0

      while True:
          if switch.value() == 1:
              count += 1
              print("Switch pressed {} times".format(count))
              utime.sleep(0.5)

**小结**

配合 Raspberry Pi Pico 2 W 使用微动开关，可以可靠地检测物理操作。掌握如何连接开关以及如何在代码中读取其状态，是制作响应灵敏的交互式项目的关键。

