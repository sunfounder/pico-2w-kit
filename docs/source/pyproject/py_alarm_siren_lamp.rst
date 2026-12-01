.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_alarm_lamp:

7.3 制作报警器警笛灯
=======================================================

在本项目中，我们将使用 Raspberry Pi Pico 2 W 制作一个 **报警器警笛灯**。该设备模拟警车或急救车的闪烁灯光和警笛声。这是一个有趣的方式，可以学习 PWM（脉宽调制）、中断以及控制 LED 和蜂鸣器等多种器件。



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
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|
    *   - 6
        - :ref:`cpn_transistor`
        - 1(S8050)
        - |link_transistor_buy|
    *   - 7
        - :ref:`cpn_resistor`
        - 3(1KΩ, 220Ω, 10KΩ)
        - |link_resistor_buy|
    *   - 8
        - 无源 :ref:`cpn_buzzer`
        - 1
        - |link_passive_buzzer_buy|
    *   - 9
        - :ref:`cpn_capacitor`
        - 1(104)
        - |link_capacitor_buy|
    *   - 10
        - :ref:`cpn_slide_switch`
        - 1
        - 

**了解各器件**

* **无源蜂鸣器**：需要外部信号才能产生声音。我们将使用 PWM 生成不同的频率，营造警笛效果。
* **LED**：将通过改变亮度来模拟警笛的闪烁灯光。
* **拨动开关**：用作控制报警器的开关。
* **NPN 三极管（S8050）**：用于驱动蜂鸣器，因为 Pico 的 GPIO 引脚无法直接提供足够的电流。
* **电阻和电容**：用于为拨动开关消抖，确保读数稳定。

**原理图**

|sch_alarm_siren_lamp|

* GP17 连接到拨动开关的中间引脚，同时与一个 10K 电阻和一个电容（滤波）并联到 GND，这样当开关拨向左侧或右侧时，就能输出稳定的高电平或低电平。
* 一旦 GP15 变为高电平，NPN 三极管导通，无源蜂鸣器开始发声。该无源蜂鸣器经过编程，频率逐渐升高，从而产生警笛声。
* LED 连接到 GP16，并通过编程定期改变其亮度，以模拟警笛灯。



**接线**

|wiring_alarm_siren_lamp|


**编写代码**

我们将编写一个 MicroPython 脚本，根据拨动开关的位置控制蜂鸣器和 LED。

.. note::

    * 打开 ``7.3_alarm_siren_lamp.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime

    # Initialize PWM for buzzer and LED
    buzzer = machine.PWM(machine.Pin(15))
    led = machine.PWM(machine.Pin(16))
    led.freq(1000)  # Set LED PWM frequency

    # Initialize the slide switch
    switch = machine.Pin(17, machine.Pin.IN, machine.Pin.PULL_DOWN)

    # Function to map values from one range to another
    def interval_mapping(x, in_min, in_max, out_min, out_max):
        # Ensure in_min != in_max to avoid division by zero
        if in_max - in_min == 0:
            return out_min
        return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)

    # Main loop
    try:
        while True:
            if switch.value() == 1:
                # Alarm is ON
                # Increase frequency and brightness
                for i in range(0, 100, 2):
                    # Map 'i' to LED brightness and buzzer frequency
                    brightness = interval_mapping(i, 0, 100, 0, 65535)
                    frequency = interval_mapping(i, 0, 100, 500, 2000)
                    
                    # Set LED brightness
                    led.duty_u16(brightness)
                    
                    # Set buzzer frequency and duty cycle
                    buzzer.freq(frequency)
                    buzzer.duty_u16(32768)  # 50% duty cycle
                    
                    utime.sleep(0.01)
                    
                # Decrease frequency and brightness
                for i in range(100, 0, -2):
                    brightness = interval_mapping(i, 0, 100, 0, 65535)
                    frequency = interval_mapping(i, 0, 100, 500, 2000)
                    
                    led.duty_u16(brightness)
                    buzzer.freq(frequency)
                    buzzer.duty_u16(32768)
                    
                    utime.sleep(0.01)
            else:
                # Alarm is OFF
                # Turn off LED and buzzer
                led.duty_u16(0)
                buzzer.duty_u16(0)
                utime.sleep(0.1)
    except KeyboardInterrupt:
        # Clean up
        buzzer.deinit()
        led.deinit()
        print("Program stopped.")

运行代码后，将拨动开关拨到 ON 位置。蜂鸣器应发出警笛声，LED 应相应地闪烁。将开关拨到 OFF 即可停止报警。

**代码解析**

#. 初始化：

   * **buzzer**：GP15 上的 PWM 对象。
   * **led**：GP16 上的 PWM 对象，频率设为 1kHz 以实现平滑的亮度控制。
   * **switch**：GP17 上的输入引脚，带内部下拉电阻。

#. 区间映射函数：

   将一个值从一个范围映射到另一个范围，用于将循环变量缩放到所需的频率和亮度范围。

   .. code-block:: python

        # Function to map values from one range to another
        def interval_mapping(x, in_min, in_max, out_min, out_max):
            # Ensure in_min != in_max to avoid division by zero
            if in_max - in_min == 0:
                return out_min
            return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)

#. 主循环：

   * 检查开关的状态。
   * 如果开关为 ON（``switch.value() == 1``）：

     * 运行两个循环以模拟警笛效果：
     * 频率和亮度逐渐升高。
     * 频率和亮度逐渐降低。
     * 蜂鸣器频率在 500 Hz 和 2000 Hz 之间变化。
     * LED 亮度从熄灭变为最亮，再返回。

     .. code-block:: python

        if switch.value() == 1:
            # Alarm is ON
            # Increase frequency and brightness
            for i in range(0, 100, 2):
                # Map 'i' to LED brightness and buzzer frequency
                brightness = interval_mapping(i, 0, 100, 0, 65535)
            ...
                
                utime.sleep(0.01)

   * 如果开关为 OFF：关闭 LED 和蜂鸣器。

     .. code-block:: python

            else:
                # Alarm is OFF
                # Turn off LED and buzzer
                led.duty_u16(0)
                buzzer.duty_u16(0)
                utime.sleep(0.1)

   * 异常处理：捕获键盘中断（Ctrl+C），以便干净地反初始化 PWM 对象。

     .. code-block:: python
    
        except KeyboardInterrupt:
            # Clean up
            buzzer.deinit()
            led.deinit()
            print("Program stopped.")

**拓展实验**

* 调整警笛效果：

  * 修改 ``interval_mapping`` 函数中的频率范围以改变音调。
  * 调整循环中的延时（``utime.sleep(0.01)``），以加快或减慢警笛循环。

* 添加更多 LED：

  * 加入更多不同颜色的 LED，打造更动态的灯光效果。
  * 使用多个 GPIO 引脚和 PWM 通道。

* 运动触发：

  用运动传感器（例如 PIR 传感器）替换拨动开关，在检测到移动时触发报警。

* 遥控：

  接入红外接收头，使用遥控器控制报警器。


**小结**

你已经成功使用 Raspberry Pi Pico 2 W 制作了一个报警器警笛灯！本项目演示了如何控制多种器件并创建交互效果。这是构建更复杂项目（如安防系统、紧急信号或创意艺术装置）的良好基础。