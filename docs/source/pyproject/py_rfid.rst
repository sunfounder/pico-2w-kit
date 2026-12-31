.. note:: 

    Hallo, willkommen in der SunFounder Raspberry Pi & Arduino & ESP32 Enthusiasten-Community auf Facebook! Tauche tiefer ein in Raspberry Pi, Arduino und ESP32 zusammen mit anderen Enthusiasten.

    **Warum beitreten?**

    - **Expertenunterstützung**: Löse Probleme nach dem Verkauf und technische Herausforderungen mit Hilfe unserer Community und unserem Team.
    - **Lernen & Teilen**: Tausche Tipps und Tutorials aus, um deine Fähigkeiten zu verbessern.
    - **Exklusive Vorschauen**: Erhalte frühzeitigen Zugang zu neuen Produktankündigungen und exklusiven Einblicken.
    - **Spezialrabatte**: Genieße exklusive Rabatte auf unsere neuesten Produkte.
    - **Festliche Promotionen und Giveaways**: Nimm an Verlosungen und Feiertagsaktionen teil.

    👉 Bereit, mit uns zu erkunden und zu kreieren? Klicke auf [|link_sf_facebook|] und tritt heute bei!

.. _py_rfid:


6.5 RFID-Schnittstelle
===========================================

In dieser Lektion werden wir die Nutzung von **Radiofrequenz-Identifikation (RFID)** Technologie mit dem Raspberry Pi Pico 2 W erforschen. RFID ermöglicht eine drahtlose Kommunikation zwischen einem Lesegerät und Tags, die für Identifikation, Authentifizierung und Datenspeicherung verwendet werden können.

* :ref:`cpn_mfrc522`

**Benötigte Komponenten**

Für dieses Projekt benötigen wir die folgenden Komponenten.

Es ist definitiv praktisch, ein ganzes Kit zu kaufen, hier ist der Link: 

.. list-table::
    :widths: 20 20 20
    :header-rows: 1

    *   - Name	
        - ARTIKEL IN DIESEM KIT
        - LINK
    *   - Pico 2 W Starter Kit	
        - 450+
        - |link_pico2w_kit|

Du kannst sie auch einzeln über die untenstehenden Links kaufen.


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - SN
        - KOMPONENTE	
        - MENGE
        - LINK

    *   - 1
        - :ref:`cpn_pico_2w`
        - 1
        - |link_pico2w_buy|
    *   - 2
        - Micro-USB-Kabel
        - 1
        - 
    *   - 3
        - :ref:`cpn_breadboard`
        - 1
        - |link_breadboard_buy|
    *   - 4
        - :ref:`cpn_wire`
        - Mehrere
        - |link_wires_buy|
    *   - 5
        - :ref:`cpn_mfrc522`
        - 1
        - |link_rfid_buy|

**Verständnis von RFID**

Die RFID-Technologie nutzt elektromagnetische Felder, um automatisch Tags zu identifizieren und zu verfolgen, die an Objekten angebracht sind. Die Tags enthalten elektronisch gespeicherte Informationen, die aus der Ferne ohne direkte Sichtlinie gelesen werden können.

* **RFID-Lesegerät (MFRC522):** Ein Gerät, das Radiowellen aussendet, um mit RFID-Tags zu kommunizieren.
* **RFID-Tag:** Ein kleines Objekt, wie eine Karte oder ein Schlüsselanhänger, das einen Mikrochip und eine Antenne enthält. Es kann passiv (ohne Batterie) oder aktiv (mit Batterie) sein.

**Schaltplan**

|sch_rfid|

**Verdrahtung**

|wiring_rfid|

**Programmierung**

Wir werden zwei separate Skripte schreiben:

.. note::

    Hier benötigst du die Bibliothek ``mfrc522.py``, bitte überprüfe, ob sie auf den Pico hochgeladen wurde, für eine detaillierte Anleitung siehe :ref:`add_libraries_py`.

1. Persönliche Daten auf ein RFID-Tag schreiben:

   * Erstellt ein ``MFRC522``-Objekt und initialisiert es mit ``PCD_Init()``.
   * Wartet mit ``PICC_IsNewCardPresent()`` auf ein Tag und wählt es mit ``PICC_ReadCardSerial()`` aus.
   * Fordert den Benutzer auf, den Nachnamen und den Vornamen einzugeben.
   * Schreibt den Nachnamen in die Blöcke 1 und 2 und den Vornamen in Block 4, mit ``PCD_Authenticate()`` und ``MIFARE_Write()``.
   * Liest die drei Blöcke mit ``MIFARE_Read()`` zurück, um das Ergebnis zu überprüfen.

   .. note::

       Öffne die Datei ``6.5_rfid_write.py`` aus ``pico-2w-kit-main/micropython`` oder kopiere diesen Code in Thonny, dann klicke auf „Run Current Script“ oder drücke einfach F5, um es auszuführen.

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

   Nach dem Start erfolgt Folgendes:

   * Das Programm zeigt an:

     .. code-block::

       Write personal data on a MIFARE PICC
       Waiting for card... (place the card on the antenna)

   * Du legst das RFID-Tag in die Nähe des Lesemoduls; die Karten-UID und der PICC-Typ werden angezeigt.
   * Das Programm zeigt an:

     .. code-block::

       Type Family name, ending with #

   * Du gibst den Nachnamen ein und drückst Enter. Das Programm zeigt an:

     .. code-block::

       MIFARE_Write() success: block 1
       MIFARE_Write() success: block 2

   * Dann zeigt das Programm an:

     .. code-block::

       Type First name, ending with #

   * Du gibst den Vornamen ein und drückst Enter. Block 4 wird geschrieben und die Blöcke werden zurückgelesen:

     .. code-block::

       --- read back ---
       block 1: b'Zhang           '
       block 2: b'                '
       block 4: b'San             '
       --- done, waiting for next card ---

   .. note::

       Für die Namen werden nur ASCII-Zeichen (Buchstaben, Ziffern und Leerzeichen) unterstützt. Die Eingabe kann optional mit ``#`` abgeschlossen werden; das ``#`` wird ignoriert.

2. Persönliche Daten von einem RFID-Tag lesen:

   * Wartet auf ein Tag und wählt es aus.
   * Liest Block 4 (Vorname) und die Blöcke 1 und 2 (Nachname) mit ``MIFARE_Read()`` nach der Authentifizierung mit dem Standardschlüssel A.
   * Gibt UID, SAK, PICC-Typ, Vorname und Nachname aus.

   .. note::

       Öffne die Datei ``6.5_rfid_read.py`` aus ``pico-2w-kit-main/micropython`` oder kopiere diesen Code in Thonny, dann klicke auf „Run Current Script“ oder drücke einfach F5, um es auszuführen.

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

   Nach dem Start legst du ein RFID-Tag in die Nähe des MFRC522-Lesemoduls. Das Programm gibt die Kartendetails und die gespeicherten Namen auf der Konsole aus. Die Ausgabe sieht in etwa so aus:

   .. code-block::

       Read personal data on a MIFARE PICC:
       **Card Detected:**
       Card UID: 33 F8 B8 1A
       Card SAK: 08
       PICC type: MIFARE 1KB
       Name: San
       Last name: Zhang
       **End Reading**

**Verständnis des Codes**

* **RFID-Kommunikation**: Das MFRC522-Modul kommuniziert mittels Radiowellen mit dem RFID-Tag. Wenn das Tag in Reichweite ist, kann der Leser Daten im Speicher des Tags lesen oder schreiben.
* **SPI-Schnittstelle**: Das Modul kommuniziert über das SPI-Protokoll mit dem Pico, was einen schnellen Datentransfer ermöglicht.
* **Authentifizierung**: Bevor ein Block gelesen oder geschrieben werden kann, muss der Sektor mit ``PCD_Authenticate()`` authentifiziert werden. In dieser Lektion wird der Standard-Schlüssel A (``0xFFFFFFFFFFFF``) ab Werk verwendet.
* **MIFARE-Blöcke**: Der Kartenspeicher ist in Blöcke von 16 Bytes aufgeteilt. Der Nachname wird in den Blöcken 1 und 2 gespeichert und der Vorname in Block 4; unbenutzte Bytes werden mit Leerzeichen gefüllt.
* **Datenspeicherung**: RFID-Tags haben eine begrenzte Speicherkapazität, geeignet für das Speichern von kleinen Datenmengen wie IDs oder kurzen Texten.

**Anwendungen**

* **Zugangskontrollsysteme**: Verwende RFID-Tags als Schlüssel, um Türen oder Geräte zu entsperren.
* **Bestandsmanagement**: Verfolge Artikel in einem Lager oder Geschäft, indem du sie mit RFID-Tags versiehst.
* **Anwesenheitssysteme**: Erfasse die Anwesenheit, indem du RFID-Tags scanst, die Personen zugewiesen sind.

**Weiteres Experimentieren**

* **Mehrere Tags**: Versuche, unterschiedliche Daten auf mehrere Tags zu schreiben und sie zurückzulesen.
* **Sicherheitsmaßnahmen**: Implementiere eine grundlegende Authentifizierung, um unbefugten Zugriff zu verhindern.
* **Datenformatierung**: Speichere strukturierte Daten, wie JSON oder CSV, für komplexere Anwendungen.

**Fazit**

In dieser Lektion hast du gelernt, wie man ein RFID-Lesegerät mit dem Raspberry Pi Pico 2 W verbindet, um Daten von und zu RFID-Tags zu lesen und zu schreiben. Diese Technologie eröffnet zahlreiche Möglichkeiten für Anwendungen in Identifikation, Verfolgung und Automatisierung.

