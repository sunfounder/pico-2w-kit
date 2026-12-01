.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_neopixel:

3.3 RGB LED 灯带
======================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 和 MicroPython 控制 **RGB 灯带** （具体为 WS2812 型号）。

WS2812 是一种智能 LED，它将控制电路和 RGB 芯片集成在 5050 尺寸的 LED 封装中。每个 LED 都有内置控制器，因此我们可以用一根数据线单独控制每个 LED。这意味着可以独立改变灯带上每个 LED 的颜色和亮度。


* :ref:`cpn_ws2812`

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
        - :ref:`cpn_ws2812`
        - 1
        - |link_ws2812_buy|


**原理图**

|sch_ws2812|


**接线**


|wiring_ws2812|

注意电流消耗。Pico 的 VBUS 引脚可以为少量 LED（例如 8 个）供电，但使用更多 LED 时可能需要外部电源，以免使 Pico 过载。


    

**编写代码**

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``3.3_rgb_led_strip.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

    * 这里需要使用名为 ``ws2812.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。


.. code-block:: python

    import machine
    from ws2812 import WS2812

    # Initialize the LED strip
    led_strip = WS2812(machine.Pin(0), 8)  # Using GP0, 8 LEDs

    # Set colors for each LED
    led_strip[0] = [255, 0, 0]     # Red
    led_strip[1] = [0, 255, 0]     # Green
    led_strip[2] = [0, 0, 255]     # Blue
    led_strip[3] = [255, 255, 0]   # Yellow
    led_strip[4] = [0, 255, 255]   # Cyan
    led_strip[5] = [255, 0, 255]   # Magenta
    led_strip[6] = [255, 255, 255] # White
    led_strip[7] = [128, 128, 128] # Gray

    # Update the LED strip to show the colors
    led_strip.write()

运行这段代码时，连接到 GP0 引脚、包含 8 个 LED 的 WS2812 灯带会显示以下颜色：

* **LED 0**：红色（255, 0, 0）
* **LED 1**：绿色（0, 255, 0）
* **LED 2**：蓝色（0, 0, 255）
* **LED 3**：黄色（255, 255, 0）
* **LED 4**：青色（0, 255, 255）
* **LED 5**：品红色（255, 0, 255）
* **LED 6**：白色（255, 255, 255）
* **LED 7**：灰色（128, 128, 128）

**代码解析**

#. 导入库：

   * ``machine``：提供对硬件相关功能的访问。
   * ``WS2812``：用于控制 WS2812 灯带的库。

#. 初始化灯带：

   * ``led_strip = WS2812(machine.Pin(0), 8)``：初始化连接到 GP0 引脚、包含 8 个 LED 的灯带。

#. 设置颜色：

   * ``led_strip[0] = [255, 0, 0]``：使用 RGB 值（红、绿、蓝）为每个 LED 指定颜色，取值范围为 0 到 255。

#. 更新灯带：

   * ``led_strip.write()``：将颜色数据发送到灯带以显示颜色。

**来做一个流动彩虹效果吧！**

现在，我们将通过随机生成颜色并沿灯带移动，制作一个多彩的流动灯光效果。

.. code-block:: python

    import machine
    from ws2812 import WS2812
    import utime
    import urandom

    # Number of LEDs in the strip
    NUM_LEDS = 8

    # Initialize the LED strip with 8 LEDs
    led_strip = WS2812(machine.Pin(0), NUM_LEDS)

    def flowing_light():
        # Shift colors along the strip
        for i in range(NUM_LEDS - 1, 0, -1):
            led_strip[i] = led_strip[i - 1]
        # Generate a random color for the first LED
        led_strip[0] = [urandom.getrandbits(8), urandom.getrandbits(8), urandom.getrandbits(8)]
        # Update the strip
        led_strip.write()
        # Small delay for smooth animation
        utime.sleep_ms(100)

    # Main loop
    while True:
        flowing_light()


代码运行时，灯带会呈现随机颜色的流动动态效果：每个循环在开头加入一种新的随机颜色，并逐步向末端移动。

**代码解析**

#. 随机颜色生成：生成一个随机 RGB 颜色，每个分量的取值范围为 0 到 255。

   .. code-block:: python

        [urandom.getrandbits(8), urandom.getrandbits(8), urandom.getrandbits(8)]

#. 移动颜色：将每个 LED 的颜色移到下一个位置，形成流动效果。

   .. code-block:: python

        for i in range(NUM_LEDS - 1, 0, -1):
            led_strip[i] = led_strip[i - 1]

#. 无限循环：持续更新灯带，使动画一直运行。

   .. code-block:: python

        while True:
            flowing_light()

**拓展实验**

* **调整速度**：修改 ``utime.sleep_ms(100)`` 可以让流动效果更快或更慢。
* **更多 LED**：如果你有更长的灯带，请相应修改 ``WS2812(machine.Pin(0), number_of_leds)`` 中的数字。
* **自定义动画**：尝试不同的图案和颜色组合，创作属于自己的动画。

**小结**

你已经成功学会如何使用 Raspberry Pi Pico 2 W 和 MicroPython 控制 RGB LED 灯带！这为制作绚丽灯光秀、氛围照明，甚至互动艺术项目开启了无限可能。



