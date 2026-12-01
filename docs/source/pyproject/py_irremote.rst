.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_irremote:


6.4 使用红外遥控器
==========================================================

在本课中，我们将学习如何在 Raspberry Pi Pico 2 W 上使用 **红外（IR）遥控器** 和 **红外接收模块**。这样我们就能接收并解码红外遥控器发出的信号，从而实现无线控制项目。

* :ref:`cpn_ir_receiver`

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
        - :ref:`cpn_ir_receiver`
        - 1
        - |link_receiver_buy|

**了解红外通信**

红外通信是通过红外光无线传输数据的方式。电视机、DVD 播放器等常见的家用设备都使用红外遥控器进行操作。

* **红外发射器（遥控器）**：按下按键时发出经过调制的红外光。
* **红外接收模块：** 检测调制后的红外光，并将其转换为可解码的电信号。

**原理图**

|sch_irrecv|

**接线**


|wiring_irrecv|


**编写代码**

让我们编写一个 MicroPython 脚本，接收并解码遥控器发出的红外信号。

.. note::

    * 打开 ``pico-2w-kit-main/micropython`` 中的 ``6.4_ir_remote_control.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里需要使用 ``ir_rx`` 文件夹中的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python

    import time
    from machine import Pin
    from ir_rx.nec import NEC_8  # Adjust based on your remote's protocol
    from ir_rx.print_error import print_error

    # Initialize the IR receiver pin
    ir_pin = Pin(17, Pin.IN)

    # Callback function to handle received data
    def ir_callback(data, addr, ctrl):
        if data < 0:  # Repeat code or error
            pass
        else:
            key = decode_key(data)
            print("Received Key:", key)

    # Function to decode the received data into key presses
    def decode_key(data):
        key_codes = {
            0x45: "POWER",
            0x46: "MODE",
            0x47: "MUTE",
            0x44: "PLAY/PAUSE",
            0x40: "BACKWARD",
            0x43: "FORWARD",
            0x07: "EQ",
            0x15: "-",
            0x09: "+",
            0xD: "U/SD",
            0x16: "0",
            0x19: "cycle",
            0xC: "1",
            0x5E: "3",
            0x18: "2",
            0x8: "4",
            0x1C: "5",
            0x5A: "6",
            0x42: "7",
            0x52: "8",
            0x4A: "9",
            0x0: "ERROR",
            # Add more key codes based on your remote
        }
        return key_codes.get(data, "UNKNOWN")

    # Instantiate the IR receiver
    ir = NEC_8(ir_pin, ir_callback)
    ir.error_function(print_error)  # Optional: to print errors

    try:
        while True:
            time.sleep(1)  # Keep the main thread alive
    except KeyboardInterrupt:
        ir.close()
        print("Program terminated")

运行这段代码并按下红外遥控器上的按键时，Thonny Shell（或其他串口监视器）会显示你所按键的名称。例如，按下遥控器上的“PLAY”按钮，Shell 会显示“Received Key: PLAY”。

**代码解析**

#. 导入模块：

   * ``ir_rx.nec.NEC_8``：用于 8 位地址的 NEC 协议解码器。
   * ``print_error``：用于打印错误消息的函数。

   .. code-block:: python

        import time
        from machine import Pin
        from ir_rx.nec import NEC_8
        from ir_rx.print_error import print_error

#. 初始化红外接收引脚：

   .. code-block:: python

        ir_pin = Pin(17, Pin.IN)

#. 定义回调函数：

   收到数据时该函数会被自动调用。data 参数包含按键编码。

   .. code-block:: python

        def ir_callback(data, addr, ctrl):
            if data < 0:
                pass  # Ignore repeat codes
            else:
                key = decode_key(data)
                print("Received Key:", key)

#. 解码按键函数：

   将收到的按键编码映射为易读的标签。

   .. code-block:: python

        def decode_key(data):
            key_codes = {
            0x45: "POWER",
            0x46: "MODE",
            0x47: "MUTE",
            0x44: "PLAY/PAUSE",
            0x40: "BACKWARD",
            0x43: "FORWARD",
            0x07: "EQ",
            0x15: "-",
            0x09: "+",
            0xD: "U/SD",
            0x16: "0",
            0x19: "cycle",
            0xC: "1",
            0x5E: "3",
            0x18: "2",
            0x8: "4",
            0x1C: "5",
            0x5A: "6",
            0x42: "7",
            0x52: "8",
            0x4A: "9",
            0x0: "ERROR",
            # Add more key codes based on your remote
            }
            return key_codes.get(data, "UNKNOWN")

#. 实例化红外接收器：

   使用回调函数设置红外接收器。

   .. code-block:: python

        ir = NEC_8(ir_pin, ir_callback)
        ir.error_function(print_error)


#. 主循环：

   让程序持续运行以监听红外信号，并优雅地处理程序终止。

   .. code-block:: python

        try:
            while True:
                time.sleep(1)
        except KeyboardInterrupt:
            ir.close()
            print("Program terminated")

**应用**

* **无线控制项目**：使用红外遥控器控制 LED、电机或其他外设。
* **制作通用遥控解码器**：扩展代码以处理多种协议或多个遥控器。

**小结**

在本课中，你已学会如何在 Raspberry Pi Pico 2 W 上使用红外接收器解码红外遥控器的信号。这让你可以使用常见的家用遥控器为项目添加无线控制。

* `回调函数 - 维基百科 <https://en.wikipedia.org/wiki/Callback_(computer_programming)>`_

