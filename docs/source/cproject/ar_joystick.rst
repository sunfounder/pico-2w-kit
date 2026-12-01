.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_joystick:

4.1 读取摇杆数值
==================================

本课中，我们将学习如何将 **摇杆** 与 Raspberry Pi Pico 2 W 配合使用，读取模拟值并检测按键按下。摇杆是一种常见的输入设备，可控制沿两个轴（X 轴和 Y 轴）的移动，通常还带有一个按下时触发的按键（Z 轴）。

* :ref:`cpn_joystick`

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
        - :ref:`cpn_joystick`
        - 1
        - 

**认识摇杆**

典型的摇杆模块由两个互成直角的电位器组成：

* **X 轴电位器**：测量左右方向的移动。
* **Y 轴电位器**：测量上下方向的移动。
* **Z 轴（开关）**：按下摇杆时触发的数字按键。

通过读取 X 轴和 Y 轴的模拟值，可以确定摇杆的位置。Z 轴按键则可用于检测摇杆是否被按下。

**原理图**

|sch_joystick|

SW 引脚连接了一个 10K 上拉电阻，这样在摇杆未被按下时，SW 引脚（Z 轴）才能获得稳定的高电平；否则 SW 处于悬空状态，输出值可能在 0/1 之间变化。


**接线**

|wiring_joystick|

**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/4.1_toggle_the_joyostick`` 下的文件 ``4.1_toggle_the_joyostick.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。

    

.. code-block:: arduino

   // Define the pins
   const int joystickX = 26;  // GP26 (ADC0) connected to VRx
   const int joystickY = 27;  // GP27 (ADC1) connected to VRy
   const int joystickSW = 22; // GP22 connected to SW (button)

   void setup() {
     // Initialize serial communication at 115200 baud
     Serial.begin(115200);

     // Initialize the joystick switch pin as input
     pinMode(joystickSW, INPUT_PULLUP);

   }

   void loop() {
     // Read analog values from the joystick
     int xValue = analogRead(joystickX);
     int yValue = analogRead(joystickY);

     // Read the joystick button state
     int buttonState = digitalRead(joystickSW);

     // Print the joystick values to the Serial Monitor
     Serial.print("X: ");
     Serial.print(xValue);
     Serial.print(" | Y: ");
     Serial.print(yValue);
     Serial.print(" | Button: ");
     Serial.println(buttonState == LOW ? "Pressed" : "Released");

     delay(500); // Wait for half a second before the next reading
   }

运行代码并打开串口监视器后：

* 向不同方向（左、右、上、下）移动摇杆，观察串口监视器中 X 和 Y 值随之变化的情况。
* 按下摇杆按键（Z 轴），观察按键状态从 "Released" 变为 "Pressed"。


**代码解析**

#. 定义引脚：

   * ``joystickX`` 和 ``joystickY``：连接到摇杆 X 轴和 Y 轴的模拟引脚。
   * ``joystickSW``：连接到摇杆按键（Z 轴）的数字引脚。

#. Setup 函数：

   * 初始化串口通信，用于调试和监视。
   * 将摇杆按键引脚设为输入，并启用内部上拉电阻以稳定输入。

   .. code-block:: arduino

        void setup() {
          Serial.begin(115200); // Initialize serial communication at 115200 baud
          pinMode(joystickSW, INPUT_PULLUP); // Set joystick button as input with pull-up resistor
        }
  
#. ``loop()`` 函数：

   * 读取模拟值：
       
     读取摇杆在 X 轴和 Y 轴上的当前位置。数值范围为 0 到 1023，对应模拟电压大小。
   
     .. code-block:: arduino
   
           int xValue = analogRead(joystickX);
           int yValue = analogRead(joystickY);
       
   * 读取按键状态：
       
     读取摇杆按键的状态。 ``LOW`` 表示按下，``HIGH`` 表示松开。
   
     .. code-block:: arduino
   
           int buttonState = digitalRead(joystickSW);
       
   * 打印到串口监视器：
       
     把当前摇杆位置和按键状态输出到串口监视器，便于调试和监视。
   
     .. code-block:: arduino
   
       Serial.print("X: ");
       Serial.print(xValue);
       Serial.print(" | Y: ");
       Serial.print(yValue);
       Serial.print(" | Button: ");
       Serial.println(buttonState == LOW ? "Pressed" : "Released");

**进一步探索**

* 将模拟值映射为动作：
  
  * 根据移动方向和幅度，用摇杆位置控制舵机、LED 或其他执行器。

* 实现死区：
  
  * 在中心位置附近设置死区，避免摇杆轻微抖动造成的误动作。

* 与其他传感器结合：
  
  * 将摇杆与其他传感器（如加速度计、测距传感器）结合，实现更复杂的交互。

* 制作游戏手柄：
  
  * 使用多个摇杆和按键，自制用于简单游戏或机器人控制的游戏手柄。

**小结**

本课中，你学会了如何将摇杆与 Raspberry Pi Pico 连接，读取 X 轴和 Y 轴的模拟值并检测 Z 轴按键的按下。这一方案可作为各类项目的输入方式，包括遥控器、机器人和互动装置。掌握了如何读取和解析摇杆数值后，你就能做出响应灵敏、富有动态的应用。


