.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_iot_sunfounder_controller_plant:

8.9 在 @SunFounder Controller 中监测植物
================================================

通过本项目，你将学习如何使用 Sunfounder Controller APP 构建一个植物浇水系统。

在 APP 中，你可以查看当前环境的温度和湿度，以及盆栽植物的水位。要给植物浇水，你也可以点击 APP 上的按钮。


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
        - |link_dht22_buy|
    *   - 6
        - :ref:`cpn_water_level`
        - 1
        - 
    *   - 7
        - :ref:`cpn_ta6586`
        - 1
        - 
    *   - 8
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 9
        - 电池盒
        - 1
        -  
    *   - 10
        - :ref:`cpn_pump`
        - 1
        -  

**步骤**

.. note::
    建议你先完成上一个项目 :ref:`py_iot_sunfounder_controller`，这将有助于你掌握 SunFounder Controller 的基本用法。

#. 搭建电路。

    .. image:: img/wiring/10.sc_2_bb.png

#. 创建一个新控制器，添加以下控件并修改它们的名称。

    .. image:: img/10_plant2.jpg
        :width: 800

#. 打开 ``pico-2w-kit-main/micropython/iot`` 路径下的 ``10_plant_monitor.py``。点击 **Run current script** 按钮或按 F5 运行。连接成功后，你将看到 Pico 2 W 的 IP。

    .. image:: img/10_plant_monitor.png


#. 回到 SunFounder APP，连接 PicoW 后点击 Run。在 APP 上，你将能看到环境的温度和湿度，以及盆栽植物的水位。如果你觉得它缺水，可以点击按钮为盆栽植物浇水五秒。

    .. image:: img/10_plant2.jpg
        :width: 800

#. 如果你希望此脚本能够开机自动运行，可以将其保存为 ``main.py`` 到 Raspberry Pi Pico 2 W 中。

**工作原理**

本项目的工作原理与 :ref:`py_iot_sunfounder_controller` 基本相同。

此外，本项目还使用了 DHT11、水泵和水位模块，这些器件的使用详情可在 :ref:`py_dht11`、:ref:`py_pump`、:ref:`py_water` 中查看。