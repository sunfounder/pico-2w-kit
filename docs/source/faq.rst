.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

常见问题
============

Arduino
---------------------

#. 在 Arduino IDE 中代码上传失败？
    * 检查 Arduino IDE 是否正确识别了你的 Pico，端口应为 COMXX (Raspberry Pi Pico)，具体操作请参考 :ref:`setup_pico2w_arduino`。
    * 检查是否正确选择了开发板 (Raspberry Pi Pico) 或端口 (COMXX (Raspberry Pi Pico))。
    * 如果代码没有问题，也已选对开发板和端口，但上传仍然失败。此时可以再次点击 **Upload** 图标，当下方进度显示 “Upload...” 时，拔下 USB 线，然后按住 **BOOTSEL** 按键重新插入，代码就会成功上传。


MicroPython
------------------

#. 如何打开并运行代码？详细教程请参考 :ref:`open_run_code_py`。

#. 如何向 Raspberry Pi Pico 2 W 上传库？详细教程请参考 :ref:`add_libraries_py`。

#. Thonny IDE 中没有 MicroPython (Raspberry Pi Pico 2 W) 解释器选项？
    * 检查 Pico 2 W 是否已通过 USB 线连接到计算机。
    * 检查是否已为 Pico 2 W 安装 MicroPython（:ref:`install_micropython_on_pico`）。
    * Raspberry Pi Pico 2 W 解释器仅在 Thonny 3.3.3 或更高版本中提供。如果你使用的是旧版本，请更新（:ref:`thonny_ide`）。
    * 如果此时锂电池充电模块已插在面包板上，请先拔下它，再把 Pico 2 W 重新插入计算机。

#. 无法通过 Thonny IDE 打开 Pico 2 W 中的代码，或无法将代码保存到 Pico 2 W？
    * 检查 Pico 2 W 是否已通过 USB 线连接到计算机。
    * 检查是否已将解释器选择为 **MicroPython (Raspberry Pi Pico)**。

#. Raspberry Pi Pico2 W 可以同时用于 Thonny 和 Arduino 吗？不可以，你需要进行不同的操作。

    * 如果你先在 Arduino 上使用，现在想在 Thonny IDE 上使用，需要为其 :ref:`install_micropython_on_pico`。
    * 如果你先在 Thonny 上使用，现在想在 Arduino IDE 上使用，则需要 :ref:`setup_pico2w_arduino`。


.. #. If your computer is win7 and Pico 2 W cannot be detected.
    * 从 http://aem-origin.microchip.com/en-us/mindi-sw-library?swsearch=Atmel%2520USB%2520CDC%2520Virtual%2520COM%2520Driver 下载 USB CDC 驱动
    * 将 ``amtel_devices_cdc.inf`` 文件解压到一个名为 ``pico-serial`` 的文件夹中。
    * 将 ``amtel_devices_cdc.inf`` 文件重命名为 ``pico-serial.inf``。
    * 用记事本等基础编辑器打开或编辑 ``pico-serial.inf``
    * 删除并替换以下标题下的行：

    .. code-block::

        [DeviceList]
        %PI_CDC_PICO%=DriverInstall, USB\VID_2E8A&PID_0005&MI_00

        [DeviceList.NTAMD64]
        %PI_CDC_PICO%=DriverInstall, USB\VID_2E8A&PID_0005&MI_00

        [DeviceList.NTIA64]
        %PI_CDC_PICO%=DriverInstall, USB\VID_2E8A&PID_0005&MI_00

        [DeviceList.NT]
        %PI_CDC_PICO%=DriverInstall, USB\VID_2E8A&PID_0005&MI_00

        [Strings]
        Manufacturer = "ATMEL, Inc."
        PI_CDC_PICO = "Pi Pico Serial Port"
        Serial.SvcDesc = "Pi Pico Serial Driver"

    #. 关闭并保存，确保文件名仍为 pico-serial.inf
    #. 打开计算机的设备列表，在端口下找到 Pico，名称类似 CDC Device。带有黄色感叹号的就是它。
    #. 右键点击该 CDC Device，选择更新或安装驱动程序，并选中你在保存位置创建的那个文件。




.. Piper Make
.. ------------------

.. #. How to set up the Pico 2 W on Piper Make?
    详细教程请参考 :ref:`per_setup_pico`。

.. #. How to download or import code?
    详细教程请参考 :ref:`per_save_import`。

.. #. How to connect to Pico 2 W?
    详细教程请参考 :ref:`connect_pico_per`。


