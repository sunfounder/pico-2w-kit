.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_light_theremin:

7.1 制作光控特雷门琴
====================================================

在这个有趣的项目中，我们将使用 Raspberry Pi Pico 2 W、光敏电阻和无源蜂鸣器制作一个 **光控特雷门琴**。特雷门琴是一种无需接触即可演奏的独特乐器，它根据演奏者手的位置发出不同的音调。虽然我们无法完全复制传统特雷门琴，但可以通过光照强度控制声音频率来模拟它的功能。

* `特雷门琴 - 维基百科 <https://en.wikipedia.org/wiki/Theremin>`_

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
        - 
    *   - 9
        - :ref:`cpn_photoresistor`
        - 1
        - |link_photoresistor_buy|

**理解原理**

* **光敏电阻：** 一种阻值随光照强度变化的传感器。光照越强，阻值越小；光照越弱，阻值越大。
* **无源蜂鸣器：** 需要外部信号才能发声。我们可以使用脉宽调制（PWM）来控制其频率。
* **三极管（S8050）：** 用于放大电流，使 Pico 能够有效地驱动蜂鸣器。

通过读取光敏电阻的值，我们可以将光照强度映射为声音频率。也就是说，在光敏电阻上方移动手掌会改变蜂鸣器发出声音的音高，就像演奏特雷门琴一样。

**原理图**

|sch_light_theremin|

在开始项目之前，请在光敏电阻上方上下挥动手掌以校准光照强度范围。连接在 GP16 上的 LED 用于指示调试时间，LED 点亮表示调试开始，熄灭表示调试结束。

当 GP15 输出高电平时，S8050（NPN 三极管）导通，无源蜂鸣器开始发声。

光照越强，GP28 的值越小；反之，光照越弱，该值越大。通过编程让光敏电阻的值影响无源蜂鸣器的频率，就可以模拟出一个光敏器件。

**接线**

|wiring_light_theremin|

**编写代码**

下面我们编写一个 MicroPython 程序，读取光敏电阻的光照强度，将其映射为频率，并通过蜂鸣器播放该频率。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``7.1_light_theremin.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。


.. code-block:: python

    import machine
    import utime

    # Initialize components
    led = machine.Pin(16, machine.Pin.OUT)  # LED on GP16
    photoresistor = machine.ADC(28)         # Photoresistor connected to ADC0 (GP28)
    buzzer = machine.PWM(machine.Pin(15))   # Buzzer connected to GP15

    # Variables for calibration
    light_low = 65535
    light_high = 0

    # Function to map values from one range to another
    def interval_mapping(x, in_min, in_max, out_min, out_max):
        # Ensure in_min != in_max to avoid division by zero
        if in_max - in_min == 0:
            return out_min
        return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)

    # Function to play a tone on the buzzer
    def play_tone(pin, frequency):
        if frequency <= 0:
            pin.duty_u16(0)
        else:
            pin.freq(frequency)
            pin.duty_u16(32768)  # 50% duty cycle

    # Calibration process
    def calibrate():
        global light_low, light_high
        print("Calibrating... Move your hand over the sensor.")
        led.value(1)  # Turn on LED to indicate calibration
        start_time = utime.ticks_ms()
        while utime.ticks_diff(utime.ticks_ms(), start_time) < 5000:  # 5 seconds calibration
            light_value = photoresistor.read_u16()
            if light_value > light_high:
                light_high = light_value
            if light_value < light_low:
                light_low = light_value
            utime.sleep_ms(10)
        led.value(0)  # Turn off LED after calibration
        print("Calibration complete.")
        print("Light Low:", light_low)
        print("Light High:", light_high)

    # Main function
    def main():
        calibrate()
        try:
            while True:
                light_value = photoresistor.read_u16()
                # Map the light value to a frequency range (e.g., 200 Hz to 2000 Hz)
                frequency = interval_mapping(light_value, light_low, light_high, 200, 2000)
                play_tone(buzzer, frequency)
                utime.sleep_ms(20)
        except KeyboardInterrupt:
            buzzer.deinit()
            print("Program stopped.")

    # Run the main function
    if __name__ == "__main__":
        main()

代码运行时，LED 会点亮，表示进入校准阶段。

* 校准：

  * 在 5 秒校准期间，在光敏电阻上方移动手掌。
  * 这有助于程序了解光照条件的范围。

* 演奏特雷门琴：

  * 校准结束后，LED 熄灭。
  * 在光敏电阻上方移动手掌。
  * 蜂鸣器会根据光照强度发出音高变化的音调。
  * 尝试不同的手部位置和动作来创造声音。


**代码解析**

#. 初始化：

   * **LED 指示灯**：用于提示正在进行校准。
   * **光敏电阻**：读取与光照强度对应的模拟值。
   * **蜂鸣器**：使用 PWM 控制，产生不同频率的音调。

#. 校准函数（``calibrate()``）：

   * 运行 5 秒，其间记录光照强度的最小值和最大值。
   * 提示用户在传感器上方移动手掌，以获取取值范围。
   * 使用 LED 作为视觉指示。

   .. code-block:: python

        # Calibration process
        def calibrate():
            global light_low, light_high
            print("Calibrating... Move your hand over the sensor.")
            led.value(1)  # Turn on LED to indicate calibration
            start_time = utime.ticks_ms()
            while utime.ticks_diff(utime.ticks_ms(), start_time) < 5000:  # 5 seconds calibration
                light_value = photoresistor.read_u16()
                if light_value > light_high:
                    light_high = light_value
                if light_value < light_low:
                    light_low = light_value
                utime.sleep_ms(10)
            led.value(0)  # Turn off LED after calibration
            print("Calibration complete.")
            print("Light Low:", light_low)
            print("Light High:", light_high)


#. 区间映射函数（``interval_mapping()``）：

   * 将光敏传感器的值映射到适合蜂鸣器的频率范围。
   * 防止除零错误。

   .. code-block:: python

        # Function to map values from one range to another
        def interval_mapping(x, in_min, in_max, out_min, out_max):
            # Ensure in_min != in_max to avoid division by zero
            if in_max - in_min == 0:
                return out_min
            return int((x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min)

#. 播放音调（``play_tone()``）：

   * 使用 PWM 设置蜂鸣器的频率。
   * 如果频率为零或负数，则关闭蜂鸣器。

   .. code-block:: python

        # Function to play a tone on the buzzer
        def play_tone(pin, frequency):
            if frequency <= 0:
                pin.duty_u16(0)
            else:
                pin.freq(frequency)
                pin.duty_u16(32768)  # 50% duty cycle

#. 主循环：

   * 持续读取光敏电阻的光照值。
   * 将该值映射为频率。
   * 播放与该频率对应的音调。
   * 包含错误处理，在退出时进行清理。

   .. code-block:: python

        # Main function
        def main():
            calibrate()
            try:
                while True:
                    light_value = photoresistor.read_u16()
                    # Map the light value to a frequency range (e.g., 200 Hz to 2000 Hz)
                    frequency = interval_mapping(light_value, light_low, light_high, 200, 2000)
                    play_tone(buzzer, frequency)
                    utime.sleep_ms(20)
            except KeyboardInterrupt:
                buzzer.deinit()
                print("Program stopped.")

**拓展实验**

* 调整频率范围：

  修改 ``interval_mapping()`` 中的数值即可改变音高范围。例如：将 200, 2000 改为 100, 5000 可获得更宽的范围。

* 视觉反馈：

  使用额外的 LED 提供与音高对应的视觉提示。

* 添加第二个传感器：

  再接入一个光敏电阻来控制音量或其他参数。

* 制作乐器：

  结合其他传感器或输入设备，构建更复杂的乐器。

**了解局限性**

* 环境光：

  环境光的变化会影响效果。请保持光照稳定，或根据需要重新校准。

* 传感器灵敏度：

  光敏电阻对快速的手部动作可能响应不够及时。

* 音质：

  无源蜂鸣器的音质有限。如需更好的音质，可考虑使用带 DAC 输出的有源扬声器。

**小结**

你已经成功用 Raspberry Pi Pico 2 W 制作出一个光控特雷门琴！本项目展示了如何将传感器和执行器结合起来，创造出有趣且可交互的实验。请继续探索和修改这个项目，以提升你的理解和创造力。

