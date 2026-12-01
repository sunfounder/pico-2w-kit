.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_sunfounder_controller:

8.8 在 @SunFounder Controller 中操作
========================================

在本项目中，你将学习如何使用 Sunfounder Controller APP 构建一个远程项目。在局域网环境中，你可以用手机/平板控制你的 Pico 2 W 电路。如果你想用 Pico 2 W 构建一个简单的机器人，你会发现这个 APP 非常有用。

这里，我们将使用 APP 上的滑块控制舵机角度，并用 APP 上的仪表显示超声波检测到的距离。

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
        - :ref:`cpn_servo`
        - 1
        - |link_servo_buy|
    *   - 6
        - :ref:`cpn_ultrasonic`
        - 1
        - |link_ultrasonic_buy|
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

.. image:: img/wiring/9.sc_bb.png
    :width: 800


**3. 设置 SunFounder Controller**

1. 从 **APP Store(iOS)** 或 **Google Play(Android)** 安装 `SunFounder Controller APP <https://docs.sunfounder.com/projects/sf-controller/en/latest/>`_。

2. 打开 APP，点击主页上的 **+** 按钮创建一个控制器。

    .. image:: img/sc-a-2.jpg
        :width: 800

3. 这里我们选择 **Blank** 和 **Dual Stick**。

    .. image:: img/sc-a-3.jpg
        :width: 800

4. 现在我们得到一个空白的控制器。

    .. image:: img/sc-a-4.jpg
        :width: 800

5. 点击 **H** 区域并添加一个 **Slider** 控件。

    .. image:: img/sc-a-5.jpg
        :width: 800

6. 点击控件上的齿轮打开设置窗口。

    .. image:: img/sc-a-6.png
        :width: 300

7. 将 Maximum 设为 180，Minimum 设为 0，然后点击 **Confirm**。

    .. image:: img/sc-a-7.jpg
        :width: 800

8. 点击 L 区域并添加一个 Gauge 控件。

    .. image:: img/sc-a-8.jpg
        :width: 800

9. 点击 Gauge 的齿轮，打开设置窗口，将 Maximum 设为 100，Minimum 设为 0，单位设为 cm。

    .. image:: img/sc-a-9.jpg
        :width: 800

10. 完成控件设置后，点击 Save。

    .. image:: img/sc-a-10.png
        :width: 300



**4. 运行代码**

.. note:: 
    如果你的 Pico 2 W 现在使用 Anvil 固件，那么你需要 :ref:`install_micropython_on_pico`。


1. 将 ``pico-2w-kit-main/micropython/libs`` 路径下的 ``ws.py`` 和 ``websocket_helper.py`` 上传到 Raspberry Pi Pico 2 W。

    .. image:: img/9_sc3.png

2. 双击 ``ws.py`` 脚本，填入你 WiFi 的 ``SSID`` 和 ``PASSWORD``。

    .. image:: img/9_sc1.png

3. 打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``9_sunfounder_controller.py``。点击 **Run current script** 按钮或按 F5 运行。连接成功后，你将看到 Pico 2 W 的 IP。

    .. image:: img/9_sc2.png

    .. note::
        如果你希望此脚本能够开机自动运行，可以将其保存为 ``main.py`` 到 Raspberry Pi Pico 2 W 中。

4. 回到 SunFounder Controller APP，点击 **Connect** 按钮。

    .. image:: img/sc-c-4.jpg
        :width: 300

5. 如果检测到 PicoW，直接点击它即可连接。

    .. image:: img/sc-c-5.jpg
        :width: 300

6. 如果它没有自动搜索到，你也可以手动输入 IP 进行连接。

    .. image:: img/sc-c-6.png
        :width: 800

7. 点击 Run 按钮后，滑动 H 区域的滑块，舵机就会调整角度。如果你的手在超声波传感器 100cm 范围内，L 区域的仪表就会显示距离。

    .. image:: img/sc-c-8.jpg
        :width: 300

**工作原理**


``ws.py`` 库中的 ``WS_Server`` 类实现了与 APP 的通信。下面是实现其基本功能的框架。

.. code-block:: python

    from ws import WS_Server
    import json
    import time

    ws = WS_Server(8765) # init websocket 

    def main():
        ws.start()
        while True:
            status,result=ws.transfer()
            time.sleep_ms(100)

    try:
        main()
    finally:
        ws.stop()


首先，我们需要创建一个 ``WS_Server`` 对象。

.. code-block:: python

    ws = WS_Server(8765) 

启动它。

.. code-block:: python

    ws.start()


接下来，使用 ``while True`` 循环在 Pico 2 W 与 SunFounder Controller APP 之间进行数据传输。

.. code-block:: python

    while True:
        #  websocket transfer data
        status,result = ws.transfer()

        # the status of transfer data
        print(status)

        # the data you recv
        print(result)

        # the data you send
        print(ws.send_dict)

        
        time.sleep_ms(100)

如果无法从 SunFounder Controller APP 获取数据，``status`` 为 ``False``。

而 ``result`` 是 Pico 2 W 从 SunFounder Controller APP 获取的数据。将其打印出来，你会看到类似下面的内容。这是所有控件区域的值。

.. code-block:: 

    {'C': None, 'B': None, 'M': None,,,,, 'A': None, 'R': None}

如本例所示，我们单独打印 H 区域的值，并用它们来操作电路。

.. code-block:: python

        status,result=ws.transfer()
        #print(result)
        if status == True:
            print(result['H'])


而 ``ws.send_dict`` 字典是 Pico 2 W 发送给 SunFounder Controller APP 的数据。它在 ``WS_Server`` 类中创建。当执行 ``ws.transfer()`` 时就会发送。

其消息如下所示。

.. code-block:: python

    {'Check': 'SunFounder Controller', 'Name': 'Pico2W', 'Type': 'Blank'}

这是一条空白消息，要把它对应到 SunFounder Controller APP 上的控件，我们需要为字典中相应的区域赋值。例如，将值 ``50`` 赋给 L 区域。

.. code-block:: python

        ws.send_dict['L'] = 50

数据如下所示：

.. code-block:: python

    {'L': 50, 'Type': 'Blank', 'Name': 'Pico2W', 'Check': 'SunFounder Controller'}


有关使用 SunFounder Controller 的更多详情，请参见 `SunFounder Controller APP <https://docs.sunfounder.com/projects/sf-controller/en/latest/>`_。