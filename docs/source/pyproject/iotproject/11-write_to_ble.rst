.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

8.11 向蓝牙写入数据
=================================

在本项目中，Raspberry Pi Pico 2 W 充当低功耗蓝牙（BLE）网络中的外围设备。它提供一个自定义 BLE 服务，其中的特征同时支持读取和通知。手机等中心设备可以连接到 Pico W，接收通过 BLE 发送的文本消息。

板载 LED 显示连接状态：中心设备连接时点亮，断开时熄灭。你可以自定义设备名称，也可以让系统根据 MAC 地址自动生成。脚本会持续广播 BLE 服务，并允许用户通过终端输入文本，然后将其发送给所有已连接的中心设备。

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

本项目无需搭建任何额外电路。只需用 USB 数据线将 Raspberry Pi Pico 2 W 连接到电脑。

2. 运行代码
+++++++++++++++++++++++++++++++++

把下面的代码复制到你的 IDE 中。也可以在我们的仓库中找到，路径为：``pico-2w-kit/micropython/iot/8.11-write_to_ble/8.11-write_to_ble.py``。

注意：本代码依赖 ``ble_advertising.py`` 文件。运行脚本前请务必将其上传到 Pico 板。

.. code-block:: python

   import bluetooth
   import struct
   import time
   import machine
   import ubinascii
   from ble_advertising import advertising_payload
   from micropython import const
   from machine import Pin 
   
   _IRQ_CENTRAL_CONNECT = const(1)
   _IRQ_CENTRAL_DISCONNECT = const(2)
   _IRQ_GATTS_INDICATE_DONE = const(20)
   
   _FLAG_READ = const(0x0002)
   _FLAG_NOTIFY = const(0x0010)
   
   # Custom Service and Characteristic UUIDs
   # Modify these as needed.
   _SERVICE_UUID = bluetooth.UUID("3ec837af-b0c6-4e7e-a8c5-4b31311d98cf")
   _CHAR_UUID = (
       bluetooth.UUID("945c4d90-825d-452f-820a-0d8b0cc74a12"),
       _FLAG_READ | _FLAG_NOTIFY,
   )
   
   _SERVICE = (
       _SERVICE_UUID,
       (_CHAR_UUID,),
   )
   
   led = Pin("LED", Pin.OUT)
   
   class BLEText:
       def __init__(self, ble, name=""):
           # Initialize the BLE interface and register the custom service
           self._ble = ble
           self._ble.active(True)
           self._ble.irq(self._irq)
           ((self._handle,),) = self._ble.gatts_register_services((_SERVICE,))
           self._connections = set()
   
           # If no name is provided, generate one based on the MAC address
           if len(name) == 0:
               name = 'Pico %s' % ubinascii.hexlify(self._ble.config('mac')[1], ':').decode().upper()
           print('Device name: %s' % name)
   
           # Create the advertising payload with the custom service
           self._payload = advertising_payload(
               name=name, services=[_SERVICE_UUID]
           )
           self._advertise()
   
       def _irq(self, event, data):
           # Handle BLE events
           if event == _IRQ_CENTRAL_CONNECT:
               # A central has connected
               conn_handle, _, _ = data
               self._connections.add(conn_handle)
               print("New connection", conn_handle)
               led.value(1)
           elif event == _IRQ_CENTRAL_DISCONNECT:
               # A central has disconnected
               conn_handle, _, _ = data
               self._connections.remove(conn_handle)
               print("Disconnected", conn_handle)
               led.value(0)
               # Start advertising again to allow a new connection
               self._advertise()
           elif event == _IRQ_GATTS_INDICATE_DONE:
               # Indication confirmation received (not used here)
               conn_handle, value_handle, status = data
   
       def send_text(self, text):
           # Write the given text to the characteristic value
           self._ble.gatts_write(self._handle, text.encode('utf-8'))
           # Notify all connected centrals about the new value
           for conn_handle in self._connections:
               self._ble.gatts_notify(conn_handle, self._handle)
   
       def _advertise(self, interval_us=500000):
           print("Starting advertising")
           # Start BLE advertising with the given interval
           self._ble.gap_advertise(interval_us, adv_data=self._payload)
       
       def is_connected(self):
           return len(self._connections) > 0
   
   def demo():
       # Create a BLE instance and a BLEText peripheral
       ble = bluetooth.BLE()
       ble_text = BLEText(ble,"pico2w")
   
       # Continuously read input from the terminal and send it via BLE
       while True:
           if ble_text.is_connected():
               line = input("Enter text to send via BLE (Ctrl+C to exit): ")
               ble_text.send_text(line)
   
   
   if __name__ == "__main__":
       demo()

3. 从蓝牙读取数据
+++++++++++++++++++++++++++++++++

要与本代码中定义的服务和特征交互，请使用通用的 Bluetooth® Low Energy 中心设备应用，例如 LightBlue（支持 iOS 和 Android）或 nRF Connect（支持 Android）。

本节以 LightBlue 为例，演示如何通过蓝牙控制 Pico 2 W 的功能。

a. 安装 LightBlue

   从 |link_lightblue_apple| （iOS 版）或 |link_lightblue_google| （Android 版）下载 LightBlue 应用。

   .. image:: img/lightblue.png
      :width: 90%

b. 连接 Pico 2 W

   启动 LightBlue，如果提示授权，请开启定位和蓝牙权限。在 **Peripherals** 页面，于搜索栏中搜索“pico”，然后点击连接 Pico 2 W 设备。

   .. image:: img/11-1-connect-pico.png
      :width: 60%
      :align: center

c. 从 BLE 读取数据

   连接后，LightBlue 会显示 Pico 2 W 蓝牙设备的详细信息。向下滚动找到 **Service (3ec837af-b0c6-4e7e-a8c5-4b31311d98cf)** 和 **Characteristic (945c4d90-825d-452f-820a-0d8b0cc74a12)**。

   点击特征 945c4d90-825d-452f-820a-0d8b0cc74a12。应用会显示该特征的属性：支持读取和通知。

   .. image:: img/11-2-new.png
      :width: 100%

   在右上角选择 **"UTF-8 String"** 作为数据类型。

   .. image:: img/11-4-new.png
      :width: 100%
    
   点击 Read 获取当前值。由于尚未定义数据，值显示为“No Value”。接着回到电脑，在终端中输入 "hello"。再切回 LightBlue，再次点击 **"Read"**，此时会出现 "hello" 消息，由 Pico 2 W 发送到手机。

   .. image:: img/11-6-new.png
      :width: 100%

   .. image:: img/11-6-micropython.png
      :align: center
      :width: 80%

   如需持续监控更新，也可以点击 **"Subscribe"** 订阅该特征。当你从终端发送新的字符时，它们会自动更新并显示在手机上。

   .. image:: img/11-8-new.png
      :width: 100%

   