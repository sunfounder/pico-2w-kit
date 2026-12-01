.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_photoresistor:


2.12 感知光线
=====================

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
        - :ref:`cpn_photoresistor`
        - 1
        - |link_photoresistor_buy|

**原理图**

|sch_photoresistor|

在本电路中，一个 10K 电阻与光敏电阻串联，构成分压电路。GP28 读取光敏电阻两端的电压，10K 电阻则通过限流起到保护作用。

* **强光**：光敏电阻的阻值减小，其两端电压降低，GP28 的读数也随之降低。在强光下，其阻值接近零，GP28 读数接近 0。此时 10K 电阻起到保护作用，使 3.3V 与 GND 不会直接连通而造成短路。
* **黑暗**：光敏电阻的阻值增大，其两端电压升高，GP28 的读数也随之增大。在完全黑暗时，其阻值近乎无穷大（10K 电阻可忽略），GP28 读数接近 1023。

计算公式如下所示。

.. code-block::

  Digital Value = (Analog Voltage/3.3V) * 1023




**接线**


|wiring_photoresistor|


**编写代码**


.. code-block:: Arduino

   const int sensorPin = 28;   // Photoresistor connected to GP28 (ADC2)

   void setup() {
     Serial.begin(115200);    // Initialize Serial Monitor
   }

   void loop() {
     // Read the analog value from the photoresistor
     int sensorValue = analogRead(sensorPin);
     // Print the sensor value to the Serial Monitor
     Serial.println(sensorValue);
     delay(500);  // Wait half a second before reading again
   }

运行代码并打开串口监视器后：

* 观察传感器数值：

  你应能看到一连串数字，表示光敏电阻输出的模拟值。

* 与光敏电阻互动：

  * 用手电筒或台灯照射光敏电阻，传感器数值应减小（光线越强，阻值越小）。
  * 用手遮住光敏电阻，或把它放到暗处，传感器数值应增大（光线越弱，阻值越大）。

**代码解析**

#. 定义传感器引脚：

   将 sensorPin 指定为 GPIO 28，该引脚连接到模拟输入。

   .. code-block:: arduino

        const int sensorPin = 28;   // Photoresistor connected to GP28 (ADC2)

#. 初始化串口通信：

   启动串口通信，从而可以将信息打印到串口监视器。

   .. code-block:: arduino

        Serial.begin(115200);

#. 读取模拟值：

   读取 sensorPin 上的模拟电压，返回 0 到 1023 之间的数值。

   .. code-block:: arduino

        int sensorValue = analogRead(sensorPin);

#. 打印传感器数值：

   将传感器数值输出到串口监视器。

   .. code-block:: arduino

        Serial.println(sensorValue);

#. 添加延时：

   等待 500 毫秒后进行下一次读取。

   .. code-block:: arduino

        delay(500);

**换算为电压**

如果想看到实际读取的电压值，可以修改代码：

.. code-block:: arduino

   const int sensorPin = 28;   // Photoresistor connected to GP28 (ADC2)

   void setup() {
     Serial.begin(115200);    // Initialize Serial Monitor
   }

    void loop() {
      int sensorValue = analogRead(sensorPin);
      // Convert the analog reading to voltage
      float voltage = sensorValue * (3.3 / 1023.0);
      Serial.print("Sensor Value: ");
      Serial.print(sensorValue);
      Serial.print("  Voltage: ");
      Serial.print(voltage);
      Serial.println(" V");
      delay(500);
    }

**进一步探索**

* 根据光线控制 LED：

  使用光敏电阻根据光照水平控制 LED 的亮度，或控制它的开关。

* 数据记录：

  记录一段时间内的光照强度，以监测环境变化。

* 制作小夜灯：

  制作一盏天黑时自动亮起的灯。

**小结**

本课中，你学习了如何使用光敏电阻配合 Raspberry Pi Pico 测量光照强度。通过读取分压电路的模拟电压，你可以检测光照水平的变化，并将这一信息用于自己的项目。




