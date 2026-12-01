.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_dht11:

6.2 使用 DHT11 测量温度和湿度
=======================================================

本课中，我们将学习如何使用 **DHT11 温湿度传感器** 配合 Raspberry Pi Pico 2 W。DHT11 是一款基础的低成本数字传感器，可以测量环境温度和湿度，输出经过校准的数字信号。

|img_Dht11|

* :ref:`cpn_dht11`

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
        - :ref:`cpn_dht11`
        - 1
        - |link_dht22_buy|

**认识 DHT11 传感器**

**DHT11** 传感器使用电容式湿度敏感元件和热敏电阻测量周围的空气。它在数据引脚上输出数字信号，使用相当简单，但需要精确的时序才能读取数据。

* 温度范围：0–50 °C，精度 ±2 °C
* 湿度范围：20–80% RH，精度 ±5%
* 采样率：1 Hz（每秒一次）

**原理图**

|sch_dht11|


**接线**


|wiring_dht11|

**编写代码**

让我们编写一个 MicroPython 程序，从 DHT11 传感器读取温度和湿度值。

.. note::

    * 打开 ``6.2_temperature_humidity.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。

    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

     
    
    * 这里你需要使用名为 ``dht.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python

   from machine import Pin
   import utime
   import dht

   # Initialize the DHT11 sensor
   sensor = dht.DHT11(Pin(16))

   while True:
      try:
         # Trigger measurement
         sensor.measure()
         # Read values
         temperature = sensor.temperature  # In Celsius
         humidity = sensor.humidity        # In Percent
         # Print values
         print("Temperature: {}°C   Humidity: {}%".format(temperature, humidity))
      except OSError as e:
         print("Failed to read sensor.")
      # Wait before the next reading
      utime.sleep(2)

运行代码后，温度和湿度读数将显示在 Thonny 的 Shell 中。

.. code-block::

  Temperature: 29.3°C   Humidity: 60.0%
  Temperature: 29.2°C   Humidity: 60.0%
  Temperature: 29.2°C   Humidity: 60.0%
  Temperature: 29.1°C   Humidity: 60.0%
  Temperature: 29.2°C   Humidity: 60.0%
  Temperature: 29.3°C   Humidity: 60.0%

**代码解析**

#. 导入模块：

   * ``machine.Pin``：用于控制 GPIO 引脚。
   * ``utime``：包含与时间相关的函数。
   * ``dht``：用于 DHT 传感器的库。

#. 初始化传感器：

   .. code-block:: python

      sensor = dht.DHT11(Pin(16))
      Creates an instance of the DHT11 sensor connected to GP16.

#. 主循环：

   * ``sensor.measure()``：触发传感器进行一次测量。
   * ``sensor.temperature``：读取摄氏温度。
   * ``sensor.humidity``：读取湿度百分比。
   * ``Exception Handling``：捕获读取过程中出现的任何错误。
   * ``utime.sleep(2)``：每次读数之间等待 2 秒。

   .. code-block:: python

      while True:
         try:
            sensor.measure()
            temperature = sensor.temperature
            humidity = sensor.humidity
            print("Temperature: {}°C   Humidity: {}%".format(temperature, humidity))
         except OSError as e:
            print("Failed to read sensor.")
         utime.sleep(2)

**拓展实验**

* 将温度转换为华氏度：

   .. code-block:: python

      temperature_f = temperature * 9 / 5 + 32
      print("Temperature: {}°F   Humidity: {}%".format(temperature_f, humidity))

* 在 LCD 上显示读数：

  接入 LCD 显示屏，无需电脑即可显示读数。


* 设置警报：

  使用 LED 或蜂鸣器，在温度或湿度超过特定阈值时发出警报。

**故障排除提示**

* 读数不正确：

  * 确保传感器连接正确。
  * 检查是否有线缆松动或接触不良。

* 读取传感器失败：

  这可能会因时序问题偶尔发生。代码中包含 try-except 块来处理这种情况。

* 上拉电阻：

  如果传感器不工作，请确保在 VCC 和数据引脚之间连接了上拉电阻（如果你的传感器需要）。

**小结**

在本课中，你学习了如何将 DHT11 温湿度传感器与 Raspberry Pi Pico 2 配合使用。监测环境状况是许多项目的基本内容，从气象站到家庭自动化系统都是如此。

* `try 语句 - Python 文档 <https://docs.python.org/3/reference/compound_stmts.html?#the-try-statement>`_
