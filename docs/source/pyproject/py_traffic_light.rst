.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_traffic_light:


7.6 制作交通灯控制器
==============================================================

本项目将使用 Raspberry Pi Pico 2 W、三个 LED（红、黄、绿）和一个四位数码管制作一个 **交通灯控制器**。该系统会模拟真实的交通灯时序，并在数码管上显示每盏灯的剩余时间。

* **红灯**：看到闪烁的红灯时车辆应停车，相当于停车标志。
* **黄灯**：提示信号灯即将变红的警告信号。不同国家（地区）对黄灯的理解有所不同。
* **绿灯**：允许车辆按指示方向通行。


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
        - 7(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_4_dit_7_segment`
        - 1
        - 
    *   - 7
        - :ref:`cpn_74hc595`
        - 1
        - |link_74hc595_buy|
    *   - 8
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|


**了解各器件**

* **LED**：代表交通灯。我们将控制它们来模拟标准的交通灯时序。
* **四位数码管**：显示每盏灯的倒计时。
* **74HC595 移位寄存器**：让我们能用 Pico 上更少的 GPIO 引脚控制多个输出（数码管的段和位）。


**原理图**

|sch_traffic_light|


* 该电路基于 :ref:`py_74hc_4dig`，并增加了 3 个 LED。
* 红、黄、绿 3 个 LED 分别连接到 GP7~GP9。

**接线**


|wiring_traffic_light| 


**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 控制交通灯时序。
* 在数码管上显示倒计时。
* 使用移位寄存器控制显示。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``7.6_traffic_light.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime
    from machine import Timer

    # Initialize LED pins
    led_pins = [7, 8, 9]  # Green, Yellow, Red LEDs connected to GP7, GP8, GP9
    leds = [machine.Pin(pin, machine.Pin.OUT) for pin in led_pins]

    # Define the duration for each traffic light color in seconds [Green, Yellow, Red]
    light_time = [30, 5, 30]  # [Green, Yellow, Red]

    # Define the binary codes for each digit (0-9)
    SEGMENT_CODES = [
        0x3F,  # 0
        0x06,  # 1
        0x5B,  # 2
        0x4F,  # 3
        0x66,  # 4
        0x6D,  # 5
        0x7D,  # 6
        0x07,  # 7
        0x7F,  # 8
        0x6F   # 9
    ]

    # Initialize the control pins for 74HC595
    SDI = machine.Pin(18, machine.Pin.OUT)   # Serial Data Input (DS)
    RCLK = machine.Pin(19, machine.Pin.OUT)  # Register Clock (STCP)
    SRCLK = machine.Pin(20, machine.Pin.OUT) # Shift Register Clock (SHCP)

    # Initialize digit select pins (common cathodes)
    digit_pins = [
        machine.Pin(10, machine.Pin.OUT),  # Digit 1
        machine.Pin(11, machine.Pin.OUT),  # Digit 2
        machine.Pin(12, machine.Pin.OUT),  # Digit 3
        machine.Pin(13, machine.Pin.OUT)   # Digit 4
    ]

    # Function to send data to 74HC595
    def shift_out(data):
        RCLK.low()
        for bit in range(7, -1, -1):
            SRCLK.low()
            bit_val = (data >> bit) & 0x01
            SDI.value(bit_val)
            SRCLK.high()
        RCLK.high()

    # Function to display a digit at a specific position
    def display_digit(position, digit):
        # Turn off all digits
        for dp in digit_pins:
            dp.high()
        # Send segment data
        shift_out(SEGMENT_CODES[digit])
        # Activate the selected digit (common cathode is active low)
        digit_pins[position].low()
        # Small delay to allow the digit to be visible
        utime.sleep_ms(5)
        # Turn off the digit
        digit_pins[position].high()

    # Function to display a number on the 4-digit display
    def display_number(number):
        # Extract individual digits
        digits = [
            (number // 1000) % 10,
            (number // 100) % 10,
            (number // 10) % 10,
            number % 10
        ]
        # Display each digit rapidly
        for i in range(4):
            display_digit(i, digits[i])

    # Function to update the LEDs based on the current state
    def update_leds(state):
        # States: 0 = Green, 1 = Yellow, 2 = Red
        for i in range(3):
            leds[i].value(0)
        leds[state].value(1)

    # Timer variables
    counter = light_time[0]  # Start with green light duration
    current_state = 0  # 0 = Green, 1 = Yellow, 2 = Red

    # Timer interrupt callback to update the traffic light state and counter
    def timer_callback(t):
        global counter, current_state
        counter -= 1
        if counter <= 0:
            current_state = (current_state + 1) % 3  # Cycle through the states
            counter = light_time[current_state]  # Reset counter for the new state
            update_leds(current_state)

    # Initialize the timer
    timer = Timer(period=1000, mode=Timer.PERIODIC, callback=timer_callback)

    # Initial LED state
    update_leds(current_state)

    # Main loop
    try:
        while True:
            display_number(counter)
    except KeyboardInterrupt:
        timer.deinit()
        print("Program stopped.")


代码运行后，绿色 LED 先点亮，数码管从 30 开始倒计时。30 秒后，黄色 LED 点亮，数码管从 5 开始倒计时。接着红色 LED 点亮，数码管从 30 开始倒计时。该循环不断重复。

**代码解析**

#. 导入与初始化：

   * ``machine``：提供对硬件相关功能的访问。
   * ``utime``：提供与时间相关的函数。
   * ``Timer``：用于创建硬件定时器。

#. LED 初始化：

   定义红、黄、绿 LED 所用的 GPIO 引脚，并将每个引脚初始化为输出。

   .. code-block:: python

        led_pins = [7, 8, 9]  # Green, Yellow, Red LEDs connected to GP7, GP8, GP9
        leds = [machine.Pin(pin, machine.Pin.OUT) for pin in led_pins]

#. 交通灯时序：

   指定每种交通灯状态的持续时间（单位：秒）。

   .. code-block:: python

        light_time = [30, 5, 30]  # [Green, Yellow, Red]

#. 显示函数：

   * ``display_digit(digit)``：激活数码管上的某一位。
   * ``shift_out(data)``：将数据发送到移位寄存器。
   * ``display_number(num)``：将数字拆分为各个位，并用动态扫描方式显示。

#. ``update_leds(state)`` 函数：

   * 根据当前交通灯状态更新 LED 状态。
   * 先熄灭所有 LED，再点亮与当前状态对应的 LED。

   .. code-block:: python

        def update_leds(state):
            # States: 0 = Green, 1 = Yellow, 2 = Red
            for i in range(3):
                leds[i].value(0)
            leds[state].value(1)

#. ``timer_callback(t)`` 函数：

   * 定时器中断回调函数。
   * 每秒将计数器减 1。
   * 当计数器减到 0 时，切换到下一个交通灯状态并重置计数器。

   .. code-block:: python

        def timer_callback(t):
            global counter, current_state
            counter -= 1
            if counter <= 0:
                current_state = (current_state + 1) % 3  # Cycle through the states
                counter = light_time[current_state]  # Reset counter for the new state
                update_leds(current_state)

#. 主程序：

   * 初始变量：将初始状态设为绿灯，并初始化计数器。

     .. code-block:: python

        counter = light_time[0]  # Start with green light duration
        current_state = 0  # 0 = Green, 1 = Yellow, 2 = Red
   
   * 初始化定时器：创建一个周期定时器，每 1000 毫秒（1 秒）触发一次并调用 timer_callback。


     .. code-block:: python

        timer = Timer(period=1000, mode=Timer.PERIODIC, callback=timer_callback)
   
   * 设置初始 LED 状态：确保启动时点亮正确的 LED。

     .. code-block:: python

        update_leds(current_state)

   * 主循环：进入无限循环，显示倒计时。处理键盘中断（例如 Ctrl+C），以安全地反初始化定时器并退出。


     .. code-block:: python

        try:
            while True:
                display_number(counter)
        except KeyboardInterrupt:
            timer.deinit()
            print("Program stopped.")

**拓展实验**

* 调整时序：

  修改 ``light_time`` 列表，调整每盏灯的持续时间。

* 添加人行横道信号：

  加入按键和额外的 LED，模拟人行横道信号。

* 改进显示：

  修改代码，添加诸如时间将尽时让 LED 闪烁之类的功能。

* 模拟真实交通灯：

  添加更复杂的时序，例如左转信号或多个路口。

**小结**

你已成功用 Raspberry Pi Pico 2 W 制作出交通灯控制器！本项目演示了如何用微控制器控制 LED 和显示屏等硬件器件，以及如何用定时器和中断构建实时应用。

你可以随意扩展本项目，添加新功能或将其集成到更大的系统中。