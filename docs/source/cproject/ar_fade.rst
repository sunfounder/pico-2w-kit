.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_fade:

2.3 LED 呼吸灯
========================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 上的脉宽调制（PWM）控制 LED 的亮度。这是电子学中的一项基本技术，可以让我们以不同的强度控制 LED、电机等设备。

**什么是 PWM？**

**脉宽调制（PWM）** 是一种通过以高频不断开启和关闭电源来控制输送到电子设备功率大小的方法。脉冲的“宽度”（即保持开启的时间）决定了设备获得的功率大小。

|img_pwm_duty_cycle|

* **占空比**：信号在一个周期内处于有效状态所占的百分比。占空比 100% 表示信号始终开启，0% 表示始终关闭。
* **频率**：信号每秒开启和关闭的次数。

通过调节占空比，我们可以用数字信号模拟模拟输出。例如，如果我们快速地开启和关闭 LED，人眼就会根据每个周期中 LED 保持点亮的时间长短感知到不同的亮度。

**为什么要使用 PWM？**

* **LED 亮度控制**：平滑地调节 LED 的亮度。
* **电机调速**：控制直流电机的转速。
* **效率**：PWM 比使用可变电阻更高效，因为它减少了以热量形式损耗的能量。

**了解 Raspberry Pi Pico 2 W 上的 PWM**

Raspberry Pi Pico 2 W 的所有 GPIO 引脚都支持 PWM，但它实际上有 8 个 PWM 切片（PWM0 到 PWM7），每个切片有两个通道（A 和 B），总共提供 16 路独立的 PWM 输出。

|pin_pwm|

.. note::
     共用同一个 PWM 切片的引脚（如 GP0 和 GP16）不能设置不同的频率，但可以设置不同的占空比。


* :ref:`cpn_led`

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
        - 1(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led`
        - 1
        - |link_led_buy|

**原理图**

|sch_led|


**接线**


|wiring_led|


**编写代码**


.. note::

    * 你可以打开 ``pico-2w-kit-main/arduino/2.3_fading_led`` 路径下的 ``2.3_fading_led.ino`` 文件。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。



.. code-block:: Arduino

    const int ledPin = 15; // GPIO pin connected to the LED

    void setup() {
      pinMode(ledPin, OUTPUT); // Initialize the GPIO pin as an output
    }

    void loop() {
      // Increase brightness
      for (int value = 0; value <= 255; value += 5) {
        analogWrite(ledPin, value); // Set the brightness
        delay(30);                  // Wait for 30 milliseconds
      }
      // Decrease brightness
      for (int value = 255; value >= 0; value -= 5) {
        analogWrite(ledPin, value);
        delay(30);
      }
    }

上传代码后，你应该看到 LED 逐渐变亮，然后变暗，形成平滑的呼吸效果。

**代码解析**

#. 声明 LED 引脚：
   
   声明一个整型常量 ``ledPin``，并将其赋值为 15，对应 LED 所连接的 GPIO 15 引脚。

   .. code-block:: Arduino

        const int ledPin = 15;


#. 设置引脚：
   
   ``setup()`` 函数在开发板上电时执行一次。我们使用 ``pinMode()`` 将 ``ledPin`` 初始化为输出。

   .. code-block:: Arduino

        void setup() {
          pinMode(ledPin, OUTPUT);
        }


#. 循环函数：
   
    ``loop()`` 函数会反复执行。它包含两个 ``for`` 循环：

     * 亮度递增：从 ``value = 0`` 开始，每次增加 5，直到 255。
     * 亮度递减：从 value = 255 开始，每次减少 5，直到 0。
     
   * ``analogWrite()`` 函数向指定引脚输出 PWM 信号。取值范围为 0（始终关闭）到 255（始终开启），可实现 256 级亮度。
   * 加上 ``delay(30);`` 会减慢循环速度，使亮度的变化平缓，人眼可见。

   .. code-block:: Arduino

        void loop() {
          // Increase brightness
          for (int value = 0; value <= 255; value += 5) {
            analogWrite(ledPin, value);
            delay(30);
          }
          // Decrease brightness
          for (int value = 255; value >= 0; value -= 5) {
            analogWrite(ledPin, value);
            delay(30);
          }
        }


**补充提示**

* **动手实验**：尝试改变数值的增量或延时时间，看看它如何影响渐变速度。
* **了解 PWM 的限制**：虽然 Pico 的所有 GPIO 引脚都支持 PWM，但共用同一个 PWM 切片的引脚不能设置不同的频率，不过可以设置不同的占空比。
* **安全第一**：务必给 LED 串联一个电阻，防止电流过大而烧毁。

**小结**

你已经成功使用 Raspberry Pi Pico 2 W 上的 PWM 实现了 LED 渐亮渐暗效果。本项目展示了如何用 PWM 以数字信号模拟模拟行为，这是电子学和微控制器编程中的基础概念。
