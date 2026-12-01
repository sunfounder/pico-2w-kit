.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_mqtt_subscribe:

8.6 基于 @MQTT 的云端播放器
=========================================

建议你先完成 :ref:`py_iot_mqtt_publish` 项目，以完成一些模块的安装以及 HiveMQ 平台的配置。

在本项目中，Pico 2 W 将作为订阅者，接收主题下的歌曲名称。如果该歌曲名称已在代码中，Pico 2 W 就会让蜂鸣器播放这首歌曲。

**1. 所需器件**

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
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 9
        - 电池盒
        - 1
        -  

**2. 搭建电路**

套件中包含两个蜂鸣器，我们使用无源蜂鸣器（背面露出 PCB 的那种）。蜂鸣器需要三极管才能工作，这里我们使用 S8050。

    .. warning:: 
        
        确保锂电池充电模块按图示连接正确。否则很可能发生短路，损坏电池盒和电路。

.. image:: img/wiring/6.mqtt_sub_bb.png



**3. 运行代码**

#. 将 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``play_music.py`` 文件上传到 Raspberry Pi Pico 2 W。

    .. image:: img/mqtt-A-1.png

#. 打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``8.6_mqtt_subscribe_music.py`` 文件，点击 **Run current script** 按钮或按 F5 运行。

    .. image:: img/6_cloud_player.png

    .. note::

        运行代码之前，你需要在 Pico 2 W 中创建 ``do_connect.py`` 和 ``secrets.py`` 脚本，请参考 :ref:`py_iot_access` 创建它们。

#. 在浏览器中打开 |link_hivemq|，将 Topic 填写为 ``SunFounder MQTT Music``，将歌曲名称填写为 **Message**。点击 **Publish** 按钮后，连接到 Pico 2 W 的蜂鸣器将播放相应歌曲。

    .. note::
        play_music.py 中包含 ``nokia``、``starwars``、``nevergonnagiveyouup``、``gameofthrone``、``songofstorms``、``zeldatheme``、``harrypotter``。

    .. image:: img/mqtt-5.png
        :width: 500

#. 如果你希望此脚本能够开机自动运行，可以将其保存为 ``main.py`` 到 Raspberry Pi Pico 2 W 中。

**工作原理**

为了更易于理解，我们将 MQTT 代码与其他部分分开。因此，你会得到以下代码，它在三个地方实现了 MQTT 订阅的最基本功能。

.. code-block:: python
    :emphasize-lines: 13,14,15,16,20,28,29,30

    import time
    from umqtt.simple import MQTTClient

    #This imports the `do_connect()` function, which contains the logic for connecting to Wi-Fi using the `network` module. Once the `do_connect()` function is called, it will connect to the Wi-Fi network specified in `secrets.py`. If the connection fails, it will raise an exception; if successful, the next step will proceed.
    from do_connect import * 
    do_connect()

    mqtt_server = 'broker.hivemq.com'
    client_id = 'Jimmy'

    # to subscribe the message
    topic = b'SunFounder MQTT Music'

    def callback(topic, message):
        print("New message on topic {}".format(topic.decode('utf-8')))
        message = message.decode('utf-8')
        print(message)

    try:
        client = MQTTClient(client_id, mqtt_server, keepalive=60)
        client.set_callback(callback)
        client.connect()
        print('Connected to %s MQTT Broker'%(mqtt_server))
    except OSError as e:
        print('Failed to connect to MQTT Broker. Reconnecting...')
        time.sleep(5)
        machine.reset()
        
    while True:
        client.subscribe(topic)
        time.sleep(1)


连接 MQTT broker 时，我们调用 ``client.set_callback(callback)`` 函数，它作为接收订阅消息的回调。

.. code-block:: python
    :emphasize-lines: 3

    try:
        client = MQTTClient(client_id, mqtt_server, keepalive=60)
        client.set_callback(callback)
        client.connect()
        print('Connected to %s MQTT Broker'%(mqtt_server))
    except OSError as e:
        print('Failed to connect to MQTT Broker. Reconnecting...')
        time.sleep(5)
        machine.reset()

接下来是回调函数，它打印从主题获取的消息。MQTT 是基于二进制的协议，其控制元素是二进制字节而不是文本字符串，因此这些消息需要使用 ``message.decode('utf-8')`` 进行解码。

.. code-block:: python

    def callback(topic, message):
        print("New message on topic {}".format(topic.decode('utf-8')))
        message = message.decode('utf-8')
        print(message)

使用 ``While True`` 循环按固定间隔获取该主题下的消息。

.. code-block:: python

    while True:
        client.subscribe(topic)
        time.sleep(1)

        
接下来将播放音乐。该函数放在 ``play_music.py`` 脚本中，主要由三部分组成。

   * ``Tone``：根据基础 |link_piano_frequency| 模拟特定的音调，用于播放。

        .. code-block:: python

            NOTE_B0 =  31
            NOTE_C1 =  33
            ...
            NOTE_DS8 = 4978
            REST =      0

   * ``Score``：将音乐编辑成程序可用的格式。这些乐谱来自 `Robson Couto 的免费分享 <https://github.com/robsoncouto/arduino-songs>`_，你也可以按下面的格式添加自己喜欢的音乐。

    .. code-block:: python

        # notes of the moledy followed by the duration.
        # a 4 means a quarter note, 8 an eighteenth , 16 sixteenth, so on
        # !!negative numbers are used to represent dotted notes,
        # so -4 means a dotted quarter note, that is, a quarter plus an eighteenth!!
        song = {
            "nokia":[NOTE_E5, 8, NOTE_D5, 8, NOTE_FS4, 4, NOTE_GS4, 4, NOTE_CS5, 8, NOTE_B4, 8, NOTE_D4, 4, 
                        NOTE_E4, 4,NOTE_B4, 8, NOTE_A4, 8, NOTE_CS4, 4, NOTE_E4, 4, NOTE_A4, 2],
            "starwars":[,,,],
            "nevergonnagiveyouup":[,,,],
            "gameofthrone":[,,,],
            "songofstorms":[,,,],
            "zeldatheme":[,,,],
            "harrypotter":[,,,],
        }

    * ``Play``：这部分与 :ref:`py_pa_buz` 基本相同，只是为了适配上述乐谱做了少许优化。

   .. code-block:: python

       import time
       import machine

       # change this to make the song slower or faster
       tempo = 220

       # this calculates the duration of a whole note in ms
       wholenote = (60000 * 4) / tempo

       def tone(pin,frequency,duration):
           if frequency is 0:
               pass
           else:
               pin.freq(frequency)
               pin.duty_u16(30000)
           time.sleep_ms(duration)
           pin.duty_u16(0)

       def noTone(pin):
           tone(pin,0,100)

       def play(pin,melody):

           # iterate over the notes of the melody.
           # Remember, the array is twice the number of notes (notes + durations)
           for thisNote in range(0,len(melody),2):
               # calculates the duration of each note
               divider = melody[thisNote+1]
               if divider > 0:
                   noteDuration = wholenote/divider
               elif divider < 0:
                   noteDuration = wholenote/-(divider)
                   noteDuration *= 1.5

               # we only play the note for 90% of the duration, leaving 10% as a pause
               tone(pin,melody[thisNote],int(noteDuration*0.9))

               # Wait for the specief duration before playing the next note.
               time.sleep_ms(int(noteDuration))

               # stop the waveform generation before the next note.
               noTone(pin)


回到主函数，让 MQTT 触发音乐播放。在回调函数中，判断收到的消息是否属于已收录的歌曲名称。如果是，就将歌曲名称赋给变量 ``melody``，并将 ``play_flag`` 设为 ``True``。

.. code-block:: python
    :emphasize-lines: 5,6,7,8

    def callback(topic, message):
        print("New message on topic {}".format(topic.decode('utf-8')))
        message = message.decode('utf-8')
        print(message)
        if message in song.keys():
            global melody,play_flag
            melody = song[message]
            play_flag = True

在主循环中，如果 ``play_flag`` 为 ``True``，就播放 ``melody``。

.. code-block:: python
    :emphasize-lines: 4,5,6

    while True:
        client.subscribe(topic)
        time.sleep(1)
        if play_flag is True:
            play(buzzer,melody)
            play_flag = False