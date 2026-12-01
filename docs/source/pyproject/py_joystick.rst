.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_joystick:

4.1 拨动摇杆
================================

本课中，我们将学习如何将 **摇杆** 与 Raspberry Pi Pico 2 W 配合使用，读取模拟值并检测按键按下。摇杆是一种常见的输入设备，可控制沿两个轴（X 轴和 Y 轴）的移动，通常还带有一个按下时触发的按键（Z 轴）。

* :ref:`cpn_joystick`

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
        - :ref:`cpn_joystick`
        - 1
        - 

**认识摇杆**

典型的摇杆模块由两个互成直角的电位器组成：

* **X 轴电位器**：测量左右方向的移动。
* **Y 轴电位器**：测量上下方向的移动。
* **Z 轴（开关）**：按下摇杆时触发的数字按键。

通过读取 X 轴和 Y 轴的模拟值，可以确定摇杆的位置。Z 轴按键则可用于检测摇杆是否被按下。


**原理图**

|sch_joystick|

SW 引脚连接了一个 10K 上拉电阻，这样在摇杆未被按下时，SW 引脚（Z 轴）才能获得稳定的高电平；否则 SW 处于悬空状态，输出值可能在 0/1 之间变化。

**接线**

|wiring_joystick|


**编写代码**

让我们编写一个 MicroPython 程序，读取摇杆的 X 和 Y 位置并检测按键按下。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``4.1_toggle_the_joystick.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

    

.. code-block:: python

    import machine
    import utime

    # Initialize ADC for X and Y axes
    x_adc = machine.ADC(27)  # GP27
    y_adc = machine.ADC(26)  # GP26

    # Initialize digital input for the switch
    z_button = machine.Pin(22, machine.Pin.IN, machine.Pin.PULL_UP)

    while True:
        # Read the analog values (0-65535)
        x_value = x_adc.read_u16()
        y_value = y_adc.read_u16()
        
        # Read the button state (0 or 1)
        z_state = z_button.value()
        
        # Print the values
        print("X:", x_value, "Y:", y_value, "Button:", z_state)
        
        # Small delay to make the output readable
        utime.sleep(0.2)


**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件相关功能的访问。
   * ``utime``：包含用于延时的与时间相关的函数。

#. 初始化 ADC 输入：

   我们在 GP27 和 GP26 引脚上设置模数转换器（ADC），以读取摇杆的 X 和 Y 位置。

   .. code-block:: python

      x_adc = machine.ADC(27)  # X-axis connected to GP27
      y_adc = machine.ADC(26)  # Y-axis connected to GP26

#. 初始化数字输入：

   * 将 GP22 配置为带内部上拉电阻的数字输入，用于摇杆的按键（Z 轴）。
   * ``machine.Pin.PULL_UP`` 参数确保按键未按下时引脚读到高电平（1），按下时读到低电平（0）。

   .. code-block:: python

      z_button = machine.Pin(22, machine.Pin.IN, machine.Pin.PULL_UP)

#. 读取数值的主循环：

   * 读取模拟值：``read_u16()`` 读取表示电压水平的 16 位数值（0 到 65535）。
   * 打印数值：在控制台中显示 X、Y 位置和按键状态。

   .. code-block:: python

      while True:
          x_value = x_adc.read_u16()
          y_value = y_adc.read_u16()
          z_state = z_button.value()
          
          print("X:", x_value, "Y:", y_value, "Button:", z_state)
          
          utime.sleep(0.2)

运行程序后，打开 Thonny 中的 Shell 或 REPL 窗口。

* 你应该能看到 X、Y 和 Button 的值被打印出来。
* 向不同方向移动摇杆并按下按键，观察数值的变化。

**数值含义**

* X 和 Y 值：

  * 范围为 0 到 65535。
  * 居中位置：约 32768。
  * 最左或最上：接近 0。
  * 最右或最下：接近 65535。

* 按键状态：

  * 未按下：1。
  * 按下：0。

**拓展实验**

* 归一化数值：

  将原始 ADC 值转换为 -100 到 100 的范围，便于解读。

  .. code-block:: python

    import machine
    import utime

    # Initialize ADC for X and Y axes
    x_adc = machine.ADC(27)  # GP27
    y_adc = machine.ADC(26)  # GP26

    # Initialize digital input for the switch
    z_button = machine.Pin(22, machine.Pin.IN, machine.Pin.PULL_UP)

    # Function to normalize ADC values to a range of -100 to 100
    def normalize(value):
        return int((value - 32768) / 327.68)

    while True:
        # Read the analog values (0-65535)
        x_value = x_adc.read_u16()
        y_value = y_adc.read_u16()
        
        # Read the button state (0 or 1)
        z_state = z_button.value()
        
        # Normalize the values to -100 to 100
        x_normalized = normalize(x_value)
        y_normalized = normalize(y_value)
        
        # Print the normalized values
        print("X:", x_normalized, "Y:", y_normalized, "Button:", z_state)
        
        # Small delay to make the output readable
        utime.sleep(0.2)


* 控制输出：

  使用摇杆输入控制 LED、舵机或电机。例如，根据 X 轴数值左右移动物体。

* 制作游戏手柄：

  结合摇杆输入来控制简单的游戏或图形输出。

**小结**

在本课中，你已学会如何使用 Raspberry Pi Pico 2 W 读取摇杆的模拟和数字输入。这些知识让你可以将摇杆控制集成到项目中，实现机器人、游戏或遥控器等交互应用。


