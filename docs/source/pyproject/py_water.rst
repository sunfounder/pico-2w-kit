.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_water:

2.14 感知水位
=====================================

本节课我们将学习如何配合 Raspberry Pi Pico 2 W 使用 **水位传感器**，检测是否有水或测量水位。该传感器常用于降雨检测、水位监测和液体泄漏报警等项目。

**水位传感器的工作原理**

水位传感器上有一系列裸露的平行导线条，用于检测水滴或测量水量。当水与这些导线条接触时，传感器会输出模拟信号。接触传感器的水越多，输出值越高，该值可由 Raspberry Pi Pico 2 W 的模数转换器（ADC）读取。

|img_water_sensor|

* 不要将传感器完全浸入水中。只有带裸露导线条的区域应与水接触。
* 在潮湿环境中通电使用传感器可能会加速探头腐蚀，因此建议只在读取数据时才给传感器供电。

* :ref:`cpn_water_level`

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
        - :ref:`cpn_water_level`
        - 1
        - 



**原理图**

|sch_water|


**接线**


|wiring_water|

**编写代码**

我们将编写一个简单的 MicroPython 程序，读取水位传感器的模拟值并打印到控制台。随着水位传感器浸入水中，GP28 读到的值会增大。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.14_feel_the_water_level.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。

.. code-block:: python

    import machine
    import utime

    # Initialize ADC on GP28
    sensor = machine.ADC(28)

    while True:
        # Read the analog value from the sensor
        value = sensor.read_u16()
        print("Water level reading:", value)
        utime.sleep(0.2)  # Delay to avoid flooding the console with data


代码运行时，慢慢将水位传感器浸入水中，观察控制台打印的数值。传感器检测到的水越多，打印的数值越大。

**进一步了解：用该传感器检测漏水**

我们还可以把水位传感器当作数字传感器使用，来检测液体泄漏。方法如下：

#. 测量基准值：

   * 首先，在完全干燥的环境中读取水位传感器的值。记录该值作为阈值。
   * 如果传感器的读数超过基准阈值，就可以认为传感器接触到了水，说明可能存在泄漏。

#. 漏水检测代码：

   在本示例中，我们将检查传感器的读数是否超过阈值（该阈值需要你根据实际环境设置）。

   .. code-block:: python

      import machine
      import utime
  
      # Initialize ADC on GP28
      sensor = machine.ADC(28)
  
      # Set a threshold value based on dry readings (adjust as needed)
      threshold = 30000
  
      while True:
          # Read the analog value from the sensor
          value = sensor.read_u16()
          
          # Check if the value exceeds the threshold, indicating water exposure
          if value > threshold:
              print("Liquid leakage detected!")
          
          utime.sleep(0.2)  # Delay for readability
    

   程序检查传感器的值是否超过预设阈值。如果该值更高，就打印一条表示有水或液体泄漏的信息。

**实际应用**

* **漏水检测**：将传感器放在水管附近，管道开始漏水时它就能提醒你。
* **水位监测**：将传感器用于水箱或容器中，监测水位并触发提醒或动作。
* **降雨检测**：将传感器安装在室外（并做好相应防护）来检测降雨。

**小结**

水位传感器是检测水位或潜在液体泄漏的简单而强大的工具。将它和 Raspberry Pi Pico 2 W 结合，你就能为各种应用制作响应灵敏、实用可靠的水检测系统。

