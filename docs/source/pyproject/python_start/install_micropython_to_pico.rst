.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _install_micropython_on_pico:

1.3 在 Pico 2 W 上安装 MicroPython
=============================================


现在来为 Raspberry Pi Pico 2 W 安装 MicroPython。


.. .. note::
..     you can use the Raspberry Pi official |link_micropython_pi| by dragging and dropping an firmware file into Raspberry Pi Pico.
        
.. #. Open the |link_raspberrypi_documention| and download the firmware file 

..    .. image:: img/download_pico2w_file.jpg

.. #. Press and hold the **BOOTSEL** button and then connect the Pico to computer via a Micro USB cable. Release the **BOOTSEL** button after your Pico is mount as a Mass Storage Device called **RPI-RP2350**.

..    .. image:: img/bootsel_onboard.png

.. #. Drag and drop the firmware file into Raspberry Pi Pico 2 W . Afterward, your Pico 2 W will restart.

..    .. image:: img/drag_and_drop.jpg


Thonny IDE 提供了一种非常方便的方式，让你一键完成安装。



#. 打开 Thonny IDE。

   .. image:: img/set_pico1.png


#. 按住 **BOOTSEL** 按键，然后用 Micro USB 数据线将 Pico 2 W 连接到电脑。当 Pico 2 W 被识别为名为 **RPI-RP2350** 的大容量存储设备后，松开 **BOOTSEL** 按键。

   .. image:: img/bootsel_onboard.png


#. 在右下角点击解释器选择按钮，然后选择 **Install Micropython**。

    .. note::

        如果你的 Thonny 没有该选项，请更新到最新版本。


    .. image:: img/set_pico2.png

#. 在 **Target volume** 中会自动出现刚插上的 Pico 2 W 盘符，在 **Micropython variant** 中选择 **Raspberry Pi.Pico 2 W/Pico 2 WH**。

   .. image:: img/set_pico2w3.png


#. 点击 **Install** 按钮，等待安装完成后关闭该页面。

   .. image:: img/set_pico2w4.png


恭喜，现在你的 Raspberry Pi Pico 2 W 已经准备就绪。
