.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_ble_relay:

8.15 蓝牙语音控制继电器
==========================================

本项目演示如何使用 Raspberry Pi Pico 2 W 通过低功耗蓝牙（BLE）控制继电器。Pico W 接收来自智能手机或其他支持 BLE 的设备的 BLE 命令。当它收到 "1" 信号时，继电器接通；收到 "0" 信号时，继电器断开。

本项目非常适合想要探索 BLE 通信和基于 Raspberry Pi Pico 2 W 的 IoT 应用的人。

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
        - :ref:`cpn_diode`
        - 1
        - 
    *   - 7
        - :ref:`cpn_resistor`
        - 1(1KΩ) 1(220Ω)
        - |link_resistor_buy|
    *   - 8
        - :ref:`cpn_relay`
        - 1
        - |link_relay_buy|
    *   - 9
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 10
        - 电池盒
        - 1
        - 
  
.. warning ::

   本示例演示如何使用继电器控制 LED。实际应用中继电器可以连接其他电器，但操作高压交流电时务必格外小心。使用不当可能造成严重伤害甚至死亡。请始终把安全放在首位。
   
.. image:: img/wiring/8.15_bb.png
   :width: 90%

.. raw:: html

   <br/>

1. 创建 Android 应用
+++++++++++++++++++++++++++++++++

你将使用 |link_appinventor| 开发 Android 应用，这是一个免费的 Web 应用，非常适合 Android 开发初学者。它提供直观的拖拽功能，可用于创建实用的应用。

按以下步骤开始：

#. 访问 |link_appinventor_login|，点击 "online tool" 登录。注册 MIT App Inventor 需要 Google 账号。

   .. image:: img/13-ai-signup.png
       :width: 90%
       :align: center

#. 登录后，依次进入 **Projects** -> **Import project (.aia) from my computer**。然后上传位于以下路径的 ``ble_relay_picow.aia`` 文件：``pico-2w-kit/micropython/iot/8.15-ble_relay``。

   也可以直接下载该文件：:download:`ble_relay_picow.aia</_static/other/ble_relay_picow.aia>`

   .. image:: img/13-ai-import.png
        :align: center

#. 上传后，应用模板会出现在 MIT App Inventor 界面中。熟悉该平台后，你可以对这个预配置模板进行自定义。

#. MIT App Inventor 有两个主要部分：**Designer** 和 **Blocks**。你可以在页面右上角切换这两个部分。

   .. image:: img/13-ai-intro-1.png

#. **Designer** 部分可以添加按钮、文本、屏幕，并修改应用的整体外观。

   .. image:: img/15-ai-intro-2.png
      :width: 100%
   
#. 接下来是 **Blocks** 部分。在这里可以为应用构建自定义功能，对应用 GUI 上的每个组件进行编程，以实现所需功能。

   .. image:: img/15-ai-intro-3.png
      :width: 100%

#. 要在手机上安装应用，请进入 **Build** 选项卡。

   .. image:: img/13-ai-intro-4.png
      :width: 60%
      :align: center

   * 生成 ``.apk`` 文件。选择该选项后会出现一个页面，你可以选择下载 ``.apk`` 文件或扫描二维码安装。按照安装指南完成应用安装。

     也可以在这里下载我们预先编译好的 APK 文件：:download:`ble_relay_picow.apk</_static/other/ble_relay_picow.apk>`

   * 如果你希望将此应用发布到 Google Play 或其他应用市场，可以生成 ``.aab`` 文件。


3. 运行代码
+++++++++++++++++++++++++++++++++

打开 ``pico-2w-kit/micropython/iot/8.15-ble_relay`` 路径下的 ``8.15-ble_relay.py`` 文件，或把这段代码复制到你的 IDE 中。
   
.. note:: 
   本代码依赖 ``ble_advertising.py`` 文件。运行脚本前请务必将其上传到 Pico 板。

.. code-block:: python

   import bluetooth
   import random
   import struct
   import time
   from ble_example.ble_advertising import advertising_payload
   from machine import Pin
   import time
   
   from micropython import const
   
   relay = machine.Pin(15, machine.Pin.OUT)
   
   _IRQ_CENTRAL_CONNECT = const(1)
   _IRQ_CENTRAL_DISCONNECT = const(2)
   _IRQ_GATTS_WRITE = const(3)
   
   _FLAG_READ = const(0x0002)
   _FLAG_WRITE_NO_RESPONSE = const(0x0004)
   _FLAG_WRITE = const(0x0008)
   _FLAG_NOTIFY = const(0x0010)
   
   _RELAY_UUID = bluetooth.UUID("46719f98-3141-4bbb-aede-47a7630d024b")
   _SWITCH_CHAR = (
       bluetooth.UUID("08b82cd0-6877-4308-b08d-a32520c327a2"),
       _FLAG_READ | _FLAG_WRITE | _FLAG_WRITE_NO_RESPONSE,
   )
   _RELAY_SERVICE = (
       _RELAY_UUID,
       (_SWITCH_CHAR,),
   )
   
   
   class BLERelay:
       def __init__(self, ble, name="ble-relay"):
   
           self._ble = ble
           self._ble.active(True)
           self._ble.irq(self._irq)
   
           handles = self._ble.gatts_register_services((_RELAY_SERVICE,))
           # print("Registered handles:", handles)
   
           ((self._handle_note,),) = handles
           self._connections = set()
   
           self._write_callback = None
   
           self._payload = advertising_payload(name=name, services=[_RELAY_UUID])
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
   
   def relay_update(data):
       print("Receive:", data)
   
       decoded_data = int(data.decode('utf-8').rstrip('\x00'))
   
       # print(decoded_data)
   
       relay.value(decoded_data)
   
   
   def demo():
       ble = bluetooth.BLE()
       relay = BLERelay(ble,"pico2w")
   
       while True:
           if relay.is_connected():
               relay.on_write(relay_update)
           # time.sleep_ms(100)
   
   if __name__ == "__main__":
       demo()
   

4. 应用与蓝牙连接
++++++++++++++++++++++++++++++++++++++++++

确保之前创建的 "Voice-Controlled Relay BLE" 应用已安装在你的手机上。

#. 在手机上开启蓝牙。

#. 打开 **Voice-Controlled Relay BLE** 应用。

   .. image:: img/15_app_2.png
      :width: 25%
      :align: center

#. 首次打开应用时，会看到连续两个权限请求提示。蓝牙功能需要这些权限。

   .. image:: img/15_app_3.png
      :width: 100%
      :align: center

#. 在应用中点击 **Connect** 按钮，通过蓝牙建立应用与 Pico 2 W 之间的连接。

   .. image:: img/15_app_4.png
      :width: 55%
      :align: center

#. 该页面会列出所有蓝牙设备。从列表中选择 ``xx.xx.xx.xx.xx.xx pico2w`` 选项。每个设备名称都会与其 MAC 地址一起显示。

   .. image:: img/13_app_5.png
      :width: 60%
      :align: center

#. 如果列表中没有出现设备，请尝试开启手机的定位功能。（在某些 Android 版本中，定位设置与蓝牙功能相关联。）

#. 连接成功后，会跳转到主界面。点击麦克风图标即可用语音命令控制继电器。如果语音命令中包含 "on"，继电器将接通；如果包含 "off"，继电器将断开。

   .. image:: img/15_app_7.png
      :width: 80%
      :align: center