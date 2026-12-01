.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

if else 语句
================

当我们希望仅在满足某个条件时才执行代码时，就需要做出判断。

if
--------------------
.. code-block:: python

    if test expression:
        statement(s)

这里，程序会求值 ``test expression``，仅当 ``test expression`` 为 True 时才执行 ``statement``。

如果 ``test expression`` 为 False，则 ``statement(s)`` 不会执行。

在 MicroPython 中，缩进表示 ``if`` 语句的语句体。语句体以缩进开始，到第一条未缩进的行结束。

Python 将非零值解释为“True”。None 和 0 被解释为“False”。

**if 语句流程图**

.. image:: img/if_statement.png

**示例**

.. code-block:: python

    num = 8
    if num > 0:
        print(num, "is a positive number.")
    print("End with this line")

>>> %Run -c $EDITOR_CONTENT 8 is a positive number. End with this line



if...else
-----------------------

.. code-block:: python

    if test expression:
        Body of if
    else:
        Body of else

``if..else`` 语句会求值 ``test expression``，仅当测试条件为 ``True`` 时才执行 ``if`` 的语句体。

如果条件为 ``False``，则执行 ``else`` 的语句体。使用缩进来分隔这些代码块。

**if...else 语句流程图**

.. image:: img/if_else.png

**示例**

.. code-block:: python

    num = -8
    if num > 0:
        print(num, "is a positive number.")
    else:
        print(num, "is a negative number.")

>>> %Run -c $EDITOR_CONTENT
-8 是负数。



if...elif...else
--------------------

.. code-block:: python

    if test expression:
        Body of if
    elif test expression:
        Body of elif
    else: 
        Body of else

``Elif`` 是 ``else if`` 的缩写。它允许我们检查多个表达式。

如果 ``if`` 的条件为 False，则检查下一个 elif 块的条件，依此类推。

如果所有条件都为 ``False``，则执行 ``else`` 的语句体。

根据条件，多个 ``if...elif...else`` 块中只有一个会被执行。

``if`` 块只能有一个 ``else`` 块，但可以有多个 ``elif`` 块。

**if...elif...else 语句流程图**

.. image:: img/if_elif_else.png

**示例**

.. code-block:: python

    x = 10
    y = 9

    if x > y:
        print("x is greater than y")
    elif x == y:
        print("x and y are equal")
    else:
        print("x is greater than y")

>>> %Run -c $EDITOR_CONTENT x is greater than y


嵌套 if
---------------------

我们可以将一个 if 语句嵌入到另一个 if 语句中，这称为嵌套 if 语句。

**示例**

.. code-block:: python

    x = 67

    if x > 10:
        print("Above ten,")
        if x > 20:
            print("and also above 20!")
        else:
            print("but not above 20.")

>>> %Run -c $EDITOR_CONTENT Above ten, and also above 20!