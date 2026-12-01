.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_mqtt_publish:

8.5 基于 @MQTT 的云端呼叫系统
============================================

消息队列遥测传输（MQTT）是一种简单的消息传递协议。它也是物联网（IoT）中最常用的消息传递协议。

MQTT 协议定义了 IoT 设备传输数据的方式。它们是事件驱动的，并使用发布/订阅（Pub/Sub）模型相互连接。发送方（Publisher）与接收方（Subscriber）通过主题（Topics）通信。设备在特定主题上发布消息，所有订阅该主题的设备都会收到该消息。

本节将使用 Pico 2 W、HiveMQ（一个免费的公共 MQTT broker 服务）和四个按键制作一个服务铃系统。四个按键代表餐厅的四张桌子，当顾客按下按键时，你可以在 HiveMQ 上看到哪张桌子的客人需要服务。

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
        - :ref:`cpn_resistor`
        - 4(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_button`
        - 4
        - |link_button_buy|
    *   - 7
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 8
        - 电池盒
        - 1
        -  

**2. 搭建电路**

    .. warning:: 
        
        确保锂电池充电模块按图示连接正确。否则很可能发生短路，损坏电池盒和电路。

.. image:: img/wiring/5.mqtt_pub.png
    :width: 800

**3. 访问 HiveMQ**

HiveMQ 是一个基于 MQTT broker 和客户端的消息传递平台，可为 IoT 设备提供快速、高效且可靠的数据传输。

1. 在浏览器中打开 |link_hivemq|。

2. 将客户端连接到默认的公共代理。

   .. image:: img/mqtt-1.png


3. 点击 **Add New Topic Subscription**。

   .. image:: img/mqtt-2.png


4. 填写你想关注的主题并点击 **Subscribe**。这里设置的主题应尽量个人化，以避免收到其他用户的消息，并注意区分大小写。

   .. image:: img/mqtt-3.png



**4. 安装 MQTT 模块**

在开始项目之前，我们需要为 Pico 2 W 安装 MQTT 模块。

1. 在 Shell 中运行我们之前编写的 ``do_connect()`` 以连接网络。

    .. note::
        * 在 Shell 中输入以下命令并按 ``Enter`` 运行。
        * 如果你的 Pico 2 W 中没有 ``do_connect.py`` 和 ``secrets.py`` 脚本，请参考 :ref:`py_iot_access` 进行创建。

    .. code-block:: python

        from do_connect import *
        do_connect()

2. 网络连接成功后，在 shell 中导入 ``mip`` 模块，并使用 ``mip`` 安装 ``umqtt.simple`` 模块，这是一个用于 MicroPython 的简化 MQTT 客户端。

    .. code-block:: python

        import mip
        mip.install('umqtt.simple')

3. 完成后你会看到 ``umqtt`` 模块已安装到 Pico 2 W 的 ``/micropython/libs/`` 路径下。

    .. image:: img/5_calling_system1.png

**5. 运行脚本**

#. 打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``8.5_mqtt_publish.py`` 文件。

#. 点击 **Run current script** 按钮或按 F5 运行。

    .. image:: img/5_calling_system2.png

#. 再次回到 |link_hivemq|，当你按下面包板上的某个按键时，就能在 HiveMQ 上看到 Messages 提示。

    .. image:: img/mqtt-4.png
  

#. 如果你希望此脚本能够开机自动运行，可以将其保存为 ``main.py`` 到 Raspberry Pi Pico 2 W 中。

**工作原理**

本项目需要网络连接，请使用 :ref:`py_iot_access` 中的方法连接到网络。

.. code-block:: python

    from secrets import *
    from do_connect import *
    do_connect()
    
from do_connect import \*：这条语句导入 `do_connect()` 函数，其中包含使用 `network` 模块连接 Wi-Fi 的逻辑。调用 `do_connect()` 函数后，它会连接到 `secrets.py` 中指定的 Wi-Fi 网络。如果连接失败，会抛出异常；如果成功，则继续执行下一步。

from secrets import \*：`secrets.py` 文件通常是一个单独的文件，用于存放 Wi-Fi SSID、密码以及其他敏感信息（例如 API Key）。这样可以避免将敏感信息直接嵌入主代码文件中。

初始化 4 个按键引脚。

.. code-block:: python

    sensor1 = Pin(16, Pin.IN)
    sensor2 = Pin(17, Pin.IN)
    sensor3 = Pin(18, Pin.IN)
    sensor4 = Pin(19, Pin.IN)

创建两个变量，用于存储我们将要连接的 MQTT broker 的 ``URL`` 和 ``client ID``。由于使用的是公共 broker，因此即使需要，我们的 ``client ID`` 也不会被使用。

.. code-block:: python

    mqtt_server = 'broker.hivemq.com'
    client_id = 'Jimmy'

连接到 MQTT 代理并保持一小时。如果失败，请复位 Pico 2 W。

.. code-block:: python

    try:
        client = MQTTClient(client_id, mqtt_server, keepalive=3600)
        client.connect()
        print('Connected to %s MQTT Broker'%(mqtt_server))
    except OSError as e:
        print('Failed to connect to the MQTT Broker. Reconnecting...')
        time.sleep(5)
        machine.reset()

创建一个变量 ``topic``，即订阅者需要关注的主题。它应与上面 **2. Visit HiveMQ** 中 **step 4** 填写的主题相同。顺便说一下，这里的 ``b`` 是将字符串转换为字节，因为 MQTT 是基于二进制的协议，其控制元素是二进制字节而不是文本字符串。

.. code-block:: python

    topic = b'SunFounder MQTT Test'

为每个按键设置中断。当按键被按下时，会在 ``topic`` 下发布一条消息。

.. code-block:: python

    def press1(pin):
        message = b'button 1 is pressed'
        client.publish(topic, message)
        print(message)

    sensor1.irq(trigger=machine.Pin.IRQ_RISING, handler=press1)


* `UMQTT Client API  <https://pypi.org/project/micropython-umqtt.simple/>`_



.. https://www.tomshardware.com/how-to/send-and-receive-data-raspberry-pi-pico-w-mqtt