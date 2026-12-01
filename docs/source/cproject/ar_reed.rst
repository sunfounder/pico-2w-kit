.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_reed:

2.9 感知磁性
===============================

本课中，我们将学习如何使用 **干簧管** 配合 Raspberry Pi Pico 2 W 检测磁场是否存在。干簧管是一种利用磁场工作的简单电气开关。当磁铁靠近开关时，其内部触点闭合，接通电路。

* :ref:`cpn_reed`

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
        - :ref:`cpn_reed`
        - 1
        - 

**认识干簧管**

干簧管由两片密封在玻璃管中的薄金属簧片组成。这两片簧片由铁磁材料制成，彼此间隔很小。在没有磁场时，簧片分开，开关处于 **断开** 状态。当磁铁靠近开关时，簧片被磁化，相互吸引，从而接通电路。

* **附近无磁铁**：开关 **断开**，电路不导通。
* **附近有磁铁**：开关 **闭合**，电路导通。

|img_reed_sche|

**原理图**

|sch_reed|

默认情况下，GP14 为低电平；当磁铁靠近干簧管时，GP14 会变为高电平。

10K 电阻的作用是在没有磁铁靠近时让 GP14 保持稳定的低电平。

* **没有磁铁靠近**：

  * 干簧管处于 **断开** 状态。
  * **GP14** 通过下拉电阻连接到 **GND**。
  * GPIO 引脚读取到 **低电平** （0）。

* **磁铁靠近**：

  * 干簧管处于 **闭合** 状态。
  * **GP14** 通过干簧管连接到 **3.3V**。
  * GPIO 引脚读取到 **高电平** （1）。

**接线**


|wiring_reed|

**代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.9_feel_the_magnetism`` 下的文件 ``2.9_feel_the_magnetism.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。

.. code-block:: Arduino


   const int reedPin = 14;    // GPIO pin connected to the reed switch
   int reedState = 0;

   void setup() {
     Serial.begin(115200);       // Initialize Serial Monitor at 115200 baud
     pinMode(reedPin, INPUT);    // Set the reed pin as input
   }

   void loop() {
     reedState = digitalRead(reedPin);  // Read the state of the reed switch

     if (reedState == HIGH) {
       Serial.println("Magnet Detected!");
     } else {
       Serial.println("No Magnet.");
     }
     delay(500);  // Delay to avoid flooding the Serial Monitor
   }

运行代码并打开串口监视器后：

* **没有磁铁靠近**：串口监视器将显示 “No Magnet.”。
* **磁铁靠近**：将磁铁靠近干簧管。串口监视器将显示 “Magnet Detected!”。

**代码解析**

#. 初始化串口通信：

   以 115200 的波特率启动串口通信。这样我们就能向串口监视器打印信息。

   .. code-block:: Arduino

        Serial.begin(115200);

#. 设置干簧管引脚：
 
   将 reedPin（GP14）配置为输入，以读取干簧管的状态。

   .. code-block:: Arduino

        pinMode(reedPin, INPUT);

#. 读取干簧管状态：

   读取干簧管的当前状态。磁铁靠近（开关闭合）时为 HIGH，没有磁铁靠近（开关断开）时为 LOW。

   .. code-block:: Arduino

        reedState = digitalRead(reedPin);

#. 响应磁铁的存在：

   根据磁铁是否靠近干簧管打印相应信息。

   .. code-block:: Arduino

        if (reedState == HIGH) {
          Serial.println("Magnet Detected!");
        } else {
          Serial.println("No Magnet.");
        }


**了解更多：在干簧管中使用中断**

* **中断简介**

  想象你正在读一本书，完全沉浸在故事中。突然有人拍了拍你的肩膀问你一个问题。你暂时停下阅读，处理这个问题，然后继续读书。这种打断与微控制器中中断的工作方式类似。
  
  中断使得程序能够立即响应重要事件，暂停主程序流程去执行一个称为中断服务函数（ISR）的特殊函数。处理完中断后，程序从暂停处继续运行。
  
* **为什么要使用中断？**

  在干簧管中使用中断，可以让微控制器在检测到磁铁时立即响应，而不必在 ``loop()`` 函数中持续轮询（检查）干簧管。这样效率更高，在电池供电的应用中还能节省电量。

* **使用中断编写代码**

  让我们修改程序，使用中断来检测磁铁。

  .. code-block:: Arduino

        const int reedPin = 14;            // GPIO pin connected to the reed switch
        volatile bool magnetDetected = false;  // Flag to indicate if the magnet is detected

        void setup() {
          Serial.begin(115200);               // Initialize Serial Monitor
          pinMode(reedPin, INPUT);            // Set the reed pin as input
          attachInterrupt(digitalPinToInterrupt(reedPin), onMagnetChange, CHANGE);  // Attach interrupt on any change
        }

        void loop() {
          if (magnetDetected) {
            Serial.println("Magnet Present!");
          } else {
            Serial.println("Waiting for magnet...");
          }
          delay(1000);                         // Delay to avoid flooding the serial monitor
        }

        void onMagnetChange() {
          // Update the flag based on the current state of the reed pin
          magnetDetected = digitalRead(reedPin) == HIGH;  // If HIGH, magnet is present; if LOW, magnet is absent
        }


  .. code-block:: Arduino

        attachInterrupt(digitalPinToInterrupt(reedPin), onMagnetChange, CHANGE);
    
  * ``digitalPinToInterrupt(reedPin)``：将引脚编号转换为相应的中断编号。
  * ``onMagnetChange``：中断发生时要调用的 ISR 函数名。
  * ``CHANGE``：当引脚电平发生任何变化时触发中断。


**小结**

本课中，你学习了如何使用干簧管配合 Raspberry Pi Pico 检测磁场是否存在。你还了解了中断如何通过立即响应事件、而不必在主循环中不断检查传感器，让程序更加高效。理解如何使用中断是嵌入式编程中的一项宝贵技能，可以让你创建响应更快、更高效的应用。

**进一步探索**

* **门磁传感器**：使用干簧管制作一个简单的门磁报警器，在门被打开时触发。
* **计数转数**：将磁铁固定在旋转物体上，用干簧管统计每分钟转数（RPM）。
* **安防系统**：在安防系统中使用多个干簧管来监测窗户和门。

**更多资源**

* `attachInterrupt() - Arduino 参考 <https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/>`_


