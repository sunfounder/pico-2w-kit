.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_dht11:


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

我们将编写一个程序，从 DHT11 传感器读取温度和湿度数据，并将数值打印到串口监视器。


.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/6.2_dht11`` 路径下的 ``6.2_dht11.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``DHT sensor library`` 库，你可以在 **库管理器** 中安装它。

      .. image:: img/lib_dht.png



.. code-block:: arduino

    #include <DHT.h>

    // Define the connection pins
    #define DHTPIN 16       // GPIO 16 -> Data pin of DHT11
    #define DHTTYPE DHT11    // Define the sensor type

    // Create a DHT object
    DHT dht(DHTPIN, DHTTYPE);

    unsigned long previousMillis = 0; // Stores the last time the display was updated
    const long interval = 2000;        // Interval at which to read sensor (milliseconds)

    void setup() {
      // Initialize serial communication at 115200 baud
      Serial.begin(115200);
      Serial.println(F("DHT11 Sensor Test!"));
    
      // Initialize the DHT sensor
      dht.begin();
   
    }

    void loop() {
      unsigned long currentMillis = millis();

      // Update the sensor reading every 'interval' milliseconds
      if (currentMillis - previousMillis >= interval) {
        previousMillis = currentMillis;

        // Read humidity and temperature
        float humidity = dht.readHumidity();
        float temperatureC = dht.readTemperature();
        float temperatureF = dht.readTemperature(true);

        // Check if any reads failed
        if (isnan(humidity) || isnan(temperatureC) || isnan(temperatureF)) {
          Serial.println(F("Failed to read from DHT sensor!"));
          return;
        }

        // Calculate heat index
        float heatIndexC = dht.computeHeatIndex(temperatureC, humidity, false);
        float heatIndexF = dht.computeHeatIndex(temperatureF, humidity);

        // Print the results to the Serial Monitor
        Serial.print(F("Humidity: "));
        Serial.print(humidity);
        Serial.print(F("%  Temperature: "));
        Serial.print(temperatureC);
        Serial.print(F("°C "));
        Serial.print(temperatureF);
        Serial.print(F("°F  Heat index: "));
        Serial.print(heatIndexC);
        Serial.print(F("°C "));
        Serial.print(heatIndexF);
        Serial.println(F("°F"));
      }
    }

上传代码后，串口监视器应每两秒显示一次温度和湿度读数。

.. code-block::

    DHT11 Sensor Test!
    Humidity: 45.00%  Temperature: 25.00°C 77.00°F  Heat index: 25.00°C 77.00°F
    Humidity: 46.00%  Temperature: 25.50°C 78.00°F  Heat index: 25.50°C 78.00°F
    Humidity: 47.00%  Temperature: 26.00°C 79.00°F  Heat index: 26.00°C 79.00°F

* **湿度**：让传感器处于不同的湿度环境中，观察读数的变化。
* **温度**：改变传感器周围的温度，观察温度测量值。

**代码解析**

#. 引入库并定义常量：

   * ``DHT.h``：引入 DHT 传感器库，简化与传感器的交互。
   * ``DHTPIN``：指定连接 DHT11 数据引脚的 GPIO 引脚。
   * ``DHTTYPE``：定义所使用的 DHT 传感器类型（此处为 DHT11）。

   .. code-block:: arduino

        #include <DHT.h>
        #define DHTPIN 16       // GPIO 16 -> Data pin of DHT11
        #define DHTTYPE DHT11    // Define the sensor type

#. 创建 ``DHT`` 对象：

   用指定的数据引脚和传感器类型初始化一个 ``DHT`` 对象。

   .. code-block:: arduino

        DHT dht(DHTPIN, DHTTYPE);

#. Setup 函数：

   * **串口通信**：启动串口通信，用于调试和数据显示。
   * **DHT 传感器初始化**：让 DHT11 传感器准备好读取数据。

   .. code-block:: arduino

        void setup() {
          // Initialize serial communication at 115200 baud
          Serial.begin(115200);
          Serial.println(F("DHT11 Sensor Test!"));

          // Initialize the DHT sensor
          dht.begin();
        }

#. Loop 函数：

   * 使用 ``millis()`` 定时：
   
     使用非阻塞的定时方式，每 2 秒读取一次传感器（interval = 2000 毫秒）。
   
     .. code-block:: arduino
   
        if (currentMillis - previousMillis >= interval) {
          previousMillis = currentMillis;
          ...
        }
   
   * 读取传感器数据：
   
     * ``dht.readHumidity()``：读取当前湿度。
     * ``dht.readTemperature()``：读取当前温度（摄氏度）。
     * ``dht.readTemperature(true)``：读取当前温度（华氏度）。
   
   * 错误处理：
   
     检查是否有读数失败（返回 NaN），若有则打印错误信息。
   
     .. code-block:: arduino
   
        if (isnan(humidity) || isnan(temperatureC) || isnan(temperatureF)) {
          Serial.println(F("Failed to read from DHT sensor!"));
          return;
        }
   
   * 计算热指数：
   
     * ``dht.computeHeatIndex(temperatureC, humidity, false)``：计算摄氏温标下的热指数。
     * ``dht.computeHeatIndex(temperatureF, humidity)``：计算华氏温标下的热指数。
   
   * 显示数据：
   
     将湿度、摄氏和华氏温度以及热指数打印到串口监视器。
   
     .. code-block:: arduino
   
        Serial.print(F("Humidity: "));
        Serial.print(humidity);
        Serial.print(F("%  Temperature: "));
        Serial.print(temperatureC);
        Serial.print(F("°C "));
        Serial.print(temperatureF);
        Serial.print(F("°F  Heat index: "));
        Serial.print(heatIndexC);
        Serial.print(F("°C "));
        Serial.print(heatIndexF);
        Serial.println(F("°F"));

**故障排除**

* 不显示读数：

  * 检查所有接线连接。
  * 确保 DHT11 传感器已供电。
  * 确认代码中定义的是正确的 GPIO 引脚。

* 读数不正确：

  * 确认 DHT11 传感器没有损坏。
  * 查阅传感器数据手册，确认时序和信号要求是否正确。

* 传感器干扰：

  * 避免将传感器放在其他可能造成干扰的电子设备附近。
  * 确保没有物体遮挡传感器的视线。

**进一步探索**

* 与显示屏集成：

  连接 LCD 或 OLED 显示屏，无需串口监视器即可显示温度和湿度读数。

* 创建提醒：

  实现蜂鸣器或通知系统，在温度或湿度超过设定阈值时触发。

* 与其他传感器结合：

  将 DHT11 与人体红外传感器、光敏传感器或其他环境传感器搭配使用，构建全面的监测系统。

* 搭建气象站：

  通过添加气压传感器、雨量计和风速传感器等额外的传感器来扩展项目，搭建一个完整的气象站。

**小结**

本课中，你学习了如何使用 DHT11 温湿度传感器配合 Raspberry Pi Pico 测量并显示环境温度和湿度。借助 DHT 库，你可以轻松地将环境感知集成到项目中。可选的 LED 指示灯提供了一种简单的方式，可以根据传感器读数给出视觉反馈，增强系统的交互性。
