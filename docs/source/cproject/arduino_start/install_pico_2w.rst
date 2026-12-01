.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _setup_pico2w_arduino:

1.3 配置 Raspberry Pi Pico 2 W（重要）
=====================================================

1. 安装开发板包
--------------------------------------

要为 Raspberry Pi Pico 2 W 编程，需要在 Arduino IDE 中安装相应的开发板包。请按以下步骤操作：

#. 打开 Arduino IDE，依次进入 **File** -> **Preferences**。

   .. image:: img/arduino_pico_file.png

#. 在弹出的对话框中，在 “Additional Boards Manager URLs” 一栏输入以下 URL：``https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json``。

   .. image:: img/arduino_pico_link.png

#. 从菜单中打开 **开发板管理器**，搜索 **pico**。点击 **INSTALL** 按钮开始安装。这将安装 **Raspberry Pi Pico /RP2040/PR2350** 包，其中包含对 Raspberry Pi Pico 2 W 的支持。

   .. image:: img/arduino_pico_install.png

#. 安装过程中可能会弹出多个提示，要求安装特定的设备驱动。请选择 **“Install”**。

   .. image:: img/install_pico_sa.png

#. 安装完成后，会出现通知，确认配置成功。

2. 选择开发板和端口
------------------------------------------

#. 按住 **BOOTSEL** 按键，然后拔下 Raspberry Pi Pico 2 W，再迅速重新插入。

   .. image:: img/led_onboard.png
        :width: 500
        :align: center

   .. warning::
        
      * 这一步非常关键，尤其是对第一次使用 Arduino IDE 的用户。跳过这一步会导致上传失败。
      * 成功上传代码后，计算机就能识别你的 Pico。之后上传时，只需将它插入计算机，无需按住按键。

#. 要选择相应的开发板，依次进入 **Tools** -> **Board** -> **Raspberry Pi Pico /RP2040/PR2350** -> **Raspberry Pi Pico 2 W**。

   .. image:: img/arduino_pico_board2.jpg
      :width: 600
      :align: center

2. 接着，依次进入 **Tools** -> **Port** -> **UF2 Board** 选择正确的端口。

   .. note::
     
     * 首次连接或按住 **BOOTSEL** 按键时，请选择 **UF2 Board**。
     * 成功上传代码后，计算机就能识别你的 Pico 2 W。之后使用时，请选择对应的 **COMxx (Raspberry Pi Pico 2 W)**。

   .. image:: img/arduino_pico_port.jpg


3. 上传代码
--------------------------

接下来，我们开始向 Raspberry Pi Pico 2 W 上传代码。

#. 打开任意 ``.ino`` 文件，或使用默认出现的空白示例程序。然后点击 **Upload** 按钮。

   .. image:: img/install_pico_upload1.png

#. 上传完成后，会出现确认提示。

   .. image:: img/install_pico_upload_done2.png

#. 此时计算机应已成功识别 Pico 2 W。

   .. image:: img/arduino_pico_port_com2.png

