.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_micro_switch:

微动开关
========================

|img_micro_switch|

微动开关的结构非常简单。开关的主要部件有：

|img_micro_switch2|

* 1.推杆（执行器）
* 2.外壳盖
* 3.动片
* 4.支架
* 5.壳体
* 6.NO 端子：常开
* 7.NC 端子：常闭
* 8.触点
* 9.动臂


微动开关与物体发生物理接触后，其触点会改变位置。基本工作原理如下。

当推杆处于释放或静止位置时。

* 常闭电路可以通电。
* 常开电路处于电气绝缘状态。

当推杆被按下或切换时。

* 常闭电路断开。
* 常开电路闭合。

|img_micro_switch1|

 **示例**

* :ref:`py_micro` （适用于 MicroPython 用户）
* :ref:`ar_micro` （适用于 Arduino 用户）

.. * :ref:`per_service_bell` (For Piper Make User)
