.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_ultrasonic:

6.1 使用超声波传感器测量距离
================================================

本节课我们将学习如何配合 Raspberry Pi Pico 2 W 使用 **超声波模块**，测量到物体的距离。超声波传感器常用于机器人和自动化系统中，进行物体检测和距离测量。

* :ref:`cpn_ultrasonic`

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
        - :ref:`cpn_ultrasonic`
        - 1
        - |link_ultrasonic_buy|

**认识超声波传感器**

超声波传感器的工作原理是：从 **Trig** 引脚发出一个短的超声波脉冲，并在 **Echo** 引脚上等待回波。通过测量回波返回所需的时间，再利用声速即可计算出到物体的距离。

|ultrasonic_prin|

* **触发脉冲**：在 Trig 引脚上给出一个 10 微秒的高电平脉冲，启动测量。
* **超声波脉冲串**：传感器发出 8 个周期、频率为 40 kHz 的超声波脉冲串。
* **回波接收**：Echo 引脚变为高电平，并保持高电平，直到接收到回波。
* **时间测量**：通过测量 Echo 引脚保持高电平的时间，即可计算出距离。

**原理图**

|sch_ultrasonic|

**接线**

|wiring_ultrasonic|

**编写代码**

我们将编写一个程序，触发超声波传感器、测量回波时间，并计算到物体的距离。距离会打印到串口监视器中。

.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/6.1_ultrasonic`` 路径下的 ``6.1_ultrasonic.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: arduino

    // Define the connection pins
    const int trigPin = 17;  // GPIO 17 -> Trig
    const int echoPin = 16;  // GPIO 16 -> Echo

    void setup() {
      // Initialize serial communication at 115200 baud
      Serial.begin(115200);
    
      // Initialize the sensor pins
      pinMode(trigPin, OUTPUT);
      pinMode(echoPin, INPUT);
    }

    void loop() {
      long duration;
      float distance;

      // Trigger the sensor by setting Trig HIGH for 10 microseconds
      digitalWrite(trigPin, HIGH);
      delayMicroseconds(10);
      digitalWrite(trigPin, LOW);
    
      // Read the Echo pin, returns the duration in microseconds
      duration = pulseIn(echoPin, HIGH);
    
      // Calculate the distance in centimeters
      distance = duration * 0.034 / 2;
    
      // Print the distance to the Serial Monitor
      Serial.print("Distance: ");
      Serial.print(distance);
      Serial.println(" cm");
    
      delay(500); // Wait for half a second before the next measurement
    }

上传代码后，串口监视器应显示以厘米为单位的距离测量值。

.. code-block::

    Distance: 25.3 cm
    Distance: 24.8 cm
    Distance: 24.5 cm

将物体放在距传感器不同距离的位置。把物体移近或移远，观察距离读数的变化。

**代码解析**

#. 定义连接引脚：

   * ``trigPin``：发送超声波脉冲。
   * ``echoPin``：接收超声波脉冲的回波。

   .. code-block:: arduino

        const int trigPin = 17;  // GPIO 17 -> Trig
        const int echoPin = 16;  // GPIO 16 -> Echo

#. Setup 函数：

   * **串口通信**：使 Pico 与计算机之间能够通信，以便调试。
   * **引脚模式**：将 ``Trig`` 引脚设为 ``OUTPUT``，将 ``Echo`` 引脚设为 ``INPUT``。

   .. code-block:: arduino

        void setup() {
          // Initialize serial communication at 115200 baud
          Serial.begin(115200);

          // Initialize the sensor pins
          pinMode(trigPin, OUTPUT);
          pinMode(echoPin, INPUT);
        }

#. Loop 函数：

   * **触发传感器**：将 ``Trig`` 引脚置为 ``HIGH`` 并保持 10 微秒，以发送超声波脉冲；再将 ``Trig`` 引脚置为 ``LOW``，结束脉冲。

     .. code-block:: arduino

        digitalWrite(trigPin, HIGH);
        delayMicroseconds(10);
        digitalWrite(trigPin, LOW);

   * **读取回波**：测量 ``Echo`` 引脚保持 ``HIGH`` 的持续时间（单位为微秒），即回波返回所需的时间。

     .. code-block:: arduino

        duration = pulseIn(echoPin, HIGH);

   * **计算距离**：将时间换算为距离（厘米/微秒）。除以 2 是为了补偿脉冲的往返行程。

     .. code-block:: arduino

        distance = duration * 0.034 / 2;

   * **串口输出**：将计算出的距离打印到串口监视器，以便实时查看。

     .. code-block:: arduino

        Serial.print("Distance: ");
        Serial.print(distance);
        Serial.println(" cm");

   * **延时**：加入 500 毫秒的延时，避免串口监视器被大量数据刷爆，并在两次测量之间留出时间。

**故障排除**

* 不显示读数：

  * 确保 Trig 和 Echo 引脚连接正确。
  * 确认传感器已正常供电（VCC 与 GND 已连接）。
  * 检查串口监视器的波特率是否设置正确。

* 读数不正确：

  * 确保代码中的计算正确无误。
  * 确认声速常数（0.034）适合你的环境（湿度和温度会影响声速）。


* 传感器干扰：

  * 确保没有可能干扰超声波脉冲的遮挡物或反射面。
  * 避免将传感器放在其他超声波设备附近，以免造成误读。


**进一步探索**

* 与 LED 或显示屏结合：

  * 使用多个 LED 制作直观的距离指示器。
  * 结合七段数码管或 LCD 显示屏，以数字形式显示距离。

* 制作接近报警系统：

  设置阈值来触发报警（例如物体距离过近时发出声音警报）。

* 搭建简单的避障机器人：

  利用超声波传感器检测障碍物并绕开它们行驶。

**小结**

本节课你学习了如何配合 Raspberry Pi Pico 使用超声波模块，测量到物体的距离。通过触发超声波脉冲并测量回波时间，你可以准确判断附近物体的距离。本项目为进一步开发机器人、自动化和交互系统等更复杂的应用打下了基础。
