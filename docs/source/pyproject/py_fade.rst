.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_fade:

2.3 LED 呼吸灯
========================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 上的脉宽调制（PWM）控制 LED 的亮度。这是电子学中的一项基本技术，可以让我们以不同的强度控制 LED、电机等设备。

**什么是 PWM？**

**脉宽调制（PWM）** 是一种通过以高频不断开启和关闭电源来控制输送到电子设备功率大小的方法。脉冲的“宽度”（即保持开启的时间）决定了设备获得的功率大小。

|img_pwm_duty_cycle|

* **占空比**：信号在一个周期内处于有效状态所占的百分比。占空比 100% 表示信号始终开启，0% 表示始终关闭。
* **频率**：信号每秒开启和关闭的次数。

通过调节占空比，我们可以用数字信号模拟模拟输出。例如，如果我们快速地开启和关闭 LED，人眼就会根据每个周期中 LED 保持点亮的时间长短感知到不同的亮度。

**为什么要使用 PWM？**

* **LED 亮度控制**：平滑地调节 LED 的亮度。
* **电机调速**：控制直流电机的转速。
* **效率**：PWM 比使用可变电阻更高效，因为它减少了以热量形式损耗的能量。

**了解 Raspberry Pi Pico 2 W 上的 PWM**

Raspberry Pi Pico 2 W 的所有 GPIO 引脚都支持 PWM，但它实际上有 8 个 PWM 切片（PWM0 到 PWM7），每个切片有两个通道（A 和 B），总共提供 16 路独立的 PWM 输出。

|pin_pwm|

.. note::
     共用同一个 PWM 切片的引脚（如 GP0 和 GP16）不能设置不同的频率，但可以设置不同的占空比。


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

**电路图**

|sch_led|

**接线图**

|wiring_led|


**编写代码**


.. note::

  * 打开 ``2.3_fading_led.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。
  
  * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
  


.. code-block:: python

    import machine
    import utime

    # Set up PWM on pin GP15
    led = machine.PWM(machine.Pin(15))
    led.freq(1000)  # Set frequency to 1000Hz

    # Gradually increase brightness
    for duty in range(0, 65536, 64):
        led.duty_u16(duty)  # Set duty cycle (16-bit value)
        utime.sleep(0.01)   # Wait 10ms

    # Turn off the LED
    led.duty_u16(0)


运行代码后，连接到 GP15 引脚的 LED 将从熄灭逐渐变亮，直至最亮。


**代码解析**

* 导入库：

  * ``machine``：提供对硬件组件的访问。
  * ``utime``：让我们可以添加延时。

* 设置 PWM：

  * ``machine.PWM(machine.Pin(15))``：在 GP15 上初始化 PWM。
  * ``led.freq(1000)``：将 PWM 频率设为 1000Hz（每个周期 1ms）。

* 调整占空比：

  * ``for duty in range(0, 65536, 64)``：从 0 到 65535 以 64 为步长循环。
  * ``led.duty_u16(duty)``：设置占空比。 ``duty_u16`` 函数接受 16 位值（0 到 65535），其中 0 表示 0% 占空比，65535 表示 100% 占空比。
  * ``utime.sleep(0.01)``：添加一个很小的延时，使亮度的变化可以被感知到。

* 关闭 LED：

  * ``led.duty_u16(0)``：将占空比设为 0%，关闭 LED。


**拓展实验**

* **淡入与淡出**：修改代码，让 LED 先淡入再淡出。
* **改变速度**：调整 ``utime.sleep()`` 的值，以改变亮度变化的快慢。
* **不同频率**：使用 ``led.freq()`` 尝试不同的 PWM 频率，观察它对 LED 的影响。

**小结**

PWM 是一项强大的技术，可以用数字输出控制需要类模拟输入的设备。理解 PWM 为你打开制作电机控制、音频信号生成等更复杂项目的可能性。

掌握了 Raspberry Pi Pico 2 W 上 PWM 的基础知识，你就向制作更高级的电子项目迈出了坚实的一步。

**参考资料**

* |link_mpython_pwm|