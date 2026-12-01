.. _py_iot_adafruitio:

8.3 通过 @AdafruitIO 进行温湿度监测
==========================================================

在本项目中，你将探索 Adafruit IO，一个强大且易用的 IoT 平台。使用 MicroPython，你的 Raspberry Pi Pico W 连接到 Wi-Fi 并接入 Adafruit IO，以展示其实时通信和控制能力。

本项目使用 DHT11 传感器测量温度和湿度，并通过 MQTT 协议将数据发送到 Adafruit IO 仪表板。此外，仪表板上虚拟开关的状态可以远程控制一个 LED。代码在初始化阶段还会使用 Adafruit IO REST API 将 LED 的状态与硬件同步，确保运行顺畅。

通过结合用于实时数据交换的 MQTT 和用于初始化同步的 REST API，本项目为 IoT 编程概念提供了极佳的入门。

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

2. 设置 Adafruit IO 仪表板
+++++++++++++++++++++++++++++++++++++++++

#. 访问 |link_adafruit_io|，点击 **Start for Free** 创建一个免费账户。

   .. image:: img/3-1_get_start.png
      :width: 90%

#. 填写注册表单以创建账户。

   .. image:: img/3-2_sign_up.png
      :width: 90%

#. 账户创建完成后，返回 Adafruit IO。点击 **Dashboards**，然后选择 **New Dashboard**。

   .. image:: img/3-3_create_dashboard.png
      :width: 90%

#. 创建一个 **New Dashboard**。

   .. image:: img/3-4_create_dashboard_2.png
      :width: 75%

#. 进入新建的 **Dashboard**，创建一个新的 block。

   .. image:: img/3-5_create_block.png
      :width: 90%

   .. image:: img/3-6_create_block_2.png
      :width: 90%

#. 在仪表板中添加一个 **Toggle Block**。

   .. image:: img/3-7_toggle_block.png
      :width: 90%

#. 为这个 block 创建一个新的 feed。该 feed 将用于控制 LED，因此将其命名为 LED。

   .. image:: img/3-8_connect_feed.png
      :width: 90%

#. 选择 **LED** feed，然后进入下一步。

   .. image:: img/3-9_connect_feed_2.png
      :width: 90%

#. 完成 block 设置（主要是 Block Title、On Text 和 Off Text），然后点击右下角的 **Create block** 按钮完成。

   .. image:: img/3-10_create_block_2.png
      :width: 90%

#. 再创建两个 **Text Blocks** 来显示温度和湿度。对于这两个 block，创建名为 **temperature** 和 **humidity** 的 feed。

   .. image:: img/3-11_text_block.png
      :width: 90%

   .. image:: img/3-12_connect_feed.png
      :width: 90%

#. 创建这些 block 后，你的仪表板应类似下图：

   .. image:: img/3-13_connect_feed.png
      :width: 90%

#. 根据需要，使用 **Edit Layout** 选项调整布局。

   .. image:: img/3-14_edit_layout.png
      :width: 50%

#. 点击 **API Key** 查看你的用户名和 API Key。请记下这些凭据，因为代码中会用到。

   .. image:: img/3-15_api_key.png
      :width: 90%

   .. image:: img/3-16_api_key.png
      :width: 90%


3. 运行代码
+++++++++++++++++++++++++++++++++

#. 然后，使用 USB 线将 pico 2 w 板连接到电脑。

#. 打开 ``pico-2w-kit/micropython/iot/8.3_adafruitio`` 路径下的 ``8.3_adafruitio.py`` 文件，或将此代码复制到你的 IDE 中。
      
   .. note::
      此代码依赖 ``lib/umqtt/simple.mpy`` 文件。运行脚本前请确保已将其上传到 Pico 板。

   .. note::
      运行代码前，请确保已更新 Wi-Fi 凭据和 Adafruit IO 配置（如第 2.13 步所述）。

   .. code-block:: python
      :emphasize-lines: 10,11,16,17

      import network
      import time
      from umqtt.simple import MQTTClient
      from machine import Pin
      import utime
      import dht
      import urequests
      
      # Wi-Fi configuration
      SSID = "your_wifi_ssid"            # modify this
      PASSWORD = "your_password"         # modify this
      
      # Adafruit IO configuration
      AIO_SERVER = "io.adafruit.com"
      AIO_PORT = 1883
      AIO_USER = "your_name_adafruitIO"  # modify this
      AIO_KEY = "aio_xxxxxxxxx"          # modify this
      AIO_FEED_HUM = "humidity"
      AIO_FEED_TEMP = "temperature"
      AIO_FEED_LED = "led"
      
      # DHT11 and LED configuration
      sensor = dht.DHT11(Pin(15))
      led = Pin("LED", Pin.OUT)
      
      # Timestamp for periodic tasks
      last_update = time.ticks_ms()
      
      # Connect to Wi-Fi
      def connect_wifi():
         wlan = network.WLAN(network.STA_IF)
         wlan.active(True)
         wlan.connect(SSID, PASSWORD)
         while not wlan.isconnected():
            print("Connecting to WiFi...")
            time.sleep(1)
         print("WiFi Connected:", wlan.ifconfig())
      
      # Handle received MQTT messages
      def message_callback(topic, msg):
         global led
         message = msg.decode()
         print("Received message on topic {}: {}".format(topic, message))
         if message.lower() == "on":
            led.value(1)  # Turn LED on
         elif message.lower() == "off":
            led.value(0)  # Turn LED off
      
      # Connect to Adafruit IO
      def connect_adafruit():
         client = MQTTClient("pico", AIO_SERVER, AIO_PORT, AIO_USER, AIO_KEY)
         client.set_callback(message_callback)
         client.connect()
         print("Connected to Adafruit IO")
         return client
      
      # Fetch the last value from a feed
      def get_feed_value(feed_name):
         url = f"https://io.adafruit.com/api/v2/{AIO_USER}/feeds/{feed_name}/data/last"
         headers = {"X-AIO-Key": AIO_KEY}
         try:
            response = urequests.get(url, headers=headers)
            if response.status_code == 200:
                  data = response.json()
                  print(f"Feed {feed_name} last value: {data['value']}")
                  return data["value"]
            else:
                  print(f"Failed to get feed value: {response.status_code}")
                  return None
         except Exception as e:
            print("Error fetching feed value:", e)
            return None
      
      # Main program
      def main():
         global last_update
      
         connect_wifi()
         client = connect_adafruit()
      
         # Subscribe to LED feed
         led_topic = f"{AIO_USER}/feeds/{AIO_FEED_LED}"
         client.subscribe(led_topic)
         print(f"Subscribed to {led_topic}")
      
         # Sync initial LED state
         led_state = get_feed_value(AIO_FEED_LED)
         if led_state:
            if led_state.lower() == "on":
                  led.value(1)
            elif led_state.lower() == "off":
                  led.value(0)
      
         while True:
            # Check for new MQTT messages
            client.check_msg()
      
            # Update DHT11 data every 10 seconds
            if time.ticks_diff(time.ticks_ms(), last_update) > 10000:
                  try:
                     sensor.measure()
                     temperature = str(sensor.temperature)  # Temperature
                     humidity = str(sensor.humidity)        # Humidity
      
                     print("Temperature: {}C   Humidity: {}%".format(temperature, humidity))
      
                     # Publish data to Adafruit IO
                     client.publish(f"{AIO_USER}/feeds/{AIO_FEED_TEMP}", temperature)
                     client.publish(f"{AIO_USER}/feeds/{AIO_FEED_HUM}", humidity)
      
                     last_update = time.ticks_ms()  # Update timestamp
                  except Exception as e:
                     print("Error:", e)
      
      try:
         main()
      except Exception as e:
         print("Error:", e)

#. 代码成功保存到 Pico 并执行后，你将在串口监视器中看到以下消息，确认已与 Adafruit IO 成功通信。
   
   .. image:: img/3-17_micropython.png
      :width: 90%

#. 返回 Adafruit IO。现在你可以在仪表板上查看温度和湿度读数，或使用 LED 拨动开关控制电路中外部 LED 的开/关状态。

   .. image:: img/3-18_adafruitio.png
      :width: 90%