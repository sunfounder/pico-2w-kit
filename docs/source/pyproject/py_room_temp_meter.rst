.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_room_temp:

7.2 制作室内温度计
============================================================

本项目将使用热敏电阻和 I2C LCD1602 显示屏制作一个 **室内温度计**。这个简单又实用的设备会测量环境温度并显示在 LCD 屏幕上，实时提供周围环境的温度读数。

:ref:`py_temp`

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
    *   - 7
        - :ref:`cpn_i2c_lcd`
        - 1
        - |link_i2clcd1602_buy|

**了解各器件**

* **热敏电阻**：一种阻值随温度显著变化的电阻。我们将使用负温度系数（NTC）热敏电阻，即温度升高时阻值下降。
* **分压电路**：将热敏电阻与一个固定电阻组合，就构成分压电路，使我们能测量与温度变化对应的电压变化。
* **I2C LCD1602 显示屏**：一款带 I2C 接口的 16x2 字符型 LCD 显示屏，只需两根数据线（SDA 和 SCL）即可简化接线和代码。

**原理图**

|sch_room_temp|


**接线**

|wiring_room_temp|

**编写代码**

我们将编写一个 MicroPython 程序，从热敏电阻读取温度并显示在 LCD 上。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``7.2_room_temperature_meter.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里需要使用名为 ``lcd1602.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。


.. code-block:: python

    from lcd1602 import LCD
    from machine import I2C, Pin, ADC
    import utime
    import math

    # Initialize the thermistor (ADC on pin 28)
    thermistor = ADC(28)  # Analog input from the thermistor

    # Initialize I2C communication for the LCD1602 display
    i2c = I2C(1, scl=Pin(7), sda=Pin(6), freq=400000)

    # Create an LCD object for controlling the LCD1602 display
    lcd = LCD(i2c)

    # Constants for the Steinhart-Hart equation
    BETA = 3950  # Beta coefficient of the thermistor
    R0 = 10000   # Resistance at 25 degrees Celsius
    T0 = 298.15  # Reference temperature in Kelvin (25°C)

    def read_temperature():
        # Read raw ADC value from the thermistor
        adc_value = thermistor.read_u16()

        # Convert the raw ADC value to voltage
        voltage = adc_value * 3.3 / 65535

        # Calculate the resistance of the thermistor
        Rt = (voltage * R0) / (3.3 - voltage)

        # Apply the Steinhart-Hart equation to calculate temperature in Kelvin
        tempK = 1 / ((1 / T0) + (1 / BETA) * math.log(Rt / R0))

        # Convert temperature from Kelvin to Celsius
        tempC = tempK - 273.15

        return tempC

    def main():
        while True:
            temperature = read_temperature()
            # Format the temperature to two decimal places
            temp_str = "{:.2f} C".format(temperature)

            # Display the temperature on the LCD
            lcd.clear()
            lcd.write(0, 0, "Room Temp:")
            lcd.write(4, 1, temp_str)

            # Optional: Print the temperature to the console
            print("Temperature:", temp_str)

            utime.sleep(1)

    if __name__ == "__main__":
        main()

代码运行后，LCD 应显示当前的室内温度（摄氏度）。如果 LCD 没有显示，可用背面的电位器调节对比度。Thonny 的控制台也会打印温度读数。

**代码解析**

#. 导入与初始化：

   * ``lcd1602.LCD``：用于控制 LCD 显示屏。
   * ``machine.ADC``：用于从热敏电阻读取模拟值。
   * ``math``：用于温度换算所需的对数计算。

#. 变量：

   * **BETA**：你的热敏电阻所对应的 Beta 系数（通常为 3950）。
   * **R0**：热敏电阻在参考温度下的阻值（通常为 25°C 时的 10kΩ）。
   * **T0**：以开尔文表示的参考温度（25°C + 273.15）。

   .. code-block:: python

        BETA = 3950  # Beta coefficient of the thermistor
        R0 = 10000   # Resistance at 25 degrees Celsius
        T0 = 298.15  # Reference temperature in Kelvin (25°C)
    
#. 读取温度（``read_temperature Function``）：

   * **ADC 读取**：采集来自热敏电阻的模拟值。
   * **电压换算**：将 ADC 值转换为实际电压。
   * **阻值计算（Rt）**：利用分压公式计算热敏电阻的阻值。
   * **Steinhart-Hart 方程**：将热敏电阻的阻值与其温度关联起来的数学模型。
   * **换算为摄氏度**：将温度从开尔文转换为摄氏度。

   .. code-block:: python

        def read_temperature():
                # Read raw ADC value from the thermistor
                adc_value = thermistor.read_u16()

                # Convert the raw ADC value to voltage
                voltage = adc_value * 3.3 / 65535

                # Calculate the resistance of the thermistor
                Rt = (voltage * R0) / (3.3 - voltage)

                # Apply the Steinhart-Hart equation to calculate temperature in Kelvin
                tempK = 1 / ((1 / T0) + (1 / BETA) * math.log(Rt / R0))

                # Convert temperature from Kelvin to Celsius
                tempC = tempK - 273.15

                return tempC

#. 主循环（main 函数）：

   * 持续读取温度。
   * 格式化温度并显示在 LCD 上。
   * 将温度打印到控制台（调试时可选）。
   * 等待 1 秒后重复。

   .. code-block:: python

        def main():
            while True:
                temperature = read_temperature()
                # Format the temperature to two decimal places
                temp_str = "{:.2f} C".format(temperature)

                # Display the temperature on the LCD
                lcd.clear()
                lcd.write(0, 0, "Room Temp:")
                lcd.write(4, 1, temp_str)

                # Optional: Print the temperature to the console
                print("Temperature:", temp_str)

                utime.sleep(1)


**故障排除**

* LCD 不显示文字：

  * 检查 SDA 和 SCL 连接（GP6 和 GP7）。
  * 检查 LCD 供电是否正常。
  * 调节 LCD 模块上的对比度电位器。

* 温度读数不准确：

  * 确保热敏电阻和电阻连接正确。
  * 仔细核对电阻的阻值。
  * 确认 BETA 值与你的热敏电阻规格一致。

* 程序报错：

  * 确保所有必要的库都已正确上传到 Pico。
  * 检查代码中是否有拼写错误或缩进错误。

**拓展实验**

* 以华氏度显示温度：

  修改 read_temperature 函数，将摄氏度转换为华氏度：``tempF = (tempC * 9 / 5) + 32``。

* 增加湿度测量：

  接入 DHT11 或 DHT22 传感器，在显示温度的同时显示湿度。

* 数据记录：

  将随时间变化的温度读数保存在 Pico 上的文件中。用计算机绘制数据曲线进行分析。

* 视觉提醒：

  添加 LED 或蜂鸣器，在温度超过特定阈值时发出提醒。

**了解背后的原理**

* 热敏电阻与温度测量：

  * 热敏电阻对温度变化敏感，因此非常适合精确测量。
  * 分压电路将阻值变化转换为 Pico 的 ADC 可读取的电压变化。

* Steinhart-Hart 方程：

  * 相比简单的线性近似，能提供更准确的温度计算。
  * 对于需要精确温度读数的应用至关重要。

**小结**

恭喜！你已经用 Raspberry Pi Pico 2 W 搭建出一个可用的室内温度计。本项目不仅演示了如何连接模拟传感器和 I2C 器件，还让你获得温度测量与显示技术的实践经验。

你可以随意通过添加新功能或接入其他传感器来增强和定制你的温度计。本项目为探索环境监测与控制系统打下了坚实的基础。
