.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_cheerlights:

8.2 关注 @CheerLights
=======================================

这是一个浪漫的项目，加入 |link_cheerlights| LED 变色社区，让世界各地的 LED 同时变色。

你可以把它放在办公室的角落，提醒自己并不孤单。

你可以发推 @cheerlights 并在推文中写上颜色名称。这样世界各地的 LED 都会变成你指定的颜色。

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
        - :ref:`cpn_ws2812`
        - 1
        - |link_ws2812_buy|
    *   - 6
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 7
        - 电池盒
        - 1
        -  
 

**步骤**

#. 搭建电路。

    这里使用的锂电池充电模块会为你的电路供电，这样你就可以拔掉 USB 线，把项目带到别处玩！

    .. warning:: 
        
        确保锂电池充电模块按图示连接正确。否则很可能发生短路，损坏电池盒和电路。

    .. image:: img/wiring/2.cheerlights_bb.png
        :width: 800



#. 将路径切换到之前下载 `代码包 <https://github.com/sunfounder/pico-2w-kit/archive/refs/heads/main.zip>`_ 的文件夹，并打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``8.2_cheer_light.py`` 文件。

#. 要运行脚本，点击 **Run current script** 按钮或按 F5，然后你会在 Shell 中看到连接成功的提示、IP 以及颜色（0xff0000 为红色）。
    .. note::

        运行代码之前，你需要在 Pico 2 W 中创建 ``do_connect.py`` 和 ``secrets.py`` 脚本，请参考 :ref:`py_iot_access` 创建它们。

    .. image:: img/2_cheerlight1.png


#. 控制全球 @CheerLights 设备

   - 加入 |link_discord_server|，使用 CheerLights 机器人设置颜色。只需在 **CheerLights Discord Server** 的任意频道中输入 ``/cheerlights`` 即可激活机器人。

   .. image:: img/05_iot_cheerlights_1.png

   - 按照机器人给出的说明设置颜色。这样就可以控制全球的 CheerLights 设备。

   .. image:: img/05_iot_cheerlights_2.png
    
5. 脚本运行后，WS2812 RGB 灯带会显示一种颜色，有时颜色会发生变化。

6. 如果想让这个脚本开机自启，需要把它以 ``main.py`` 为名保存到 Raspberry Pi Pico 2 W，如下所示。

    * 停止脚本运行，然后点击 **File** -> **Save as**。

        .. image:: img/2_cheerlight2.png

    * 在弹出的窗口中选择 **Raspberry Pi Pico**。

        .. image:: img/2_cheerlight3.png

    * 将文件名设为 ``main.py``。如果 Pico 2 W 上已存在同名文件，会出现提示。

        .. image:: img/2_cheerlight4.png
    
    * 现在你可以拔掉 USB 线，用锂电池充电模块为 Raspberry Pi Pico 2 W 供电。把它放在角落，它就会自动工作。


**工作原理**

本项目需要网络连接，使用 `network` 模块连接网络。你可以参考 :ref:`py_iot_access` 了解如何使用 network 模块。

.. code-block:: python

    from secrets import *
    from do_connect import *
    do_connect()

from do_connect import \*：这条语句导入 `do_connect()` 函数，其中包含使用 `network` 模块连接 Wi-Fi 的逻辑。调用 `do_connect()` 函数后，它会连接到 `secrets.py` 中指定的 Wi-Fi 网络。如果连接失败，会抛出异常；如果成功，则继续执行下一步。

from secrets import \*：`secrets.py` 文件通常是一个单独的文件，用于存放 Wi-Fi SSID、密码以及其他敏感信息（例如 API Key）。这样可以避免将敏感信息直接嵌入主代码文件中。

设置 WS2812 RGB 灯带，其使用详情请参考 :ref:`py_neopixel`。

.. code-block:: python

    import machine
    from ws2812 import WS2812
    ws = WS2812(machine.Pin(18), 8)

现在，我们需要一种方法来获取 @CheerLights 的颜色。有一个后端系统会接收来自 Twitter 的颜色变化，并以 JSON 格式将其发布到 http://api.thingspeak.com/channels/1417/field/2/last.json 这个 URL 上。

如果你直接在浏览器中打开这个 URL，就会看到类似下面的内容。我们需要的只是 ``field2`` 数据，它是一个十六进制颜色编码字符串。

.. code-block:: 

    {"created_at":"2022-08-16T06:12:44Z","entry_id":870488,"field2":"#ff00ff"}

我们需要使用 ``urequests`` 模块来获取这些数据，并使用 ``json`` 模块把这个字符串转换成 python 字典。下面的代码从 URL 获取最新的 @CheerLights 颜色，并返回一个可供 WS2812 使用的颜色值。

.. code-block:: python

    def get_colour():
        url = "http://api.thingspeak.com/channels/1417/field/2/last.json"
        try:
            r = urequests.get(url)
            if r.status_code > 199 and r.status_code < 300:
                cheerlights = json.loads(r.content.decode('utf-8'))
                print(cheerlights['field2'])
                colour = int('0x'+cheerlights['field2'][1:7])#Convert from String to Integer
                r.close()
                return colour
            else:
                return None
        except Exception as e:
            print(e)
            return None

最后，使用循环让 ws2812 每 5 秒工作一次。

.. code-block:: python

    while True:
        colour = get_colour()
        if colour is not None:
            ws.write_all(colour)
        time.sleep(5)

