.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_keypad:

4.2 4x4 矩阵键盘
========================

本课中，我们将学习如何将 **4x4 矩阵键盘** 与 Raspberry Pi Pico 2 W 连接，检测哪些按键被按下。矩阵键盘常用于计算器、电话、自动售货机和安防系统等设备中进行数字输入。

* :ref:`cpn_keypad`
* `E.161 - 维基百科 <https://en.wikipedia.org/wiki/E.161>`_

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
        - 4(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_keypad`
        - 1
        - |link_keypad_buy|

**认识 4x4 矩阵键盘**

4x4 矩阵键盘由以下部分组成：

* **16 个按键**，按 4 行 4 列排列。
* **8 个引脚**：4 个连接行，4 个连接列。

按下某个按键时，它会连通特定的行和列，我们就能根据行号和列号确定是哪个按键。

按键的排列方式如下：

|img_keypad|

**原理图**

|sch_keypad|

矩阵键盘的每一列都连接了一个下拉电阻（共 4 个），使 G6 ~ G9 在按键未按下时保持稳定的低电平。

将键盘的各行（G2 ~ G5）依次置为高电平；如果读到 G6 ~ G9 中某一个为高电平，就能知道按下的是哪个按键。

例如，如果读到 G6 为高电平，说明数字键 1 被按下；这是因为数字键 1 的控制引脚是 G2 和 G6，按下数字键 1 时 G2 与 G6 连通，G6 也就变为高电平。


**接线**

|wiring_keypad|

为了使接线更简单，在上图中，矩阵键盘的列引脚和 10K 电阻同时插入 G6 ~ G9 所在的孔位。


**编写代码**

让我们编写一个 MicroPython 程序，读取被按下的是哪个键。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``4.2_4x4_keypad.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

    import machine
    import time

    # Define the characters on the keypad
    keys = [
        ['1', '2', '3', 'A'],
        ['4', '5', '6', 'B'],
        ['7', '8', '9', 'C'],
        ['*', '0', '#', 'D']
    ]

    # Define the GPIO pins connected to the rows and columns
    row_pins = [2, 3, 4, 5]   # GP2-GP5
    col_pins = [6, 7, 8, 9]   # GP6-GP9

    # Initialize row pins as outputs
    rows = [machine.Pin(pin_num, machine.Pin.OUT) for pin_num in row_pins]

    # Initialize column pins as inputs with pull-down resistors
    cols = [machine.Pin(pin_num, machine.Pin.IN, machine.Pin.PULL_DOWN) for pin_num in col_pins]

    def scan_keypad():
        for i, row in enumerate(rows):
            # Set all rows low
            for r in rows:
                r.value(0)
            # Set the current row high
            row.value(1)
            # Check columns for a high signal
            for j, col in enumerate(cols):
                if col.value() == 1:
                    # Key detected
                    return keys[i][j]
        return None

    last_key = None

    while True:
        key = scan_keypad()
        if key != last_key:
            if key is not None:
                print("Key pressed:", key)
            last_key = key
        time.sleep(0.1)

**代码解析**

#. 定义键盘字符

   这个二维列表表示键盘布局，与物理排列相对应。

   .. code-block:: python

        keys = [
            ['1', '2', '3', 'A'],
            ['4', '5', '6', 'B'],
            ['7', '8', '9', 'C'],
            ['*', '0', '#', 'D']
        ]


#. 初始化引脚：

   .. code-block:: python

        row_pins = [2, 3, 4, 5]   # GPIO pins for rows
        col_pins = [6, 7, 8, 9]   # GPIO pins for columns

        # Initialize rows as outputs
        rows = [machine.Pin(pin_num, machine.Pin.OUT) for pin_num in row_pins]

        # Initialize columns as inputs with pull-down resistors
        cols = [machine.Pin(pin_num, machine.Pin.IN, machine.Pin.PULL_DOWN) for pin_num in col_pins]

#. 定义键盘扫描函数：

    该函数通过将每一行置为高电平，并检查是否有列读到高电平来扫描，从而判断该行该列有按键按下。

   .. code-block:: python

        def scan_keypad():
            for i, row in enumerate(rows):
                # Set all rows low
                for r in rows:
                    r.value(0)
                # Set the current row high
                row.value(1)
                # Check columns for a key press
                for j, col in enumerate(cols):
                    if col.value() == 1:
                        # Key is pressed
                        return keys[i][j]
            return None

#. 检测按键的主循环

   * 循环会持续扫描按键。
   * 它会检查当前按键是否与上一个按键不同，以防止同一次按键被多次检测（消抖）。
   * 检测到新的按键时打印该键。

   .. code-block:: python

        last_key = None

        while True:
            key = scan_keypad()
            if key != last_key:
                if key is not None:
                    print("Key pressed:", key)
                last_key = key
            time.sleep(0.1)

运行程序后，按下键盘上的不同按键。Thonny Shell 中应打印出对应的按键字符。

**故障排除提示**

* 按下按键时没有输出：

  * 确保所有连接正确。
  * 确认下拉电阻已正确连接在列引脚与 GND 之间。

* 检测到的按键不正确：

  * 仔细检查 keys 数组，确保它与你的键盘布局一致。
  * 确保代码中的行、列引脚与实际连接一致。

* 检测到多个按键：

  如果同时按下多个按键，机械键盘有时会出现鬼键（误报按键）。在此基础设置中，请避免同时按下多个按键。

**拓展实验**

* **实现简单的密码锁**：存储一系列按键，并与预设密码比较。
* **添加 LCD 显示屏**：在 LCD 屏幕上显示所按的键。
* **制作计算器**：使用键盘输入数字并执行基本算术运算。

**小结**

在本课中，你已学会如何将 4x4 矩阵键盘连接到 Raspberry Pi Pico 2 W 并为其编程。现在你可以检测按键，并用它们与项目交互，为实现密码锁、计算器和控制界面等交互设备带来更多可能。
