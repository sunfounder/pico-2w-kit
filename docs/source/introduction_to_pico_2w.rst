.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_pico_2w:

认识 Pico 2 W
=======================================

|pico_2w_side|

Raspberry Pi Pico 2 W 具备 2.4GHz 802.11n 无线局域网和 Bluetooth 5.2，让你在 IoT 或智能产品设计中拥有更大的灵活性，也为项目带来更多可能。它可以在 station 和 access-point 两种模式下工作。C 和 MicroPython 开发者都能完整使用其网络功能。Raspberry Pi Pico 2 W 将 RP2350 与 4MB 闪存搭配，并配有支持 1.8–5.5V 输入电压的电源芯片。它提供 26 个 GPIO 引脚，其中 3 个可用作模拟输入，引脚位于 0.1”间距的通孔焊盘上，并带半孔边缘。Raspberry Pi Pico 2 W 既可单独购买，也提供 480 片卷装，便于自动化装配。

特性
--------------
* RP2350 微控制器，带 4 MB 闪存。
* 板载单频 2.4GHz 无线接口。（802.11n、Bluetooth 5.2）
  - 支持 Bluetooth LE 的 Central 和 Peripheral 角色。
  - 支持 Bluetooth Classic。
* Micro USB B 端口，用于供电和数据传输。（也用于重新烧录闪存）
* 40 引脚、21mm×51mm 的 'DIP' 式 1mm 厚 PCB，带 0.1" 通孔引脚和边缘半孔。
  - 引出 26 个多功能 3.3V 通用 I/O（GPIO）
  - 23 个 GPIO 仅支持数字功能，其中 3 个还支持 ADC。
  - 可作为模块进行表面贴装。
* 3 引脚 Arm 串行线调试（SWD）端口。
* 简单而高度灵活的电源架构。
  - 多种供电方式，可方便地通过 micro USB、外部电源或电池盒为该单元供电。
* 1 × USB 1.1 控制器和 PHY，支持主机和设备模式。
* 3 x 可编程 I/O（PIO）模块，共 12 个状态机。
  - 灵活、可由用户编程的高速 I/O。
  - 可模拟 SD 卡和 VGA 等接口。
* 支持的输入电源为 1.8-5.5V DC。
* 工作温度 -20°C 至 +85°C。
* 半孔模块可直接焊接到载板上。
* 通过 USB 大容量存储进行拖放式编程。
* 精确的片上时钟。
* 温度传感器。
* 片上加速的整数与浮点运算库。

Pico 的引脚
---------------

|pico2w_pin|


.. list-table::
    :widths: 3 5 10
    :header-rows: 1

    *   - 名称
        - 说明
        - 功能
    *   - GP0-GP28
        - 通用输入/输出引脚
        - 可作为输入或输出，本身没有固定用途
    *   - GND
        - 0 伏接地
        - Pico 2 W 周围有多个 GND 引脚，便于接线。
    *   - RUN
        - 启用或禁用你的 Pico
        - 从另一个微控制器启动或停止你的 Pico 2 W。
    *   - GPxx_ADCx
        - 通用输入/输出或模拟输入
        - 既可用作模拟输入，也可用作数字输入或输出，但不能同时兼作两者。
    *   - ADC_VREF
        - 模数转换器（ADC）电压基准
        - 一个特殊的输入引脚，用于为所有模拟输入设置基准电压。
    *   - AGND
        - 模数转换器（ADC）0 V 接地
        - 与 ADC_VREF 引脚配合使用的专用接地端。
    *   - 3V3(O)
        - 3.3 V 电源
        - 3.3V 电源输出，与 Pico 2 W 内部工作电压相同，由 VSYS 输入生成。
    *   - 3v3(E)
        - 使能或禁用电源
        - 开启或关闭 3V3(O) 电源，也可以关闭 Pico 2 W。
    *   - VSYS
        - 2-5 V 电源
        - 直接连接到 Pico 内部电源的引脚，关闭它也会同时关闭 Pico 2 W。
    *   - VBUS
        - 5 V 电源
        - 从 Pico 的 Micro USB 端口取出的 5 V 电源，用于为需要高于 3.3 V 的硬件供电。

想获取 Raspberry Pi Pico 2 W 入门所需的全部资料，最好的去处是 `这里 <https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html>`_

或者点击下方链接：

* `Raspberry Pi Pico 2 产品简介 <https://datasheets.raspberrypi.com/pico/pico-2-product-brief.pdf>`_
* `Raspberry Pi Pico 2 W 数据手册 <https://datasheets.raspberrypi.com/picow/pico-2-w-datasheet.pdf>`_
* `Raspberry Pi Pico 入门：C/C++ 开发 <https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf>`_
* `Raspberry Pi Pico C/C++ SDK <https://datasheets.raspberrypi.com/pico/raspberry-pi-pico-c-sdk.pdf>`_
* `Raspberry Pi Pico C/C++ SDK 的 API 级 Doxygen 文档 <https://raspberrypi.github.io/pico-sdk-doxygen/>`_
* `Raspberry Pi Pico Python SDK <https://datasheets.raspberrypi.com/pico/raspberry-pi-pico-python-sdk.pdf>`_
* `Raspberry Pi RP2350 数据手册 <https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf>`_
* `RP2350 硬件设计 <https://datasheets.raspberrypi.com/rp2350/hardware-design-with-rp2350.pdf>`_
* `Raspberry Pi Pico W 设计文件 <https://datasheets.raspberrypi.com/picow/RPi-PicoW-PUBLIC-20220607.zip>`_
* `Raspberry Pi Pico W STEP 文件 <https://datasheets.raspberrypi.com/picow/PicoW-step.zip>`_
