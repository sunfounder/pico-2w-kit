.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_led_bar:

2.2 显示电平
=============================

在本课中，我们将学习如何使用 Raspberry Pi Pico 控制 LED 光柱。LED 光柱由 10 个排成一行的 LED 组成，通常用于显示音量、信号强度或其他测量值等电平。我们将依次点亮 LED，以形成电平显示效果。

|img_led_bar_pin|

* :ref:`cpn_led_bar`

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
        - 10(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led_bar`
        - 1
        - 

**电路图**

|sch_ledbar|

本项目将 LED 光柱中的 10 个 LED 分别连接到 Raspberry Pi Pico 2 W。LED 的正极（阳极）连接到 GPIO 引脚 GP6 至 GP15。负极（阴极）通过 220Ω 电阻连接到 GND（接地）引脚。



**接线图**

|wiring_ledbar|

**编写代码**

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 路径下的 ``2.2_display_the_level.py`` 文件，或将此代码复制到 Thonny 中，然后点击 "Run Current Script" 或直接按 **F5** 运行。

    * 确保已在 Thonny 右下角选择 "MicroPython (Raspberry Pi Pico).COMxx" 解释器。

.. code-block:: python

  import machine
  import utime

  # Define the GPIO pins connected to the LEDs
  pins = [6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
  leds = []

  # Initialize each pin as an output and store it in the leds list
  for pin_number in pins:
      led = machine.Pin(pin_number, machine.Pin.OUT)
      leds.append(led)

  while True:
      # Turn on LEDs one by one to simulate increasing level
      for led in leds:
          led.value(1)  # Turn the LED on
          utime.sleep(0.2)
      # Turn off LEDs one by one to simulate decreasing level
      for led in leds:
          led.value(0)  # Turn the LED off
          utime.sleep(0.2)

运行程序后，LED 光柱上的 LED 会从第一个到最后一个依次点亮，形成逐格上升的电平显示效果。随后它们会逐个熄灭，模拟电平逐格下降。

**代码解析**

本项目使用 MicroPython 中的列表和循环来控制多个 LED，使代码高效且易于阅读。

下面我们来拆解代码的关键部分：

1. 导入模块：

   * ``import machine``：提供对 Raspberry Pi Pico 2 W 硬件功能的访问。
   * ``import utime``：让我们可以使用延时等与时间相关的函数。

2. 定义引脚并初始化 LED：

   * 我们创建一个列表 ``pins``，包含连接 LED 的 GPIO 引脚编号，并初始化一个空列表 ``leds`` 用于存放 LED 对象。

     .. code-block:: python

      # Define the GPIO pins connected to the LEDs
      pins = [6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
      leds = []
     
   * 使用 ``for`` 循环遍历每个引脚编号，将其设置为输出引脚，并把对应的 ``Pin`` 对象追加到 ``leds`` 列表中。
     
     .. code-block:: python

        for pin_number in pins:
            led = machine.Pin(pin_number, machine.Pin.OUT)
            leds.append(led)
     
3. 创建电平显示效果：

   * ``while True:`` 循环会一直运行。
   * 电平上升：

     * 使用 ``for`` 循环遍历 ``leds`` 列表中的每个 ``led``。
     * ``led.value(1)`` 点亮 LED。
     * ``utime.sleep(0.2)`` 在下一个 LED 点亮前增加 200ms 延时。
     
     .. code-block:: python

        for led in leds:
            led.value(1)
            utime.sleep(0.2)
     
   * 电平下降：

     * 使用另一个 ``for`` 循环逐个关闭每个 LED。
     * ``led.value(0)`` 关闭 LED。

     .. code-block:: python

        for led in leds:
            led.value(0)
            utime.sleep(0.2)
  
**拓展实验**

欢迎自行尝试修改代码：

* 改变速度：

  * 调整 ``utime.sleep(0.2)`` 中的延时，可让 LED 点亮得更快或更慢。

* 反转顺序：

  * 使用 ``reversed(leds)`` 反转 LED 的顺序。

    .. code-block:: python

        for led in reversed(leds):
            led.value(1)
            utime.sleep(0.2)
    
* 制作乒乓球效果：

  * 让 LED 从左到右依次点亮，再从右到左返回。

    .. code-block:: python

        while True:
            for led in leds:
                led.value(1)
                utime.sleep(0.1)
            for led in reversed(leds):
                led.value(0)
                utime.sleep(0.1)
    
**小结**

通过分别控制每个 LED，我们用 Raspberry Pi Pico 2 W 实现了一个简单而有效的电平显示。本项目展示了 Python 中列表和循环的强大之处，让我们能高效地管理多个输出。

掌握如何使用多个 GPIO 引脚，以及如何运用列表和循环等编程结构，对于实现更复杂的项目（如制作动画、控制多个传感器或搭建交互设备）至关重要。

**参考资料**

* |link_python_for|
* |link_python_list|
