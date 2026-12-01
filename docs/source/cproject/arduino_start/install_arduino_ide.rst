.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _install_arduino:

1.1 安装 Arduino IDE（重要）
======================================

Arduino IDE 即 Arduino 集成开发环境（Arduino Integrated Development Environment），提供完成 Arduino 项目所需的全部软件支持。它是由 Arduino 团队提供的、专为 Arduino 设计的编程软件，让我们可以编写程序并上传到 Arduino 开发板。

Arduino IDE 2.0 是一个开源项目。相比稳定可靠的前代 Arduino IDE 1.x，它是一次重大升级，带来了全新的界面、改进的开发板与库管理器、调试器、自动补全等功能。

本教程将介绍如何在 Windows、Mac 或 Linux 计算机上下载并安装 Arduino IDE 2.0。

准备工作
-------------------

* Windows - Win 10 及更新版本，64 位
* Linux - 64 位
* Mac OS X - 版本 10.14：“Mojave” 或更新版本，64 位

下载 Arduino IDE 2.0
-------------------------------

#. 访问 |link_download_arduino| 页面。

#. 下载适用于你所使用操作系统的 IDE。

    .. image:: img/sp_001.png

安装
------------------------------

Windows
^^^^^^^^^^^^^

#. 双击下载好的 ``arduino-ide_xxxx.exe`` 文件运行它。

#. 阅读许可协议并同意。

    .. image:: img/sp_002.png

#. 选择安装选项。

    .. image:: img/sp_003.png

#. 选择安装位置。建议将软件安装在系统盘以外的磁盘上。

    .. image:: img/sp_004.png

#. 然后完成。

    .. image:: img/sp_005.png

macOS
^^^^^^^^^^^^^^^^

双击下载好的 ``arduino_ide_xxxx.dmg`` 文件，按提示将 **Arduino IDE.app** 拷贝到 **Applications** 文件夹，几秒后即可看到 Arduino IDE 安装成功。

.. image:: img/macos_install_ide.png
    :width: 800

Linux
^^^^^^^^^^^^

在 Linux 系统上安装 Arduino IDE 2.0 的教程请参考：https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing#linux


打开 IDE
--------------

#. 首次打开 Arduino IDE 2.0 时，它会自动安装 Arduino AVR Boards、内置库以及其他必需的文件。

    .. image:: img/sp_901.png

#. 此外，防火墙或安全中心可能会多次弹窗，询问是否要安装某些设备驱动。请全部安装。

    .. image:: img/sp_104.png

#. 现在你的 Arduino IDE 已准备就绪！

    .. note::
        如果因网络问题或其他原因导致部分安装未成功，可以重新打开 Arduino IDE，它会完成剩余的安装。所有安装完成后，输出窗口不会自动打开，除非你点击 Verify 或 Upload。




