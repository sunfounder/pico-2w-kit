.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_rfid:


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
        - 购买链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件说明
        - 数量
        - 购买链接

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

我们将编写两个程序，用于初始化 MFRC522 RFID 读写器、监听 RFID 标签并读取其唯一标识符（UID）。

**代码**

.. note::

   * 这里使用 ``MFRC522`` 库，你可以从 **库管理器** 中安装。

      .. image:: img/lib_mfrc522.png


1. 向 RFID 标签写入信息：

   .. note::
   
      * 可以打开 ``pico-2w-kit-main/arduino/6.5_rfid_read`` 中的文件 ``6.5_rfid_read.ino``。
      * 或者把这段代码复制到 **Arduino IDE** 中。
      * 选择 **Raspberry Pi Pico 2 W** 开发板和正确的端口，然后单击“上传”。
   
   .. code-block:: arduino
   
       #include <SPI.h>
       #include <MFRC522.h>
   
       // Define the connection pins for the RFID module
       #define SS_PIN 17    // SDA pin connected to GPIO 17 (SPI SS)
       #define RST_PIN 9    // RST pin connected to GPIO 9
   
       MFRC522 mfrc522(SS_PIN, RST_PIN); // Create MFRC522 instance
   
       void setup() {
         // Initialize serial communication
         Serial.begin(115200);
         while (!Serial); // Wait for serial port to connect
   
         // Initialize SPI bus
         SPI.begin();
   
         // Initialize RFID reader
         mfrc522.PCD_Init();
         Serial.println("RFID Writer Initialized!");
   
       }
   
       void loop() {
         // Check if data is available in the serial buffer
         if (Serial.available() > 0) {
           String data = Serial.readStringUntil('#'); // Read until '#' is received
           data.trim(); // Remove any trailing whitespace
   
           // Wait for a new RFID card
           Serial.println("Place your RFID tag near the reader...");
           if ( ! mfrc522.PICC_IsNewCardPresent()) {
             return;
           }
   
           // Select one of the cards
           if ( ! mfrc522.PICC_ReadCardSerial()) {
             return;
           }
   
           // Authenticate using key A
           MFRC522::MIFARE_Key key;
           for (byte i = 0; i < 6; i++) {
             key.keyByte[i] = 0xFF;
           }
   
           byte block = 4; // Example block to write to
           byte sector = mfrc522.PICC_GetUid()->uidByte[0] % 32; // Calculate sector
   
           MFRC522::StatusCode status;
           status = mfrc522.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A, block, &key, &(mfrc522.uid));
           if (status != MFRC522::STATUS_OK) {
             Serial.print("Authentication failed: ");
             Serial.println(mfrc522.GetStatusCodeName(status));
             return;
           }
   
           // Prepare data to write (16 bytes)
           byte buffer[18];
           data.getBytes(buffer, sizeof(buffer));
           buffer[16] = 0x00; // Padding
           buffer[17] = 0x00; // Padding
   
           // Write data to the block
           status = mfrc522.MIFARE_Write(block, buffer, 16);
           if (status != MFRC522::STATUS_OK) {
             Serial.print("Write failed: ");
             Serial.println(mfrc522.GetStatusCodeName(status));
             return;
           }
   
           Serial.println("Data written successfully!");
         }
       }

   上传代码后，将发生以下情况：
   
   * 在串口监视器中，你将看到：
   
     .. code-block::

        RFID Reader Initialized!
        Place your RFID tag near the reader...
   
   * 输入要写入 RFID 标签的数据，以 ``#`` 字符结尾。例如：
   
     .. code-block::
   
        Hello World#
   
   * 将 RFID 标签靠近读写器。观察串口监视器中的确认信息：
   
     .. code-block::
       
        Data written successfully!

2. 读取 RFID 标签：

   .. note::
   
      * 可以打开 ``pico-2w-kit-main/arduino/6.5_rfid_read`` 中的文件 ``6.5_rfid_read.ino``。
      * 或者把这段代码复制到 **Arduino IDE** 中。
      * 选择 **Raspberry Pi Pico 2 W** 开发板和正确的端口，然后单击“上传”。
   
   .. code-block:: arduino

        #include <SPI.h>
        #include <MFRC522.h>

        // Define the connection pins for the RFID module
        #define SS_PIN 17    // SDA pin connected to GPIO 17 (SPI SS)
        #define RST_PIN 9    // RST pin connected to GPIO 9

        MFRC522 mfrc522(SS_PIN, RST_PIN); // Create MFRC522 instance

        void setup() {
          // Initialize serial communication
          Serial.begin(115200);
          while (!Serial); // Wait for serial port to connect

          // Initialize SPI bus
          SPI.begin();

          // Initialize RFID reader
          mfrc522.PCD_Init();
          Serial.println("RFID Reader Initialized!");
        }

        void loop() {
          // Look for new RFID cards
          if ( ! mfrc522.PICC_IsNewCardPresent()) {
            return;
          }

          // Select one of the cards
          if ( ! mfrc522.PICC_ReadCardSerial()) {
            return;
          }

          // Read the UID of the card
          Serial.print("UID tag :");
          String content= "";
          byte letter;
          for (byte i = 0; i < mfrc522.uid.size; i++) {
             content.concat(String(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " "));
             content.concat(String(mfrc522.uid.uidByte[i], HEX));
          }
          Serial.println(content);

          // Print the associated user data
          if (userData.length() > 0) {
            Serial.print("Associated Data: ");
            Serial.println(userData);
          } else {
            Serial.println("No data associated with this UID.");
          }
        }

   上传代码后，将发生以下情况：
   
   * 在串口监视器中，你将看到：
   
     .. code-block::
   
        RFID Reader Initialized!
   
   * 将 RFID 标签（例如钥匙扣或卡片）靠近 MFRC522 RFID 模块。串口监视器应同时显示 UID 和标签中存储的数据：
   
     .. code-block::
   
        UID tag : 04 A3 1B 7C 3E
        Data on tag: HelloWorld

**故障排除**

* 不显示读数：

  * 检查所有接线，特别是 SPI 线路（SCK、MOSI、MISO、SS）。
  * 确保 RFID 模块已通电（VCC 和 GND 连接正常）。
  * 确认代码中定义的是正确的 GPIO 引脚。

* 读数不正确：

  * 确保 RFID 标签与 MFRC522 模块兼容。
  * 换一个 RFID 标签，以排除标签本身的问题。

* 写入失败：

  * 确保 RFID 标签未被锁定或写保护。
  * 验证认证密钥与标签的密钥是否一致。
  * 检查数据缓冲区格式是否正确，且不超过 16 字节。

* 信号干扰：

  * 避免将 RFID 模块放置在其他可能造成干扰的电子设备附近。
  * 确保没有物理障碍物阻碍 RFID 标签与读写器之间的通信。

**进一步探索**

* 门禁系统：

  实现由 RFID 标签控制的门锁机构。

* 库存管理：

  使用 RFID 标签跟踪和管理库存物品，实现自动计数和监控。

* 基于 RFID 的认证：创建用于用户登录或设备访问的安全认证系统。

* 与其他传感器结合：

  将 RFID 与温度传感器或运动传感器等其他传感器结合，构建全面的监控系统。

**小结**

本课中，你学习了如何使用 MFRC522 RFID 模块与 Raspberry Pi Pico 连接 RFID 系统。借助 SPI 通信协议和 MFRC522 库，你可以轻松地读写 RFID 标签中的数据，从而实现门禁系统、库存管理以及互动项目等多种应用。
