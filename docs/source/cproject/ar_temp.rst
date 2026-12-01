.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_temp:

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
        - 购买链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件说明
        - 数量
        - 购买链接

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

**原理图**

|sch_temp|

在该电路中，10K 电阻与 NTC 热敏电阻构成分压电路，GP28 读取热敏电阻两端的电压。10K 电阻还通过限流起到保护作用。

* **高温**：热敏电阻阻值减小，其两端电压降低，GP28 的读数也随之降低。温度足够高时，阻值趋近于零，GP28 读数接近 0。
* **低温**：热敏电阻阻值增大，其两端电压升高，GP28 的读数也随之升高。极度寒冷时，阻值几乎无穷大，GP28 读数接近 1023。

10K 电阻确保 3.3V 与 GND 不会直接相连，从而防止短路。



**接线**


|wiring_temp|
 
.. #. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Connect one lead of the thermistor to the GP28 pin, then connect the same lead to the positive power bus with a 10K ohm resistor.
.. #. Connect another lead of thermistor to the negative power bus.


**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.13_thermometer`` 下的文件 ``2.13_thermometer.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: arduino

    // Define the pins
    const int thermistorPin = 28;  // Thermistor connected to GP28 (ADC2)

    // Constants for the thermistor and calculations
    const float BETA = 3950;       // Beta value of the thermistor (provided by manufacturer)
    const float SERIES_RESISTOR = 10000; // 10KΩ resistor
    const float NOMINAL_RESISTANCE = 10000; // Resistance at 25°C (provided by manufacturer)
    const float NOMINAL_TEMPERATURE = 25.0; // 25°C in Celsius

    void setup() {
      Serial.begin(115200);  // Initialize Serial Monitor
    }

    void loop() {
      // Read the analog value from the thermistor
      int adcValue = analogRead(thermistorPin);
      // Convert the ADC value to voltage
      float voltage = adcValue * (3.3 / 1023.0);
      // Calculate the resistance of the thermistor
      float resistance = (voltage * SERIES_RESISTOR) / (3.3-voltage);
      // Calculate the temperature in Kelvin using the Beta formula
      float temperatureK = 1 / ( (1 / (NOMINAL_TEMPERATURE + 273.15)) + (1 / BETA) * log(resistance / NOMINAL_RESISTANCE) );
      // Convert Kelvin to Celsius
      float temperatureC = temperatureK - 273.15;
      // Convert Celsius to Fahrenheit
      float temperatureF = (temperatureC * 9.0 / 5.0) + 32.0;

      // Print the temperature readings
      Serial.print("Temperature: ");
      Serial.print(temperatureC);
      Serial.print(" °C, ");
      Serial.print(temperatureF);
      Serial.println(" °F");

      delay(1000);  // Wait a second before the next reading
    }

运行代码并打开串口监视器后：

* 你应该能看到以摄氏度和华氏度表示的温度读数。
* 用手指轻轻捏住热敏电阻。随着热敏电阻变暖，温度读数应升高。
* 向热敏电阻吹冷风，或在它附近放一个冷的物体。温度读数应降低。

**代码解析**

#. 定义引脚和常量：

   指定用于读取热敏电阻的 GPIO 引脚。

   .. code-block:: arduino

        const int thermistorPin = 28;  // Thermistor connected to GP28 (ADC2)

#. 计算用的常量：

   这些常量用于计算温度。

   .. code-block:: arduino

        const float BETA = 3950;       // Beta value of the thermistor
        const float SERIES_RESISTOR = 10000; // 10KΩ resistor
        const float NOMINAL_RESISTANCE = 10000; // Resistance at 25°C
        const float NOMINAL_TEMPERATURE = 25.0; // 25°C in Celsius

#. 读取模拟值：

   读取 thermistorPin 上的模拟电压，返回 0 到 1023 之间的值。

   .. code-block:: arduino

        int adcValue = analogRead(thermistorPin);

#. 计算电压：

   将 ADC 值转换为实际电压。

   .. code-block:: arduino

        float voltage = adcValue * (3.3 / 1023.0);

#. 计算热敏电阻阻值：

   使用分压公式计算热敏电阻的阻值。

   .. code-block:: arduino

        float resistance = (voltage * SERIES_RESISTOR) / (3.3-voltage);

#. 计算温度：

   .. code-block:: arduino

        float temperatureK = 1 / ( (1 / (NOMINAL_TEMPERATURE + 273.15)) + (1 / BETA) * log(resistance / NOMINAL_RESISTANCE) );
        float temperatureC = temperatureK - 273.15;
        float temperatureF = (temperatureC * 9.0 / 5.0) + 32.0;

#. 打印温度：

   将摄氏度和华氏度温度输出到串口监视器。

   .. code-block:: arduino

        Serial.print("Temperature: ");
        Serial.print(temperatureC);
        Serial.print(" °C, ");
        Serial.print(temperatureF);
        Serial.println(" °F");

#. 延时：

   等待一秒后再进行下一次读取。

   .. code-block:: arduino

        delay(1000);

**理解温度计算**

* Steinhart-Hart 方程：

Steinhart-Hart 方程给出了热敏电阻阻值随温度变化的模型：

|temp_format|

* ``T`` 是热敏电阻的温度，单位为开尔文。
* ``T0`` 是参考温度，通常为 25°C（即 273.15 + 25 开尔文）。
* ``B`` 是材料的 beta 参数，本套件所用 NTC 热敏电阻的 beta 系数为 3950。
* ``R`` 是我们测得的阻值。
* ``R0`` 是参考温度 T0 下的阻值，本套件中 NTC 热敏电阻在 25°C 时的阻值为 10 千欧。

**关于精度**

* 热敏电阻是非线性器件，Beta 方程提供的只是近似值。
* 若要在更宽范围内获得更精确的温度测量，可以使用 Steinhart-Hart 方程。
* 对于需要精确度的应用，可能需要进行校准。

**进一步探索**

* 在 LCD 上显示温度：

  连接 LCD 显示屏，无需电脑即可显示温度读数。

* 数据记录：

  记录一段时间内的温度读数，以监测环境变化。

* 温控设备：

  利用温度读数控制风扇或加热器。

**小结**

本课中，你学习了如何使用热敏电阻配合 Raspberry Pi Pico 测量温度。通过搭建分压电路并使用 Beta 方程，你能够读取模拟值、计算阻值，并以摄氏度和华氏度确定温度。


