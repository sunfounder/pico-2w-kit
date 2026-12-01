.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_pir:

2.10 检测人体移动
==========================

本课中，我们将学习如何使用人体红外传感器（PIR）配合 Raspberry Pi Pico 2 W 检测人体移动。PIR 传感器常用于安防系统、自动照明，以及其他需要检测移动的场合。它们可以检测视野内人体或动物等温暖物体发出的红外辐射。

:ref:`cpn_pir`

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
        - :ref:`cpn_pir`
        - 1
        - |link_pir_buy|


**原理图**

|sch_pir|

当 PIR 模块检测到有人经过时，GP14 为高电平，否则为低电平。

.. note::

    PIR 传感器上有两个电位器：

    * **灵敏度调节**：控制检测范围。
    * **延时调节**：控制检测到移动后输出保持高电平的时间。

    初次测试时，将两个电位器都逆时针旋到最小位置。这样传感器处于最高灵敏度和最短延时状态，便于观察到即时响应。


    |img_PIR_TTE|

**接线**

|wiring_pir|

**编写代码**

.. note::

    * 你可以在 ``pico-2w-kit-main/arduino/2.10_detect_human_movement`` 路径下打开文件 ``2.10_detect_human_movement.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: python

   const int pirPin = 14;     // PIR sensor output pin connected to GP14
   int pirState = LOW;        // Current state of PIR sensor
   int val = 0;               // Variable to store the PIR reading

   void setup() {
     Serial.begin(115200);    // Initialize Serial Monitor
     pinMode(pirPin, INPUT);  // Set the PIR pin as input
     Serial.println("PIR Sensor Test");
     delay(2000);             // Allow the PIR sensor to stabilize
   }

   void loop() {
     val = digitalRead(pirPin);  // Read the PIR sensor

     if (val == HIGH) {
       if (pirState == LOW) {
         Serial.println("Motion detected!");
         pirState = HIGH;
       }
     } else {
       if (pirState == HIGH) {
         Serial.println("Motion ended!");
         pirState = LOW;
       }
     }
     delay(500);  // Wait half a second before checking again
   }

运行代码并打开串口监视器后：

* 在 PIR 传感器前移动，串口监视器应显示 "Motion detected!"
* 停止移动或走出传感器检测范围。稍等片刻后，串口监视器应显示 "Motion ended!"

**代码解析**

#. 读取 PIR 传感器：

   读取 PIR 传感器的当前状态。检测到移动时为高电平（HIGH），未检测到移动时为低电平（LOW）。

   .. code-block:: Arduino

      val = digitalRead(pirPin);

#. 检测移动：

   * 当检测到移动且是首次检测时，打印 "Motion detected!" 并更新 pirState。
   * 当移动结束时，打印 "Motion ended!" 并更新 pirState。
  
   .. code-block:: Arduino

      if (val == HIGH) {
        if (pirState == LOW) {
          Serial.println("Motion detected!");
          pirState = HIGH;
        }
      } else {
        if (pirState == HIGH) {
          Serial.println("Motion ended!");
          pirState = LOW;
        }
      }


**实际应用**

* **安防系统**：检测入侵者或未经授权的移动。
* **自动照明**：检测到移动时打开灯光。
* **节能**：在一段时间内未检测到移动时关闭设备电源。

**故障排除提示**

* 误触发：

  * PIR 传感器可能对温度变化或阳光等环境因素比较敏感。
  * 避免将传感器直接对准热源或窗户。

* 传感器检测不到移动：

  * 确认传感器已有足够的初始化时间（某些传感器最多需要 60 秒）。
  * 调节灵敏度电位器。

* 干扰：

  * 让传感器远离可能产生电磁干扰的电子设备。

**小结**

本课中，你学习了如何使用 PIR 传感器配合 Raspberry Pi Pico 检测人体移动。你完成了硬件连接，编写代码读取传感器的输出，并测试了它对移动的响应。了解如何调整 PIR 传感器的设置，你就可以根据具体应用（无论是安防、自动化还是互动项目）对它进行适配。

