.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_music_player:

7.8 RFID 音乐播放器
==========================

在本项目中，我们将使用 Raspberry Pi Pico 2 W、MFRC522 RFID 读写器、无源蜂鸣器和 WS2812 RGB LED 制作一个 **RFID 音乐播放器**。我们把音符写入 RFID 标签，再读回来，让 Pico 播放相应的旋律，同时显示绚丽的 LED 效果。本项目把 RFID 技术与音乐生成结合起来，让你可以把旋律存储在 RFID 卡或钥匙扣上并与人分享。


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
    *   - 8
        - :ref:`cpn_mfrc522`
        - 1
        - |link_rfid_buy|
    *   - 9
        - :ref:`cpn_ws2812`
        - 1
        - |link_ws2812_buy|

**了解各器件**

* **MFRC522 RFID 读写模块**：一款低成本的 RFID 读写器，通过 SPI 通信。它可以读写工作在 13.56 MHz 的 RFID 标签。
* **RFID 标签/钥匙扣**：可存储少量数据的无源器件。我们将把音符写入这些标签。
* **无源蜂鸣器**：一种电子器件，在 PWM 信号驱动下可以发声。我们将用它来演奏音符。
* **WS2812 RGB LED**：也称 NeoPixel，这类 LED 可以显示丰富的颜色，并能通过一根数据线单独控制。

**原理图**

|sch_music_player|


**接线**

|wiring_rfid_music_player| 


**编写代码**

我们将编写两个脚本：

* ``6.5_rfid_write.py``：用于把音符存储到 RFID 标签上。
* ``7.8_rfid_music_player.py``：用于读取已存储的音符并播放旋律。

.. note::

    这里需要使用 ``mfrc522`` 文件夹中的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

#. 打开 ``pico-2w-kit-main/micropython`` 中的 ``6.5_rfid_write.py`` 文件，或把这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。

   .. code-block:: python

        from mfrc522 import SimpleMFRC522
        from machine import Pin, SPI

        # Initialize the RFID reader
        reader = SimpleMFRC522(spi_id=0, sck=18, mosi=19, miso=16, cs=17, rst=9)

        def write_to_tag():
            try:
                data = input("Enter data to write to the tag: ")
                print("Place your tag near the reader...")
                reader.write(data)
                print("Data written successfully!")
            finally:
                pass

        write_to_tag()

#. 运行后，在 shell 中输入 ``EEFGGFEDCCDEEDD EEFGGFEDCCDEDCC``，然后把 RFID 标签靠近读写器，即可存入一段《欢乐颂》的乐谱。等待确认消息："Data written successfully!"。

#. 打开 ``pico-2w-kit-main/micropython`` 中的 ``7.8_rfid_music_player.py`` 文件，或把这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。

   .. code-block:: python

        from mfrc522 import SimpleMFRC522
        import machine
        import time
        from ws2812 import WS2812
        import urandom

        # WS2812 LED setup
        # Initialize an 8-LED WS2812 strip on pin 0
        ws = WS2812(machine.Pin(0), 8)

        # MFRC522 RFID reader setup
        # Initialize the RFID reader using SPI on specific pins
        reader = SimpleMFRC522(spi_id=0, sck=18, miso=16, mosi=19, cs=17, rst=9)

        # Buzzer note frequencies (in Hertz)
        NOTE_C4 = 262
        NOTE_D4 = 294
        NOTE_E4 = 330
        NOTE_F4 = 349
        NOTE_G4 = 392
        NOTE_A4 = 440
        NOTE_B4 = 494
        NOTE_C5 = 523

        # Initialize PWM for buzzer on pin 15
        buzzer = machine.PWM(machine.Pin(15))

        # List of note frequencies corresponding to musical notes
        note = [NOTE_C4, NOTE_D4, NOTE_E4, NOTE_F4, NOTE_G4, NOTE_A4, NOTE_B4, NOTE_C5]

        # Function to play a tone on the buzzer with a specified frequency and duration
        def tone(pin, frequency, duration):
         pin.freq(frequency)  # Set the buzzer frequency
         pin.duty_u16(30000)  # Set duty cycle to 50% (approx)
         time.sleep_ms(duration)  # Play the tone for the specified duration
         pin.duty_u16(0)  # Stop the tone by setting duty cycle to 0

        # Function to light up a WS2812 LED at a specific index with a random color
        def lumi(index):
         for i in range(8):
             ws[i] = 0x000000  # Turn off all LEDs
         ws[index] = int(urandom.uniform(0, 0xFFFFFF))  # Set a random color for the LED at the given index
         ws.write()  # Write the color data to the WS2812 LEDs

        # Encode musical notes text into indices and play the corresponding notes
        words = ["C", "D", "E", "F", "G", "A", "B", "N"]  # Mapping of musical notes to text characters
        def take_text(text):
         string = text.replace(' ', '').upper()  # Remove spaces and convert the text to uppercase
         while len(string) > 0:
             index = words.index(string[0])  # Find the index of the first note in the string
             tone(buzzer, note[index], 250)  # Play the corresponding note on the buzzer for 250 ms
             lumi(index)  # Light up the LED corresponding to the note
             string = string[1:]  # Move to the next character in the string

        # Function to read from the RFID card and play the stored score
        def read():
         print("Reading...Please place the card...")
         id, text = reader.read()  # Read the RFID card (ID and stored text)
         print("ID: %s\nText: %s" % (id, text))  # Print the ID and text
         take_text(text)  # Play the score from the text stored on the card

        # Start reading from the RFID card and play the corresponding score
        read()



#. 运行后，控制台会显示："Place your tag near the reader..."。

   把 RFID 标签靠近读写器：
   
   * Pico 读取标签中的数据。
   * 控制台显示标签 ID 和文本。
   * 蜂鸣器播放与标签上存储的音符对应的旋律。
   * WS2812 LED 随着与音乐同步的效果亮起。

**代码解析**

* RFID 交互：

  * ``SimpleMFRC522`` 类简化了对 RFID 标签的读写。
  * **写入数据**：在 ``write_to_tag()`` 中，用户输入的内容会被写入标签。
  * **读取数据**：在 ``read_and_play()`` 中，标签靠近读写器时会从中读取数据。

* 音乐播放：

  * **音符字典**：把 ``note`` 字符映射为频率。
  * **解析音符**：对 RFID 标签上的文本进行清理，并逐字符遍历。
  * **播放音符**：对每个字符，用蜂鸣器播放相应的频率。

* LED 效果：

  * **WS2812 控制**：``ws`` 对象控制 RGB LED。
  * **点亮 LED**：每播放一个音符，就有一颗 LED 以随机颜色亮起。

* 时序：

  * **音符时长**：每个音符播放 300 毫秒。
  * **音符间停顿**：音符之间短暂停顿 100 毫秒。

**拓展实验**

* 创作自己的旋律：

  * 向 RFID 标签写入不同的音符。
  * 使用音符 C、D、E、F、G、A、B 以及 N（表示休止）。
  * 把你的音乐 RFID 标签分享给朋友。

* 扩展音域：

  * 通过定义更多频率来增加八度。
  * 相应地更新音符字典。

* 视觉增强：

  * 修改 light_led 函数，做出不同的 LED 图案。
  * 让 LED 效果与音乐配合得更紧密。

* 多张标签对应不同歌曲：

  * 给多张 RFID 标签写入不同的旋律。
  * 建立一个简单的基于 RFID 的音乐库。

**了解局限性**

* RFID 标签的数据存储：

  * RFID 标签的存储容量有限（MFRC522 通常最多 48 个字符）。
  * 让音乐序列尽量简短。

* 音质：

  * 无源蜂鸣器只能产生简单的音调。
  * 若想获得更好的音质，可以考虑使用带 DAC 输出的有源音箱。

* RFID 标签兼容性：

  确保你的 RFID 标签与 MFRC522 读写器兼容。

**小结**

你已经成功用 Raspberry Pi Pico 2 W 制作了一个 RFID 音乐播放器！本项目把 RFID 技术、音乐生成和 LED 控制结合起来，带来互动而有趣的体验。通过把旋律存储在 RFID 标签上，你可以轻松分享并播放不同的曲子。
