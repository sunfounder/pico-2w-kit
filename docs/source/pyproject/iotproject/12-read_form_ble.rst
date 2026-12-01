.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_read_ble:

8.12 从蓝牙读取数据
=================================

在本项目中，Pico 2 W 充当低功耗蓝牙（BLE）网络中的外围设备，提供一个自定义 BLE 服务来控制基于 LED 的交通灯系统。该服务包含一个可写特征，允许智能手机或电脑等中心设备发送命令。Pico 板会处理这些命令，切换红、黄、绿 LED，模拟交通灯的运行。接收到的命令等调试信息会显示在串口监视器上，以辅助开发。

板载 LED 指示连接状态：中心设备连接时点亮，连接断开时熄灭。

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
        - :ref:`cpn_resistor`
        - 3(220Ω)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_led`
        - 3
        - |link_led_buy|



.. image:: img/wiring/8.12_bb.png
   :width: 90%

2. 上传代码
+++++++++++++++++++++++++++++++++

把下面的代码复制到你的 IDE 中。也可以在我们的仓库中找到，路径为：``pico-2w-kit/micropython/iot/8.12-read_from_ble/ble_trafficlight.py``。

注意：本代码依赖 ``ble_advertising.py`` 和 ``ble_simple_peripheral.py`` 文件。运行脚本前请务必将其上传到 Pico 板。

.. code-block:: python

   # Import necessary modules
   from machine import Pin 
   import bluetooth
   from ble_example.ble_simple_peripheral import BLESimplePeripheral
   
   # Create a Bluetooth Low Energy (BLE) object
   ble = bluetooth.BLE()
   
   # Create an instance of the BLESimplePeripheral class with the BLE object
   sp = BLESimplePeripheral(ble,"pico2w")
   
   # Create a Pin object for the onboard LED, configure it as an output
   led = Pin("LED", Pin.OUT)
   
   red = machine.Pin(13, machine.Pin.OUT)
   yellow = machine.Pin(12, machine.Pin.OUT)
   green = machine.Pin(11, machine.Pin.OUT)
   
   def update_traffic(data):
       
       decoded_data = data.decode('utf-8').rstrip('\r\n')
       
       red.off()
       green.off()
       yellow.off()
       
       if decoded_data == "R" or decoded_data == "r":
           red.on()
       elif decoded_data == "G" or decoded_data == "g":
           green.on()
       elif decoded_data == "Y" or decoded_data == "y":
           yellow.on()
       
   
   # Define a callback function to handle received data
   def on_rx(data):
       print("Data received: ", data)  # Print the received data
       
       update_traffic(data)
   
   # Start an infinite loop
   while True:
       if sp.is_connected():  # Check if a BLE connection is established
           sp.on_write(on_rx)  # Set the callback function for data reception


3. 向蓝牙写入数据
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

c. 发送数据切换灯光

   连接后，LightBlue 会显示 Pico 2 W 蓝牙设备的详细信息。向下滚动找到 **Service (6E400001-B5A3-F393-E0A9-E50E24DCCA9E)** 和 **Characteristic (6E400002-B5A3-F393-E0A9-E50E24DCCA9E)**。

   点击特征 6E400002-B5A3-F393-E0A9-E50E24DCCA9E。应用会显示该特征的属性：它可写。

   .. image:: img/12-2-new.png
      :width: 100%

   在右上角选择 **"UTF-8 String"** 作为数据类型。

   .. image:: img/12-4-new.png
      :width: 100%   

   点击 **"Write New Value"**，输入 ``R``。该字符将通过蓝牙发送到 Pico 板。Pico 板会解析接收到的字符，并相应地控制特定 LED：
   
   - ``r`` 点亮红色 LED
   - ``y`` 点亮黄色 LED
   - ``g`` 点亮绿色 LED

   .. image:: img/12-6-new.png
      :width: 100%  