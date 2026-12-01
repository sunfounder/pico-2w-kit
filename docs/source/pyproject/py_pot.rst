.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_pot:

2.11 转动旋钮
===========================

本课中，我们将探索如何使用 Raspberry Pi Pico 2 W 内置的模数转换器（ADC）读取模拟输入，并用该输入控制 LED 的亮度。具体来说，我们使用电位器（一种可变电阻）作为模拟输入器件。转动电位器的旋钮，即可改变 Pico 读取到的电压电平，再通过脉宽调制（PWM）控制 LED 的亮度。

**认识模拟输入**

到目前为止，我们使用的都是数字输入和输出，它们只有开（高电压）和关（低电压）两种状态。然而现实中的许多信号是模拟信号，即可以在一定范围内连续变化，例如光照强度、温度以及声音大小。

Raspberry Pi Pico 2 W 内置 ADC，可以读取模拟电压，并将其转换为可在代码中处理的数字值。

ADC 使用以下公式将电位器的模拟电压转换为数字值：

.. code-block::

  Digital Value = (Analog Voltage/3.3V) * 65535


**Pico 的 ADC 引脚**

|pin_adc|

Pico 有三个可用于模拟输入的 GPIO 引脚：

* **GP26** （ADC0）
* **GP27** （ADC1）
* **GP28** （ADC2）

此外还有第四个 ADC 通道，内部连接到温度传感器（ADC4），我们将在后续课程中探索。

* :ref:`cpn_potentiometer`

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
        - 1(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|
    *   - 7
        - :ref:`cpn_potentiometer`
        - 1
        - |link_potentiometer_buy|


**原理图**

|sch_pot|

电位器是一种模拟器件，你可以向两个不同的方向旋转它。

将电位器的中间引脚连接到模拟引脚 GP28。Raspberry Pi Pico 2 W 内含一个多通道、16 位的模数转换器。这意味着它会把 0 到工作电压（3.3V）之间的输入电压映射为 0 到 65535 之间的整数值，因此 GP28 的值范围为 0 到 65535。

计算公式如下所示。

    (Vp/3.3V) x 65535 = Ap

然后把 GP28（电位器）的值写入程序，作为 GP15（LED）的 PWM 值。这样你会发现，旋转电位器的同时，LED 的亮度也会随之改变。

**接线**



|wiring_pot|


**编写代码**

.. note::

  * 打开路径 ``pico-2w-kit-main/micropython`` 下的 ``2.11_turn_the_knob.py`` 文件，或把下面的代码复制到 Thonny 中。然后点击 "Run Current Script" 或按 **F5** 运行。
  * 确保 Thonny 右下角已选择 "MicroPython (Raspberry Pi Pico).COMxx" 解释器。
  * 详细说明请参考 :ref:`open_run_code_py`。

.. code-block:: python

  import machine
  import utime

  # Initialize ADC on GP28
  potentiometer = machine.ADC(28)

  # Initialize PWM on GP15
  led = machine.PWM(machine.Pin(15))
  led.freq(1000)  # Set PWM frequency to 1000Hz

  while True:
      # Read the analog value (0-65535)
      value = potentiometer.read_u16()
      print("Potentiometer value:", value)

      # Set the LED brightness
      led.duty_u16(value)

      # Small delay to stabilize readings
      utime.sleep_ms(200)

运行程序后，LED 的亮度会随着你旋转电位器旋钮而变化。此外，控制台会显示从电位器读取的当前模拟值。

**代码解析**

#. 模拟读取：

   * ``potentiometer = machine.ADC(28)`` 初始化 GP28 引脚上的 ADC。
   * ``value = potentiometer.read_u16()`` 读取电位器的模拟电压，返回 **0** 到 **65535** 之间的 16 位整数。
     
     * **0** 对应 **0V**。
     * **65535** 对应 **3.3V** （Pico 的工作电压）。

#. 用 PWM 控制 LED：

   * ``led = machine.PWM(machine.Pin(15))`` 在 GP15 引脚上设置 PWM。
   * ``led.freq(1000)`` 将 PWM 频率设为 1000Hz。
   * ``led.duty_u16(value)`` 根据电位器的读数设置 PWM 信号的占空比。

     * ``value`` 越大，占空比越高，LED 越亮。
     * ``value`` 越小，占空比越低，LED 越暗。

#. 打印数值：

   * ``print("Potentiometer value:", value)`` 将当前模拟值输出到控制台，便于监视。


**拓展实验**

* **改变 PWM 频率**：用 ``led.freq()`` 尝试不同的频率，观察对 LED 的影响。
  
* **映射 ADC 值**：引入一个缩放系数，或把 ADC 值映射到另一个范围，看看它如何影响 LED 亮度。

* **使用其他 ADC 引脚**：把电位器接到 GP26 或 GP27，并相应调整代码。

**故障排除提示**

* LED 亮度不变：

  * 确保 LED 和电阻连接正确。
  * 检查电位器的接线是否正确。

* ADC 数值不正确：

  * 检查与 GP28 的连接。
  * 确保电位器的两侧引脚已连接到 3.3V 和 GND。

**小结**

通过把模拟输入与 PWM 输出结合起来，我们实现了一种简单而强大的方式，用电位器控制 LED 的亮度。本项目演示了如何读取模拟信号并用它控制其他器件，这是电子学和微控制器编程中的一项基本技能。

**参考资料**

* |link_wiki_pwm|
* |link_mpython_adc|