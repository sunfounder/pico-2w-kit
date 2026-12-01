.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_pa_buz:

3.2 用无源蜂鸣器播放自定义音调
==============================================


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
        - 链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件
        - 数量
        - 链接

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

**电路图**

|sch_buzzer|

在本电路中，无源蜂鸣器通过三极管（**S8050** NPN）驱动。三极管放大电流，使蜂鸣器的声音比直接连接到 Pico 时更响。

具体过程如下：

* **GP15** 输出高电平信号，控制三极管。
* 三极管导通后，电流流过蜂鸣器，使其发声。

**1kΩ 电阻** 用于限制电流，保护三极管。

**接线图**

请确认使用的是 **无源蜂鸣器**。可以通过背面裸露的 PCB 来辨认（背面密封的则是有源蜂鸣器）。

|img_buzzer|

|wiring_buzzer|


.. 1. Connect 3V3 and GND of Pico 2 W to the power bus of the breadboard.
.. #. Connect the positive pin of the buzzer to the positive power bus.
.. #. Connect the cathode pin of the buzzer to the **collector** lead of the transistor.
.. #. Connect the **base** lead of the transistor to the GP15 pin through a 1kΩ resistor.
.. #. Connect the **emitter** lead of the transistor to the negative power bus.


**编写代码**

现在，我们来编写一些代码，让蜂鸣器播放不同的音调。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``3.2_custom_tone.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    

.. code-block:: python

   import machine
   import utime

   # Initialize PWM on GP15
   buzzer = machine.PWM(machine.Pin(15))

   def play_tone(frequency, duration):
       # Set the frequency of the PWM signal
       buzzer.freq(frequency)
       # Set duty cycle to 50%
       buzzer.duty_u16(32768)
       # Play the tone for the specified duration
       utime.sleep_ms(duration)
       # Turn off the buzzer
       buzzer.duty_u16(0)

   # Play some tones
   play_tone(440, 500)  # A4 note for 500ms
   utime.sleep_ms(200)
   play_tone(494, 500)  # B4 note for 500ms
   utime.sleep_ms(200)
   play_tone(523, 500)  # C5 note for 500ms

代码运行时，你会听到无源蜂鸣器分别播放 A4 音 500ms、B4 音 500ms 和 C5 音 500ms。


**代码解析**

#. 初始化 PWM：

   * ``buzzer = machine.PWM(machine.Pin(15))``：在 GP15 引脚上设置 PWM（脉宽调制），我们将用它来控制蜂鸣器。

#. 定义 ``play_tone`` 函数：

   .. code-block:: python

      def play_tone(frequency, duration):
          buzzer.freq(frequency)
          buzzer.duty_u16(32768)
          utime.sleep_ms(duration)
          buzzer.duty_u16(0)

   * ``frequency``：音调的音高。频率越高，音高越高。
   * ``duration``：音调播放的时长，单位为毫秒。
   * ``buzzer.duty_u16(32768)``：将占空比设为 50%（65535 的一半），这是发声的理想占空比。
   * 持续时间结束后，我们将占空比设为 0 来关闭蜂鸣器。

#. 播放音符：

   我们以对应不同音符的频率调用 ``play_tone``。

   .. code-block:: python

      # Play some tones
      play_tone(440, 500)  # A4 note for 500ms
      utime.sleep_ms(200)
      play_tone(494, 500)  # B4 note for 500ms
      utime.sleep_ms(200)
      play_tone(523, 500)  # C5 note for 500ms

   
**演奏一段旋律**

既然已经学会用无源蜂鸣器播放单个音调，下面我们来制作一段简单的旋律！这将帮助我们理解如何编排音符顺序并控制其时值，从而演奏出音乐。

.. code-block:: python

    import machine
    import utime

    # Note frequencies (in Hz)
    NOTE_C4 = 262
    NOTE_D4 = 294
    NOTE_E4 = 330
    NOTE_F4 = 349
    NOTE_G4 = 392
    NOTE_A4 = 440
    NOTE_B4 = 494
    NOTE_C5 = 523

    melody = [
        NOTE_C4, NOTE_D4, NOTE_E4, NOTE_F4,
        NOTE_G4, NOTE_A4, NOTE_B4, NOTE_C5
    ]

    note_durations = [
        500, 500, 500, 500,
        500, 500, 500, 500
    ]

    # Initialize PWM on GP15
    buzzer = machine.PWM(machine.Pin(15))

    def play_tone(frequency, duration):
        buzzer.freq(frequency)
        buzzer.duty_u16(32768)
        utime.sleep_ms(duration)
        buzzer.duty_u16(0)
        utime.sleep_ms(50)  # Short pause between notes

    for i in range(len(melody)):
        play_tone(melody[i], note_durations[i])

运行这段代码时，蜂鸣器会依次奏响序列中的每个音符，演奏出一段简单的旋律。每个音符持续 500 毫秒，音符之间有短暂停顿。你会听到蜂鸣器演奏出从中央 C（C4）上行到下一个八度的 C（C5）的音阶。

**拓展实验**

* **创作自己的旋律**：修改 melody 和 ``note_durations`` 列表中的音符与时长，谱写属于你的曲调。
* **调整节奏**：修改 ``note_durations`` 中的数值，可让旋律变快或变慢。
* **添加更多音符**：通过添加频率来定义更多音符，并将它们加入旋律中。
* **改变音量**：调整 ``buzzer.duty_u16()`` 中的占空比，可让蜂鸣器声音变大或变小。数值约为 32768 时占空比为 50%。

**小结**

本课你学习了如何使用无源蜂鸣器配合 Raspberry Pi Pico 2 W 播放音调和旋律。通过控制 PWM 信号的频率，你可以发出各种声音，甚至演奏简单的歌曲。这是为项目添加音频反馈或趣味音乐元素的好方法。
