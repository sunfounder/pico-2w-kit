.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_water:

2.14 水位检测
============================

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
        - :ref:`cpn_water_level`
        - 1
        - 

**原理图**

|sch_water|


**接线**

|wiring_water|

**代码**

.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/2.14_feel_the_water_level`` 路径下的 ``2.14_feel_the_water_level.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: arduino

   const int waterSensorPin = 28;  // Water sensor connected to GP28 (ADC2)

   void setup() {
     Serial.begin(115200);  // Initialize Serial Monitor
   }

   void loop() {
     // Read the analog value from the water sensor
     int sensorValue = analogRead(waterSensorPin);
     // Print the sensor value to the Serial Monitor
     Serial.print("Water Sensor Value: ");
     Serial.println(sensorValue);
     delay(500);  // Wait half a second before reading again
   }

上传代码后打开串口监视器，你会看到一串数字，它们代表水位传感器输出的模拟值。

* 传感器干燥时，读数应较低（接近 0）。
* 从底部开始，轻轻将传感器浸入水中。随着传感器上越来越多的导线条被浸没，读数应逐渐增大。

**代码解析**

#. 定义传感器引脚：

   把 ``waterSensorPin`` 指定为 GPIO 28，该引脚连接到模拟输入端。

   .. code-block:: arduino

      const int waterSensorPin = 28;  // Water sensor connected to GP28 (ADC2)


#. 初始化串口通信：

   启动串口通信，从而可以将信息打印到串口监视器。

   .. code-block:: arduino

      Serial.begin(115200);

#. 读取模拟值：

   读取 ``waterSensorPin`` 处的模拟电压，返回 0 到 1023 之间的值（10 位 ADC）。

   .. code-block:: arduino

      int sensorValue = analogRead(waterSensorPin);

#. 打印传感器数值：

   将传感器数值输出到串口监视器。

   .. code-block:: arduino

      Serial.print("Water Sensor Value: ");
      Serial.println(sensorValue);

#. 添加延时：

   等待 500 毫秒后进行下一次读取。

   .. code-block:: arduino

      delay(500);


**将水位传感器用作数字传感器**

设置一个阈值，就可以把模拟输入模块当作数字传感器使用。

* 确定阈值：

  * 读取传感器干燥时的读数。
  * 以此值作为基准（例如干燥时的读数约为 100）。

* 修改代码：

   .. code-block:: arduino

      const int waterSensorPin = 28;  // Water sensor connected to GP28 (ADC2)
      const int threshold = 500;      // Set a threshold value

      void setup() {
        Serial.begin(115200);  // Initialize Serial Monitor
      }

      void loop() {
        // Read the analog value from the water sensor
        int sensorValue = analogRead(waterSensorPin);

        // Check if the sensor value exceeds the threshold
        if (sensorValue > threshold) {
          Serial.println("Water Detected!");
        } else {
          Serial.println("No Water Detected.");
        }
        delay(500);  // Wait half a second before reading again
      }

将传感器放在可能漏水的位置附近。当水与传感器接触时，串口监视器应显示 “Water Detected!”。

**安全注意事项**

* 避免短路：

  * 确保连接牢固，且传感器的浸没深度不超过裸露导线条的范围。
  * 不要让水接触到 Pico 或其他任何电子元件。

* 防止腐蚀：

  * 不要长时间在浸水的状态下给传感器通电。
  * 使用后彻底擦干传感器，以防腐蚀。


**进一步探索**

* 水位报警：

  添加蜂鸣器或 LED，在检测到水时发出提醒。

* 自动水泵控制：

  用传感器控制水泵，根据水位开启或关闭水泵。

* 数据记录：

  记录水位随时间的变化，以便分析。

**小结**

本节课你学习了如何配合 Raspberry Pi Pico 使用水位传感器，检测是否有水或测量水位。通过读取传感器的模拟值，你可以监测水位变化，并在项目中做出相应处理。
