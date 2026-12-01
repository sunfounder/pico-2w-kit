.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

1.1 MicroPython 简介
======================================

MicroPython 是用 C 语言编写的、与 Python 3 高度兼容的编程语言的软件实现，并针对在微控制器上运行做了优化。

MicroPython 由将 Python 编译为字节码的编译器以及该字节码的运行时解释器组成。用户会看到一个交互式提示符（REPL），可立即执行支持的命令。它还包含一组精选的核心 Python 库；MicroPython 提供的模块可让程序员访问底层硬件。

* 参考：`MicroPython - 维基百科 <https://en.wikipedia.org/wiki/MicroPython>`_

故事从这里开始
--------------------------------

2013 年，Damien George 发起了一场众筹活动（Kickstarter），情况从此改变。

Damien 当时是剑桥大学的本科生，也是一位热衷机器人编程的开发者。他想把 Python 的世界从 GB 级机器缩小到 KB 级。他的 Kickstarter 众筹活动旨在支持他的开发工作，让他把概念验证变成完整的实现。

MicroPython 得到了一个多元的 Pythonista 社区的支持，他们非常希望看到该项目取得成功。

除了测试和支持代码库之外，开发者们还提供了教程、代码库和硬件移植，因此 Damien 能够专注于项目的其他方面。

* 参考：`realpython <https://realpython.com/micropython/>`_

为什么选择 MicroPython？
----------------------------

尽管最初的 Kickstarter 众筹活动将 MicroPython 以搭载 STM32F4 的开发板“pyboard”形式发布，但 MicroPython 支持许多基于 ARM 的产品架构。主线支持的移植包括 ARM Cortex-M（多种 STM32 开发板、TI CC3200/WiPy、Teensy 开发板、Nordic nRF 系列、SAMD21 和 SAMD51）、ESP8266、ESP32、16 位 PIC、Unix、Windows、Zephyr 和 JavaScript。其次，MicroPython 可以实现快速反馈，因为你可以使用 REPL 交互式输入命令并获得响应。你甚至可以修改代码并立即运行，而不必经历代码—编译—上传—执行的循环。

虽然 Python 也有这些优势，但对于 Raspberry Pi Pico 这类微控制器开发板来说，它们体积小、结构简单、内存有限，根本无法运行完整的 Python。这就是 MicroPython 出现的原因：它保留了 Python 的主要特性，并新增了许多特性以适配这些微控制器开发板。

接下来你将学习如何将 MicroPython 安装到 Raspberry Pi Pico。

* 参考：`MicroPython - 维基百科 <https://en.wikipedia.org/wiki/MicroPython>`_
* 参考：`realpython <https://realpython.com/micropython/>`_
