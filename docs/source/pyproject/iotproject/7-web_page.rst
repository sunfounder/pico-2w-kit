.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_web_server:

8.7 搭建 Web 服务器
====================================


在本文中，你将学习如何把 Pico 2 W 变成一个 Web 服务器，让你可以从浏览器操作电路并获取传感器读数。

|setup_web|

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
        - 4（1-330Ω，2-220Ω，1-10KΩ）
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_rgb`
        - 1
        - |link_rgb_led_buy|
    *   - 7
        - :ref:`cpn_thermistor`
        - 1
        - |link_thermistor_buy|
    *   - 8
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 9
        - 电池盒
        - 1
        -  

**2. 搭建电路**

    .. warning:: 
        
        确保锂电池充电模块按图示连接正确。否则很可能发生短路，损坏电池盒和电路。

.. image:: img/wiring/7.web_page_bb.png
    :width: 800


**3. 运行代码**

    .. note::

        运行代码前，你需要确保 Pico 2 W 中有 ``do_connect.py`` 和 ``secrets.py`` 脚本，如果没有请参考 :ref:`py_iot_access` 创建。

#. 打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``7_web_page.py`` 文件。
#. 点击 **Run current script** 按钮或按 F5 运行。连接成功后，你将看到 Pico 2 W 的 IP。

    .. image:: img/7_web_server.png

#. 在浏览器中输入 Pico 2 W 的 IP 地址，即可访问为本项目构建的网页。点击任意按钮可改变 RGB LED 的颜色，并刷新温度和湿度。

    .. image:: img/web-1.png
        :width: 500

#. 如果你希望此脚本能够开机自动运行，可以将其保存为 ``main.py`` 到 Raspberry Pi Pico 2 W 中。

**工作原理**

本项目需要网络连接，请使用 :ref:`py_iot_access` 中的方法连接到网络。

.. code-block:: python

    from secrets import *
    from do_connect import *
    
from do_connect import \*：这条语句导入 `do_connect()` 函数，其中包含使用 `network` 模块连接 Wi-Fi 的逻辑。调用 `do_connect()` 函数后，它会连接到 `secrets.py` 中指定的 Wi-Fi 网络。如果连接失败，会抛出异常；如果成功，则继续执行下一步。

from secrets import \*：`secrets.py` 文件通常是一个单独的文件，用于存放 Wi-Fi SSID、密码以及其他敏感信息（例如 API Key）。这样可以避免将敏感信息直接嵌入主代码文件中。

你访问的网页实际上托管在某个服务器上，当我们访问时，服务器上的 socket 会把网页发送给我们。socket 是服务器监听想要连接它的客户端的方式。

在本项目中，Pico 2 W 就是你的服务器，你的电脑通过浏览器访问托管在 Pico 2 W 上的网页。

首先我们创建一个 socket，它需要一个 IP 地址和一个 |link_port|。网络连接以及获取 IP 的方法在 :ref:`py_iot_access` 中介绍。至于端口，我们使用 80。设置好 socket 后，将其返回并用于下一步。

`socket 库 - Python 文档 <https://docs.python.org/3/library/socket.html>`_ 

.. code-block:: python

    import socket

    def open_socket(ip):
        # Open a socket
        address = (ip, 80)
        connection = socket.socket()
        connection.bind(address)
        connection.listen(1)
        print(connection)
        return(connection)

然后，设置你的 Web 服务，这里会用到前面设置的 socket。下面的代码将使你的 Pico 2 W 能够接收来自浏览器的访问请求。

.. code-block:: python

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            client.close()

接下来，你需要一个 html 页面发送给访问者。本例将简单的 html 页面以字符串的形式存储在变量 ``html`` 中。

.. note:: 
    如果你希望自己编写 html，可以在 |link_html| 获得帮助。

.. code-block:: python

    def webpage(value):
        html = f"""
                <!DOCTYPE html>
                <html>
                <body>
                <form action="./red">
                <input type="submit" value="red " />
                </form>
                <form action="./green">
                <input type="submit" value="green" />
                </form>
                <form action="./blue">
                <input type="submit" value="blue" />
                </form>
                <form action="./off">
                <input type="submit" value="off" />
                </form>
                <p>Temperature is {value} degrees Celsius</p>
                </body>
                </html>
                """
        return html

向访问者发送 html 页面。

.. code-block:: python
    :emphasize-lines: 5,6

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            html=webpage(0)
            client.send(html)
            client.close()


把上面的部分组合起来，即可通过浏览器访问该页面。如果想看效果，请用 thonny 运行下面的代码。

.. code-block:: python

    import machine
    import socket

    from secrets import *
    from do_connect import *

    def webpage(value):
        html = f"""
                <!DOCTYPE html>
                <html>
                <body>
                <form action="./red">
                <input type="submit" value="red " />
                </form>
                <form action="./green">
                <input type="submit" value="green" />
                </form>
                <form action="./blue">
                <input type="submit" value="blue" />
                </form>
                <form action="./off">
                <input type="submit" value="off" />
                </form>
                <p>Temperature is {value} degrees Celsius</p>
                </body>
                </html>
                """
        return html

    def open_socket(ip):
        # Open a socket
        address = (ip, 80)
        connection = socket.socket()
        connection.bind(address)
        connection.listen(1)
        print(connection)
        return(connection)

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            html=webpage(0)
            client.send(html)
            client.close()

    try:
        ip=do_connect()
        if ip is not None:
            connection=open_socket(ip)
            serve(connection)
    except KeyboardInterrupt:
        machine.reset()



运行上面的代码后，你会发现它只显示一个网页，既不能控制 RGB LED，也不显示传感器读数。Web 服务还需要进一步完善。

我们首先需要知道的是，当浏览器访问网页时，服务器收到了什么信息。因此，稍微修改 ``serve()`` 以打印 ``request``。

.. code-block:: python
    :emphasize-lines: 5,6

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            request = str(request)
            print(request)  
            html=webpage(0)
            client.send(html)
            client.close()

重新运行脚本，当我们在网页上按下按键时，Shell 将打印以下消息。

.. code-block:: 

    b'GET /red? HTTP/1.1\r\nHost: 192.168.18.162\r\nConnection: keep-alive.......q=0.5\r\n\r\n'
    b'GET /favicon.ico HTTP/1.1\r\nHost: 192.168.18.162\r\nConnection: keep-alive.......q=0.5\r\n\r\n'
    b'GET /blue? HTTP/1.1\r\nHost: 192.168.18.162\r\nConnection: keep-alive.......q=0.5\r\n\r\n'
    b'GET /favicon.ico HTTP/1.1\r\nHost: 192.168.18.162\r\nConnection: keep-alive.......q=0.5\r\n\r\n'

它们太长了，根本读不过来！！！

但我们真正需要的只是 ``/red?``、``/blue?`` 前面的那一小段信息。它告诉我们按下了哪个按键。因此我们对 ``serve()`` 做了一点改进，以提取按键信息。

.. code-block:: python
    :emphasize-lines: 6,7,8,9

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            request = str(request)
            try:
                request = request.split()[1]
            except IndexError:
                pass
            print(request)  
            html=webpage(0)
            client.send(html)
            client.close()

重新运行程序，当我们在网页上按下按键时，Shell 将打印以下消息。

.. code-block:: 

    /red?
    /favicon.ico
    /blue?
    /favicon.ico
    /off?
    /favicon.ico

然后，我们只需根据 ``request`` 的值改变 RGB LED 的颜色。

.. code-block:: python

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            request = str(request)
            try:
                request = request.split()[1]
            except IndexError:
                pass
            
            print(request)
            
            if request == '/off?':
                red.low()
                green.low()
                blue.low()
            elif request == '/red?':
                red.high()
                green.low()
                blue.low()
            elif request == '/green?':
                red.low()
                green.high()
                blue.low()
            elif request == '/blue?':
                red.low()
                green.low()
                blue.high()
 
            html=webpage(0)
            client.send(html)
            client.close()

最后一件事是在网页上显示热敏电阻的值（热敏电阻的使用详见 :ref:`py_temp`）。这部分实际上是通过修改 html 上的文字来实现的。我们在 ``webpage(value)`` 函数中设置参数，只需改变传入的参数就能改变网页上显示的数字。

.. code-block:: python
    :emphasize-lines: 30,31

    def serve(connection):
        while True:
            client = connection.accept()[0]
            request = client.recv(1024)
            request = str(request)
            try:
                request = request.split()[1]
            except IndexError:
                pass
            
            #print(request)
            
            if request == '/off?':
                red.low()
                green.low()
                blue.low()
            elif request == '/red?':
                red.high()
                green.low()
                blue.low()
            elif request == '/green?':
                red.low()
                green.high()
                blue.low()
            elif request == '/blue?':
                red.low()
                green.low()
                blue.high()

            value='%.2f'%temperature()    
            html=webpage(value)
            client.send(html)
            client.close()





.. https://projects.raspberrypi.org/en/projects/get-started-pico-w/3