
.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _add_libraries_py:

1.4 将库上传到 Pico
===================================

在有些项目中，你会需要额外的库。因此这里我们先把这些库上传到 Raspberry Pi Pico 2 W，之后就可以直接运行代码了。

#. 从下方链接下载相关代码。


   * :download:`SunFounder Pico 2 W Starter Kit <https://github.com/sunfounder/pico-2w-kit/archive/refs/heads/main.zip>`


#. 打开 Thonny IDE，用 micro USB 线将 Pico 连接到电脑，然后点击右下角的 "MicroPython (Raspberry Pi Pico).COMXX" 解释器。

    .. image:: img/sec_inter.png

#. 在顶部导航栏中，点击 **View** -> **Files**。

    .. image:: img/th_files.png

#. 将路径切换到之前下载 `代码包 <https://github.com/sunfounder/pico-2w-kit/archive/refs/heads/main.zip>`_ 的文件夹，然后进入 ``pico-2w-kit-main/micropython/libs`` 文件夹。

    .. image:: img/th_path.png

#. 选中 ``libs/`` 文件夹中的所有文件或文件夹，右键点击并选择 **Upload to**，上传需要一些时间。

    .. image:: img/th_upload.png

#. 现在你会在驱动器 ``Raspberry Pi Pico`` 中看到刚刚上传的文件。

    .. image:: img/th_done.png