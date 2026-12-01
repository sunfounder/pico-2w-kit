.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _thonny_ide:

1.2 安装并认识 Thonny IDE
=======================================

要用 MicroPython 为 Pico 编程，你需要一个集成开发环境（IDE），这里推荐 Thonny。Thonny IDE 中已预装 Python 3.7，因此你只需安装它即可。

从网页下载
------------------------

在开始用 MicroPython 为 Pico 编程之前，你需要一个集成开发环境（IDE），这里推荐 Thonny。Thonny 内置 Python 3.7，只需运行一个简单的安装程序，就可以开始学习编程了。


.. note::

    由于 Raspberry Pi Pico 2 W 解释器仅支持 Thonny 3.3.3 或更高版本，如果你已安装该版本，可以跳过本章；否则请更新或安装它。


#. 你可以访问 |link_thonny| 网站下载。打开页面后，你会看到右上角有一个浅灰色方框，点击适用于你的操作系统的链接。

   .. image:: img/download_thonny.png
    :width: 400


#. 安装程序已使用新证书签名，该证书的声誉尚未建立。你可能需要逐一点击通过浏览器警告（例如在 Chrome 中选择“Keep”而不是“Discard”）以及 Windows Defender 警告（**More info** ⇒ **Run anyway**）。

   .. image:: img/install_thonny1.png

#. 接下来，点击 **Next** 和 **Install** 完成 Thonny 的安装。

   .. image:: img/install_thonny6.png

Thonny IDE 简介
----------------------------------

* 参考：`realpython <https://realpython.com/micropython/>`_

.. image:: img/thonny_ide.jpg

* **A**：包含新建、保存、编辑、视图、运行、调试等的菜单栏。
* **B**：这个纸张图标用于创建新文件。
* **C**：如果你的 Raspberry Pi Pico 2 W 已连接到电脑，你可以打开电脑或 Pico 上已有的文件。
* **D**：点击软盘图标即可保存代码。你还可以选择将代码保存到电脑或 Raspberry Pi Pico 2 W。
* **E**：播放图标用于运行代码。运行代码前，如果尚未保存，请先保存。
* **F**：调试图标用于调试代码。编写代码时，你不可避免地会遇到错误。错误有多种形式，包括语法错误和逻辑错误。调试是查找和排查错误的工具。

.. note::

    当选择 MicroPython (Raspberry Pi Pico).COMxx 作为解释器时，无法使用调试工具。
    
    要调试代码，请将解释器选择为默认解释器，调试完成后再将其保存到电脑。

    现在，你可以再次选择 MicroPython (Raspberry Pi Pico).COMxx 解释器，点击另存为按钮，再点击保存按钮，将调试后的代码保存到 Raspberry Pi Pico 2 W。

* 点击 Degug（调试）图标后，你可以使用 G、H、I 箭头图标逐步运行程序。每次点击箭头，都会出现一条黄色高亮条，指示正在执行哪一行或哪一段 Python 代码。

    * **G**：单步跳跃，即跳到下一行或下一个代码块。
    * **H**：单步执行，即深入执行每个组成部分。
    * **I**：退出调试器。
* **J**：点击它可从调试模式返回运行模式。
* **K**：使用停止图标停止运行代码。
* **L**：脚本区，可在此编写 Python 代码。
* **M**：Python Shell，可在此输入单条命令，按回车键后该命令就会运行并输出运行程序的信息。这也称为 REPL，意为“读取、求值、打印、循环”。
* **N**：解释器，显示当前运行程序所用的 Python 版本，点击可手动切换为其他版本。

.. note::

   **没有 MicroPython (Raspberry Pi Pico 2 W) 解释器选项？**

   * 确保 Pico 已通过 USB 数据线连接到电脑。
   * Raspberry Pi Pico 2 W 解释器仅在 Thonny 3.3.3 或更高版本中提供。如果你使用的是旧版本，请更新。
