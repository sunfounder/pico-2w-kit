.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_rgb:


2.4 彩色灯光
==============================================

本课中，我们将探索如何使用 RGB LED 和 Raspberry Pi Pico 2 W 产生各种颜色。通过调整红、绿、蓝三色的强度，我们可以混合光线，产生丰富的颜色。这一概念基于加色法混色原理。

**什么是加色法混色？**

加色法混色就是将不同颜色的光组合起来产生新的颜色。当红、绿、蓝三色光以不同强度组合时，可以产生可见光谱中的任何颜色。例如：

* **红 + 绿 = 黄**
* **红 + 蓝 = 品红**
* **绿 + 蓝 = 青**
* **红 + 绿 + 蓝 = 白**

|img_rgb_mix|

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
        - 3(1-330Ω, 2-220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_rgb`
        - 1
        - |link_rgb_led_buy|

**原理图**

|sch_rgb|

PWM 引脚 GP13、GP14 和 GP15 分别控制 RGB LED 的红色、绿色和蓝色引脚，公共阴极引脚连接到 GND。通过在这些引脚上以不同的 PWM 值叠加光线，RGB LED 就能显示出特定的颜色。


**接线图**

|img_rgb_pin|

RGB LED 有 4 个引脚：长脚是公共阴极，通常连接到 GND；紧邻最长脚左侧的引脚是红色；右侧的两个引脚分别是绿色和蓝色。

红色 LED 使用更大的阻值，因为在相同电流下它通常比绿色和蓝色 LED 更亮。


|wiring_rgb|



**编写代码**

我们将编写一个 MicroPython 程序，使用脉宽调制（PWM）控制每种颜色的强度，从而产生不同的颜色。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.4_colorful_light.py``，或把代码复制到 Thonny 中，然后点击 "Run" 或按 F5 运行。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine
    import utime

    # Initialize PWM for red, green, and blue pins
    red = machine.PWM(machine.Pin(13))
    green = machine.PWM(machine.Pin(14))
    blue = machine.PWM(machine.Pin(15))

    # Set the PWM frequency
    red.freq(1000)
    green.freq(1000)
    blue.freq(1000)

    def map_value(x, in_min, in_max, out_min, out_max):
        # Map a value from one range to another
        return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)

    def set_color(r, g, b):
        # Set the color by adjusting duty cycles
        red.duty_u16(map_value(r, 0, 255, 0, 65535))
        green.duty_u16(map_value(g, 0, 255, 0, 65535))
        blue.duty_u16(map_value(b, 0, 255, 0, 65535))

    # Example: Set the color to orange
    set_color(255, 165, 0)

运行代码后，RGB LED 会发出橙色的光。

**代码解析**

#. 导入库：

   * ``machine``：用于访问与硬件相关的函数。
   * ``utime``：提供与时间相关的函数（本示例未使用，但对制作动画很有用）。

#. 初始化 PWM 对象：

   * 为连接 RGB LED 的红、绿、蓝引脚创建 PWM 对象，并把所有颜色的 PWM 频率设为 1000 Hz。

   .. code-block:: python

        # Initialize PWM for red, green, and blue pins
        red = machine.PWM(machine.Pin(13))
        green = machine.PWM(machine.Pin(14))
        blue = machine.PWM(machine.Pin(15))

        # Set the PWM frequency
        red.freq(1000)
        green.freq(1000)
        blue.freq(1000)

#. 定义 ``map_value`` 函数：

   * 由于 ``duty_u16`` 方法接受 0 到 65535 的值，而颜色值通常在 0 到 255 之间，因此需要把 0-255 的范围映射到 0-65535。
   * ``map_value`` 函数会相应地缩放输入值。

   .. code-block:: python

        def map_value(x, in_min, in_max, out_min, out_max):
            # Map a value from one range to another
            return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)

#. 定义 ``set_color`` 函数：

   该函数接收 RGB 值（每个都在 0 到 255 之间），并在映射后设置每个颜色通道的占空比。

   .. code-block:: python

        def set_color(r, g, b):
            # Set the color by adjusting duty cycles
            red.duty_u16(map_value(r, 0, 255, 0, 65535))
            green.duty_u16(map_value(g, 0, 255, 0, 65535))
            blue.duty_u16(map_value(b, 0, 255, 0, 65535))
    
#. 设置想要的颜色：

   调用 ``set_color(255, 165, 0)`` 把 RGB LED 设为橙色。你可以把这些值改成任意喜欢的 RGB 颜色。

**示例：颜色循环**

我们来改进代码，让它循环显示不同的颜色。

#. 要找出不同颜色的 RGB 值，你可以使用任意图形软件或在线取色工具。例如：

   * 红色：(255, 0, 0)
   * 绿色：(0, 255, 0)
   * 蓝色：(0, 0, 255)
   * 白色：(255, 255, 255)
   * 紫色：(128, 0, 128)

#. 编写代码。

   我们定义一个由 RGB 元组组成的列表，代表不同的颜色。 ``while True`` 循环会依次遍历每种颜色，把 RGB LED 设为该颜色，等待 1 秒后再切换到下一种颜色。

   .. code-block:: python
   
       import machine
       import utime
   
       # Initialize PWM for red, green, and blue pins
       red = machine.PWM(machine.Pin(13))
       green = machine.PWM(machine.Pin(14))
       blue = machine.PWM(machine.Pin(15))
   
       # Set the PWM frequency
       red.freq(1000)
       green.freq(1000)
       blue.freq(1000)
   
       def map_value(x, in_min, in_max, out_min, out_max):
           return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)
   
       def set_color(r, g, b):
           red.duty_u16(map_value(r, 0, 255, 0, 65535))
           green.duty_u16(map_value(g, 0, 255, 0, 65535))
           blue.duty_u16(map_value(b, 0, 255, 0, 65535))
   
       # List of colors to cycle through
       colors = [
           (255, 0, 0),     # Red
           (0, 255, 0),     # Green
           (0, 0, 255),     # Blue
           (255, 255, 0),   # Yellow
           (0, 255, 255),   # Cyan
           (255, 0, 255),   # Magenta
           (255, 255, 255)  # White
       ]
   
       while True:
           for color in colors:
               set_color(*color)
               utime.sleep(1)

运行这段代码后，RGB LED 会依次循环显示这些颜色：红、绿、蓝、黄、青、品红和白色。

每种颜色会显示 1 秒，然后切换到列表中的下一种颜色。

**小结**

通过用 PWM 控制 RGB LED 中红、绿、蓝三种成分的强度，我们可以调出极其丰富的颜色。本项目演示了加色混合的原理，也为用微控制器制作彩色灯光展示打下了基础。


**参考资料**

* |link_mpython_pwm|
