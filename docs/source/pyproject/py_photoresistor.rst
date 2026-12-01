.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_photoresistor:

2.12 感知光线
=============================

本课中，我们将学习如何使用 **光敏电阻** （也称为光依赖电阻，LDR）配合 Raspberry Pi Pico 2 W 测量光照强度。光敏电阻的阻值会随接收到的光量变化：光线越亮，阻值越小。因此它非常适合检测环境光的变化。


* :ref:`cpn_photoresistor`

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
        - 1(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_photoresistor`
        - 1
        - |link_photoresistor_buy|


**原理图**

|sch_photoresistor|

在本电路中，一个 10K 电阻与光敏电阻串联，构成分压电路。GP28 读取光敏电阻两端的电压，10K 电阻则通过限流起到保护作用。

* **强光**：光敏电阻的阻值减小，其两端电压降低，GP28 的读数也随之降低。在强光下，其阻值接近零，GP28 读数接近 0。此时 10K 电阻起到保护作用，使 3.3V 与 GND 不会直接连通而造成短路。
* **黑暗**：光敏电阻的阻值增大，其电压和 GP28 的值也随之升高。在完全黑暗的环境中，它的阻值几乎为无穷大（10K 电阻可以忽略不计），GP28 的读数接近 65535。

计算公式如下所示。

.. code-block::

  Digital Value = (Analog Voltage/3.3V) * 65535



**接线**

|wiring_photoresistor|

**编写代码**

我们将编写一个 MicroPython 程序，读取光敏电阻的模拟值并显示出来。

.. note::

  * 打开路径 ``pico-2w-kit-main/micropython`` 下的 ``2.12_feel_the_light.py`` 文件，或把下面的代码复制到 Thonny 中。然后点击 "Run Current Script" 或按 **F5** 运行。
  * 确保 Thonny 右下角已选择 "MicroPython (Raspberry Pi Pico).COMxx" 解释器。
  * 详细说明请参考 :ref:`open_run_code_py`。

.. code-block:: python

    import machine
    import utime

    # Initialize ADC on GP28
    photoresistor = machine.ADC(28)

    while True:
        # Read the analog value (0-65535)
        light_value = photoresistor.read_u16()
        print("Light value:", light_value)
        utime.sleep(0.5)

运行代码后，观察控制台打印的数值。

* 用手遮住光敏电阻来模拟黑暗环境，数值应当增大。
* 用灯光或手电筒照射光敏电阻，数值应当减小。

**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件相关功能的访问。
   * ``utime``：让我们可以使用与时间相关的函数，例如 sleep。

#. 初始化 ADC 引脚：

   * ``photoresistor = machine.ADC(28)``：将 GP28 设置为模拟输入，用于读取电压水平。

#. 主循环：

   ``while True``：启动一个无限循环。 ``light_value = photoresistor.read_u16()``：读取光敏电阻的模拟值，取值范围为 0（0V）到 65535（3.3V）。 ``print("Light value:", light_value)``：将光照值输出到控制台。 ``utime.sleep(0.5)``：在下次读取前暂停循环 0.5 秒。


**拓展实验**

* 校准读数：

  将模拟值映射为百分比或更有意义的刻度。

  .. code-block:: python
  
      import machine
      import utime
  
      photoresistor = machine.ADC(28)
  
      while True:
          light_value = photoresistor.read_u16()
          light_percentage = (light_value / 65535) * 100
          print("Light level: {:.2f}%".format(light_percentage))
          utime.sleep(0.5)

* 根据光照强度控制 LED：

  使用光传感器在黑暗中点亮 LED，在光照充足时将其熄灭。

  .. code-block:: python

    import machine
    import utime

    photoresistor = machine.ADC(28)
    led = machine.Pin(15, machine.Pin.OUT)

    while True:
        light_value = photoresistor.read_u16()
        if light_value > 50000:
            led.value(1)  # Turn on LED in darkness
        else:
            led.value(0)  # Turn off LED in bright light
        utime.sleep(0.5)

* 制作光控报警器或提示装置：当光照水平发生明显变化时触发一个动作。

**小结**

通过将光敏电阻与 Raspberry Pi Pico 2 W 配合使用，你已经学会了如何读取模拟输入并响应环境光照的变化。这些知识可以应用到各种项目中，例如自动照明系统、追光机器人，或对光照变化做出反应的安全设备。


