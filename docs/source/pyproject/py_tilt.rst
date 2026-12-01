.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_tilt:


2.6 倾斜它！
==========================

|img_tilt|

本课中，我们将学习如何使用倾斜开关配合 Raspberry Pi Pico 2 W 检测方向变化。倾斜开关是一种简单的器件，可以感知自身是直立还是倾斜，因此适用于运动检测、方向感应，或作为基于位置的触发装置。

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
        - :ref:`cpn_tilt`
        - 1
        - 

**电路图**

|sch_tilt|

* **直立时（开关闭合）**：

  * 倾斜开关将 **3.3V** 直接连接到 **GP14**。
  * GPIO 引脚读取到 **高电平** （1）。

* **倾斜时（开关断开）**：

  * 倾斜开关将 **3.3V** 与 **GP14** 断开。
  * 下拉电阻将 **GP14** 拉向 **GND**。
  * GPIO 引脚读取到 **低电平** （0）。

* :ref:`cpn_tilt`

**接线**

|wiring_tilt|



**编写代码**

我们将编写一个简单的 MicroPython 程序，检测倾斜开关的状态，并在开关倾斜时打印信息。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.6_tilt_switch.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input pin
    tilt_switch = machine.Pin(14, machine.Pin.IN)

    while True:
        if tilt_switch.value() == 0:
            print("Tilt detected!")
            utime.sleep(1)  # Delay to avoid multiple rapid detections

运行代码后，你将观察到以下现象：

* 让倾斜开关保持竖直，此时不应出现任何信息。
* 倾斜面包板或开关，控制台中应出现“Tilt detected!”。

**代码解析**

#. 导入模块：

   * ``import machine``：让我们能访问硬件组件。
   * ``import utime``：让我们可以使用与时间相关的函数。

#. 初始化倾斜开关引脚：

   * ``tilt_switch = machine.Pin(14, machine.Pin.IN)``：将 GP14 设为输入引脚。

#. 主循环：

   * ``while True``：创建无限循环，持续检测倾斜开关状态。
   * ``if tilt_switch.value() == 0``：检查 GPIO 引脚是否读到低电平（0），表示开关已倾斜。
   * ``print("Tilt detected!")``：检测到倾斜时输出一条信息。
   * ``utime.sleep(1)``：加入 1 秒延时，为开关消抖并避免重复检测。

**另一种接线方式：使用内部下拉电阻**

Raspberry Pi Pico 2 W 允许启用内部上拉或下拉电阻，从而省去外部电阻。

.. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input pin with internal pull-down resistor
    tilt_switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)

    while True:
        if tilt_switch.value() == 1:
            print("Tilt detected!")
            utime.sleep(1)

启用内部下拉电阻（``machine.Pin.PULL_DOWN``）后，没有施加电压时 GPIO 引脚默认处于低电平。当倾斜开关竖直（闭合）时，它把 3.3V 接到 GP14，引脚读到高电平（1）。

**实际应用**

* **姿态检测**：判断设备是竖直还是倾斜状态。
* **动作触发事件**：检测到移动时激活报警、通知或动作。
* **互动项目**：作为输入来控制响应倾斜的游戏或装置。

**拓展实验**

* 添加 LED 指示：

用合适的电阻将一个 LED 连接到另一个 GPIO 引脚（例如 GP15）。修改代码，在检测到倾斜时点亮该 LED。

.. code-block:: python

    import machine
    import utime

    tilt_switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
    led = machine.Pin(15, machine.Pin.OUT)

    while True:
        if tilt_switch.value() == 1:
            print("Tilt detected!")
            led.value(1)  # Turn on the LED
            utime.sleep(1)
        else:
            led.value(0)  # Turn off the LED

* 与其他传感器配合：

  将倾斜开关与按键或光敏传感器等其他传感器组合，实现更复杂的交互。

**小结**

在 Raspberry Pi Pico 2 W 项目中加入倾斜开关，就能基于姿态和移动为项目增添新的交互维度。掌握如何读取倾斜开关这类传感器的数字输入，可以提升你制作动态、响应式电子装置的能力。
