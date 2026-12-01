.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _syntax_forloop:

for 循环
============

``for`` 循环可以遍历任何项目序列，例如列表或字符串。

for 循环的语法格式如下：

.. code-block:: python

    for val in sequence:
        Body of for


这里，``val`` 是一个变量，在每次迭代中获取序列中该项的值。

循环会一直持续到序列中的最后一项。使用缩进将 ``for`` 循环体与其他代码分开。

**for 循环流程图**

.. image:: img/for_loop.png




.. code-block:: python

    numbers = [1, 2, 3, 4]
    sum = 0

    for val in numbers:
        sum = sum+val
        
    print("The sum is", sum)

>>> %Run -c $EDITOR_CONTENT The sum is 10

break 语句
-------------------------

使用 break 语句，我们可以在循环遍历完所有项目之前停止循环：



.. code-block:: python

    numbers = [1, 2, 3, 4]
    sum = 0

    for val in numbers:
        sum = sum+val
        if sum == 6:
            break
    print("The sum is", sum)

>>> %Run -c $EDITOR_CONTENT The sum is 6

continue 语句
--------------------------------------------

使用 ``continue`` 语句，我们可以停止循环的当前迭代，并继续下一次迭代：



.. code-block:: python

    numbers = [1, 2, 3, 4]

    for val in numbers:
        if val == 3:
            continue
        print(val)

>>> %Run -c $EDITOR_CONTENT 1 2 4

range() 函数
--------------------------------------------

我们可以使用 range() 函数生成数字序列。range(6) 会产生 0 到 5 之间的数字（共 6 个数字）。

我们也可以按 range(start, stop, step_size) 的形式定义起始值、终止值和步长。如果未提供，step_size 默认为 1。

从 range 的意义上说，该对象是“惰性”的，因为当我们创建对象时，它并不会生成其“包含”的每一个数字。然而，它不是迭代器，因为它支持 in、len 和 ``__getitem__`` 操作。

该函数不会把所有值都存储在内存中，否则效率会很低。因此它会记住起始值、终止值和步长，并在运行过程中生成下一个数字。

要强制该函数输出所有项目，我们可以使用 list() 函数。



.. code-block:: python

    print(range(6))

    print(list(range(6)))

    print(list(range(2, 6)))

    print(list(range(2, 10, 2)))

>>> %Run -c $EDITOR_CONTENT range(0, 6) [0, 1, 2, 3, 4, 5] [2, 3, 4, 5] [2, 4, 6, 8]


我们可以在 ``for`` 循环中使用 ``range()`` 遍历一个数字序列。它还可以与 len() 函数结合使用，通过索引遍历序列。



.. code-block:: python

    fruits = ['pear', 'apple', 'grape']

    for i in range(len(fruits)):
        print("I like", fruits[i])
        
>>> %Run -c $EDITOR_CONTENT I like pear I like apple I like grape

for 循环中的 else
--------------------------------

``for`` 循环还可以有一个可选的 ``else`` 块。如果用于循环的序列中的项目已耗尽，就会执行 ``else`` 部分。

``break`` 关键字可用于停止 ``for`` 循环。在这种情况下，``else`` 部分将被忽略。

因此，如果没有发生中断，``for`` 循环的 ``else`` 部分就会运行。



.. code-block:: python

    for val in range(5):
        print(val)
    else:
        print("Finished")

>>> %Run -c $EDITOR_CONTENT 0 1 2 3 4 Finished

如果循环被 break 语句停止，else 块将不会被执行。



.. code-block:: python


    for val in range(5):
        if val == 2: break
        print(val)
    else:
        print("Finished")

>>> %Run -c $EDITOR_CONTENT 0 1

