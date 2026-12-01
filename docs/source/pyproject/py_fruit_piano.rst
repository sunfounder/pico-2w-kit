.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_fruit_piano:

7.9 制作水果钢琴
=================================================

在本项目中，我们将使用 Raspberry Pi Pico 2 W、MPR121 电容触摸传感器、蜂鸣器和 RGB LED 制作一台 **水果钢琴**。通过将水果（或任何导电物体）连接到电容触摸传感器，我们将把它们变成钢琴键，触摸时即可演奏音符并显示彩色灯光。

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
        - :ref:`cpn_transistor`
        - 1(S8050)
        - |link_transistor_buy|
    *   - 6
        - :ref:`cpn_resistor`
        - 4(1-1KΩ, 1-330Ω, 2-220Ω)
        - |link_resistor_buy|
    *   - 7
        - 无源 :ref:`cpn_buzzer`
        - 1
        - |link_passive_buzzer_buy|
    *   - 8
        - :ref:`cpn_rgb`
        - 1
        - |link_rgb_led_buy|
    *   - 9
        - :ref:`cpn_mpr121`
        - 1
        - 

**了解各器件**

* **MPR121 电容触摸传感器**：一种电容触摸传感器控制器，最多可处理 12 路触摸输入。它通过检测触摸相连电极引起的电容变化来工作。
* **无源蜂鸣器**：一种在 PWM 信号驱动下发出声音的电子元件。我们将用它来演奏不同的音符。
* **RGB LED**：一种将红色、绿色和蓝色 LED 集成在一个封装中的 LED。通过调整每种颜色的强度，我们可以产生丰富的颜色。
* **水果或导电物体**：水果、金属物体甚至水等物品，连接到 MPR121 后都可以作为导电触摸输入。

**原理图**

|sch_fruit_piano| 

要把水果变成钢琴键，你还需要将 MPR121 上的电极连接到水果（例如插入香蕉）。

开始时，MPR121 会进行初始化，每个电极会根据当前的电荷获得一个值；当导体（例如人体）触摸电极时，电荷会发生移动并重新达到平衡。因此，该电极的值会与初始值不同，从而告诉主控板它被触摸了。在此过程中，请确保每个电极的接线稳固，以便在初始化时其电荷处于平衡状态。


**接线**


|wiring_fruit_piano| 


**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 初始化 MPR121 触摸传感器。
* 检测来自所连接水果的触摸输入。
* 在蜂鸣器上播放对应的音符。
* 让 RGB LED 以随机颜色点亮。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``7.9_fruit_piano.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里需要使用名为 ``mpr121.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python

    from mpr121 import MPR121
    from machine import Pin, I2C, PWM
    import time
    import urandom

    # Initialize I2C connection for MPR121 capacitive touch sensor
    i2c = I2C(1, sda=Pin(6), scl=Pin(7))
    mpr = MPR121(i2c)

    # Define note frequencies (in Hertz)
    NOTE_FREQUENCIES = [
        220,  # A3
        247,  # B3
        262,  # C4
        294,  # D4
        330,  # E4
        349,  # F4
        392,  # G4
        440,  # A4
        494,  # B4
        523,  # C5
        587,  # D5
        659   # E5
    ]

    # Initialize PWM for buzzer on GP15
    buzzer = PWM(Pin(15))

    # Initialize PWM for RGB LED on GP13 (Red), GP12 (Green), GP11 (Blue)
    red = PWM(Pin(13))
    green = PWM(Pin(12))
    blue = PWM(Pin(11))

    # Set PWM frequency for LEDs
    red.freq(1000)
    green.freq(1000)
    blue.freq(1000)

    # Function to play a tone
    def play_tone(frequency):
        if frequency == 0:
            buzzer.duty_u16(0)
        else:
            buzzer.freq(frequency)
            buzzer.duty_u16(32768)  # 50% duty cycle

    # Function to stop the tone
    def stop_tone():
        buzzer.duty_u16(0)

    # Function to set a random color on the RGB LED
    def set_random_color():
        red.duty_u16(urandom.getrandbits(16))
        green.duty_u16(urandom.getrandbits(16))
        blue.duty_u16(urandom.getrandbits(16))

    # Function to turn off the RGB LED
    def turn_off_led():
        red.duty_u16(0)
        green.duty_u16(0)
        blue.duty_u16(0)

    # Main loop
    try:
        last_touched = mpr.touched()
        while True:
            current_touched = mpr.touched()
            for i in range(12):
                pin_bit = 1 << i
                if current_touched & pin_bit and not last_touched & pin_bit:
                    # Electrode i was just touched
                    print("Pin {} touched".format(i))
                    play_tone(NOTE_FREQUENCIES[i])
                    set_random_color()
                if not current_touched & pin_bit and last_touched & pin_bit:
                    # Electrode i was just released
                    print("Pin {} released".format(i))
                    stop_tone()
                    turn_off_led()
            last_touched = current_touched
            time.sleep(0.01)
    except KeyboardInterrupt:
        pass
    finally:
        stop_tone()
        turn_off_led()


.. note::
    
    运行程序前请勿触摸水果或导电物体，以确保正常初始化。

程序启动后，轻轻触摸水果。

* 蜂鸣器将播放对应的音符。
* RGB LED 将以随机颜色点亮。
* 尝试触摸不同的水果，以播放不同的音符。

**代码解析**

#. 初始化：

   * **I2C 连接**：建立与 MPR121 传感器的通信。
   * **PWM 设置**：为蜂鸣器和 RGB LED 引脚初始化 PWM。

#. 音符频率：

   与音符（A3 到 E5）对应的频率列表。

#. 函数：

   * ``play_tone(frequency)``：以指定频率开始播放音调。
   * ``stop_tone()``：停止蜂鸣器。
   * ``set_random_color()``：将 RGB LED 设置为随机颜色。
   * ``turn_off_led()``：关闭 RGB LED。

#. 主循环：

   * **触摸检测**：持续检查电极上的触摸事件。
   * **触摸处理**：

     * 当某个电极被触摸时，播放对应音符并点亮 RGB LED。
     * 当某个电极被松开时，停止音调并关闭 LED。

   * **消抖**：短暂延时（``time.sleep(0.01)``）以防止抖动问题。

#. 异常处理：

   * 使用 try 代码块，以便在键盘中断时优雅退出。
   * 确保在 finally 代码块中关闭蜂鸣器和 LED。


**故障排除**

* 没有声音或灯光：

  * 检查所有接线连接。
  * 确保 MPR121 已正确连接到 Pico。
  * 确认水果已牢固连接到电极。
  * 确保 ``mpr121.py`` 已正确上传到 Pico。

* 检测不到触摸：

  * 确保没有同时触摸多个电极。
  * 避免直接触摸导线；请触摸水果或导电物体。
  * 确保水果不要太干；湿润的水果导电性更好。

* 行为不稳定：

  * 确保 Pico 和传感器不会受到静电影响。
  * 保持导线和连接稳定，以维持一致的电容读数。

**拓展实验**

* 扩展乐器：

  * 使用不同的导电材料（例如水、金属物体）作为按键。
  * 通过为电极映射更多频率来增加音符数量。

* 视觉效果：

  * 修改 ``set_random_color()`` 函数，以创建特定的颜色图案。
  * 添加更多 LED，以增强视觉体验。

* 调整灵敏度：

  尝试调整 MPR121 的触摸阈值设置，以调节灵敏度。

* 与其他传感器结合：

  集成其他传感器（例如光线传感器），根据环境条件改变声音或灯光效果。

**小结**

你已经使用 Raspberry Pi Pico 2 W 成功制作了一台水果钢琴！本项目展示了如何将电容式触摸检测与声音和灯光结合，创造出交互体验。这是一种探索导电性、触摸检测和创意编程原理的有趣方式。

欢迎通过添加新功能、尝试不同材料或集成更多器件来扩展本项目。
