.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

注释
=============

代码中的注释有助于我们理解代码，让整个代码更具可读性，并且在测试时注释掉部分代码，使这部分代码不运行。

单行注释
----------------------------

MicroPython 中的单行注释以 # 开头，其后的文本直到该行结束都被视为注释。注释可以放在代码之前或之后。

.. code-block:: python

    print("hello world") #This is a annotationhello world

>>> %Run -c $EDITOR_CONTENT hello world

注释不一定是用来说明代码的文字。你也可以注释掉部分代码，让 MicroPython 不运行该段代码。


.. code-block:: python

    #print("Can't run it！")
    print("hello world") #This is a annotationhello world

>>> %Run -c $EDITOR_CONTENT hello world

多行注释
------------------------------

如果要注释多行，可以使用多个 # 符号。

.. code-block:: python

    #This is a comment
    #written in
    #more than just one line
    print("Hello, World!")

>>> %Run -c $EDITOR_CONTENT Hello, World!

或者，你可以改用多行字符串来代替。

由于 MicroPython 会忽略未赋值给变量的字符串字面量，你可以在代码中添加多行字符串（三引号），并把注释写在其中：

.. code-block:: python

    """
    This is a comment
    written in
    more than just one line
    """
    print("Hello, World!")

>>> %Run -c $EDITOR_CONTENT Hello, World!

只要字符串没有被赋值给变量，MicroPython 在读取代码后就会忽略它，并将其视作多行注释。
