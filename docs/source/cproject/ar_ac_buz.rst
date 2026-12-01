.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_ac_buz:

3.1 让蜂鸣器响起来！
==========================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 让 **蜂鸣器** 发出蜂鸣声。蜂鸣器和 LED 一样是数字输出设备，控制起来非常简单。本项目我们将使用 **有源蜂鸣器**，它接收到信号就会发声。

**什么是有源蜂鸣器？**

**有源蜂鸣器** 内部带有振荡器，因此使用更简单。你只需给蜂鸣器发送信号就能让它发声，无需复杂的频率控制。这与 **无源蜂鸣器** 不同，后者需要外部信号才能发声。

|img_buzzer|

* :ref:`cpn_buzzer`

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
        - :ref:`cpn_transistor`
        - 1(S8050)
        - |link_transistor_buy|
    *   - 6
        - :ref:`cpn_resistor`
        - 1(1KΩ)
        - |link_resistor_buy|
    *   - 7
        - 有源蜂鸣器 :ref:`cpn_buzzer`
        - 1
        - 

**原理图**

|sch_buzzer|

在该电路中，蜂鸣器通过一个三极管（**S8050** NPN）供电。三极管对电流进行放大，使蜂鸣器的声音比直接连接到 Pico 时更响亮。

具体过程如下：
* **GP15** 输出高电平信号，控制三极管。
* 三极管导通后，电流流过蜂鸣器，使其发声。

**1kΩ 电阻** 用于限制电流，保护三极管。

**接线**

请确保使用的是 **有源蜂鸣器**。背面密封的即为正确型号（背面露出 PCB 的是无源蜂鸣器）。

|img_buzzer|

|wiring_beep|


**编写代码**


.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/3.1_beep`` 路径下的 ``3.1_beep.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。


.. code-block:: Arduino

    const int buzzerPin = 15;  // GPIO pin connected to the transistor base

    void setup() {
      pinMode(buzzerPin, OUTPUT);
    }

    void loop() {
      digitalWrite(buzzerPin, HIGH);  // Turn the buzzer on
      delay(1000);                    // Wait for 1 second
      digitalWrite(buzzerPin, LOW);   // Turn the buzzer off
      delay(1000);                    // Wait for 1 second
    }

上传代码后：蜂鸣器会鸣响 1 秒，然后静音 1 秒，并不断重复这一过程。如果没有听到蜂鸣声，请检查接线，确保所有连接正确，并确认使用的是有源蜂鸣器。

**代码解析**

#. 定义蜂鸣器引脚：

   将 buzzerPin 指定为 GPIO 15，该引脚控制三极管，从而控制蜂鸣器。

   .. code-block:: Arduino

        const int buzzerPin = 15;  // GPIO pin connected to the transistor base

#. 设置引脚模式：

   将 buzzerPin 配置为输出。

   .. code-block:: Arduino

        void setup() {
          pinMode(buzzerPin, OUTPUT);
        }

#. 控制蜂鸣器：``loop()`` 函数会不断重复这一过程，使蜂鸣器每秒鸣响一次。


   * ``digitalWrite(buzzerPin, HIGH)``：将 ``buzzerPin`` 置为 ``HIGH``，使三极管导通，电流流过蜂鸣器，使其发声。
   * ``delay(1000)``：让程序暂停 1000 毫秒（1 秒）。
   * ``digitalWrite(buzzerPin, LOW)``：将 ``buzzerPin`` 置为 ``LOW``，使三极管截止，电流停止流动，蜂鸣器停止发声。

   .. code-block:: Arduino

        void loop() {
          digitalWrite(buzzerPin, HIGH);  // Turn the buzzer on
          delay(1000);                    // Wait for 1 second
          digitalWrite(buzzerPin, LOW);   // Turn the buzzer off
          delay(1000);                    // Wait for 1 second
        }


**进一步探索**

* 改变鸣响时长：

  * 修改 ``delay()`` 的值，改变蜂鸣器开启和关闭的时长。
  * 尝试更短或更长的时长。

* 创建鸣响模式：

  * 通过调整 ``loop()`` 函数中的时序，创建更复杂的模式。
  * 例如，用摩尔斯电码发出 SOS 信号。

* 使用无源蜂鸣器：

  * 尝试使用无源蜂鸣器和 ``tone()`` 函数产生不同的频率。
  * 注意，无源蜂鸣器的接线和代码会有所不同。

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 和三极管让有源蜂鸣器发声。通过 GPIO 引脚控制三极管，你可以安全地开启和关闭蜂鸣器，而不会使 Pico 的 GPIO 引脚过载。这一基础概念可以进一步扩展，用来产生更复杂的声音，或将蜂鸣器用于报警、提醒和交互式项目中。

