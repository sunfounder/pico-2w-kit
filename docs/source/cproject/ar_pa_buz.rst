.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_pa_buz:


3.2 用无源蜂鸣器播放自定义音调
===========================================

本课中，我们将学习如何使用 **无源蜂鸣器** 配合 Raspberry Pi Pico 2 W 播放不同音调，甚至简单的旋律！与有源蜂鸣器不同，无源蜂鸣器需要变化的电信号才能发声，这意味着我们可以通过改变信号频率来控制音调高低。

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
        - 无源 :ref:`cpn_buzzer`
        - 1
        - |link_passive_buzzer_buy|

**认识无源蜂鸣器**

无源蜂鸣器的工作原理类似一个小喇叭。它本身不会发声，需要振荡信号才能发出声音。提供不同频率的信号，就能让蜂鸣器发出不同音调，从而演奏音符和旋律。

|img_buzzer|

**原理图**

|sch_buzzer|

在本电路中，无源蜂鸣器通过三极管（**S8050** NPN）驱动。三极管放大电流，使蜂鸣器的声音比直接连接到 Pico 时更响。

具体过程如下：

* **GP15** 输出高电平信号，控制三极管。
* 三极管导通后，电流流过蜂鸣器，使其发声。

**1kΩ 电阻** 用于限制电流，保护三极管。

**接线**

|img_buzzer|

请确认使用的是 **无源蜂鸣器**。可以通过背面裸露的 PCB 来辨认（背面密封的则是有源蜂鸣器）。

|wiring_buzzer|

**编写代码**


.. note::

    * 你可以在 ``pico-2w-kit-main/arduino/3.2_custom_tone`` 路径下打开文件 ``3.2_custom_tone.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 点击 **Upload** 按钮之前，别忘了选择开发板（Raspberry Pi Pico）和正确的端口。




.. code-block:: arduino

    const int buzzerPin = 15;  // GPIO pin connected to the transistor base

    void setup() {
      pinMode(buzzerPin, OUTPUT);
    }

    void loop() {
      // Play a tone at 440 Hz (A4 note) for 1 second
      tone(buzzerPin, 440, 1000);
      delay(1000);  // Wait for the tone to finish
      // Wait for 1 second before playing again
      delay(1000);
    }

代码会播放 1 秒 440 Hz 的音调（标准 A 音），等待 1 秒，然后重复。

* ``tone(pin, frequency, duration)``:

  * ``pin``：连接到蜂鸣器的 GPIO 引脚（通过三极管）。
  * ``frequency``：音调的频率，单位为赫兹（Hz）。频率越高，音调越高。
  * ``duration (optional)``：音调持续时间，单位为毫秒。


**演奏一段旋律**

我们扩展一下代码，通过定义音符及其对应频率来演奏一段简单的旋律。

* 数组 ``melody[]`` 保存要演奏的音符序列。
* 数组 ``noteDurations[]`` 定义每个音符的时值。时值为 4 表示四分音符。
* ``for`` 循环遍历旋律中的每个音符。

  * 计算音符的持续时间（毫秒）。
  * 使用 ``tone()`` 演奏每个音符。
  * 使用 ``delay()`` 在音符之间停顿。
  * 调用 ``noTone()``，在进入下一个音符前停止发声。

.. code-block:: arduino

        // Define the buzzer pin
        const int buzzerPin = 15;

        // Define note frequencies
        #define NOTE_C4  262
        #define NOTE_D4  294
        #define NOTE_E4  330
        #define NOTE_F4  349
        #define NOTE_G4  392
        #define NOTE_A4  440
        #define NOTE_B4  494
        #define NOTE_C5  523

        // Melody notes
        int melody[] = {
          NOTE_C4, NOTE_D4, NOTE_E4, NOTE_F4,
          NOTE_G4, NOTE_A4, NOTE_B4, NOTE_C5
        };

        // Note durations: 4 = quarter note, 8 = eighth note, etc.
        int noteDurations[] = {
          4, 4, 4, 4,
          4, 4, 4, 4
        };

        void setup() {
          pinMode(buzzerPin, OUTPUT);
        }

        void loop() {
          // Iterate over the notes of the melody
          for (int thisNote = 0; thisNote < 8; thisNote++) {
            int noteDuration = 1000 / noteDurations[thisNote];
            tone(buzzerPin, melody[thisNote], noteDuration);
            // Pause between notes
            int pauseBetweenNotes = noteDuration * 1.30;
            delay(pauseBetweenNotes);
            // Stop the tone playing
            noTone(buzzerPin);
          }
          // Add a delay before repeating the melody
          delay(2000);
        }

上传代码后，应能听到蜂鸣器演奏旋律。如果声音太小，请确认所有连接牢固。请注意，无源蜂鸣器的声音可能不会很大。


**了解更多**

* 创作自己的旋律：

  你可以通过修改 ``melody[]`` 和 ``noteDurations[]`` 数组创作自己的旋律。

* 使用 ``pitches.h`` 库：

  为方便起见，可以引入库文件 ``pitches.h``，其中包含许多音符的定义。新建一个名为 ``pitches.h`` 的文件，并在你的程序中引入它。
  
  .. code-block:: arduino

    #include "pitches.h"

**进一步探索**

* 编写一首曲子：

  试着定义新的音符和时值序列，创作自己的曲子。

* 互动音乐：

  加入按键或传感器来控制旋律的播放。

* 视觉反馈：

  结合 LED，让灯光与演奏的音符同步亮起。

**小结**

本课中，你学习了如何使用无源蜂鸣器配合 Raspberry Pi Pico 播放不同音调和旋律。通过控制发送给蜂鸣器的信号频率，你可以产生各种音调，在项目中创作音乐。




