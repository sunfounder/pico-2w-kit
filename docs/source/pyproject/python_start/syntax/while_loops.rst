.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_syntax_while:

while 循环
====================

``while`` 语句用于循环执行程序，即在特定条件下循环执行程序，以处理需要重复处理的同一任务。

其基本形式为：

.. code-block:: python

    while test expression:
        Body of while


在 ``while`` 循环中，首先检查 ``test expression``。只有当 ``test expression`` 的值为 ``True`` 时，才进入 while 的循环体。完成一次迭代后，再次检查 ``test expression``。此过程一直持续到 ``test expression`` 的值为 ``False`` 为止。

在 MicroPython 中，``while`` 循环的循环体由缩进决定。

循环体以缩进开始，以第一条未缩进的行结束。

Python 将任何非零值解释为 ``True``。None 和 0 被解释为 ``False``。

**while 循环流程图**

.. image:: img/while_loop.png



.. code-block:: python

    x = 10

    while x > 0:
        print(x)
        x -= 1

>>> %Run -c $EDITOR_CONTENT 10 9 8 7 6 5 4 3 2 1


break 语句
--------------------

使用 break 语句，即使 while 条件为真，我们也可以停止循环：



.. code-block:: python

    x = 10

    while x > 0:
        print(x)
        if x == 6:
            break
        x -= 1

>>> %Run -c $EDITOR_CONTENT 10 9 8 7 6

带 else 的 while 循环
-------------------------
与 ``if`` 语句类似，``while`` 循环也可以有可选的 ``else`` 块。

如果 ``while`` 循环中的条件被求值为 ``False``，则执行 ``else`` 部分。



.. code-block:: python

    x = 10

    while x > 0:
        print(x)
        x -= 1
    else:
        print("Game Over")

>>> %Run -c $EDITOR_CONTENT 10 9 8 7 6 5 4 3 2 1 Game Over