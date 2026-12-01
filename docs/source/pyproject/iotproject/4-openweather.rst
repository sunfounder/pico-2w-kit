.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_openweather:

8.4 从 @OpenWeatherMap 获取实时天气
===========================================


本项目将制作一个智能时钟，在 LCD 上显示你所在城市的天气以及时间。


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
        - :ref:`cpn_i2c_lcd`
        - 1
        - |link_i2clcd1602_buy|
    *   - 6
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 7
        - 电池盒
        - 1
        -  

**2. 搭建电路**

    .. warning:: 
        
        确保锂电池充电模块按图示连接正确。否则很可能发生短路，损坏电池盒和电路。

.. image:: img/wiring/4.owm_bb.png


**3. 获取 OpenWeather API 密钥**

|link_openweather| 是一个由 OpenWeather Ltd 拥有的在线服务，通过 API 提供全球天气数据，包括任意地理位置的当前天气数据、预报、临近预报和历史天气数据。

#. 访问 |link_openweather| 登录/创建账户。

    .. image:: img/OWM-1.png


#. 在导航栏中点击进入 API 页面。

    .. image:: img/OWM-2.png


#. 找到 **Current Weather Data** 并点击 Subscribe。

    .. image:: img/OWM-3.png


#. 在 **Current weather and forecasts collection** 下，订阅合适的服务。在我们的项目中，Free 就足够了。

   .. image:: img/OWM-4.png


#. 从 **API keys** 页面复制 Key。

   .. image:: img/OWM-5.png

#. 将其复制到 Raspberry Pi Pico 2 W 中的 ``secrets.py`` 脚本中。

    .. image:: img/4_openweather1(1).png

    .. note::

        如果你的 Pico 2 W 中没有 ``do_connect.py`` 和 ``secrets.py`` 脚本，需要在 Pico 2 W 中创建它们，请参考 :ref:`py_iot_access` 进行创建。

    .. code-block:: python
        :emphasize-lines: 5

        secrets = {
        'ssid': 'SSID',
        'password': 'PASSWORD',
        'openweather_api_key':'OPENWEATHERMAP_API_KEY'
        }

**4. 运行脚本**

#. 打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``8.4_weather.py`` 文件，点击 **Run current script** 按钮或按 F5 运行。

    .. image:: img/4_openweather2.png


#. 脚本运行后，你将在 I2C LCD1602 上看到你所在位置的时间与天气信息。


    .. note:: 

        运行代码后，如果屏幕空白，可以转动模块背面的电位器来提高对比度。

#. 如果你希望此脚本能够开机自动运行，可以将其保存为 ``main.py`` 到 Raspberry Pi Pico 2 W 中。


**工作原理**

本项目需要网络连接，请使用 :ref:`py_iot_access` 中的方法连接到网络。

.. code-block:: python

    from secrets import *
    from do_connect import *
    do_connect()

from do_connect import \*：这条语句导入 `do_connect()` 函数，其中包含使用 `network` 模块连接 Wi-Fi 的逻辑。调用 `do_connect()` 函数后，它会连接到 `secrets.py` 中指定的 Wi-Fi 网络。如果连接失败，会抛出异常；如果成功，则继续执行下一步。

from secrets import \*：`secrets.py` 文件通常是一个单独的文件，用于存放 Wi-Fi SSID、密码以及其他敏感信息（例如 API Key）。这样可以避免将敏感信息直接嵌入主代码文件中。

连接互联网后，以下几行代码将帮助你的 Pico 2 W 同步到格林尼治标准时间。

.. code-block:: python

   import ntptime
   while True:
      try:
         ntptime.settime()
         print('Time Set Successfully')
         break
      except OSError:
         print('Time Setting...')
         continue   

初始化你的 LCD，其使用详情请参考 :ref:`py_lcd`。

.. code-block:: python

   from lcd1602 import LCD
   lcd=LCD()
   lcd.clear() 
   string = 'Loading...'
   lcd.message(string)

在获取天气数据之前，我们需要为某些天气数据（例如温度、风速）选择单位。本例中，单位为 ``metric``。

.. code-block:: python

   # Open Weather
   TEMPERATURE_UNITS = {
      "standard": "K",
      "metric": "°C",
      "imperial": "°F",
   }

   SPEED_UNITS = {
      "standard": "m/s",
      "metric": "m/s",
      "imperial": "mph",
   }

   units = "metric"

接下来，这个函数会从 ``openweathermap.org`` 获取天气数据。我们将向其发送包含你的城市、API 密钥和设定单位的 URL 消息。作为结果，你将收到一个包含天气数据的 ``JSON`` 文件。

.. code-block:: python

   def get_weather(city, api_key, units='metric', lang='en'):
      '''
      Get weather data from openweathermap.org
         city: City name, state code and country code divided by comma, Please, refer to ISO 3166 for the state codes or country codes. https://www.iso.org/obp/ui/#search
         api_key: Your unique API key (you can always find it on your openweather account page under the "API key" tab https://home.openweathermap.org/api_keys)
         unit: Units of measurement. standard, metric and imperial units are available. If you do not use the units parameter, standard units will be applied by default. More: https://openweathermap.org/current#data
         lang: You can use this parameter to get the output in your language. More: https://openweathermap.org/current#multi
      '''
      url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units={units}&lang={lang}"
      print(url)
      res = urequests.post(url)
      return res.json()

如果把这组原始数据打印出来，你将能看到与下方类似的信息。

.. code-block:: python

   weather data example:
   {
       'timezone': 28800,
       'sys': {
           'type': 2,
           'sunrise': 1659650200,
           'country': 'CN',
           'id': 2031340,
           'sunset': 1659697371
       },
       'base': 'stations',
       'main': {
           'pressure': 1008,
           'feels_like': 304.73,
           'temp_max': 301.01,
           'temp': 300.4,
           'temp_min': 299.38,
           'humidity': 91,
           'sea_level': 1008,
           'grnd_level': 1006
       },
       'visibility': 10000,
       'id': 1795565,
       'clouds': {
           'all': 96
       }, 
       'coord': {
           'lon': 114.0683,
           'lat': 22.5455
       },
       'name': 'Shenzhen',
       'cod': 200,
       'weather':[{
           'id': 804,
           'icon': '04d',
           'main': 'Clouds',
           'description': 'overcast clouds'
       }],
       'dt': 1659663579,
       'wind': {
           'gust': 7.06,
           'speed': 3.69,
           'deg': 146
       }
   }

我们使用 ``print_weather(weather_data)`` 函数把这些原始数据转换为易于阅读的数据格式并打印出来。

但该函数并未被调用，你可以根据需要取消 ``while True`` 中这一行的注释。

.. image:: img/4_openweather3.png

.. code-block:: python
   :emphasize-lines: 2

   # shell print
   print_weather(weather_data)

在 ``while True`` 循环中，首先调用 ``get_weather()`` 函数获取本项目所需的 ``weather``、``temperature`` 和 ``humidity`` 信息。

.. code-block:: python

   weather_data = get_weather('shenzhen', secrets['openweather_api_key'], units=units)
   weather=weather_data["weather"][0]["main"]
   t=weather_data["main"]["temp"]
   rh=weather_data["main"]["humidity"]

获取本地时间。这里调用 ``time.localtime()`` 函数返回一组元组（年、月、日、时、分、秒、星期、一年中的第几天）。我们从中取出 ``hour`` 和 ``minute``。

注意，我们已经将 Pico 2 W 同步到格林尼治标准时间，因此需要加上你所在位置的时区。

.. code-block:: python
    
    # get time (+24 allows for western hemisphere)
    # if negative, add 24
    # hours = time.localtime()[3] + int(weather_data["timezone"] / 3600) + 24  #only for west hemisphere

    hours=time.localtime()[3]+int(weather_data["timezone"] / 3600)
    mins=time.localtime()[4]

最后，天气信息和时间就会显示在 LCD1602 上。

.. code-block:: python

   lcd.clear() 
   time.sleep_ms(200)
   string = f'{hours:02d}:{mins:02d} {weather}\n'
   lcd.message(string)
   string = f'{t}{TEMPERATURE_UNITS[units]} {rh}%rh'
   lcd.message(string)

当主循环每 30 秒运行一次时，你的 LCD1602 将成为每 30 秒刷新一次的时钟。



.. OPW的文档页面, 可以查找每种产品的所有技术信息。https://openweathermap.org/api


.. 查看获取到的key https://home.openweathermap.org/api_keys
.. 当前天气的资料页 https://openweathermap.org/current
.. https://openweathermap.org/appid