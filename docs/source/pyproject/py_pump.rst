.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_pump:

3.6 抽水
=======================


本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 和 **TA6586 电机驱动** 控制 **小型水泵**。小型离心泵可用于自动浇花系统或制作微型水景等项目。控制水泵与控制直流电机类似，原理相同。

它的动力部件是一台电动机，驱动方式与普通电机完全相同。

* :ref:`cpn_pump`
* :ref:`cpn_motor`
* :ref:`cpn_ta6586`
* :ref:`cpn_power_module`

**开始前的重要提示**

* **水泵安装**：把软管连接到水泵的出水口。通电前先将水泵浸入水中。
* **避免空转**：确保水泵始终浸在水中。空转会使其过热并损坏电机。
* **防止堵塞**：如果用这个水泵给植物浇水，请确保水中没有杂质，以免堵塞。
* **给水泵排气**：如果一开始不出水，可能是软管中藏有空气。你可能需要让水先流一遍，排出气泡。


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
        - :ref:`cpn_ta6586`
        - 1
        - 
    *   - 6
        - :ref:`cpn_lipo_charger`
        - 1
        -  
    *   - 7
        - 电池盒
        - 1
        -  
    *   - 8
        - :ref:`cpn_pump`
        - 1
        -  


**开始前的重要提示**

* **水泵安装**：把软管连接到水泵的出水口。通电前先将水泵浸入水中。
* **避免空转**：确保水泵始终浸在水中。空转会使其过热并损坏电机。
* **防止堵塞**：如果用这个水泵给植物浇水，请确保水中没有杂质，以免堵塞。
* **给水泵排气**：如果一开始不出水，可能是软管中藏有空气。你可能需要让水先流一遍，排出气泡。

**原理图**

|sch_pump|


**接线**

在这个电路中，你会看到按键连接到 RUN 引脚。这是因为电机工作时电流过大，可能导致 Pico 与电脑断开连接，此时需要按下按键（让 Pico 的 **RUN** 引脚接收到低电平）来复位。

|wiring_pump|

**代码**

.. note::

    * 打开路径 ``pico-2w-kit-main/micropython`` 下的 ``3.6_pumping.py`` 文件，或把这段代码复制到 Thonny 中，然后点击 "Run Current Script" 或直接按 F5 运行。

    * 别忘了点击右下角的 "MicroPython (Raspberry Pi Pico)" 解释器。

    * 详细教程请参考 :ref:`open_run_code_py`。


.. code-block:: python

    import machine
    import utime

    # Define the control pins connected to the TA6586
    motor1A = machine.Pin(14, machine.Pin.OUT)
    motor2A = machine.Pin(15, machine.Pin.OUT)

    # Start the pump by setting motor1A high and motor2A low
    while True:
        motor1A.high()
        motor2A.low()


运行代码后，水泵开始工作，你会同时看到水从软管中流出。

**代码解析**

#. 导入模块：

   * ``machine``：用于访问与硬件相关的函数。
   * ``utime``：用于延时的与时间相关的函数。

#. 初始化控制引脚：

   ``motor1A`` 和 ``motor2A`` 通过 TA6586 控制水泵。

   .. code-block:: python

      motor1A = machine.Pin(14, machine.Pin.OUT)
      motor2A = machine.Pin(15, machine.Pin.OUT)

#. 启动水泵：

   通过给 motor1A 高电平、给 motor2A 低电平，使水泵朝一个方向运转。

   .. code-block:: python

      motor1A.high()
      motor2A.low()



**故障排除提示**

* 水泵不启动：

  * 检查所有接线连接。
  * 确保水泵已浸入水中。

* Pico 无响应：

  * 如果 Pico 断开连接或程序停止，你可能需要复位它。
  * 把 RUN 引脚短暂连接到 GND 来完成复位。

* 停止脚本后水泵仍在运行：

  * 停止脚本后，GPIO 引脚会保持最后的状态不变。
  * 将 RUN 连接到 GND 复位 Pico，即可停止水泵。

  |wiring_run_reset|

**安全注意事项**

* 用电安全：

  * 同时操作水和电子器件时要格外小心。
  * 让 Pico 和其他电子元件远离水，以免损坏设备或造成伤害。

* 水泵保养：

  * 不要让水泵空转。
  * 如果使用可能含有颗粒的水，请定期清洗水泵。

**小结**

在本课中，你学会了用 Raspberry Pi Pico 2 W 和一个 TA6586 电机驱动模块控制小型水泵。这套装置可以作为自动浇花系统或微型喷泉等项目的基础。
