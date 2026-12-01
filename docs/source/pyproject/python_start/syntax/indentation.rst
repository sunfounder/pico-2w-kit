.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

缩进
=============

缩进是指代码行开头的空格。与标准 Python 程序一样，MicroPython 程序通常从上到下运行：它依次遍历每一行，在解释器中运行，然后继续下一行，就像你在 Shell 中逐行输入一样。不过，仅仅逐行浏览指令列表的程序并不算聪明，因此 MicroPython 和 Python 一样，有自己的方法来控制程序执行的顺序：缩进。

在 print() 之前必须至少留一个空格，否则会出现 "Invalid syntax" 错误提示。通常建议统一按 Tab 键来规范空格。



.. code-block:: python

    if 8 > 5:
    print("Eight is greater than Five!")

>>> %Run -c $EDITOR_CONTENT Traceback (most recent call last): File "<stdin>", line 2 SyntaxError: invalid syntax

同一段代码块中必须使用相同数量的空格，否则 Python 会报错。


.. code-block:: python

    if 8 > 5:
    print("Eight is greater than Five!")
            print("Eight is greater than Five")
            
>>> %Run -c $EDITOR_CONTENT Traceback (most recent call last): File "<stdin>", line 2 SyntaxError: invalid syntax
