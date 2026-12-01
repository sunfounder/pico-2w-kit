.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_mpr121:

4.3 电极键盘
================================

本课中，我们将学习如何使用 **MPR121 电容式触摸传感器** 配合 Raspberry Pi Pico 2 W 制作触摸键盘。MPR121 可检测最多 12 个电极上的触摸输入，这些电极可以连接到导线、铝箔，甚至香蕉等导电物体上！

* :ref:`cpn_mpr121`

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
        - :ref:`cpn_mpr121`
        - 1
        - 

**认识 MPR121 传感器**

**MPR121** 是一款通过 I2C 接口通信的电容式触摸传感器控制器，最多可处理 12 路触摸输入，非常适合制作具有多个触摸点的互动项目。

MPR121 传感器会检测其电极上电容的变化。当你触摸某个电极时，电容发生变化，传感器便会记录到一次触摸。传感器通过 I2C 将该信息传送给 Raspberry Pi Pico 2 W。

**原理图**

|sch_mpr121_ar|


**接线**

|wiring_mpr121_ar|

* 将导线或导电材料连接到 MPR121 上的电极引脚（标注为 **E0** 至 **E11**）。
* 可以把导线的另一端接到导电物体上，如水果、铝箔造型或触摸板。

**接线图**

* 将导线或导电材料连接到 MPR121 上的电极引脚（标注为 **E0** 至 **E11**）。
* 可以把导线的另一端接到导电物体上，如水果、铝箔造型或触摸板。

**编写代码**

下面我们编写一个 MicroPython 程序，检测电极上的触摸输入，并打印出哪些电极被触摸。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``4.3_electrode_keyboard.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里需要使用名为 ``mpr121.py`` 的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python
    
    from mpr121 import MPR121
    from machine import Pin, I2C
    import utime

    i2c = I2C(0, sda=Pin(4), scl=Pin(5))
    mpr = MPR121(i2c)

    # check all keys
    while True:
        value = mpr.get_all_states()
        if len(value) != 0:
            print(value)
        utime.sleep_ms(100)

运行程序后，触摸已连接的电极或导电物体。观察 Thonny Shell 中打印的输出，你应该会看到提示哪些电极正被触摸的信息。

**代码解析**

#. 导入模块：

   * ``machine``：提供对硬件相关功能的访问。
   * ``mpr121``：用于与 MPR121 传感器通信的库。
   * ``utime``：包含用于延时的与时间相关的函数。

#. 初始化 I2C 通信：


   * ``i2c = I2C(0, sda=Pin(4), scl=Pin(5))``：使用 GP4（SDA）和 GP5（SCL）在 I2C0 总线上建立 I2C 通信。

#. 创建 MPR121 对象：

   * ``mpr = MPR121(i2c)``：使用已建立的 I2C 通信初始化 MPR121 传感器。

#. 检测触摸输入的主循环：

   * ``get_all_states()``：返回当前被触摸的电极编号列表。
   * 如果有电极被触摸，就打印出它们的编号。
   * 循环持续运行，每次间隔 100 毫秒的短暂延时。

   .. code-block:: python

        while True:
            value = mpr.get_all_states()
            if len(value) != 0:
                print(value)
            time.sleep_ms(100)

**扩展电极**

你可以将电极连接到各种导电材料，让项目更丰富：

* **水果**：将杜邦线接到香蕉、苹果或其他水果上，把它们变成触摸输入。
* **锡箔造型**：用铝箔剪出各种形状，再把它们接到电极上。
* **导电涂料**：用导电墨水或导电涂料绘制图案。

.. note::
    
    如果更换了电极（例如连接了不同材料），可能需要复位传感器以重新校准基准值。

**拓展实验**

* 检测特定电极：

  如果你想监测某个特定电极，可以使用 ``is_touched(pin)`` 方法：如果指定的电极（引脚）正被触摸，它返回 True，否则返回 False。

  .. code-block:: python
  
        from mpr121 import MPR121
        from machine import Pin, I2C
        import utime

        i2c = I2C(0, sda=Pin(4), scl=Pin(5))
        mpr = MPR121(i2c)

        # check all keys
        while True:
          if mpr.is_touched(0):
              print("Electrode 0 is touched!")
          utime.sleep(0.1)


* **制作乐器**：将每个电极映射到一个音符，触摸时播放声音。
* **互动艺术**：使用导电漆创作对触摸敏感的艺术作品。
* **游戏控制器**：为游戏设计自定义的触摸控制。

**小结**

本课你学习了如何将 MPR121 电容式触摸传感器与 Raspberry Pi Pico 2 W 配合，制作触摸敏感的电极键盘。这为以创意方式响应触摸输入的交互式项目打开了更多可能。


