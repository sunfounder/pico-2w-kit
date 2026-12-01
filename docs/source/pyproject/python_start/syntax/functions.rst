.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

函数
==============

在 MicroPython 中，函数是一组执行特定任务的相关语句。

函数有助于将程序分解为更小的模块化代码块。随着我们的计划越来越大，函数使其更有条理、更易管理。

此外，它避免了重复，使代码可复用。

创建函数
------------------

.. code-block::

    def function_name(parameters): 
        """docstring"""
        statement(s)

* 函数使用 ``def`` 关键字定义

* 函数名用于唯一标识该函数。函数命名与变量命名相同，都遵循以下规则。
    
   * 只能包含数字、字母和下划线。
   * 第一个字符必须是字母或下划线。
   * 区分大小写。

* 参数（实参），我们通过它们向函数传递值。它们是可选的。

* 冒号（:）表示函数头的结束。

* 可选的文档字符串，用于描述函数的功能，我们通常使用三引号，以便文档字符串可以扩展到多行。

* 一条或多条构成函数体的有效 MicroPython 语句。语句必须具有相同的缩进级别（通常是 4 个空格）。

* 每个函数至少需要一条语句，但如果由于某种原因某个函数不包含任何语句，请填入 pass 语句以避免出错。

* 可选的 ``return`` 语句，用于从函数返回值。


调用函数
-------------------

要调用函数，请在函数名后加上括号。



.. code-block:: python

    def my_function():
        print("Your first function")

    my_function()

>>> %Run -c $EDITOR_CONTENT Your first function

return 语句
-----------------------

return 语句用于退出函数并返回到调用它的位置。

**return 的语法**

.. code-block:: python

    return [expression_list]

该语句可以包含一个表达式，该表达式会被求值并返回一个值。如果语句中没有表达式，或函数中不存在 ``return`` 语句，函数将返回 ``None`` 对象。



.. code-block:: python

    def my_function():
            print("Your first function")

    print(my_function())

>>> %Run -c $EDITOR_CONTENT Your first function None

这里 ``None`` 是返回值，因为没有使用 ``return`` 语句。

参数
-------------

信息可以作为参数传递给函数。

在函数名后的括号中指定参数。你可以按需添加任意多个参数，只需用逗号分隔。



.. code-block:: python

    def welcome(name, msg):
        """This is a welcome function for
        the person with the provided message"""
        print("Hello", name + ', ' + msg)

    welcome("Lily", "Welcome to China!")

>>> %Run -c $EDITOR_CONTENT Hello Lily, Welcome to China!


参数的数量
*************************

默认情况下，调用函数时必须使用正确数量的参数。也就是说，如果你的函数需要 2 个参数，就必须用 2 个参数调用该函数，不能多也不能少。



.. code-block:: python

    def welcome(name, msg):
        """This is a welcome function for
        the person with the provided message"""
        print("Hello", name + ', ' + msg)

    welcome("Lily", "Welcome to China!")

这里，函数 welcome() 有 2 个参数。

由于我们用两个参数调用了该函数，函数运行正常，没有出现任何错误。

如果使用不同数量的参数调用它，解释器会显示错误信息。

以下是对该函数的调用，分别为传入一个参数和不传参数，以及它们各自的错误信息。

.. code-block::

    welcome("Lily")＃Only one argument

>>> %Run -c $EDITOR_CONTENT Traceback (most recent call last): File "<stdin>", line 6, in <module> TypeError: function takes 2 positional arguments but 1 were given

.. code-block::

    welcome()＃No arguments

>>> %Run -c $EDITOR_CONTENT Traceback (most recent call last): File "<stdin>", line 6, in <module> TypeError: function takes 2 positional arguments but 0 were given


默认参数
*************************

在 MicroPython 中，我们可以使用赋值运算符（=）为参数提供默认值。

如果我们调用函数时不传参数，它就会使用默认值。



.. code-block:: python

    def welcome(name, msg = "Welcome to China!"):
        """This is a welcome function for
        the person with the provided message"""
        print("Hello", name + ', ' + msg)
    welcome("Lily")

>>> %Run -c $EDITOR_CONTENT Hello Lily, Welcome to China!

在这个函数中，参数 ``name`` 没有默认值，调用时必须提供（强制）。

另一方面，参数 ``msg`` 的默认值是“Welcome to China!”。因此它在调用时是可选的。如果提供了值，它将覆盖默认值。

函数中任意数量的参数都可以有默认值。但是，一旦某个参数有默认值，其右侧的所有参数也必须具有默认值。

这意味着非默认参数不能跟在默认参数之后。

例如，如果我们将上述函数头定义为：

.. code-block:: python

    def welcome(name = "Lily", msg):

我们将收到以下错误信息：

>>> %Run -c $EDITOR_CONTENT Traceback (most recent call last): File "<stdin>", line 1, in <module> SyntaxError: non-default argument follows default argument


关键字参数
**************************

当我们用某些值调用函数时，这些值将根据其位置分配给相应的参数。

例如，在上面的函数 welcome() 中，当我们以 welcome("Lily", "Welcome to China") 调用它时，值 "Lily" 被赋给 ``name``，同样 "Welcome to China" 被赋给参数 ``msg``。

MicroPython 允许使用关键字参数调用函数。当我们以这种方式调用函数时，参数的顺序（位置）可以改变。

.. code-block:: python

    # keyword arguments
    welcome(name = "Lily",msg = "Welcome to China!")

    # keyword arguments (out of order)
    welcome(msg = "Welcome to China！",name = "Lily") 

    #1 positional, 1 keyword argument
    welcome("Lily", msg = "Welcome to China!")

如我们所见，在函数调用中可以混合使用位置参数和关键字参数。但必须记住，关键字参数必须放在位置参数之后。

在关键字参数之后使用位置参数会导致错误。

例如，如果函数调用如下：

.. code-block:: python

    welcome(name="Lily","Welcome to China!")

将导致错误：

>>> %Run -c $EDITOR_CONTENT Traceback (most recent call last): File "<stdin>", line 5, in <module> SyntaxError: non-keyword arg after keyword arg


任意参数
********************

有时，你事先并不知道将传递给函数的参数数量。

在函数定义中，我们可以在参数名前加一个星号（*）。



.. code-block:: python

    def welcome(*names):
        """This function welcomes all the person
        in the name tuple"""
        #names is a tuple with arguments
        for name in names:
            print("Welcome to China!", name)
            
    welcome("Lily","John","Wendy")

>>> %Run -c $EDITOR_CONTENT Welcome to China! Lily Welcome to China! John Welcome to China! Wendy

这里，我们用多个参数调用了函数。这些参数在传入函数之前会被打包成一个元组。

在函数内部，我们使用 for 循环取出所有参数。

递归
----------------
在 Python 中，我们知道一个函数可以调用其他函数。函数甚至可以调用自身。这类构造称为递归函数。

这样做的好处是，你可以通过循环处理数据来得到结果。

开发者使用递归时应格外小心，因为很容易写出永不终止的函数，或占用过多内存或处理器资源的函数。不过，如果编写正确，递归可以是一种非常高效且数学上优雅的编程方法。



.. code-block:: python

    def rec_func(i):
        if(i > 0):
            result = i + rec_func(i - 1)
            print(result)
        else:
            result = 0
        return result

    rec_func(6)

>>> %Run -c $EDITOR_CONTENT 1 3 6 10 15 21

在这个示例中，rec_func() 是我们定义的一个调用自身的函数（“递归”）。我们使用变量 ``i`` 作为数据，每次递归时它都会递减（-1）。当条件不大于 0（即为 0）时，递归结束。

对于新手开发者来说，理解它的工作原理可能需要一些时间，最好的测试方式就是动手测试并修改它。

**递归的优点**

* 递归函数使代码看起来简洁优雅。
* 使用递归可以将复杂任务分解为更简单的子问题。
* 与使用嵌套迭代相比，用递归生成序列更容易。

**递归的缺点**

* 有时递归背后的逻辑很难理清。
* 递归调用代价高昂（效率低），因为它们占用大量内存和时间。
* 递归函数难以调试。
