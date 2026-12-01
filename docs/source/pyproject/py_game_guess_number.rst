.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_guess_number:

7.7 制作“猜数字”游戏
=============================================================

在本项目中，我们将使用 Raspberry Pi Pico 2 W、4x4 矩阵键盘和 I2C LCD1602 显示屏制作一个互动式 **猜数字** 游戏。游戏会生成一个 0 到 99 之间的随机数，玩家轮流猜这个数字。每次猜完后，游戏会根据猜测偏大还是偏小缩小范围，直到有人猜中正确数字。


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
    *   - 7
        - :ref:`cpn_i2c_lcd`
        - 1
        - |link_i2clcd1602_buy|

**了解各器件**

* **4x4 矩阵键盘**：一个包含 16 个按键、按 4 行 4 列矩阵排列的键盘。我们将用它输入数字和命令。
* **I2C LCD1602 显示屏**：带 I2C 接口的 16x2 字符型 LCD 显示屏，仅使用两条数据线（SDA 和 SCL），简化了接线。

**原理图**


|sch_guess_number|

本电路基于 :ref:`py_keypad`，并增加了用于显示所按键的 I2C LCD1602。


**接线**

|wiring_game_guess_number| 

为了使接线更简单，在上图中，矩阵键盘的列引脚和 10K 电阻同时插入 G10 ~ G13 所在的孔位。


**编写代码**

我们将编写一个 MicroPython 程序，它可以：

* 生成 0 到 99 之间的随机数。
* 读取键盘输入。
* 在 LCD 上更新提示和玩家输入。
* 每次猜测后缩小范围。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``7.7_game_guess_number.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里需要使用名为 ``lcd1602.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python

    from lcd1602 import LCD
    from machine import I2C, Pin
    import utime
    import urandom

    # Initialize I2C communication for the LCD1602 display
    i2c = I2C(1, sda=Pin(6), scl=Pin(7), freq=400000)
    lcd = LCD(i2c)

    # Keypad character mapping for a 4x4 matrix keypad
    keypad_map = [
        ["1", "2", "3", "A"],
        ["4", "5", "6", "B"],
        ["7", "8", "9", "C"],
        ["*", "0", "#", "D"]
    ]

    # Define row and column pins
    row_pins = [Pin(pin_num, Pin.OUT) for pin_num in [21, 20, 19, 18]]  # R1-R4
    col_pins = [Pin(pin_num, Pin.IN, Pin.PULL_DOWN) for pin_num in [13, 12, 11, 10]]  # C1-C4

    # Function to scan the keypad
    def read_keypad():
        for row_num, row_pin in enumerate(row_pins):
            row_pin.high()
            for col_num, col_pin in enumerate(col_pins):
                if col_pin.value() == 1:
                    row_pin.low()
                    return keypad_map[row_num][col_num]
            row_pin.low()
        return None

    # Initialize game variables
    def init_game():
        global target_number, lower_bound, upper_bound, guess
        target_number = urandom.randint(0, 99)
        lower_bound = 0
        upper_bound = 99
        guess = ""
        lcd.clear()
        lcd.message("Press A to Start")

    # Display function
    def update_display(message):
        lcd.clear()
        lcd.message(message)

    # Main program
    init_game()
    game_started = False

    while True:
        key = read_keypad()
        if key:
            utime.sleep(0.2)  # Debounce delay

            if not game_started:
                if key == "A":
                    game_started = True
                    update_display("Enter your guess:")
            else:
                if key in "0123456789":
                    if len(guess) < 2:
                        guess += key
                        update_display("Guess: {}\n{} < ? < {}".format(guess, lower_bound, upper_bound))
                elif key == "D":
                    if guess != "":
                        guess_number = int(guess)
                        if guess_number < lower_bound or guess_number > upper_bound:
                            update_display("Out of range!\n{} < ? < {}".format(lower_bound, upper_bound))
                        elif guess_number > target_number:
                            upper_bound = guess_number - 1
                            guess = ""
                            update_display("Too High!\n{} < ? < {}".format(lower_bound, upper_bound))
                        elif guess_number < target_number:
                            lower_bound = guess_number + 1
                            guess = ""
                            update_display("Too Low!\n{} < ? < {}".format(lower_bound, upper_bound))
                        else:
                            update_display("Correct!\nNumber is {}".format(target_number))
                            game_started = False
                            utime.sleep(2)
                            init_game()
                    else:
                        update_display("Enter a number")
                elif key == "A":
                    # Restart the game
                    init_game()
                    game_started = True
                    update_display("Enter your guess:")
                elif key == "B":
                    # Clear current guess
                    guess = ""
                    update_display("Guess cleared")
                elif key == "C":
                    # Show hint or any other functionality
                    update_display("Hint not available")
        utime.sleep(0.1)

代码运行后，按以下步骤进行游戏：

* 开始游戏：

  按下键盘上的 'A' 键。

* 输入猜测：

  * 使用数字键输入你的猜测（0-99）。
  * 按 'D' 提交猜测。

* 获取反馈：

  * LCD 会提示你的猜测偏大、偏小还是正确。
  * 范围会相应调整。

* 赢得游戏：

  * 当你猜中正确数字时，LCD 会显示“Correct! Number is XX”。
  * 短暂延时后游戏会自动重置。

**代码解析**

#. 导入与初始化：

   * ``lcd1602.LCD``：用于控制 LCD 显示屏。
   * ``machine.Pin``：用于操作 GPIO 引脚。
   * ``urandom``：用于生成随机数。
   * 为 LCD1602 显示屏初始化 I2C 通信。

#. 键盘扫描函数（``read_keypad``）：

   * 依次将每一行置为高电平。
   * 检查是否有列读到高电平，表示有按键被按下。
   * 返回所按键对应的字符。

   .. code-block:: python

        def read_keypad():
            for row_num, row_pin in enumerate(row_pins):
                row_pin.high()
                for col_num, col_pin in enumerate(col_pins):
                    if col_pin.value() == 1:
                        row_pin.low()
                        return keypad_map[row_num][col_num]
                row_pin.low()
            return None

#. 游戏变量与初始化（``init_game``）：

   * ``target_number``：0 到 99 之间的随机数。
   * ``lower_bound and upper_bound``：分别从 0 和 99 开始。
   * ``guess``：用于存储当前猜测输入的字符串。

   .. code-block:: python

        def init_game():
            global target_number, lower_bound, upper_bound, guess
            target_number = urandom.randint(0, 99)
            lower_bound = 0
            upper_bound = 99
            guess = ""
            lcd.clear()
            lcd.message("Press A to Start")

#. 显示更新函数（``update_display``）：

   清空 LCD 并显示提供的消息。

   .. code-block:: python

        # Display function
        def update_display(message):
            lcd.clear()
            lcd.message(message)

#. 主程序循环：

   * 等待按键并处理游戏逻辑。
   * 按键 ``A``：开始或重新开始游戏。
   * 数字 ``0``-``9``：构建当前猜测的数字。
   * 按键 ``D``：提交猜测并更新范围。
   * 检查猜测是否在当前范围内。
   * 根据猜测更新 ``lower_bound`` 或 ``upper_bound``。
   * 重置猜测，以便进行下一次输入。
   * 如果猜中，则显示成功消息并重置游戏。
   * 按键 ``B``：清除当前猜测。
   * 按键 ``C``：预留用于其他功能（例如提示）。

   .. code-block:: python

        while True:
            key = read_keypad()
            if key:
                utime.sleep(0.2)  # Debounce delay

                if not game_started:
                    if key == "A":
                        game_started = True
                        update_display("Enter your guess:")
        ...
        ...
            utime.sleep(0.1)

#. 消抖与延时：

   * ``utime.sleep(0.2)``：按键后短暂延时以消抖。
   * ``utime.sleep(0.1)``：主循环中的小延时，以降低 CPU 占用。

**故障排除**

* LCD 不显示文字：

  * 检查 SDA 和 SCL 连接（GP6 和 GP7）。
  * 检查 LCD 供电是否正常。
  * 调节 LCD 模块背面的对比度电位器。

* 键盘无响应：

  * 检查所有行和列的连接。
  * 如果未使用内部下拉，请确保已连接下拉电阻。
  * 确认键盘工作正常。

* 随机数不变化：

  * 确保 ``urandom`` 已被正确导入和使用。
  * 可能需要初始化随机种子，以获得更好的随机性。

* 游戏逻辑问题：

  * 仔细检查处理猜测时的条件和边界。
  * 确保上下边界被正确更新。

**增强与拓展**

* 添加多人支持：

  * 记录每位玩家的猜测次数。
  * 在玩家之间轮流进行。

* 实现计分系统：

  * 根据猜中数字的快慢给予分数。
  * 在 LCD 上显示分数。

* 提供提示：

  使用 'C' 键给出提示，例如“Number is even”或“Number is a multiple of 5”。

* 扩大范围：

  * 修改游戏，使其猜测 0 到 999 之间的数字。
  * 相应地调整显示和输入方式。

* 视觉与声音反馈：

  添加 LED 或蜂鸣器以提供额外反馈。

**小结**

你已经使用 Raspberry Pi Pico 2 W 成功制作了一个互动式猜数字游戏！本项目结合用户输入、随机数生成和显示输出，创造出一个有趣而吸引人的游戏。这是练习在 MicroPython 中使用键盘、LCD 显示屏和游戏逻辑的优秀方式。

欢迎通过添加新功能或改进界面来进一步完善游戏。本项目可以作为更复杂交互应用的基础。