.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

1.5 Thonny 快速指南
==================================

.. _open_run_code_py:

直接打开并运行代码
---------------------------------------------

项目中的代码部分会明确告诉你使用的是哪一个代码，因此双击 ``pico-2w-kit-main/micropython/`` 路径下带编号的 ``.py`` 文件即可打开。

不过，你必须先下载代码包并上传库，具体步骤请参见 :ref:`add_libraries_py`。

#. 打开代码。

    例如，``2.1_hello_led.py``。

    双击后，右侧会打开一个新窗口。你可以同时打开多个代码文件。

    |open_code|

#. 选择正确的解释器

    使用 micro USB 数据线将 Pico 2 W 连接到电脑，并选择“MicroPython (Raspberry Pi Pico)”解释器。

    |sec_inter|

#. 运行代码

    要运行脚本，点击 **Run current script** 按钮或按 F5。

    |run_it|

    如果代码中包含需要打印的信息，它会显示在 Shell 中；否则只会显示以下信息。

    如果 Thonny 中没有显示 Shell 窗口，请点击 **View** -> **Edit** 打开它。

        .. code-block::

            MicroPython vx.xx on xxxx-xx-xx; Raspberry Pi Pico 2 W  With RP2350

            Type "help()" for more information.
            >>> %Run -c $EDITOR_CONTENT

    * 第一行显示 MicroPython 的版本、日期和设备信息。
    * 第二行提示你输入“help()”以获取帮助。
    * 第三行是 Thonny 发出的命令，通知 Pico 2 W 上的 MicroPython 解释器运行脚本区的内容 - “EDITOR_CONTENT”。
    * 如果第三行之后还有信息，通常是你让 MicroPython 打印的信息，或代码的错误信息。


#. 停止运行

    |stop_it|

    要停止正在运行的代码，请点击 **Stop/Restart backend** 按钮。停止后 **%RUN -c $EDITOR_CONTENT** 命令会消失。

#. 保存或另存为

    按 **Ctrl+S** 或点击 Thonny 上的 **Save** 按钮，即可保存对已打开示例所做的修改。

    点击 **File** -> **Save As**，可以将代码另存为 Raspberry Pi Pico 2 W 中的单独文件。

    |save_as|

    选择 **Raspberry Pi Pico**。

    |sec_pico|

    输入文件名和扩展名 **.py** 后点击 **OK**。在 Raspberry Pi Pico 2 W 的驱动器上，你将看到已保存的文件。

    |sec_name|

    .. note::
        无论给代码起什么名字，最好能描述它是哪种代码，而不要起 ``abc.py`` 这样毫无意义的名字。如果将代码保存为 ``main.py``，它在通电时会自动运行。


创建文件并运行
---------------------------


代码会直接显示在代码部分。你可以按以下步骤将其复制到 Thonny 并运行。

#. 创建新文件

    打开 Thonny IDE，点击 **New** 按钮创建一个新的空白文件。

    |new_file|

#. 复制代码

    将项目中的代码复制到 Thonny IDE。

    |copy_file|

#. 选择正确的解释器

    用 micro USB 数据线将 Pico 2 W 连接到电脑，并在右下角选择“MicroPython (Raspberry Pi Pico)”解释器。

    |sec_inter|

#. 运行并保存代码

    你需要点击 **Run Current Script** 或直接按 F5 来运行。如果代码尚未保存，会弹出一个窗口，询问保存到 **This computer** 还是 **Raspberry Pi Pico**。

    |where_save|

    .. note::
        当你发出保存指令时，Thonny 会将程序保存到 Raspberry Pi Pico 2 W 上，因此即使你拔下 Pico 2 W 再插到别人的电脑上，你的程序依然完好。

    选择保存位置、命名文件并添加扩展名 **.py** 后，点击 OK。

    |sec_name|

    .. note::
        无论给代码起什么名字，最好能描述它是哪种代码，而不要起 ``abc.py`` 这样毫无意义的名字。如果将代码保存为 ``main.py``，它在通电时会自动运行。

    程序保存后会自动运行，你将在 Shell 区域看到以下信息。

    如果 Thonny 中没有显示 Shell 窗口，请点击 **View** -> **Edit** 打开它。


    .. code-block::

        MicroPython vx.xx.x on xxxx-xx-xx; Raspberry Pi Pico 2 W With RP2350

        Type "help()" for more information.
        >>> %Run -c $EDITOR_CONTENT


    * 第一行显示 MicroPython 的版本、日期和设备信息。
    * 第二行提示你输入“help()”以获取帮助。
    * 第三行是 Thonny 发出的命令，通知 Pico 2 W 上的 MicroPython 解释器运行脚本区的内容 - “EDITOR_CONTENT”。
    * 如果第三行之后还有信息，通常是你让 MicroPython 打印的信息，或代码的错误信息。


#. 停止运行

    |stop_it|

    要停止正在运行的代码，请点击 **Stop/Restart backend** 按钮。停止后 **%RUN -c $EDITOR_CONTENT** 命令会消失。

#. 打开文件

    打开已保存的代码文件有两种方法。

    * 第一种方法是点击 Thonny 工具栏上的打开图标，与保存程序时一样，系统会询问你要从 **this computer** 还是 **Raspberry Pi Pico** 打开，例如点击 **Raspberry Pi Pico**，你将看到保存在 Pico 2 W 上的所有程序列表。
    * 第二种是点击 **View**-> **File**-> 直接打开文件预览，然后双击对应的 ``.py`` 文件即可打开。

