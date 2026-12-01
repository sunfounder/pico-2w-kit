.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_mfrc522:

MFRC522 模块
====================

|img_mfrc522|

MFRC522 是一款用于读写非接触式卡片的集成芯片。它以 13.56 MHz 的频率工作，是 NXP 的产品，以低电压、低成本和小尺寸著称，是智能仪器和便携式手持设备的理想选择。

MFRC522 采用先进的调制解调技术，支持多种 13.56 MHz 被动非接触式通信方式和协议。它还具有用于 MIFARE 产品验证的快速 CRYPTO1 加密算法，并支持与 MIFARE 系列卡的高速双向通信，数据传输速率最高可达 424 kbit/s。

作为 13.56 MHz 读卡器芯片系列的新成员，MFRC522 与其前代产品 MFRC500 和 MFRC530 有相似之处，同时带来了显著的改进。它通过串行接口与主机设备通信，最大程度减少了接线复杂度。用户可以选择 SPI、I2C 或 UART（类似 RS232）通信模式，从而实现简化的连接、更小的 PCB 尺寸和更低的总体成本。

* `MFRC522 数据手册 <https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf>`_


**示例**

* :ref:`py_rfid` （适用于 MicroPython 用户）
* :ref:`py_music_player` （适用于 MicroPython 用户）
* :ref:`ar_rfid` （适用于 Arduino 用户）