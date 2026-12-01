.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_reed:

2.9 感知磁性
================================

本课中，我们将学习如何使用 **干簧管** 配合 Raspberry Pi Pico 2 W 检测磁场是否存在。干簧管是一种利用磁场工作的简单电气开关。当磁铁靠近开关时，其内部触点闭合，接通电路。
* :ref:`cpn_reed`

**所需器件**

本项目需要以下器件。

购买整套套件会更方便，链接如下：

.. list-table::
    :widths: 20 20 20
    :header-rows: 1

    *   - 名称
        - 套件中的物品
        - 链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|


也可以在下方链接中单独购买。


.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件
        - 数量
        - 链接

    *   - 1
        - :ref:`cpn_pico_2w`
        - 1
        - |link_pico2w_buy|
    *   - 2
        - Micro USB 线
        - 1
        - 
    *   - 3
        - :ref:`cpn_breadboard`
        - 1
        - |link_breadboard_buy|
    *   - 4
        - :ref:`cpn_wire`
        - 若干
        - |link_wires_buy|
    *   - 5
        - :ref:`cpn_resistor`
        - 1(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_reed`
        - 1
        - 

**认识干簧管**

干簧管由两片密封在玻璃管中的薄金属簧片组成。这两片簧片由铁磁材料制成，彼此间隔很小。在没有磁场时，簧片分开，开关处于 **断开** 状态。当磁铁靠近开关时，簧片被磁化，相互吸引，从而接通电路。

* **附近无磁铁**：开关 **断开**，电路不导通。
* **附近有磁铁**：开关 **闭合**，电路导通。

|img_reed_sche|

**原理图**

|sch_reed|

默认情况下，GP14 为低电平；当磁铁靠近干簧管时，GP14 会变为高电平。

10K 电阻的作用是在没有磁铁靠近时让 GP14 保持稳定的低电平。

* **没有磁铁靠近**：

  * 干簧管处于 **断开** 状态。
  * **GP14** 通过下拉电阻连接到 **GND**。
  * GPIO 引脚读取到 **低电平** （0）。

* **磁铁靠近**：

  * 干簧管处于 **闭合** 状态。
  * **GP14** 通过干簧管连接到 **3.3V**。
  * GPIO 引脚读取到 **高电平** （1）。

**接线**

|wiring_reed|

**编写代码**

我们将编写一个 MicroPython 程序，检测磁铁靠近干簧管的情况并相应地打印消息。

.. note::

  * 从 ``pico-2w-kit-main/micropython`` 打开 ``2.9_feel_the_magnetism.py``，或把代码复制到 Thonny 中，然后点击 "Run" 或按 F5 运行。
  * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
  
.. code-block:: python

    import machine
    import utime

    # Initialize GP14 as an input pin
    reed_switch = machine.Pin(14, machine.Pin.IN)

    while True:
        if reed_switch.value() == 1:
            print("Magnet detected!")
            utime.sleep(1)  # Delay to avoid multiple detections

运行代码后，你将观察到以下现象：

* **附近没有磁铁**：不应出现任何消息。
* **把磁铁靠近**：控制台应显示 "Magnet detected!"。
* **移开磁铁**：消息不再出现。

**代码解析**

#. 导入模块：

   * ``import machine``：访问硬件功能。
   * ``import utime``：与时间相关的函数。

#. 初始化干簧管引脚：

   * ``reed_switch = machine.Pin(14, machine.Pin.IN)``：将 GP14 设置为输入引脚。

#. 主循环：

   * ``while True``：开始一个无限循环。
   * ``if reed_switch.value() == 1``：检查是否有磁铁靠近（GPIO 引脚读到高电平）。
   * ``print("Magnet detected!")``：输出一条消息。
   * ``utime.sleep(1)``：加入延时，避免消息被快速重复打印。

**使用中断实现高效检测**

与其在循环中不断轮询干簧管，不如使用中断来更高效地检测干簧管状态的变化。

使用中断可以省去对干簧管状态的持续检查，从而提高效率；事件发生时立即调用处理函数，也提升了响应速度。

使用中断修改后的代码。把磁铁靠近干簧管时，会显示 "Magnet detected!"。主程序仍可自由执行其他任务。

.. code-block:: python

    import machine

    # Initialize GP14 as an input pin with internal pull-down resistor
    reed_switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)

    def magnet_detected(pin):
        print("Magnet detected!")

    # Set up an interrupt on the rising edge (LOW to HIGH transition)
    reed_switch.irq(trigger=machine.Pin.IRQ_RISING, handler=magnet_detected)

* ``def magnet_detected(pin)``：中断触发时会自动调用该函数。
    
  * ``print("Magnet detected!")``：检测到磁铁时输出一条消息。

* ``reed_switch.irq(trigger=machine.Pin.IRQ_RISING, handler=magnet_detected)``：在干簧管引脚上配置中断。
     
  * ``trigger=machine.Pin.IRQ_RISING``：中断在上升沿触发（即引脚值从低电平变为高电平）。
  * ``handler=magnet_detected``：指定中断发生时调用的函数。

**实际应用**

* **安防系统**：检测门窗何时被打开。
* **位置检测**：确定机械中运动部件的位置。
* **接近检测**：当磁性物体靠近时触发事件。

**拓展实验**

* 控制一个 LED：

  用合适的电阻把 LED 连接到另一个 GPIO 引脚（如 GP15）。修改中断处理函数，在检测到磁铁时点亮 LED。
  
  .. code-block:: python
  
      import machine
  
      reed_switch = machine.Pin(14, machine.Pin.IN, machine.Pin.PULL_DOWN)
      led = machine.Pin(15, machine.Pin.OUT)
  
      def magnet_detected(pin):
          led.value(1)  # Turn on the LED
  
      # Set up an interrupt on the rising edge
      reed_switch.irq(trigger=machine.Pin.IRQ_RISING, handler=magnet_detected)
  
      # Main loop
      while True:
          # Turn off the LED when the magnet is not present
          if reed_switch.value() == 0:
              led.value(0)
          machine.sleep(100)
        
* 检测磁铁移开：

  为下降沿（磁铁被移开时）设置另一个中断。

  .. code-block:: python

    def magnet_removed(pin):
        print("Magnet removed!")

    reed_switch.irq(trigger=machine.Pin.IRQ_FALLING, handler=magnet_removed)

**小结**

把干簧管与 Raspberry Pi Pico 2 W 配合使用，可以检测磁场是否存在，从而实现从安防系统到互动项目等广泛的应用。掌握干簧管的接线方法和中断的使用，能提升你编写高效、响应及时的程序的能力。

**参考资料**

* |link_mpython_irq|