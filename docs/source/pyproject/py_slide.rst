.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_slide:

2.7 左右拨动
====================================

|img_slide|

本课中，我们将学习如何使用 **拨动开关** 配合 Raspberry Pi Pico 2 W 检测其位置（左或右），并据此执行相应动作。拨动开关是一种简单的机械器件，它会根据位置将公共（中间）引脚连接到两个外侧引脚之一。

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
        - :ref:`cpn_slide_switch`
        - 1
        - 

**原理图**

|img_slide|

拨动开关有三个引脚：

- **引脚 1**：开关拨向一侧（例如左侧）时接通
- **引脚 2**：公共引脚（中间引脚）
- **引脚 3**：开关拨向另一侧（例如右侧）时接通

通过读取公共引脚上的电压，我们可以判断开关的位置。

**电路图**

|sch_slide|

当你将拨动开关拨到右侧或左侧时，GP14 会得到不同的电平。

10K 电阻的作用是在拨动过程中（未拨到最左端也未拨到最右端时）让 GP14 保持低电平。

拨动开关时，机械触点会产生快速抖动的噪声信号，称为“抖动”。连接在 GP14 与 GND 之间的电容有助于滤除这些快速波动，提供更干净的电平信号。

* 开关拨到右侧：

  * 引脚 2（GP14）通过引脚 1 连接到 **3.3V**。
  * GPIO 引脚读取到 **高电平** （1）。

* 开关拨到左侧：

  * 引脚 2（GP14）通过引脚 3 连接到 **GND**。
  * GPIO 引脚读取到 **低电平** （0）。

* 开关处于中间位置：

  * 引脚 2（GP14）既未连接 **3.3V**，也未连接 **GND**。
  * 下拉电阻使 GPIO 引脚保持 **低电平** （0）。
  * 电容有助于减少开关抖动（机械动作引起的噪声）。


**接线**

|wiring_slide|

**编写代码**

我们将编写一个 MicroPython 程序，检测拨动开关的位置并据此打印相应信息。

.. note::

  * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.7_slide_switch.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。

  * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

  

.. code-block:: python

  import machine
  import utime

  # Initialize GP14 as an input
  slide_switch = machine.Pin(14, machine.Pin.IN)

  while True:
      switch_state = slide_switch.value()
      if switch_state == 1:
          print("Switch is toggled to the LEFT!")
      else:
          print("Switch is toggled to the RIGHT!")
      utime.sleep(0.5)

运行代码后，你将观察到以下现象：

* **拨到右边**：控制台中应显示“Switch is toggled to the RIGHT!”。
* **拨到左边**：控制台中应显示“Switch is toggled to the LEFT!”。


**代码解析**

#. 导入模块：

   * ``import machine``：访问硬件功能。
   * ``import utime``：使用与时间相关的函数。

#. 初始化拨动开关引脚：

   * ``slide_switch = machine.Pin(14, machine.Pin.IN)``：将 GP14 设为输入引脚。

#. 主循环：

   * ``while True``：创建无限循环，持续检测开关状态。
   * ``switch_state = slide_switch.value()``：读取开关当前状态。
   * ``if switch_state == 1``：检查 GPIO 引脚是否为高电平（开关拨到左边）。
   * ``print("Switch is toggled to the RIGHT!")``：打印一条信息。
   * ``else``：如果 GPIO 引脚为低电平（开关拨到右边或位于中间）。
   * ``print("Switch is toggled to the LEFT!")``：打印一条信息。
   * ``utime.sleep(0.5)``：加入短暂延时，为开关消抖，避免控制台被刷屏。


**另一种方案：使用内部下拉电阻**

Raspberry Pi Pico 2 W 允许启用内部下拉电阻，从而省去外部电阻。

* 修改电路：

  移除外部的 10 kΩ 电阻和 0.1 µF 电容。

* 修改后的代码：

  .. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input with internal pull-down resistor
    slide_switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)

    while True:
        switch_state = slide_switch.value()
        if switch_state == 1:
            print("Switch is toggled to the LEFT!")
        else:
            print("Switch is toggled to the RIGHT!")
        utime.sleep(0.5)
  
**实际应用**

* **模式选择**：用开关在程序的不同模式之间切换。
* **电源控制**：控制电路中某些部分的供电。
* **用户输入**：为你的项目提供简单的用户控制。

**拓展实验**

* 添加 LED 指示：

  用合适的电阻将一个 LED 连接到另一个 GPIO 引脚（例如 GP15）。修改代码，根据开关位置点亮或熄灭该 LED。

  .. code-block:: python

    import machine
    import utime

    slide_switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
    led = machine.Pin(15, machine.Pin.OUT)

    while True:
        if slide_switch.value() == 1:
            led.value(1)  # Turn on the LED
        else:
            led.value(0)  # Turn off the LED
        utime.sleep(0.1)

* 检测中间位置：

  要检测开关是否位于中间（既不在左也不在右），你需要修改接线和代码，以读取全部三种状态。

**小结**

在 Raspberry Pi Pico 2 W 上使用拨动开关，可为你的项目添加物理输入控制。只要了解如何读取开关状态并处理开关抖动等问题，你就能做出互动性更强、更易用的应用。

