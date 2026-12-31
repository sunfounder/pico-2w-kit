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

    这里需要使用 ``mfrc522.py`` 库，请检查它是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

1. 向 RFID 标签写入个人数据：

   * 创建 ``MFRC522`` 对象并用 ``PCD_Init()`` 初始化。
   * 用 ``PICC_IsNewCardPresent()`` 等待标签，并用 ``PICC_ReadCardSerial()`` 选中标签。
   * 提示用户输入姓氏和名字。
   * 用 ``PCD_Authenticate()`` 认证后，通过 ``MIFARE_Write()`` 把姓氏写入 block 1 和 block 2，把名字写入 block 4。
   * 写完后用 ``MIFARE_Read()`` 读回这三个 block，以确认写入结果。

   .. note::

       打开 ``pico-2w-kit-main/micropython`` 中的 ``6.5_rfid_write.py`` 文件，或把这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。

   .. code-block:: python

        # Write personal data to a MIFARE card (MFRC522, MicroPython)
        # Ported from the Arduino example rfid_write_personal_data.ino (MFRC522 library)
        # Data layout:
        #   block 1 and 2 = Family name (32 bytes, padded with spaces)
        #   block 4       = First name  (16 bytes, padded with spaces)
        # Wiring (SPI0): SDA(CS)=GP17  SCK=GP18  MOSI=GP19  MISO=GP16  RST=GP9
        #                3.3V -> 3V3 (pin 36)  GND -> GND
        #
        # Run the script and type the names in the Thonny Shell (ASCII only), then
        # press Enter. Blocks 1/2/4 are read back and printed after writing.
        import time
        from machine import Pin, SPI
        from mfrc522 import MFRC522

        spi = SPI(0, baudrate=1000000, polarity=0, phase=0,
                  sck=Pin(18), mosi=Pin(19), miso=Pin(16))
        mfrc522 = MFRC522(spi, Pin(17, Pin.OUT, value=1), Pin(9, Pin.OUT, value=1))
        mfrc522.PCD_Init()
        print("Write personal data on a MIFARE PICC ")
        print("Version:", hex(mfrc522.PCD_GetVersion()))

        key = [0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]


        def wait_card():
            while True:
                if mfrc522.PICC_IsNewCardPresent():
                    if mfrc522.PICC_ReadCardSerial():
                        return True
                # A card that was halted by the previous operation ignores REQA;
                # use WUPA to wake it up again.
                st, atqa = mfrc522.PICC_WakeupA()
                if st == mfrc522.STATUS_OK:
                    if mfrc522.PICC_ReadCardSerial():
                        return True
                time.sleep_ms(50)


        def write_block(block, data):
            status = mfrc522.PCD_Authenticate(
                mfrc522.PICC_CMD_MF_AUTH_KEY_A, block, key, mfrc522.uid)
            if status != mfrc522.STATUS_OK:
                print("PCD_Authenticate() failed:", mfrc522.GetStatusCodeName(status))
                return False
            status = mfrc522.MIFARE_Write(block, data)
            if status != mfrc522.STATUS_OK:
                print("MIFARE_Write() failed:", mfrc522.GetStatusCodeName(status))
                return False
            print("MIFARE_Write() success: block", block)
            return True


        def read_block(block):
            status = mfrc522.PCD_Authenticate(
                mfrc522.PICC_CMD_MF_AUTH_KEY_A, block, key, mfrc522.uid)
            if status != mfrc522.STATUS_OK:
                print("PCD_Authenticate() failed:", mfrc522.GetStatusCodeName(status))
                return None
            status, data = mfrc522.MIFARE_Read(block)
            if status != mfrc522.STATUS_OK:
                print("MIFARE_Read() failed:", mfrc522.GetStatusCodeName(status))
                return None
            return bytes(data[:16])


        def ask_text(prompt):
            while True:
                text = input(prompt)
                if "#" in text:
                    text = text.split("#", 1)[0]
                try:
                    data = text.encode("ascii")
                    break
                except Exception:
                    print("Only ASCII letters/digits/spaces are allowed, please retry")
            return text, data


        print("Waiting for card... (place the card on the antenna)")
        while True:
            wait_card()
            print("Card UID:", mfrc522.uid.to_string(),
                  " PICC type:", mfrc522.PICC_GetTypeName(mfrc522.PICC_GetType(mfrc522.uid.sak)))

            family, family_bytes = ask_text("Type Family name, ending with #")
            family_bytes = family_bytes[:32]
            family_bytes += b" " * (32 - len(family_bytes))
            ok = write_block(1, family_bytes[0:16])
            if ok:
                ok = write_block(2, family_bytes[16:32])

            if ok:
                first, first_bytes = ask_text("Type First name, ending with #")
                first_bytes = first_bytes[:16]
                first_bytes += b" " * (16 - len(first_bytes))
                write_block(4, first_bytes)

            print()
            print("--- read back ---")
            for blk in (1, 2, 4):
                data = read_block(blk)
                if data is not None:
                    print("block %d: %r" % (blk, data))
            print("--- done, waiting for next card ---")
            mfrc522.PICC_HaltA()
            mfrc522.PCD_StopCrypto1()

   运行后会发生以下情况：

   * 程序显示：

     .. code-block::

       Write personal data on a MIFARE PICC
       Waiting for card... (place the card on the antenna)

   * 把 RFID 标签靠近读写模块，程序会打印卡片的 UID 和 PICC 类型。
   * 程序接着显示：

     .. code-block::

       Type Family name, ending with #

   * 输入姓氏并按回车，程序显示：

     .. code-block::

       MIFARE_Write() success: block 1
       MIFARE_Write() success: block 2

   * 然后程序显示：

     .. code-block::

       Type First name, ending with #

   * 输入名字并按回车，程序写入 block 4 并读回三个 block：

     .. code-block::

       --- read back ---
       block 1: b'Zhang           '
       block 2: b'                '
       block 4: b'San             '
       --- done, waiting for next card ---

   .. note::

       名字只支持 ASCII 字符（字母、数字和空格），输入末尾可以带 ``#``，它会被忽略。

2. 从 RFID 标签读取个人数据：

   * 等待并选中标签。
   * 用默认密钥 A 认证后，通过 ``MIFARE_Read()`` 读取 block 4（名字）以及 block 1 和 block 2（姓氏）。
   * 打印卡片的 UID、SAK、PICC 类型、名字和姓氏。

   .. note::

       打开 ``pico-2w-kit-main/micropython`` 中的 ``6.5_rfid_read.py`` 文件，或把这段代码复制到 Thonny 中，然后点击“Run Current Script”或直接按 F5 运行。

   .. code-block:: python

        # Read personal data from a MIFARE card (MFRC522, MicroPython)
        # Ported from the Arduino example rfid_read_personal_data.ino (MFRC522 library)
        # Data layout (same as 6.5_rfid_write.py):
        #   block 4        = First name  (padded with spaces to 16 bytes)
        #   blocks 1 and 2 = Family name (32 bytes, padded with spaces)
        # Wiring (SPI0): SDA(CS)=GP17  SCK=GP18  MOSI=GP19  MISO=GP16  RST=GP9
        #                3.3V -> 3V3 (pin 36)  GND -> GND
        import time
        from machine import Pin, SPI
        from mfrc522 import MFRC522

        spi = SPI(0, baudrate=1000000, polarity=0, phase=0,
                  sck=Pin(18), mosi=Pin(19), miso=Pin(16))
        mfrc522 = MFRC522(spi, Pin(17, Pin.OUT, value=1), Pin(9, Pin.OUT, value=1))
        mfrc522.PCD_Init()
        print("Read personal data on a MIFARE PICC:")

        key = [0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]

        while True:
            if not mfrc522.PICC_IsNewCardPresent():
                time.sleep_ms(20)
                continue
            if not mfrc522.PICC_ReadCardSerial():
                time.sleep_ms(20)
                continue

            print("**Card Detected:**")
            mfrc522.PICC_DumpDetailsToSerial(mfrc522.uid)

            # ---- First name: block 4 ----
            status = mfrc522.PCD_Authenticate(mfrc522.PICC_CMD_MF_AUTH_KEY_A, 4, key, mfrc522.uid)
            if status != mfrc522.STATUS_OK:
                print("Authentication failed:", mfrc522.GetStatusCodeName(status))
                continue
            status, buffer1 = mfrc522.MIFARE_Read(4)
            if status != mfrc522.STATUS_OK:
                print("Reading failed:", mfrc522.GetStatusCodeName(status))
                continue
            name = ""
            for i in range(16):
                if buffer1[i] != 32:
                    name += chr(buffer1[i])
            print("Name: " + name)

            # ---- Family name: blocks 1 and 2 ----
            status = mfrc522.PCD_Authenticate(mfrc522.PICC_CMD_MF_AUTH_KEY_A, 1, key, mfrc522.uid)
            if status != mfrc522.STATUS_OK:
                print("Authentication failed:", mfrc522.GetStatusCodeName(status))
                continue
            status, buffer2 = mfrc522.MIFARE_Read(1)
            if status != mfrc522.STATUS_OK:
                print("Reading failed:", mfrc522.GetStatusCodeName(status))
                continue
            status, buffer3 = mfrc522.MIFARE_Read(2)
            if status != mfrc522.STATUS_OK:
                print("Reading failed:", mfrc522.GetStatusCodeName(status))
                continue
            last_name = ""
            for i in range(16):
                last_name += chr(buffer2[i])
            for i in range(16):
                last_name += chr(buffer3[i])
            print("Last name: " + last_name.strip())

            print("**End Reading**")
            time.sleep_ms(1000)
            mfrc522.PICC_HaltA()
            mfrc522.PCD_StopCrypto1()

   运行后，把 RFID 标签靠近 MFRC522 读写模块，程序会把卡片信息和存储的名字打印到控制台。输出大致如下：

   .. code-block::

       Read personal data on a MIFARE PICC:
       **Card Detected:**
       Card UID: 33 F8 B8 1A
       Card SAK: 08
       PICC type: MIFARE 1KB
       Name: San
       Last name: Zhang
       **End Reading**

**代码解析**

* **RFID 通信**：MFRC522 模块通过无线电波与 RFID 标签通信。当标签进入有效范围时，读写器可以读写标签存储器中的数据。
* **SPI 接口**：该模块通过 SPI 协议与 Pico 通信，可实现快速的数据传输。
* **认证**：读写某个 block 之前，需要先用 ``PCD_Authenticate()`` 对所在扇区进行认证。本课使用出厂默认的密钥 A（``0xFFFFFFFFFFFF``）。
* **MIFARE 块**：卡片存储区按 16 字节一个 block 组织。姓氏存放在 block 1 和 block 2，名字存放在 block 4，未使用的字节用空格填充。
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

