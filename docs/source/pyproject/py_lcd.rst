.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_lcd:

3.4 液晶显示屏
===============================

在本课中，我们将学习如何在 Raspberry Pi Pico 2 W 上使用 **1602 LCD** 显示文字。LCD1602 是一种基于字符的液晶显示屏，可在 2 行上显示 16 个字符，非常适合需要显示消息、传感器读数或状态更新等信息的项目。

直接将 LCD 连接到微控制器通常需要大量 GPIO 引脚，会限制项目功能的发挥。为解决这个问题，我们可以使用带有 **I2C 接口** 的 LCD1602 模块。I2C 协议只使用两根数据线（SDA 和 SCL），因此只需两个 GPIO 引脚就能控制 LCD，把其他引脚留给额外的传感器或设备。

* :ref:`cpn_i2c_lcd`


**认识 Raspberry Pi Pico 2 W 上的 I2C**

Raspberry Pi Pico 2 W 支持通过多个 GPIO 引脚进行 I2C 通信，为项目提供灵活性。它有两个 I2C 总线，I2C0 和 I2C1，每个总线都可以映射到多组引脚。

以下是 Pico cpn_pico_2w 上支持 I2C 的引脚说明：

|pin_i2c|

你可以为 I2C0 或 I2C1 选择任意一组匹配的 SDA 和 SCL 引脚。这种灵活性让你可以避免与项目中外设的引脚冲突。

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
        - :ref:`cpn_i2c_lcd`
        - 1
        - |link_i2clcd1602_buy|

**原理图**

|sch_lcd|

**接线**

|wiring_lcd|

**编写代码**

让我们编写一个 MicroPython 程序，在 LCD1602 上显示消息。

.. note::

   * 打开 ``pico-2w-kit-main/micropython`` 中的 ``3.4_liquid_crystal_display.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
   * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
   * 这里需要使用名为 ``lcd1602.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。


.. code-block:: python

   from machine import I2C, Pin
   from lcd1602 import LCD
   import utime

   # Initialize I2C communication (I2C0)
   i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=400000)

   # Create an LCD object
   lcd = LCD(i2c)

   # Display the first message
   lcd.clear()
   lcd.message("Hello, World!")
   utime.sleep(2)

   # Move to the second line and display another message
   lcd.write(0, 1,"LCD1602 with I2C")  # Column 0, Line 1
   utime.sleep(5)

   # Clear the display
   lcd.clear()

运行代码后，你将看到：

* LCD 第一行应显示“Hello, World!”。
* 2 秒后，第二行将显示“LCD1602 with I2C”。
* 再过 5 秒后，显示内容会被清空。

**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件的访问。
   * ``lcd1602``：用于控制 LCD 的自定义库。
   * ``utime``：用于延时的与时间相关的函数。

#. 初始化 I2C 通信：

   .. code-block:: python
   
      i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=400000)
   
   * ``I2C(0, ...)``：使用 I2C0 总线。
   * ``sda=Pin(4)``：将 GP4 设为 SDA。
   * ``scl=Pin(5)``：将 GP5 设为 SCL。
   * ``freq=400000``：将 I2C 频率设置为 400kHz。

#. 创建 LCD 对象：

   * ``lcd = LCD(i2c)``：创建 LCD 类的实例，并传入 I2C 对象。

#. 显示消息：

   * ``lcd.clear()``：清除显示屏上的现有文字。
   * ``lcd.message("Hello, World!")``：在 LCD 上显示字符串“Hello, World!”。
   * ``utime.sleep(2)``：等待 2 秒后执行下一条命令。

#. 移动光标并显示更多文字：

   * ``lcd.write(0, 1,"LCD1602 with I2C")``：将光标移到第二行第一列，并在第二行显示该字符串。

#. 最后的延时与清屏：

   * ``utime.sleep(5)``：等待 5 秒
   * ``lcd.clear()``：清除显示。

**拓展实验**

* **显示自定义消息**：修改 ``lcd.message()`` 中的字符串，以显示你自己的消息。
* **使用换行**：由于 LCD1602 有两行，你可以使用 ``(0, 1, message[i:i+16])`` 将光标移到第二行。
* **制作滚动文字**：你可以通过在循环中更新显示来创建滚动效果。

  .. code-block:: python

      from machine import I2C, Pin
      from lcd1602 import LCD
      import utime

      # Initialize I2C communication (I2C0)
      i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=400000)

      # Create an LCD object
      lcd = LCD(i2c)

      message = "Scrolling Text Demo "
      lcd.clear()
      while True:
         for i in range(len(message)):
            lcd.write(0, 0, message[i:i+16])  # Display 16 characters at a time
            utime.sleep(0.3)

**故障排除提示**

* 字符错误或不显示：

  * 确保接线正确，尤其是 SDA 和 SCL 连接。
  * 确保 lcd1602 库中的 I2C 地址与你的 LCD 地址一致。常见默认值为 0x27 或 0x3F。

* 调整对比度：

  有些 LCD 模块带有对比度调节电位器。如果屏幕上什么都不显示，可以尝试调节它。

* 电源：

  确保 LCD 供电充足。如果使用 5V，请连接到 Pico 的 VSYS 引脚（若通过 USB 供电）或外部 5V 电源。

* 了解 I2C 地址

  如果你的 LCD 不显示文字，可能是它使用了不同的 I2C 地址。你可以扫描 I2C 总线上的设备：

  .. code-block:: python
  
      from machine import I2C, Pin
      i2c = I2C(0, sda=Pin(4), scl=Pin(5))
      devices = i2c.scan()

      # Print the I2C addresses in hexadecimal format
      print("I2C addresses found:", [hex(device) for device in devices])

  这会打印连接到 I2C 总线的设备地址。请更新 lcd1602.py 库或你的代码，使用正确的地址。

**小结**

你已经成功学会如何使用 Raspberry Pi Pico 2 的 I2C 接口控制 LCD1602 显示屏！这项技能让你可以为项目添加视觉输出，使其更具交互性且信息更丰富。
