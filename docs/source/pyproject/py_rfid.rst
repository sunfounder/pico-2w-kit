.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_rfid:


6.5 连接 RFID
===========================================

本课中，我们将探索如何将 **射频识别（RFID）** 技术用于 Raspberry Pi Pico 2 W。RFID 允许读写器与标签之间进行无线通信，可用于识别、认证和数据存储。

* :ref:`cpn_mfrc522`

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
        - :ref:`cpn_mfrc522`
        - 1
        - |link_rfid_buy|

**了解 RFID**

RFID 技术利用电磁场自动识别和跟踪附着在物体上的标签。标签内包含以电子方式存储的信息，可以在一定距离外读取，无需直视。

* **RFID 读写器（MFRC522）：** 一种发射无线电波与 RFID 标签通信的设备。
* **RFID 标签：** 一种小型物体，例如卡片或钥匙扣，内含微芯片和天线。它可以是无源的（不带电池），也可以是有源的（由电池供电）。

**原理图**

|sch_rfid|

**接线**

|wiring_rfid|

**编写代码**

我们将编写两个独立的脚本：

.. note::

    这里需要使用 ``mfrc522`` 文件夹中的库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

1. 向 RFID 标签写入数据：

   * ``mfrc522`` 库中的 ``SimpleMFRC522`` 类简化了与 RFID 读写器的交互。
   * 使用指定的 SPI 引脚初始化读写器。
   * 提示用户输入要写入的数据。
   * 提示用户把标签靠近读写器。
   * 使用 ``reader.write(data)`` 把数据写入标签。

   .. note::

       打开 ``pico-2w-kit-main/micropython`` 中的 ``6.5_rfid_write.py`` 文件，或把这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。

   .. code-block:: python

        from mfrc522 import SimpleMFRC522
        from machine import Pin, SPI

        # Initialize the RFID reader
        reader = SimpleMFRC522(spi_id=0, sck=18, mosi=19, miso=16, cs=17, rst=9)

        def write_to_tag():
            try:
                data = input("Enter data to write to the tag: ")
                print("Place your tag near the reader...")
                reader.write(data)
                print("Data written successfully!")
            finally:
                pass  # Cleanup actions if necessary

        write_to_tag()

   运行后会发生以下情况：
   
   * 程序显示：
   
     .. code-block::
   
       Enter data to write to the tag:"
   
   * 你输入想写入 RFID 标签的文本并按回车。
   * 程序接着显示：
   
     .. code-block::
       
       Place your tag near the reader...
   
   * 你把 RFID 标签靠近读写模块。
   * 数据写入成功后，会显示：
   
     .. code-block::
   
       Data written successfully!

2. 从 RFID 标签读取数据：

   * 提示用户把标签靠近读写器。
   * 使用 ``reader.read()`` 读取标签的 ID 和已存储的文本。
   * 打印标签的 ID 以及从标签读到的数据。

   .. note::

       打开 ``pico-2w-kit-main/micropython`` 中的 ``6.5_rfid_read.py`` 文件，或把这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。


   .. code-block:: python
   
       from mfrc522 import SimpleMFRC522
       from machine import Pin, SPI
   
       # Initialize the RFID reader
       reader = SimpleMFRC522(spi_id=0, sck=18, mosi=19, miso=16, cs=17, rst=9)
   
       def read_from_tag():
           try:
               print("Place your tag near the reader...")
               id, text = reader.read()
               print("Tag ID: {}".format(id))
               print("Data: {}".format(text.strip()))
           finally:
               pass  # Cleanup actions if necessary
   
       read_from_tag()
   
   运行后，程序会打印消息 "Place your tag near the reader..."。你需要把 RFID 标签靠近 MFRC522 读写模块，随后程序会把读取到的信息打印到控制台。输出大致如下：
   
   .. code-block:: 
   
       Tag ID: 1234567890
       Data: Your stored message

**代码解析**

* **RFID 通信**：MFRC522 模块通过无线电波与 RFID 标签通信。当标签进入有效范围时，读写器可以读写标签存储器中的数据。
* **SPI 接口**：该模块通过 SPI 协议与 Pico 通信，可实现快速的数据传输。
* **数据存储**：RFID 标签的存储容量有限，适合存储 ID 或简短文本这样的小量数据。

**应用**

* **门禁系统**：把 RFID 标签当作钥匙，用来开门或解锁设备。
* **库存管理**：给仓库或商店中的物品贴上 RFID 标签，以此来跟踪它们。
* **考勤系统**：通过扫描分配给个人的 RFID 标签来记录考勤。

**拓展实验**

* **多个标签**：尝试向多个标签写入不同的数据，再把它们读回来。
* **安全措施**：实现基础的认证，防止未经授权的访问。
* **数据格式**：存储 JSON 或 CSV 等结构化数据，用于更复杂的应用。

**小结**

在本课中，你学会了如何把 RFID 读写器与 Raspberry Pi Pico 2 W 连接，从而读写 RFID 标签中的数据。这项技术为身份识别、追踪和自动化领域的众多应用带来了可能。

