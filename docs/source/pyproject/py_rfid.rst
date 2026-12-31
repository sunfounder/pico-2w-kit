.. note::

    こんにちは！FacebookのSunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Communityへようこそ！仲間たちと一緒にRaspberry Pi、Arduino、ESP32についてさらに深く学びましょう。

    **参加する理由は？**

    - **専門的なサポート**: 当コミュニティとチームの助けを借りて、販売後の問題や技術的な課題を解決できます。
    - **学び・共有**: スキルを向上させるためのヒントやチュートリアルを交換しましょう。
    - **特別なプレビュー**: 新製品の発表やプレビューに早期アクセスできます。
    - **特別割引**: 最新製品の独占的な割引を楽しめます。
    - **フェスティブなプロモーションとプレゼント企画**: プレゼント企画やホリデープロモーションに参加できます。

    👉 私たちと一緒に探索し、創造を始める準備はできましたか？[|link_sf_facebook|]をクリックして、今すぐ参加しましょう！

.. _py_rfid:


6.5 RFIDインターフェース
===========================================

このレッスンでは、 **無線周波数識別（RFID）** 技術をRaspberry Pi Pico 2 Wで使用する方法について学びます。RFIDは、リーダーとタグ間での無線通信を可能にし、識別、認証、データ保存に利用できます。

* :ref:`cpn_mfrc522`

**必要な部品**

このプロジェクトでは、以下の部品が必要です。

キット一式を購入するのが便利です。こちらがリンクです：

.. list-table::
    :widths: 20 20 20
    :header-rows: 1

    *   - 名称	
        - このキットに含まれる部品
        - リンク
    *   - Pico 2 Wスターターキット	
        - 450+
        - |link_pico2w_kit|

また、以下のリンクから個別に購入することもできます。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - SN
        - 部品	
        - 数量
        - リンク

    *   - 1
        - :ref:`cpn_pico_2w`
        - 1
        - |link_pico2w_buy|
    *   - 2
        - Micro USBケーブル
        - 1
        - 
    *   - 3
        - :ref:`cpn_breadboard`
        - 1
        - |link_breadboard_buy|
    *   - 4
        - :ref:`cpn_wire`
        - 数本
        - |link_wires_buy|
    *   - 5
        - :ref:`cpn_mfrc522`
        - 1
        - |link_rfid_buy|

**RFIDの理解**

RFID技術は、電磁場を利用してタグを自動的に識別・追跡します。タグには電子的に保存された情報が含まれており、視線を合わせずに距離を置いて読み取ることができます。

* **RFIDリーダー（MFRC522）**: RFIDタグと通信するためにラジオ波を発するデバイスです。
* **RFIDタグ**: マイクロチップとアンテナを内蔵した小さなオブジェクトで、カードやキーフォブとして使用されます。パッシブ（バッテリーなし）またはアクティブ（バッテリー駆動）である場合があります。

**回路図**

|sch_rfid|

**配線**

|wiring_rfid|

**コードの作成**

二つのスクリプトを作成します：

.. note::

    ここでは ``mfrc522.py`` ライブラリを使用する必要があります。Picoにアップロードされているか確認してください。詳細なチュートリアルについては :ref:`add_libraries_py` を参照してください。

1. RFIDタグに個人データを書き込む:

   * ``MFRC522`` オブジェクトを作成し、``PCD_Init()`` で初期化します。
   * ``PICC_IsNewCardPresent()`` でタグを待ち、``PICC_ReadCardSerial()`` でタグを選択します。
   * ユーザーに姓と名を入力させます。
   * ``PCD_Authenticate()`` で認証した後、``MIFARE_Write()`` で姓を block 1 と block 2 に、名を block 4 に書き込みます。
   * 書き込み後、``MIFARE_Read()`` で 3 つの block を読み返し、書き込み結果を確認します。

   .. note::

       ``pico-2w-kit-main/micropython`` から ``6.5_rfid_write.py`` ファイルを開くか、このコードをThonnyにコピーして「Run Current Script」をクリックするか、F5キーを押して実行します。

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

   実行後、以下の操作が行われます：

   * プログラムは次のように表示します：

     .. code-block::

       Write personal data on a MIFARE PICC
       Waiting for card... (place the card on the antenna)

   * RFIDタグをリーダーモジュールの近くに置くと、カードの UID と PICC タイプが表示されます。
   * プログラムは次のように表示します：

     .. code-block::

       Type Family name, ending with #

   * 姓を入力して Enter を押します。プログラムは次のように表示します：

     .. code-block::

       MIFARE_Write() success: block 1
       MIFARE_Write() success: block 2

   * 次に、プログラムは次のように表示します：

     .. code-block::

       Type First name, ending with #

   * 名を入力して Enter を押します。block 4 に書き込み、3 つの block を読み返します：

     .. code-block::

       --- read back ---
       block 1: b'Zhang           '
       block 2: b'                '
       block 4: b'San             '
       --- done, waiting for next card ---

   .. note::

       名前には ASCII 文字（英字、数字、スペース）のみ使用できます。入力の最後に ``#`` を付けてもかまいません。``#`` は無視されます。

2. RFIDタグから個人データを読み取る:

   * タグを待って選択します。
   * デフォルトのキー A で認証した後、``MIFARE_Read()`` で block 4（名）と block 1、block 2（姓）を読み取ります。
   * カードの UID、SAK、PICC タイプ、名、姓を表示します。

   .. note::

       ``pico-2w-kit-main/micropython`` から ``6.5_rfid_read.py`` ファイルを開くか、このコードをThonnyにコピーして「Run Current Script」をクリックするか、F5キーを押して実行します。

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

   実行後、RFIDタグをMFRC522リーダーモジュールの近くに置くと、プログラムはカード情報と保存された名前をコンソールに表示します。出力は次のようになります：

   .. code-block::

       Read personal data on a MIFARE PICC:
       **Card Detected:**
       Card UID: 33 F8 B8 1A
       Card SAK: 08
       PICC type: MIFARE 1KB
       Name: San
       Last name: Zhang
       **End Reading**

**コードの理解**

* **RFID通信**: MFRC522モジュールはラジオ波を使用してRFIDタグと通信します。タグが範囲内にあると、リーダーはタグのメモリにデータを読み書きできます。
* **SPIインターフェース**: モジュールはSPIプロトコルを介してPicoと通信し、高速なデータ転送を可能にします。
* **認証**: blockを読み書きする前に、``PCD_Authenticate()`` でそのセクターを認証する必要があります。このレッスンでは出荷時のデフォルトのキー A（``0xFFFFFFFFFFFF``）を使用します。
* **MIFAREブロック**: カードのメモリは16バイトのblockに分かれています。姓はblock 1とblock 2、名はblock 4に保存され、未使用のバイトはスペースで埋められます。
* **データ保存**: RFIDタグには限られたストレージ容量があり、IDや短いテキストなどの小さなデータを保存するのに適しています。

**応用例**

* **アクセス制御システム**: RFIDタグを鍵として使用し、ドアやデバイスを解除します。
* **在庫管理**: RFIDタグを使って倉庫や店舗でアイテムを追跡します。
* **出席システム**: RFIDタグを個人に割り当て、出席を記録します。

**さらに実験する**

* **複数のタグ**: 複数のタグに異なるデータを書き込んで、それらを読み取る実験をしてみましょう。
* **セキュリティ対策**: 不正アクセスを防ぐために基本的な認証を実装します。
* **データのフォーマット**: より複雑なアプリケーションのために、JSONやCSVなどの構造化データを保存します。

**結論**

このレッスンでは、Raspberry Pi Pico 2 Wを使用してRFIDリーダーとインターフェースし、RFIDタグにデータを読み書きする方法を学びました。この技術は、識別、追跡、自動化など、さまざまなアプリケーションに役立ちます。
