.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_pump:

3.6 控制水泵
=============================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 和 **TA6586 电机驱动** 控制 **小型水泵**。小型离心泵可用于自动浇花系统或制作微型水景等项目。控制水泵与控制直流电机类似，原理相同。

* :ref:`cpn_pump`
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
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 7
        - 电池盒
        - 1
        -  
    *   - 8
        - :ref:`cpn_pump`
        - 1
        -  


**原理图**

|sch_pump|


**接线**

.. note::

    * 由于水泵需要较大电流，出于安全考虑，这里使用锂电池充电模块为电机供电。
    * 请确保锂电池充电模块按图示连接。否则短路很可能损坏你的电源组件和电路。


|wiring_pump|

**代码**

.. note::

    * 你可以在 ``pico-2w-kit-main/arduino/3.6_pumping`` 路径下打开文件 ``3.6_pumping.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。

    
.. code-block:: Arduino

    const int motor1A = 14; // Motor control pin 1
    const int motor2A = 15; // Motor control pin 2

    void setup() {
      // Set motor control pins as OUTPUT
      pinMode(motor1A, OUTPUT); // Configure motor1A as an output pin
      pinMode(motor2A, OUTPUT); // Configure motor2A as an output pin
    }

    void loop() {
      // Rotate the motor in a clockwise direction
      digitalWrite(motor1A, HIGH); // Set motor1A to HIGH (activates one side of the motor)
      digitalWrite(motor2A, LOW);  // Set motor2A to LOW (deactivates the opposite side of the motor)
    }




运行代码后，水泵开始工作，同时可以看到水从管子里流出。
* 此循环会无限重复。
* 如果一开始不出水，请确认水泵已浸入水中，且管路中没有气泡。


**安全注意事项**

* 水与电：

  * 务必格外小心，避免水接触到 Pico 和其他电子元件。
  * 确保所有连接牢固，必要时做好绝缘。

* 电源：

  * 使用符合水泵电压要求（通常为 3V-6V）的电源。
  * 不要直接从 Pico 的 3.3V 引脚为水泵供电。

* 电流消耗：

  * 水泵的工作电流可能较大。
  * 确保电源能够满足水泵的电流需求。

* 复位 Pico：

  如果在运行水泵后上传代码出现问题，可以暂时将 RUN 引脚与 GND 短接来手动复位 Pico。

  |wiring_run_reset|

**进一步探索**

* 自动浇花：

  加入土壤湿度传感器，根据土壤干燥程度自动浇水。

* PWM 调速：

  使用脉宽调制（PWM），通过改变电压来控制水泵转速。

* 定时与调度：

  使用实时时钟或调度器实现更复杂的定时。

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 和 TA6586 电机驱动控制小型水泵。这一技术可用于自动浇花系统、喷泉或水培装置等各种项目。

