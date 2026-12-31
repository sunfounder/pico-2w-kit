.. note::

    Hello, welcome to the SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasts Community on Facebook! Dive deeper into Raspberry Pi, Arduino, and ESP32 with fellow enthusiasts.

    **Why Join?**

    - **Expert Support**: Solve post-sale issues and technical challenges with help from our community and team.
    - **Learn & Share**: Exchange tips and tutorials to enhance your skills.
    - **Exclusive Previews**: Get early access to new product announcements and sneak peeks.
    - **Special Discounts**: Enjoy exclusive discounts on our newest products.
    - **Festive Promotions and Giveaways**: Take part in giveaways and holiday promotions.

    👉 Ready to explore and create with us? Click [|link_sf_facebook|] and join today!

.. _py_rfid:


6.5 Interfacing RFID
===========================================

In this lesson, we'll explore how to use **Radio Frequency Identification (RFID)** technology with the Raspberry Pi Pico 2 W. RFID allows for wireless communication between a reader and tags, which can be used for identification, authentication, and data storage.

* :ref:`cpn_mfrc522`

**Required Components**

In this project, we need the following components. 

It's definitely convenient to buy a whole kit, here's the link: 

.. list-table::
    :widths: 20 20 20
    :header-rows: 1

    *   - Name	
        - ITEMS IN THIS KIT
        - LINK
    *   - Pico 2 W Starter Kit	
        - 450+
        - |link_pico2w_kit|

You can also buy them separately from the links below.


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - SN
        - COMPONENT	
        - QUANTITY
        - LINK

    *   - 1
        - :ref:`cpn_pico_2w`
        - 1
        - |link_pico2w_buy|
    *   - 2
        - Micro USB Cable
        - 1
        - 
    *   - 3
        - :ref:`cpn_breadboard`
        - 1
        - |link_breadboard_buy|
    *   - 4
        - :ref:`cpn_wire`
        - Several
        - |link_wires_buy|
    *   - 5
        - :ref:`cpn_mfrc522`
        - 1
        - |link_rfid_buy|

**Understanding RFID**

RFID technology uses electromagnetic fields to automatically identify and track tags attached to objects. The tags contain electronically stored information, which can be read from a distance without direct line-of-sight.

* **RFID Reader (MFRC522):** A device that emits radio waves to communicate with RFID tags.
* **RFID Tag:** A small object, such as a card or key fob, that contains a microchip and antenna. It can be passive (no battery) or active (battery-powered).

**Schematic**

|sch_rfid|

**Wiring**

|wiring_rfid|

**Writing the Code**

We'll write two separate scripts:

.. note::

    Here you need to use the library ``mfrc522.py``, please check if it has been uploaded to Pico, for a detailed tutorial refer to :ref:`add_libraries_py`.

1. Writing Personal Data to an RFID Tag:

   * Creates an ``MFRC522`` object and initializes it with ``PCD_Init()``.
   * Waits for a tag with ``PICC_IsNewCardPresent()`` and selects it with ``PICC_ReadCardSerial()``.
   * Prompts the user to input the family name and the first name.
   * Writes the family name to blocks 1 and 2 and the first name to block 4 with ``PCD_Authenticate()`` and ``MIFARE_Write()``.
   * Reads the three blocks back with ``MIFARE_Read()`` to confirm the writing result.

   .. note::

       Open the ``6.5_rfid_write.py`` file from ``pico-2w-kit-main/micropython`` or copy this code into Thonny, then click “Run Current Script” or simply press F5 to run it.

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

   After running, the following occurs:

   * The program displays:

     .. code-block::

       Write personal data on a MIFARE PICC
       Waiting for card... (place the card on the antenna)

   * You place the RFID tag near the reader module, and the card UID and PICC type are printed.
   * The program displays:

     .. code-block::

       Type Family name, ending with #

   * You input the family name and press Enter. The program displays:

     .. code-block::

       MIFARE_Write() success: block 1
       MIFARE_Write() success: block 2

   * Then the program displays:

     .. code-block::

       Type First name, ending with #

   * You input the first name and press Enter. Block 4 is written and the blocks are read back:

     .. code-block::

       --- read back ---
       block 1: b'Zhang           '
       block 2: b'                '
       block 4: b'San             '
       --- done, waiting for next card ---

   .. note::

       Only ASCII characters (letters, digits and spaces) are supported for the names. You can optionally end the input with ``#``; the ``#`` is ignored.

2. Reading Personal Data from an RFID Tag:

   * Waits for a tag and selects it.
   * Reads block 4 (first name) and blocks 1 and 2 (family name) with ``MIFARE_Read()`` after authenticating with the default key A.
   * Prints the card UID, SAK, PICC type, first name and family name.

   .. note::

       Open the ``6.5_rfid_read.py`` file from ``pico-2w-kit-main/micropython`` or copy this code into Thonny, then click “Run Current Script” or simply press F5 to run it.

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

   After running, place an RFID tag near the MFRC522 reader module. The program prints the card details and the stored names to the console. The output will look something like:

   .. code-block::

       Read personal data on a MIFARE PICC:
       **Card Detected:**
       Card UID: 33 F8 B8 1A
       Card SAK: 08
       PICC type: MIFARE 1KB
       Name: San
       Last name: Zhang
       **End Reading**

**Understanding the Code**

* **RFID Communication**: The MFRC522 module communicates with the RFID tag using radio waves. When the tag is within range, the reader can read or write data to the tag's memory.
* **SPI Interface**: The module communicates with the Pico via the SPI protocol, allowing for fast data transfer.
* **Authentication**: Before a block can be read or written, the sector must be authenticated with ``PCD_Authenticate()``. This lesson uses the factory default key A (``0xFFFFFFFFFFFF``).
* **MIFARE Blocks**: The card memory is organized in 16-byte blocks. The family name is stored in blocks 1 and 2 and the first name in block 4; unused bytes are filled with spaces.
* **Data Storage**: RFID tags have limited storage capacity, suitable for storing small amounts of data like IDs or short text.

**Applications**

* **Access Control Systems**: Use RFID tags as keys to unlock doors or devices.
* **Inventory Management**: Track items in a warehouse or store by tagging them with RFID tags.
* **Attendance Systems**: Record attendance by scanning RFID tags assigned to individuals.

**Experimenting Further**

* **Multiple Tags**: Try writing different data to multiple tags and reading them back.
* **Security Measures**: Implement basic authentication to prevent unauthorized access.
* **Data Formatting**: Store structured data, such as JSON or CSV, for more complex applications.

**Conclusion**

In this lesson, you've learned how to interface an RFID reader with the Raspberry Pi Pico 2 W to read and write data to RFID tags. This technology opens up possibilities for numerous applications in identification, tracking, and automation.

