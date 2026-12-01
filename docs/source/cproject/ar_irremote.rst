.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_irremote:


6.4 使用红外遥控器
==========================================================

本课中，我们将学习如何配合 Raspberry Pi Pico 2 W 使用 **红外遥控器** 和 **红外接收头**。这样我们就能接收并解码红外遥控器发出的信号，从而实现无线控制项目。

* :ref:`cpn_ir_receiver`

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
        - :ref:`cpn_ir_receiver`
        - 1
        - |link_receiver_buy|


**了解红外通信**

红外通信是通过红外光无线传输数据的方式。电视机、DVD 播放器等常见的家用设备都使用红外遥控器进行操作。

* **红外发射器（遥控器）**：按下按键时发出经过调制的红外光。
* **红外接收头**：检测经过调制的红外光，并将其转换为可解码的电信号。

**原理图**

|sch_irrecv|

**接线**

|wiring_irrecv|


**编写代码**

我们将编写一个程序，初始化红外接收头，监听接收到的红外信号，对其进行解码，并把对应的按键按下情况打印到串口监视器。


.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/6.4_ir_remote_control`` 下的文件 ``6.4_ir_remote_control.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``IRremote`` 库，可以在 **库管理器** 中安装。

      .. image:: img/lib_ir.png

.. code-block:: arduino

    #define SEND_PWM_BY_TIMER

    #include <IRremote.hpp>  // Include the IRremote library

    const int receiverPin = 17;  // Define the pin number for the IR Sensor

    void setup() {
      // Start serial communication at a baud rate of 115200
      Serial.begin(115200);
      // Initialize the IR receiver on the specified pin with LED feedback enabled
      IrReceiver.begin(receiverPin, ENABLE_LED_FEEDBACK);
    }

    void loop() {
      if (IrReceiver.decode()) {  // Check if the IR receiver has received a signal
        bool result = 0;
        String key = decodeKeyValue(IrReceiver.decodedIRData.command);
        if (key != "ERROR") {
          Serial.println(key);  // Print the readable command
          delay(100);
        }
      IrReceiver.resume();  // Prepare the IR receiver to receive the next signal
      }
    }

    // Function to map received IR signals to corresponding keys
    String decodeKeyValue(long result) {
      switch (result) {
        case 0x45: return "POWER";
        case 0x47: return "MUTE";
        case 0x46: return "MODE";
        case 0x44: return "PLAY/PAUSE";
        case 0x40: return "BACKWARD";
        case 0x43: return "FORWARD";
        case 0x7: return "EQ";
        case 0x15: return "-";
        case 0x9: return "+";
        case 0x19: return "CYCLE";
        case 0xD: return "U/SD";
        case 0x16: return "0";
        case 0xC: return "1";
        case 0x18: return "2";
        case 0x5E: return "3";
        case 0x8: return "4";
        case 0x1C: return "5";
        case 0x5A: return "6";
        case 0x42: return "7";
        case 0x52: return "8";
        case 0x4A: return "9";
        case 0x0: return "ERROR";
        default: return "ERROR";
      }
    }

上传代码后，按下红外遥控器上的按键。观察串口监视器中打印出的对应按键标签。

.. code-block:: arduino

    BACKWARD
    CYCLE
    POWER
    MODE
    EQ
    5
    9

.. note::

  新的遥控器末端可能有一片塑料片用于隔绝电池。拔出这片塑料片即可激活遥控器。


**代码解析**

#. 头文件与常量：

   * ``#define SEND_PWM_BY_TIMER``：这一行看起来定义了一个通过定时器发送 PWM 信号的宏。不过它在代码中并未被使用，可能是遗留内容或占位符。
   * ``#include <IRremote.hpp>``：包含 ``IRremote`` 库，该库提供发送和接收红外信号的功能。
   * ``const int receiverPin = 17;``：定义红外接收头模块在 Arduino 上连接的引脚（17）。

#. Setup 函数：

   * ``Serial.begin(115200);``：以 115200 的波特率初始化串口通信，使 Arduino 能与计算机通信以便调试。
   * ``IrReceiver.begin(receiverPin, ENABLE_LED_FEEDBACK);``：在 ``receiverPin`` 上初始化红外接收头并启用 LED 反馈，红外接收头收到信号时会点亮一个 LED。

   .. code-block:: arduino

      void setup() {
        Serial.begin(115200);
        IrReceiver.begin(receiverPin, ENABLE_LED_FEEDBACK);
      }

#. Loop 函数：

   * ``if (IrReceiver.decode())``：检查红外接收头是否收到有效的红外信号。如果收到，程序将继续对其进行解码。
   * ``decodeKeyValue(IrReceiver.decodedIRData.command)``：调用函数把收到的红外指令转换为更易读的按键名称（如 "POWER" 或 "MUTE"）。
   * ``Serial.println(key);``：把解码后的按键打印到串口监视器。
   * ``delay(100);``：加入短暂延时，避免同一信号被重复打印多次。
   * ``IrReceiver.resume();``：清除上一个信号，让红外接收头准备接收下一个信号。

   .. code-block:: arduino

      void loop() {
        if (IrReceiver.decode()) {
          bool result = 0;
          String key = decodeKeyValue(IrReceiver.decodedIRData.command);
          if (key != "ERROR") {
            Serial.println(key);
            delay(100);
          }
          IrReceiver.resume();
        }
      }

#. ``decodeKeyValue`` 函数：

   * 该函数接收一个 long 型的结果值（原始红外指令），并用 switch 语句将其映射为具体的按键名称。每个 case 对应遥控器上不同的按键。
   * 例如，0x45 映射为 "POWER"，0x47 映射为 "MUTE"。
   * 如果指令与任何已知按键都不匹配，函数返回 "ERROR"。

   .. code-block:: arduino

      String decodeKeyValue(long result) {
        switch (result) {
          case 0x45: return "POWER";
          case 0x47: return "MUTE";
          case 0x46: return "MODE";
          ...
          case 0x4A: return "9";
          case 0x0: return "ERROR";
          default: return "ERROR";
        }
      }

**故障排除**

* 不显示读数：

  * 确保红外接收头正确连接到 GPIO 17。
  * 确认红外接收头已正常供电（VCC 与 GND 连接正确）。
  * 检查代码中定义的 GPIO 引脚是否正确（``receiverPin``）。

* 读数不正确：

  * 确认遥控器与红外接收头兼容。
  * 检查 ``decodeKeyValue`` 函数是否正确映射了你所用遥控器的红外编码。
  * 可使用通用遥控器以确保兼容性。

* 未知指令：

  * 更新 ``decodeKeyValue`` 函数，加入你所用遥控器的专用红外编码。
  * 使用红外解码工具或参考资料，找出遥控器实际发出的正确编码。

* 信号干扰：

  * 确保遥控器与红外接收头之间没有遮挡。
  * 避免把传感器放在其他可能产生干扰的红外发射设备附近。

**进一步探索**

* 用红外信号控制设备：

  根据遥控器的输入，用解码后的红外信号控制 LED、电机、舵机或其他执行器。

* 制作通用遥控器：

  扩展 ``decodeKeyValue()`` 函数，映射更广范围的红外编码，从而支持多种遥控器。

* 增加反馈机制：

  使用 LCD 或 OLED 显示屏显示当前状态或接收到的指令。

**小结**

本课中，你学会了如何使用红外（IR）遥控器和红外接收头配合 Raspberry Pi Pico 接收并解码红外信号。通过集成 IRremote 库，你可以轻松解析遥控器输入，并用它无线地与自己的项目交互。这一方案是制作遥控设备、自动化系统以及各种应用中易用界面的基础。

