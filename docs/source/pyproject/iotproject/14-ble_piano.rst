.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_ble_piano:

8.14 蓝牙钢琴
==========================================

本项目使用一个自制应用，把 Raspberry Pi Pico 2 W 变成一台支持蓝牙的钢琴。Pico 2 W 运行一段 MicroPython 脚本，建立 BLE 外围设备，从而能接收来自已连接设备的音符数据。收到音符后，开发板会处理数据，并用无源蜂鸣器播放对应频率的声音。

本项目是探索低功耗蓝牙（BLE）通信基础、使用 PWM 生成声音，以及如何用 Raspberry Pi Pico 2 W 创建交互式应用的好途径。

本项目使用的应用是用 |link_appinventor| 开发的。


1. 搭建电路
+++++++++++++++++++++++++++++++++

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


.. image:: img/wiring/8.14_bb.png
   :width: 90%

.. raw:: html

   <br/>

2. 创建 Android 应用
+++++++++++++++++++++++++++++++++

你将使用 |link_appinventor| 开发 Android 应用，这是一个免费的 Web 应用，非常适合 Android 开发初学者。它提供直观的拖拽功能，可用于创建实用的应用。

按以下步骤开始：

#. 访问 |link_appinventor_login|，点击 "online tool" 登录。注册 MIT App Inventor 需要 Google 账号。

   .. image:: img/13-ai-signup.png
       :width: 90%
       :align: center

#. 登录后，依次进入 **Projects** -> **Import project (.aia) from my computer**。然后上传位于以下路径的 ``ble_piano_picow.aia`` 文件：``pico-2w-kit/micropython/iot/8.14-ble_piano``。

   也可以直接下载该文件：:download:`ble_piano_picow.aia</_static/other/ble_piano_picow.aia>`

   .. image:: img/13-ai-import.png
        :align: center

#. 上传后，应用模板会出现在 MIT App Inventor 界面中。熟悉该平台后，你可以对这个预配置模板进行自定义。

#. MIT App Inventor 有两个主要部分：**Designer** 和 **Blocks**。你可以在页面右上角切换这两个部分。

   .. image:: img/13-ai-intro-1.png

#. **Designer** 部分可以添加按钮、文本、屏幕，并修改应用的整体外观。

   .. image:: img/14-ai-intro-2.png
      :width: 100%
   
#. 接下来是 **Blocks** 部分。在这里可以为应用构建自定义功能，对应用 GUI 上的每个组件进行编程，以实现所需功能。

   .. image:: img/14-ai-intro-3.png
      :width: 100%

#. 要在手机上安装应用，请进入 **Build** 选项卡。

   .. image:: img/13-ai-intro-4.png
      :width: 60%
      :align: center

   * 生成 ``.apk`` 文件。选择该选项后会出现一个页面，你可以选择下载 ``.apk`` 文件或扫描二维码安装。按照安装指南完成应用安装。

     也可以在这里下载我们预先编译好的 APK 文件：:download:`ble_piano_picow.apk</_static/other/ble_piano_picow.apk>`

   * 如果你希望将此应用发布到 Google Play 或其他应用市场，可以生成 ``.aab`` 文件。


3. 运行代码
+++++++++++++++++++++++++++++++++

打开 ``pico-2w-kit/micropython/iot/8.14-ble_piano`` 路径下的 ``8.14-ble_piano.py`` 文件，或把这段代码复制到你的 IDE 中。
   
.. note:: 
   本代码依赖 ``ble_advertising.py`` 文件。运行脚本前请务必将其上传到 Pico 板。

.. code-block:: python

   import bluetooth
   import random
   import struct
   import time
   from ble_example.ble_advertising import advertising_payload
   from machine import Pin, PWM
   import time
   
   from micropython import const
   
   buzzer = PWM(Pin(15)) 
   
   NOTES = {
       'NOTE_C4': 262,
       'NOTE_D4': 294,
       'NOTE_E4': 330,
       'NOTE_F4': 349,
       'NOTE_G4': 392,
       'NOTE_A4': 440,
       'NOTE_B4': 494,
       'NOTE_C5': 523
   }
   
   _IRQ_CENTRAL_CONNECT = const(1)
   _IRQ_CENTRAL_DISCONNECT = const(2)
   _IRQ_GATTS_WRITE = const(3)
   
   _FLAG_READ = const(0x0002)
   _FLAG_WRITE_NO_RESPONSE = const(0x0004)
   _FLAG_WRITE = const(0x0008)
   _FLAG_NOTIFY = const(0x0010)
   
   _PIANO_UUID = bluetooth.UUID("952cc3a7-1801-4c07-b141-e1e3964f54b5")
   _NOTE_CHAR = (
       bluetooth.UUID("ea30277b-d7a5-4eeb-af70-6179c45d7ee6"),
       _FLAG_READ | _FLAG_WRITE | _FLAG_WRITE_NO_RESPONSE,
   )
   _PIANO_SERVICE = (
       _PIANO_UUID,
       (_NOTE_CHAR,),
   )
   
   
   class BLEPiano:
       def __init__(self, ble, name="ble-piano"):
   
           self._ble = ble
           self._ble.active(True)
           self._ble.irq(self._irq)
   
           handles = self._ble.gatts_register_services((_PIANO_SERVICE,))
           # print("Registered handles:", handles)
   
           ((self._handle_note,),) = handles
           self._connections = set()
   
           self._write_callback = None
   
           self._payload = advertising_payload(name=name, services=[_PIANO_UUID])
           self._advertise()
   
       def _irq(self, event, data):
           # Track connections so we can send notifications.
           if event == _IRQ_CENTRAL_CONNECT:
               conn_handle, _, _ = data
               print("New connection", conn_handle)
               self._connections.add(conn_handle)
           elif event == _IRQ_CENTRAL_DISCONNECT:
               conn_handle, _, _ = data
               print("Disconnected", conn_handle)
               self._connections.remove(conn_handle)
               # Start advertising again to allow a new connection.
               self._advertise()
           elif event == _IRQ_GATTS_WRITE:
               conn_handle, value_handle = data
               value = self._ble.gatts_read(value_handle)
               # print("Write event: conn_handle={}, value_handle={}, value={}".format(conn_handle, value_handle, value))
               if value_handle == self._handle_note and self._write_callback:
                   self._write_callback(value)
                   
   
       def is_connected(self):
           return len(self._connections) > 0
   
       def _advertise(self, interval_us=500000):
           print("Starting advertising")
           self._ble.gap_advertise(interval_us, adv_data=self._payload)
   
       def on_write(self, callback):
           self._write_callback = callback
   
   def note_update(data):
       print("Receive:", data)
   
       decoded_data = data.decode('utf-8').rstrip('*\x00')
   
       buzzer.freq(NOTES[decoded_data])
       buzzer.duty_u16(32768)  
       time.sleep(0.15)
       buzzer.duty_u16(0)  
   
   def demo():
       ble = bluetooth.BLE()
       piano = BLEPiano(ble,"pico2w")
   
       while True:
           if piano.is_connected():
               piano.on_write(note_update)
           # time.sleep_ms(100)
   
   if __name__ == "__main__":
       demo()

4. 应用与蓝牙连接
++++++++++++++++++++++++++++++++++++++++++

确保之前创建的 "BLE Piano" 应用已安装在你的手机上。

#. 在手机上开启蓝牙。

#. 打开 **BLE Piano** 应用。

   .. image:: img/14_app_2.png
      :width: 25%
      :align: center

#. 首次打开应用时，会看到连续两个权限请求提示。蓝牙功能需要这些权限。

   .. image:: img/14_app_3.png
      :width: 90%
      :align: center

#. 在应用中点击 **Connect** 按钮，通过蓝牙建立应用与 Pico 2 W 之间的连接。

   .. image:: img/14_app_4.png
      :width: 90%
      :align: center

#. 该页面会列出所有蓝牙设备。从列表中选择 ``xx.xx.xx.xx.xx.xx pico2w`` 选项。每个设备名称都会与其 MAC 地址一起显示。

   .. image:: img/13_app_5.png
      :width: 60%
      :align: center

#. 如果列表中没有出现设备，请尝试开启手机的定位功能。（在某些 Android 版本中，定位设置与蓝牙功能相关联。）

#. 连接成功后，系统会跳转到主界面。你可以点击音符按钮来播放对应的音符。应用会把音符数据发送给 Pico 板，Pico 板根据数据驱动蜂鸣器播放指定音符。

   .. image:: img/14_app_7.png
      :width: 90%
      :align: center