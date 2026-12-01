.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_temp:


2.13 温度计
===========================

本课中，我们将学习如何使用 **热敏电阻** 配合 Raspberry Pi Pico 2 W 测量温度。热敏电阻是一种阻值随温度显著变化的电阻。具体来说，我们将使用负温度系数（NTC）热敏电阻，其阻值随温度升高而减小。


* :ref:`cpn_thermistor`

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
        - :ref:`cpn_thermistor`
        - 1
        - |link_thermistor_buy|


**了解热敏电阻**

NTC 热敏电阻是一种对温度敏感的电阻。其阻值随温度升高而减小。将它接入分压电路后，我们可以测量其两端的电压，而该电压随温度变化。利用 Raspberry Pi Pico 2 W 的模数转换器（ADC），我们可以读取这一电压并计算出相应的温度。

**电路图**

|sch_temp|

在该电路中，10K 电阻与 NTC 热敏电阻构成分压电路，GP28 读取热敏电阻两端的电压。10K 电阻还通过限流起到保护作用。

* **高温**：热敏电阻阻值减小，其两端电压降低，GP28 的读数也随之降低。温度足够高时，阻值趋近于零，GP28 读数接近 0。
* **低温**：热敏电阻阻值增大，其电压和 GP28 的读数随之升高。在极冷环境中，阻值几乎无穷大，GP28 读数接近 65535。

10K 电阻确保 3.3V 与 GND 不会直接相连，从而防止短路。

**接线图**

|wiring_temp|
 
.. #. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Connect one lead of the thermistor to the GP28 pin, then connect the same lead to the positive power bus with a 10K ohm resistor.
.. #. Connect another lead of thermistor to the negative power bus.

.. note::
    * 热敏电阻为黑色，标有 103。
    * 10K 欧姆电阻的色环为红、黑、黑、红、棕。

**编写代码**

我们将编写一个 MicroPython 程序，读取热敏电阻的模拟值，计算摄氏度与华氏度温度并显示出来。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.13_thermometer.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime
    import math

    # Constants
    BETA = 3950  # Beta coefficient of the thermistor
    T0 = 298.15  # Reference temperature (25°C in Kelvin)
    R0 = 10000   # Resistance at T0 (10 kΩ)

    # Initialize ADC on GP28
    thermistor = machine.ADC(28)

    while True:
        # Read the analog value (0-65535)
        analog_value = thermistor.read_u16()

        # Convert analog value to voltage
        voltage = analog_value * 3.3 / 65535

        # Calculate thermistor resistance
        Rt = (voltage * R0) / (3.3 - voltage)

        # Calculate temperature in Kelvin using the Beta formula
        tempK = 1 / ( (1 / T0) + (1 / BETA) * math.log(Rt / R0) )

        # Convert Kelvin to Celsius
        tempC = tempK - 273.15

        # Convert Celsius to Fahrenheit
        tempF = tempC * 9 / 5 + 32

        # Print the results
        print('Temperature: {:.2f}°C  {:.2f}°F'.format(tempC, tempF))

        # Wait before the next reading
        utime.sleep(2)

代码运行时，控制台会显示以摄氏度和华氏度表示的温度。

* 试着用手指触摸热敏电阻，观察温度升高。
* 用冰块或冷的物体接触它，观察温度下降。

**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件相关功能的访问。
   * ``utime``：让我们可以使用与时间相关的函数，例如 sleep。
   * ``math``：包含 log 等数学函数。

#. 常量：

   * ``BETA``：热敏电阻的 Beta 系数（见数据手册，通常约为 3950）。
   * ``T0``：以开尔文表示的参考温度（25°C + 273.15）。
   * ``R0``：热敏电阻在 T0 时的阻值（10 kΩ）。

#. 初始化 ADC 引脚：

   * ``thermistor = machine.ADC(28)``：将 GP28 设为模拟输入。

#. 主循环：

   * ``analog_value = thermistor.read_u16()``：读取原始模拟值。
   * ``voltage = analog_value * 3.3 / 65535``：将原始值转换为电压。
   * ``Rt = (voltage * R0) / (3.3 - voltage)``：用分压公式求出热敏电阻的阻值。
   * ``tempK = 1 / ( (1 / T0) + (1 / BETA) * math.log(Rt / R0) )``：使用针对单一 Beta 值简化的 Steinhart-Hart 方程。
   * 将开尔文转换为摄氏度和华氏度：
     
     .. code-block:: python
    
        tempC = tempK - 273.15
        tempF = tempC * 9 / 5 + 32

   * ``print('Temperature: {:.2f}°C {:.2f}°F'.format(tempC, tempF))``：打印结果
   * ``utime.sleep(2)``：等待 2 秒后采集下一次读数。


**理解温度计算**

* Steinhart-Hart 方程：

Steinhart-Hart 方程给出了热敏电阻阻值随温度变化的模型：

|temp_format|

* ``T`` 是热敏电阻的温度，单位为开尔文。
* ``T0`` 是参考温度，通常为 25°C（即 273.15 + 25 开尔文）。
* ``B`` 是材料的 beta 参数，本套件所用 NTC 热敏电阻的 beta 系数为 3950。
* ``R`` 是我们测得的阻值。
* ``R0`` 是参考温度 T0 下的阻值，本套件中 NTC 热敏电阻在 25°C 时的阻值为 10 千欧。

**安全提示**

给热敏电阻加热时请小心。不要让它接触过高的温度，以免损坏热敏电阻或 Raspberry Pi Pico 2。

**拓展实验**

* **数据记录**：修改代码，将温度读数记录到 Pico 上的文件中。
* **温度阈值**：添加条件，在温度高于或低于特定值时触发动作（例如点亮 LED 或启动蜂鸣器）。
* **显示输出**：连接 LCD 或 OLED 显示屏来显示温度读数。

**小结**

借助热敏电阻与 Raspberry Pi Pico 2 W，你制作出一个能测量温度变化的基本温度计。本项目演示了如何读取模拟输入、进行计算，并解读传感器数据以得出有意义的信息。



