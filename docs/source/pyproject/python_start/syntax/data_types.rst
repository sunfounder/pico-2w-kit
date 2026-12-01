.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

数据类型
============

内置数据类型
---------------------
MicroPython 有以下数据类型：

* 文本类型：str
* 数值类型：int、float、complex
* 序列类型：list、tuple、range
* 映射类型：dict
* 集合类型：set、frozenset
* 布尔类型：bool
* 二进制类型：bytes、bytearray、memoryview

获取数据类型
-----------------------------
使用 ``type()`` 函数可以获取任何对象的数据类型：



.. code-block:: python

    a = 6.8
    print(type(a))

>>> %Run -c $EDITOR_CONTENT <class 'float'>

设置数据类型
----------------------
MicroPython 不需要专门设置数据类型，在你给变量赋值时类型就已确定。



.. code-block:: python

    x = "welcome"
    y = 45
    z = ["apple", "banana", "cherry"]

    print(type(x))
    print(type(y))
    print(type(z))

>>> %Run -c $EDITOR_CONTENT <class 'str'> <class 'int'> <class 'list'>
>>> 

指定具体数据类型
----------------------------------

如果要指定数据类型，可以使用以下构造函数：

.. list-table:: 
    :widths: 25 10
    :header-rows: 1

    *   - 示例
        - 数据类型
    *   - x = int(20)
        - int
    *   - x = float(20.5)
        - float
    *   - x = complex(1j)
        - complex
    *   - x = str("Hello World")
        - str
    *   - x = list(("apple", "banana", "cherry"))
        - list
    *   - x = tuple(("apple", "banana", "cherry"))
        - tuple
    *   - x = range(6)
        - range
    *   - x = dict(name="John", age=36)
        - dict
    *   - x = set(("apple", "banana", "cherry"))
        - set
    *   - x = frozenset(("apple", "banana", "cherry"))
        - frozenset
    *   - x = bool(5)
        - bool
    *   - x = bytes(5)
        - bytes
    *   - x = bytearray(5)
        - bytearray
    *   - x = memoryview(bytes(5))
        - memoryview

你可以打印其中一些来查看结果。



.. code-block:: python

    a = float(20.5)
    b = list(("apple", "banana", "cherry"))
    c = bool(5)

    print(a)
    print(b)
    print(c)

>>> %Run -c $EDITOR_CONTENT
20.5 ['apple', 'banana', 'cherry'] True
>>> 

类型转换
----------------
你可以使用 int()、float() 和 complex() 方法将一种类型转换为另一种类型：因此 Python 中的类型转换是通过构造函数完成的：

* int() - 从整数字面量、浮点字面量（去掉所有小数）或字符串字面量（前提是该字符串表示一个整数）构造整数
* float() - 从整数字面量、浮点字面量或字符串字面量（前提是该字符串表示浮点数或整数）构造浮点数
* str() - 从多种数据类型构造字符串，包括字符串、整数字面量和浮点字面量



.. code-block:: python

    a = float("5")
    b = int(3.7)
    c = str(6.0)

    print(a)
    print(b)
    print(c)

注意：不能将复数转换为其他数字类型。