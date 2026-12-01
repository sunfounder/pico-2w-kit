.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_relay:


2.16 用继电器控制另一个电路
==========================================

本课中，我们将学习如何使用 **继电器** 和 Raspberry Pi Pico 2 W 控制另一个电路。继电器就像一个由低压电路（如 Pico）控制的开关，用来操作高压电路。例如，你可以用继电器打开一盏灯或任何其他设备，从而实现对电器的自动化控制。

.. warning::
    改装电器存在极大危险，请勿轻易尝试，请在专业人员指导下进行。

* :ref:`cpn_relay`

这里我们仅以面包板电源模块供电的简单电路为例，演示如何使用继电器控制它。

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
        - :ref:`cpn_transistor`
        - 1(S8050)
        - |link_transistor_buy|
    *   - 6
        - :ref:`cpn_diode`
        - 1
        - 
    *   - 7
        - :ref:`cpn_relay`
        - 1
        - |link_relay_buy|

**电路图**

|sch_relay_1|

* 继电器吸合：

  * 当 Pico 向 GP15 输出 **高电平信号** （3.3V）时，三极管为继电器线圈通电。
  * 三极管让电流流过继电器，使内部的开关动作。
  * 继电器切换时会发出“咔哒”声，表示对负载电路的控制。

* 续流二极管：

  * 二极管并联在继电器线圈两端，保护三极管免受继电器关断时产生的电压尖峰损坏。

**接线图**

|wiring_relay_1|

**代码**


.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/2.16_relay`` 下的文件 ``2.16_relay.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。

.. code-block:: arduino

   const int relayPin = 15;  // GPIO pin connected to the transistor base

   void setup() {
     pinMode(relayPin, OUTPUT);
     digitalWrite(relayPin, LOW);  // Ensure the relay is off at startup
   }

   void loop() {
     // Turn the relay on
     digitalWrite(relayPin, HIGH);
     Serial.println("Relay ON");
     delay(2000);  // Wait for 2 seconds

     // Turn the relay off
     digitalWrite(relayPin, LOW);
     Serial.println("Relay OFF");
     delay(2000);  // Wait for 2 seconds
   }

上传代码后，你应该每 2 秒听到继电器吸合与断开时发出的“咔哒”声。

**代码解析**

#. 定义继电器引脚：

   将 ``relayPin`` 指定为 GPIO 15，用它控制三极管，从而控制继电器。

   .. code-block:: arduino

        const int relayPin = 15;  // GPIO pin connected to the transistor base

#. 设置引脚模式：

   将 ``relayPin`` 设置为输出。把继电器初始化为关闭状态。

   .. code-block:: arduino

        void setup() {
          pinMode(relayPin, OUTPUT);
          digitalWrite(relayPin, LOW);  // Ensure the relay is off at startup
        }

#. 控制继电器：

   * 将 ``relayPin`` 置为 ``HIGH``，导通三极管，为继电器线圈通电。
   * 等待 2 秒。
   * 将 ``relayPin`` 置为 ``LOW``，关断三极管，使继电器线圈断电。
   * 再等待 2 秒。
   * 无限重复该循环。

   .. code-block:: arduino

        // Turn the relay on
        digitalWrite(relayPin, HIGH);
        Serial.println("Relay ON");
        delay(2000);  // Wait for 2 seconds

        // Turn the relay off
        digitalWrite(relayPin, LOW);
        Serial.println("Relay OFF");
        delay(2000);  // Wait for 2 seconds

**拓展实验**

* **设置定时器**：修改代码，让继电器吸合 10 分钟后自动断开。
* **控制家用电器**：在适当指导下，你可以将高压设备接到继电器上，完成开关灯或风扇等自动化任务。

  * 电路应如下图所示：为了安全地演示控制外部电路，我们将增加一个外部 5V 电源（通过面包板电源模块）为 LED 供电。这模拟了如何使用继电器控制更高电压的设备（如家用电器）。修改电路的方法如下：

    |sch_relay_2|
  
    |wiring_relay_2|

  * 控制继电器的代码：

    .. code-block:: arduino
    
       const int relayPin = 15;  // GPIO pin connected to the transistor base

       void setup() {
         pinMode(relayPin, OUTPUT);
         digitalWrite(relayPin, LOW);  // Ensure the relay is off at startup
       }

       void loop() {
         // Turn the relay on
         digitalWrite(relayPin, HIGH);
         Serial.println("Relay ON");
         delay(2000);  // Wait for 2 seconds

         // Turn the relay off
         digitalWrite(relayPin, LOW);
         Serial.println("Relay OFF");
         delay(2000);  // Wait for 2 seconds
       }

    当继电器吸合（GP15 输出高电平）时，继电器的常开（NO）引脚与公共（C）引脚连通，外部 5V 电源得以流过 LED。LED 点亮，模拟继电器如何控制外部电器。

    当继电器断开（GP15 输出低电平）时，常开（NO）引脚与公共（C）引脚断开，外部电源被切断，LED 熄灭。


**控制真实电器的安全注意事项**

本示例使用 LED 和 5V 电源演示继电器控制。如果你要控制更高电压的设备（如家用电器），请确保：

* **合适的额定电压**：使用额定电压和额定电流适合你所用电器的继电器。
* **隔离**：为了安全，请确保低压控制电路（如 Pico）与高压电器电路之间有良好的隔离。
* **保险丝保护**：考虑加装保险丝或断路器，以防短路或过载。
* **专业指导**：操作高压电路时，务必寻求专业指导以确保安全运行。

本项目可以作为家庭自动化的基础，例如根据定时器或连接到 Raspberry Pi Pico 2 W 的传感器来控制灯、风扇或其他设备。

**使用 NC 端子**

* 如果将受控电路接在 COM 与 NC 之间：

  * 继电器未通电时，电路闭合（开启）。
  * 继电器通电时，电路断开（关闭）。
  * 示例：控制外部设备
  * 警告：在没有相应知识和安全措施的情况下，请勿尝试控制高压设备。

* 如果你想控制一个小型直流电机或其他设备：

  * 用你想控制的设备替换 LED。
  * 确保设备的电压和电流要求相互匹配。
  * 为该设备提供合适的电源。
  * 将设备与继电器的 COM 和 NO（或 NC）端子串联。

**小结**

本课中，你学习了如何使用继电器和 Raspberry Pi Pico 控制另一个电路。通过用三极管开关继电器线圈，你在不使 Pico 的 GPIO 引脚过载的情况下安全地控制了电流更大的电路。掌握继电器的用法，可以为你的项目控制各种设备和电器带来许多可能。

