.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

运算符
============
运算符用于对变量和值执行运算。

* `算术运算符`

* `赋值运算符`

* `比较运算符`

* `逻辑运算符`

* `身份运算符`

* `成员运算符`

* `位运算符`



算术运算符
----------------------
你可以使用算术运算符进行一些常见的数学运算。

.. list-table:: 
    :widths: 10 30
    :header-rows: 1

    *   - 运算符
        - 名称
    *   - ``+``
        - 加法
    *   - ``-``
        - 减法
    *   - ``*``
        - 乘法
    *   - ``/``
        - 除法
    *   - ``%``
        - 取模
    *   - ``**``
        - 幂运算
    *   - ``//``
        - 向下取整除法



.. code-block:: python

    x = 5
    y = 3

    a = x + y
    b = x - y
    c = x * y
    d = x / y
    e = x % y
    f = x ** y
    g = x // y

    print(a)
    print(b)
    print(c)
    print(d)
    print(e)
    print(f)
    print(g)

>>> %Run -c $EDITOR_CONTENT 8 2 15
1.666667
2
125
1
8
2
15
>>> 



赋值运算符
---------------------

赋值运算符用于为变量赋值。

.. list-table:: 
    :widths: 10 30 30
    :header-rows: 1

    *   - 运算符
        - 示例
        - 等同于
    *   - ``=``
        - a = 6
        - a =6
    *   - ``+=``
        - a += 6
        - a = a + 6
    *   - ``-=``
        - a -= 6
        - a = a - 6
    *   - ``*=``
        - a \*= 6
        - a = a * 6
    *   - ``/=``
        - a /= 6
        - a = a / 6
    *   - ``%=``
        - a %= 6
        - a = a % 6
    *   - ``**=``
        - a \*\* = 6
        - a = a ** 6
    *   - ``//=``
        - a //= 6
        - a = a // 6
    *   - ``&=``
        - a &= 6
        - a = a & 6
    *   - ``|=``
        - a \|= 6
        - a = a | 6
    *   - ``^=``
        - a ^= 6
        - a = a ^ 6
    *   - ``>>=``
        - a >>= 6
        - a = a \>\> 6
    *   - ``<<=``
        - a <<= 6
        - a = a << 6



.. code-block:: python

    a = 6

    a *= 6
    print(a)

>>> %Run test.py 36
>>> 


比较运算符
------------------------
比较运算符用于比较两个值。

.. list-table:: 
    :widths: 10 30
    :header-rows: 1

    *   - 运算符
        - 名称
    *   - ``==``
        - 等于
    *   - ``!=``
        - 不等于
    *   - ``<``
        - 小于
    *   - ``>``
        - 大于
    *   - ``>=``
        - 大于或等于
    *   - ``<=``
        - 小于或等于




.. code-block:: python

    a = 6
    b = 8

    print(a>b)

>>> %Run test.py False
>>> 

返回 **False**，因为 **a** 小于 **b**。


逻辑运算符
-----------------------

逻辑运算符用于组合条件语句。

.. list-table:: 
    :widths: 10 30
    :header-rows: 1

    *   - 运算符
        - 说明
    *   - ``and``
        - 如果两个语句都为真，则返回 True
    *   - ``or``
        - 如果其中一个语句为真，则返回 True
    *   - ``not``
        - 对结果取反：如果结果为真，则返回 False

.. code-block:: python

    a = 6
    print(a > 2 and a < 8)

>>> %Run -c $EDITOR_CONTENT True
>>> 


身份运算符
------------------------

身份运算符用于比较对象，不是比较它们是否相等，而是比较它们是否为同一对象、是否位于同一内存位置。

.. list-table:: 
    :widths: 10 30
    :header-rows: 1

    *   - 运算符
        - 说明
    *   - ``is``
        - 如果两个变量是同一对象，则返回 True
    *   - ``is not``
        - 如果两个变量不是同一对象，则返回 True

.. code-block:: python

    a = ["hello", "welcome"]
    b = ["hello", "welcome"]
    c = a

    print(a is c)
    # returns True because z is the same object as x

    print(a is b)
    # returns False because x is not the same object as y, even if they have the same content

    print(a == b)
    # returns True because x is equal to y

>>> %Run -c $EDITOR_CONTENT True False True
>>> 


成员运算符
----------------------
成员运算符用于测试某个序列是否存在于对象中。

.. list-table:: 
    :widths: 10 30
    :header-rows: 1

    *   - 运算符
        - 说明
    *   - ``in``
        - 如果对象中存在具有指定值的序列，则返回 True
    *   - ``not in``
        - 如果对象中不存在具有指定值的序列，则返回 True

.. code-block:: python

    a = ["hello", "welcome", "Goodmorning"]

    print("welcome" in a)

>>> %Run -c $EDITOR_CONTENT True
>>> 


位运算符
------------------------

位运算符用于比较（二进制）数。

.. list-table:: 
    :widths: 10 20 50
    :header-rows: 1

    *   - 运算符
        - 名称
        - 说明
    *   - ``&``
        - 与（AND）
        - 如果两个位都为 1，则将每一位设为 1
    *   - ``|``
        - 或（OR）
        - 如果两个位中有一个为 1，则将每一位设为 1
    *   - ``^``
        - 异或（XOR）
        - 如果两个位中只有一个为 1，则将每一位设为 1
    *   - ``~``
        - 非（NOT）
        - 反转所有位
    *   - ``<<``
        - 零填充左移
        - 左移：从右侧推入零，让最左侧的位溢出
    *   - ``>>``
        - 有符号右移
        - 右移：从左侧推入最左侧位的副本，让最右侧的位溢出

.. code-block:: python

    num = 2

    print(num & 1)
    print(num | 1)
    print(num << 1)

>>> %Run -c $EDITOR_CONTENT 0 3 4
>>>
