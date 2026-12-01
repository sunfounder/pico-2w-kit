.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_motor:

3.5 控制小风扇（直流电机）
=========================================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 和 **TA6586 电机驱动** 控制 **直流电机** （例如小风扇）。TA6586 可以控制电机的旋转方向——顺时针和逆时针。由于直流电机所需电流超过 Pico 能直接提供的范围，我们将使用外部电源为电机安全供电。


* :ref:`cpn_motor`
* :ref:`cpn_ta6586`
* :ref:`cpn_power_module`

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
        - :ref:`cpn_ta6586`
        - 1
        - 
    *   - 6
        - :ref:`cpn_motor`
        - 1
        - |link_motor_buy| 
    *   - 7
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 8
        - 电池盒
        - 1
        -  

**原理图**

|sch_motor|


**接线**

|wiring_motor|



**代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/3.5_small_fan`` 下的文件 ``3.5_small_fan.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: arduino

    // Define the pins connected to the motor driver
    const int motor1A = 14; // Motor control pin 1
    const int motor2A = 15; // Motor control pin 2

    void setup() {
      // Initialize the motor control pins as OUTPUT
      pinMode(motor1A, OUTPUT); 
      pinMode(motor2A, OUTPUT); 
    }

    void loop() {
         // Rotate the motor clockwise
         clockwise();
         delay(1000); // Keep the motor running clockwise for 1 second
    
        // Stop the motor
        stopMotor();
        delay(1000); // Pause for 1 second
    
        // Rotate the motor counterclockwise
        anticlockwise();
        delay(1000); // Keep the motor running counterclockwise for 1 second
    
        // Stop the motor
        stopMotor();
        delay(1000); // Pause for 1 second
    }

        // Function to rotate the motor clockwise
    void clockwise()
    {
        digitalWrite(motor1A, HIGH); // Set motor1A to HIGH
        digitalWrite(motor2A, LOW);  // Set motor2A to LOW
       // This combination causes the motor to rotate in the clockwise direction
    }

    // Function to rotate the motor counterclockwise
    void anticlockwise()
    {
        digitalWrite(motor1A, LOW);  // Set motor1A to LOW
        digitalWrite(motor2A, HIGH); // Set motor2A to HIGH
    // This combination causes the motor to rotate in the counterclockwise direction
    }

    // Function to stop the motor
    void stopMotor()
    {
        digitalWrite(motor1A, LOW);  // Set motor1A to LOW
        digitalWrite(motor2A, LOW);  // Set motor2A to LOW
    // Setting both pins LOW stops the motor
    }

上传代码后：电机会按规律来回转动。


**代码解析**

#. 定义控制引脚：

   .. code-block:: arduino

        const int motor1A = 14; // Motor control pin 1
        const int motor2A = 15; // Motor control pin 2

#. 设置引脚模式：

   .. code-block:: arduino

        void setup() {
          pinMode(motor1A, OUTPUT); 
          pinMode(motor2A, OUTPUT); 
        }

#. 控制电机方向：

   * **顺时针旋转**：将 motor1 置为高电平、motor2A 置为低电平，电机便顺时针旋转。

   .. code-block:: arduino

        digitalWrite(motor1A, HIGH); // Set motor1A to HIGH
        digitalWrite(motor2A, LOW);  // Set motor2A to LOW

   * **逆时针旋转**：将 motor1A 置为低电平、motor2A 置为高电平，电机便逆时针旋转。

   .. code-block:: arduino

        digitalWrite(motor1A, LOW);
        digitalWrite(motor2A, HIGH);

   * 让电机保持顺时针转动 1 秒

   .. code-block:: arduino

        anticlockwise();
        delay(1000); 

   * 让电机保持逆时针转动 1 秒

   .. code-block:: arduino

        anticlockwise();
        delay(1000); 

   #. 停止电机：

   将两个输入都置为低电平，电机停止。

   .. code-block:: arduino

        digitalWrite(motor1A, LOW);  // Set motor1A to LOW
        digitalWrite(motor2A, LOW);  // Set motor2A to LOW
    
   暂停 1 秒

      .. code-block:: arduino

        stopMotor();
        delay(1000); 

**进一步探索**

* 速度控制：

  将 EN1 引脚连接到支持 PWM 的 GPIO 引脚，并通过改变占空比，用脉宽调制（PWM）控制电机转速。

* 传感器结合：

  加入传感器（如限位开关、编码器），构建更先进的电机控制系统。


**安全注意事项**

* 电源：

  * 确保外部电源电压与电机的额定电压相匹配。
  * 不要直接用 Pico 的 3.3V 引脚为电机供电。

* 电流消耗：

  * 电机的电流可能很大，尤其是在启动或堵转时。
  * 确保你的电源能满足电机的电流需求。

* 复位 Pico：

  * 某些情况下，电机的大电流会引起电压跌落，导致 Pico 复位或断开连接。
  * 如果运行电机后上传代码出现问题，可以短时把 RUN 引脚接到 GND，手动复位 Pico。

  |wiring_run_reset|


**小结**

本课中，你学会了如何使用 Raspberry Pi Pico 和 TA6586 电机驱动控制直流电机。通过控制 TA6586 的输入，可以改变电机的旋转方向。这一基本概念在机器人、自动化以及许多涉及电机的应用中都非常重要。
