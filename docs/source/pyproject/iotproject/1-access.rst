.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_access:

8.1 接入网络
===========================

.. note::

    如果你是从其他 IoT 项目过来的，请从第 3 步开始，创建 ``do_connect.py`` 和 ``secrets.py``。

现在我们来看看它是如何连接 Wi-Fi 网络的。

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


1. 连接互联网
------------------------------------

只需五行 MicroPython 代码，我们的 Raspberry Pi Pico 2 W 就能愉快地连接到互联网。

这 5 行代码可以直接在 Shell 中运行，输入后按 ``Enter`` 键。或者参考下面的方法，新建一个 ``.py`` 文件来运行。

.. code-block:: python

    import network
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect("SSID","PASSWORD")
    print(wlan.isconnected())

#. 点击 Thonny 上的 **New** 按钮新建脚本，复制并粘贴上面的代码，把 ``SSID`` 和 ``PASSWORD`` 改成你自己的。

   .. image:: img/access1.png

#. 要运行脚本，点击 **Run current script** 按钮或按 F5。如果连接成功，会打印 ``true``。

   .. note::

       确保 Raspberry Pi Pico 2 W 已通过 USB 线连接到电脑，然后点击右下角，选择 MicroPython (Raspberry Pi Pico).COMXxx 作为解释器。

   .. image:: img/access2.png


2. 超时判断与显示 IP
-----------------------------------------------


考虑到有些网络状况较差，我们在代码中加入一些超时判断。

如果连接成功，复制并运行脚本后会显示 Pico 2 W 的 IP。

.. code-block:: python

    import network
    import time

    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect("SSID","PASSWORD")

    # Wait for connect or fail
    wait = 10
    while wait > 0:
        if wlan.status() < 0 or wlan.status() >= 3:
            break
        wait -= 1
        print('waiting for connection...')
        time.sleep(1)

    # Handle connection error
    if wlan.status() != 3:
        raise RuntimeError('wifi connection failed')
    else:
        print('connected')
        print('IP: ', wlan.ifconfig()[0])

.. image:: img/access3.png

* ``wlan.status()`` 函数：返回无线连接的当前状态，返回值如下表所示。


    .. list-table::
        :widths: 40 10 50

        * - 状态
          - 返回值
          - 说明
        * - STAT_IDLE
          - 0 
          - 无连接且无活动，
        * - STAT_CONNECTING
          - 1 
          - 正在连接，
        * - STAT_WRONG_PASSWORD
          - -3 
          - 密码错误导致失败，
        * - STAT_NO_AP_FOUND
          - -2 
          - 没有接入点响应导致失败，
        * - STAT_CONNECT_FAIL
          - -1 
          - 其他问题导致失败，
        * - STAT_GOT_IP
          - 3 
          - 连接成功。

* ``wlan.ifconfig()`` 函数：获取 IP 地址、子网掩码、网关和 DNS 服务器。直接调用时该方法会返回一个包含上述信息的 4 元组。这里我们只打印 IP 地址。

*  `class WLAN – MicroPython 文档 <https://docs.micropython.org/en/latest/library/network.WLAN.html>`_

.. _create_secrets:

3. 将私有信息保存到 ``secrets.py``
----------------------------------------------------------

分享 Pico 2 W 项目时，你肯定不想让别人看到你的 Wi-Fi 密码或 API key。为了安全起见，我们可以创建一个 ``secrets.py`` 文件来存放私有信息。

#. 把下面的代码复制到 Thonny 中的新脚本文件里。注意把 ``SSID`` 和 ``PASSWORD`` 改成你自己的。

    .. code-block:: python

        secrets = {
        'ssid': 'SSID',
        'password': 'PASSWORD',
        }

#. 点击 Save 按钮或按 ``Ctrl+S`` 后，在弹出的窗口中选择 Raspberry Pi Pico。

    .. image:: img/access4.png

#. 将文件名设为 ``secrets.py``。

    .. image:: img/access5.png

#. 现在你可以在 Raspberry Pi Pico 2 W 中看到这个脚本了。

    .. image:: img/access6.png

#. 在其他脚本中，可以像下面这样调用它。运行后会看到 Wi-Fi 连接成功。 ``secrets.py`` 文件是作为库导入的，所以不必担心信息泄露。

    .. code-block:: python
        :emphasize-lines: 3,7

        import network
        import time
        from secrets import secrets

        wlan = network.WLAN(network.STA_IF)
        wlan.active(True)
        wlan.connect(secrets['ssid'], secrets['password'])

        # Wait for connect or fail
        wait = 10
        while wait > 0:
            if wlan.status() < 0 or wlan.status() >= 3:
                break
            wait -= 1
            print('waiting for connection...')
            time.sleep(1)

        # Handle connection error
        if wlan.status() != 3:
            raise RuntimeError('wifi connection failed')
        else:
            print('connected')
            print('IP: ', wlan.ifconfig()[0])

    .. image:: img/access8.png

.. _do_connect:

4. 通过 ``do_connect.py`` 连接互联网
--------------------------------------------------------------

考虑到接下来的每个项目都需要网络连接，我们不妨新建一个 ``do_connect.py`` 文件，把相关函数写进去以便复用，这样可以大大精简复杂项目的代码。

#. 把下面的代码复制到新的脚本文件中，并以 ``do_connect.py`` 为名保存到 Raspberry Pi Pico。

    .. code-block:: python

        import network
        import time
        from secrets import *

        def do_connect(ssid=secrets['ssid'],psk=secrets['password']):
            wlan = network.WLAN(network.STA_IF)
            wlan.active(True)
            wlan.connect(ssid, psk)

            # Wait for connect or fail
            wait = 10
            while wait > 0:
                if wlan.status() < 0 or wlan.status() >= 3:
                    break
                wait -= 1
                print('waiting for connection...')
                time.sleep(1)

            # Handle connection error
            if wlan.status() != 3:
                raise RuntimeError('wifi connection failed')
            else:
                print('connected')
                ip=wlan.ifconfig()[0]
                print('network config: ', ip)
                return ip

    .. image:: img/access7.png

#. 在其他脚本中按下面的方式调用，就能让 Raspberry Pi Pico 2 W 连接到网络。

    .. code-block:: python

        from do_connect import *
        do_connect()


.. https://www.tomshardware.com/reviews/raspberry-pi-pico-w


