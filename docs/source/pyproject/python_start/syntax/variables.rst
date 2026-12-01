.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

变量
==========
变量是用于存储数据值的容器。

创建变量非常简单。你只需要为它命名并赋予一个值。赋值时不需要指定变量的数据类型，因为变量是一个引用，它通过赋值来访问不同数据类型的对象。

变量命名必须遵循以下规则：

* 变量名只能包含数字、字母和下划线
* 变量名的第一个字符必须是字母或下划线
* 变量名区分大小写

创建变量
------------------
MicroPython 中没有用于声明变量的命令。变量在第一次赋值时创建。不需要使用任何特定的类型声明，设置变量之后甚至可以改变其类型。



.. code-block:: python

    x = 8       # x is of type int
    x = "lily" # x is now of type str
    print(x)

>>> %Run -c $EDITOR_CONTENT lily


类型转换
-------------
如果你想为变量指定数据类型，可以通过类型转换实现。



.. code-block:: python

    x = int(5)    # y will be 5
    y = str(5)    # x will be '5'
    z = float(5)  # z will be 5.0
    print(x,y,z)

>>> %Run -c $EDITOR_CONTENT 5 5 5.0

获取类型
-------------------
你可以使用 `type()` 函数获取变量的数据类型。



.. code-block:: python

    x = 5
    y = "hello"
    z = 5.0
    print(type(x),type(y),type(z))

>>> %Run -c $EDITOR_CONTENT <class 'int'> <class 'str'> <class 'float'>

单引号还是双引号？
---------------------------

在 MicroPython 中，可以使用单引号或双引号来定义字符串变量。



.. code-block:: python

    x = "hello"
    # is the same as
    x = 'hello'

区分大小写
---------------------
变量名区分大小写。



.. code-block:: python

    a = 5
    A = "lily"
    #A will not overwrite a
    print(a, A)

>>> %Run -c $EDITOR_CONTENT 5 lily


