.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_ble_home:

8.13 蓝牙环境监测器
==========================================

本项目使用一个用 |link_appinventor| 制作的 Android 应用，接收并显示来自 Raspberry Pi Pico 2 W 开发板的环境数据。Raspberry Pi Pico 2 W 使用 DHT11 传感器采集温度和湿度数据。采集完成后，数据通过蓝牙传输。应用收到数据后将其显示在屏幕上。

Android 应用将使用 |link_appinventor| 这个免费的在线平台来开发。本项目是学习 Arduino 与智能手机接口连接的绝佳机会。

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
        - :ref:`cpn_dht11`
        - 1
        - \-

.. image:: img/wiring/8.13_bb.png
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

#. 登录后，依次进入 **Projects** -> **Import project (.aia) from my computer**。然后上传位于以下路径的 ``ble_environmental_monitor_picow.aia`` 文件：``pico-2w-kit/micropython/iot/8.13-environmental_monitor``。

   也可以直接下载该文件：:download:`ble_environmental_monitor_picow.aia</_static/other/ble_environmental_monitor_picow.aia>`

   .. image:: img/13-ai-import.png
        :align: center

#. 上传后，应用模板会出现在 MIT App Inventor 界面中。熟悉该平台后，你可以对这个预配置模板进行自定义。

#. MIT App Inventor 有两个主要部分：**Designer** 和 **Blocks**。你可以在页面右上角切换这两个部分。

   .. image:: img/13-ai-intro-1.png

#. **Designer** 部分可以添加按钮、文本、屏幕，并修改应用的整体外观。

   .. image:: img/13-ai-intro-2.png
      :width: 100%
   
#. 接下来是 **Blocks** 部分。在这里可以为应用构建自定义功能，对应用 GUI 上的每个组件进行编程，以实现所需功能。

   .. image:: img/13-ai-intro-3.png
      :width: 100%

#. 要在手机上安装应用，请进入 **Build** 选项卡。

   .. image:: img/13-ai-intro-4.png
      :width: 60%
      :align: center

   * 生成 ``.apk`` 文件。选择该选项后会出现一个页面，你可以选择下载 ``.apk`` 文件或扫描二维码安装。按照安装指南完成应用安装。

     也可以在这里下载我们预先编译好的 APK 文件：:download:`ble_environmental_monitor.apk</_static/other/ble_environmental_monitor_picow.apk>`

   * 如果你希望将此应用发布到 Google Play 或其他应用市场，可以生成 ``.aab`` 文件。


3. 运行代码
+++++++++++++++++++++++++++++++++

打开 ``pico-2w-kit/micropython/iot/8.13-environmental_monitor`` 路径下的 ``8.13-environmental_monitor.py`` 文件，或把这段代码复制到你的 IDE 中。
   
.. note:: 
   本代码依赖 ``ble_advertising.py`` 文件。运行脚本前请务必将其上传到 Pico 板。

.. code-block:: python

   import bluetooth
   import random
   import struct
   import time
   import machine
   import ubinascii
   import dht
   from ble_example.ble_advertising import advertising_payload
   from micropython import const
   from machine import Pin
   
   _IRQ_CENTRAL_CONNECT = const(1)
   _IRQ_CENTRAL_DISCONNECT = const(2)
   _IRQ_GATTS_INDICATE_DONE = const(20)
   
   _FLAG_READ = const(0x0002)
   _FLAG_NOTIFY = const(0x0010)
   _FLAG_INDICATE = const(0x0020)
   
   # org.bluetooth.service.environmental_sensing
   _ENV_SENSE_UUID = bluetooth.UUID(0x181A)
   # org.bluetooth.characteristic.temperature
   _TEMP_CHAR = (
       bluetooth.UUID(0x2A6E),
       _FLAG_READ | _FLAG_NOTIFY | _FLAG_INDICATE,
   )
   _HUM_CHAR = (
       bluetooth.UUID(0x2A6F),
       _FLAG_READ | _FLAG_NOTIFY | _FLAG_INDICATE,
   )
   _ENV_SENSE_SERVICE = (
       _ENV_SENSE_UUID,
       (_TEMP_CHAR,_HUM_CHAR),
   )
   
   # org.bluetooth.characteristic.gap.appearance.xml
   _ADV_APPEARANCE_GENERIC_THERMOMETER = const(768)
   
   class BLETempHumidity:
       def __init__(self, ble, name=""):
   
           self._ble = ble
           self._ble.active(True)
           self._ble.irq(self._irq)
           
           ((self._temp_handle, self._hum_handle),) = self._ble.gatts_register_services((_ENV_SENSE_SERVICE,))
           self._connections = set()
   
           # If no name is provided, it will be automatically generated based on the MAC address.
           if len(name) == 0:
               name = 'Pico %s' % ubinascii.hexlify(self._ble.config('mac')[1],':').decode().upper()
           print('Sensor name %s' % name)
   
           self._payload = advertising_payload(
               name=name, services=[_ENV_SENSE_UUID]
           )
           self._advertise()
   
       def _irq(self, event, data):
           # Track connections so we can send notifications.
           if event == _IRQ_CENTRAL_CONNECT:
               conn_handle, _, _ = data
               self._connections.add(conn_handle)
           elif event == _IRQ_CENTRAL_DISCONNECT:
               conn_handle, _, _ = data
               self._connections.remove(conn_handle)
               # Start advertising again to allow a new connection.
               self._advertise()
           elif event == _IRQ_GATTS_INDICATE_DONE:
               conn_handle, value_handle, status = data
   
       def update_values(self, temperature_c, humidity_perc, notify=False, indicate=False):
           # Write the temperature to the temperature characteristic (unit: 0.01°C)
           temp_int = int(temperature_c * 100)
           self._ble.gatts_write(self._temp_handle, struct.pack("<h", temp_int))
   
           # Write the humidity to the humidity characteristic (unit: 0.01%RH)
           hum_int = int(humidity_perc * 100)
           self._ble.gatts_write(self._hum_handle, struct.pack("<H", hum_int))
   
           if notify or indicate:
               for conn_handle in self._connections:
                   if notify:
                       self._ble.gatts_notify(conn_handle, self._temp_handle)
                       self._ble.gatts_notify(conn_handle, self._hum_handle)
                   if indicate:
                       self._ble.gatts_indicate(conn_handle, self._temp_handle)
                       self._ble.gatts_indicate(conn_handle, self._hum_handle)
   
       def _advertise(self, interval_us=500000):
           self._ble.gap_advertise(interval_us, adv_data=self._payload)
   
       def is_connected(self):
           return len(self._connections) > 0
   
   def demo():
       sensor = dht.DHT11(machine.Pin(15))
       led = Pin('LED', Pin.OUT)
   
       ble = bluetooth.BLE()
       temp_hum = BLETempHumidity(ble,"pico2w")
   
       counter = 0
       while True:
   
           if temp_hum.is_connected():
               led.on()
           else:
               led.off()
   
           try:
               if counter % 10 == 0:
                   sensor.measure()
                   temperature_c = sensor.temperature
                   humidity = sensor.humidity
                   
                   print("Temp: %.2f C, Hum: %.2f %%" % (temperature_c, humidity))
                   temp_hum.update_values(temperature_c, humidity, notify=True, indicate=False)
           except Exception as e:
               print(f"Error: {e}") 
           
           time.sleep_ms(1000)
           counter += 1
   
   if __name__ == "__main__":
       demo()

4. 应用与蓝牙连接
++++++++++++++++++++++++++++++++++++++++++

确保之前创建的 Environmental Monitor BLE 应用已安装在你的手机上。

#. 在手机上开启蓝牙。

#. 打开 **Environmental Monitor BLE** 应用。

   .. image:: img/13_app_2.png
      :width: 25%
      :align: center

#. 首次打开应用时，会看到连续两个权限请求提示。蓝牙功能需要这些权限。

   .. image:: img/13_app_3.png
      :width: 100%
      :align: center

#. 在应用中点击 **Connect** 按钮，通过蓝牙建立应用与 Pico 2 W 之间的连接。

   .. image:: img/13_app_4.png
      :width: 55%
      :align: center

#. 该页面会列出所有蓝牙设备。从列表中选择 ``xx.xx.xx.xx.xx.xx pico2w`` 选项。每个设备名称都会与其 MAC 地址一起显示。

   .. image:: img/13_app_5.png
      :width: 60%
      :align: center

#. 如果列表中没有出现设备，请尝试开启手机的定位功能。（在某些 Android 版本中，定位设置与蓝牙功能相关联。）

#. 连接成功后，会跳转到显示温度和湿度读数的主界面。

   .. image:: img/13_app_7.png
      :width: 60%
      :align: center