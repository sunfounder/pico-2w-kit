.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_servo:

3.7 摆动的舵机
===================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 控制 **舵机**。舵机是一种可以旋转到 0° 到 180° 之间特定角度的器件。它广泛用于遥控玩具、机器人以及其他需要精确位置控制的应用中。

让我们开始，让舵机来回摆动吧！

* :ref:`cpn_servo`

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
        - :ref:`cpn_servo`
        - 1
        - |link_servo_buy|

**原理图**

|sch_servo|

**接线**

|wiring_servo|

* 橙色线为信号线，连接到 GP15。
* 红色线为 VCC，连接到 VBUS（5V）。
* 棕色线为 GND，连接到 GND。

舵机可能消耗较大电流，尤其是在带负载时。由于我们使用的是小型舵机且负载不重，在这个简单实验中用 Pico 的 VBUS 引脚供电是可以接受的。对于较大的舵机或多个舵机，请使用外部电源。

**安装舵机臂**

* 将舵机臂（也称舵盘）安装到舵机的输出轴上。
* 如有需要，用舵机附带的小螺丝固定。

**编写代码**


.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/3.7_swinging_servo`` 下的文件 ``3.7_swinging_servo.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: arduino

    #include <Servo.h>

    Servo myServo;  // Create a servo object

    void setup() {
      myServo.attach(15);  // Attach the servo to GPIO pin 15
    }

    void loop() {
      // Move the servo from 0 to 180 degrees
      for (int angle = 0; angle <= 180; angle += 1) {
        myServo.write(angle);
        delay(15);  // Wait 15 milliseconds for the servo to reach the position
      }
      // Move the servo from 180 to 0 degrees
      for (int angle = 180; angle >= 0; angle -= 1) {
        myServo.write(angle);
        delay(15);
      }
    }

上传代码后，舵机臂应从 0° 到 180° 再返回，平滑地来回摆动。如果舵机不转动或动作异常：

* 检查接线。
* 确保舵机供电正常。
* 确认舵机没有被机械卡住。

**代码解析**

#. 引入 ``Servo`` 库：

   引入 ``Servo`` 库，该库提供控制舵机的函数。

   .. code-block:: arduino

        #include <Servo.h>

#. 创建 ``Servo`` 对象：

   创建一个名为 ``myServo`` 的 ``Servo`` 对象来控制舵机。

   .. code-block:: arduino

        Servo myServo;

#. 将舵机连接到引脚：

   将舵机连接到 Pico 的 GPIO 15 引脚。

   .. code-block:: arduino

        myServo.attach(15);

#. 转动舵机：

   * 以 1 度为步进，将舵机从 0° 转到 180°。delay(15) 提供短暂的延时，让舵机平稳到达每个位置。
   
   .. code-block:: arduino

        for (int angle = 0; angle <= 180; angle += 1) {
          myServo.write(angle);
          delay(15);
        }

   * 反向转动：将舵机从 180° 转回 0°，形成来回摆动的动作。

   .. code-block:: arduino

        for (int angle = 180; angle >= 0; angle -= 1) {
          myServo.write(angle);
          delay(15);
        }

**进一步探索**

* 调整速度：

  修改循环中的 ``delay()`` 值，让舵机转得更快或更慢。

* 直接控制位置：

  使用 ``myServo.write(angle);`` 并指定角度，把舵机固定在某个位置。

* 交互控制：

  连接一个电位器，交互式地控制舵机角度。

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 和 Servo 库控制舵机。通过修改代码，你可以把舵机设置到 0° 到 180° 之间的任意角度，实现项目中的精确控制。


