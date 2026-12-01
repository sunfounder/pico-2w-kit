.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_led:

2.1 Hello, LED！
=======================================

欢迎来到你的第一个 Raspberry Pi Pico 硬件项目！在本课中，我们将学习如何使用 MicroPython 让 LED 闪烁。这个简单的项目是入门物理计算、理解如何用代码控制硬件的绝佳方式。

* :ref:`cpn_led`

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


**原理图**

|sch_led|

通过把 GPIO 引脚置为高电平或低电平，你就在控制该引脚的电压输出。引脚为高电平时，电流（经电阻限制后）流过 LED，使其点亮；引脚为低电平时，没有电流流过，LED 熄灭。

**接线图**

|wiring_led|

**编写代码**

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 路径下的 ``2.1_hello_led.py`` 文件，或将这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

    * 详细教程请参考 :ref:`open_run_code_py`。

.. code-block:: python

    import machine
    import utime
    
    led = machine.Pin(15, machine.Pin.OUT)
    while True:
        led.value(1)      # Turn the LED on
        utime.sleep(2)    # Wait for 2 second
        led.value(0)      # Turn the LED off
        utime.sleep(2)    # Wait for 2 second

运行代码后，LED 点亮 2 秒，然后熄灭 2 秒。



**代码解析**

#. 导入库：

   * ``machine``：提供对硬件组件的访问。
   * ``utime``：让我们可以使用延时等与时间相关的函数。

#. 设置 LED 引脚：

   * ``led = machine.Pin(15, machine.Pin.OUT)``：将 GP15 初始化为输出引脚，并赋值给变量 ``led``。


#. 创建无限循环：

   * ``while True``：启动一个无限循环，持续运行其中的代码。

#. 控制 LED：

   * ``led.value(1)``：将引脚输出设为高电平（3.3V），点亮 LED。
   * ``utime.sleep(2)``：暂停程序 2 秒。
   * ``led.value(0)``：将引脚输出设为低电平（0V），熄灭 LED。
   * ``utime.sleep(2)``：再暂停程序 2 秒。

**拓展实验**

* **改变闪烁频率**：修改 ``utime.sleep(1)`` 的数值，让 LED 闪烁得更快或更慢。
* **使用不同的引脚**：尝试将 LED 连接到其他 GPIO 引脚，并相应更新代码。
* **多个 LED**：将更多 LED 添加到不同的引脚，并在代码中控制它们。

**故障排除**

* LED 不亮：

  * 检查 LED 的方向。确保正极（阳极）和负极（阴极）连接正确。
  * 确认所有连接牢固。
  * 确保电阻与 LED 串联。

* Thonny 中出现错误消息：

  * 确保已选择正确的解释器。
  * 检查代码中是否有拼写错误。

**小结**

恭喜！你已经成功使用 Raspberry Pi Pico 和 MicroPython 让 LED 闪烁。这个基础项目带你入门用代码控制硬件，为更复杂的项目奠定基础。


**参考资料**

* |link_mpython_machine_pin|
* |link_mpython_machine|
* |link_mpython_utime|
* |link_python_while|