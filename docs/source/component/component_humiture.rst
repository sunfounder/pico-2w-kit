.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _cpn_dht11:

DHT11 温湿度传感器
=============================

DHT11 数字温湿度传感器是一款复合传感器，可为温度和湿度提供经过校准的数字输出。它结合了先进的数字信号处理与可靠的温湿度传感技术，具有高可靠性和优异的长期稳定性。

该传感器集成了电阻式湿敏元件和用于测温的 NTC 热敏电阻，并配有一颗高性能 8 位微控制器进行精确的数据处理。

.. The schematic diagram of the Humiture Sensor Module is as shown following: |img_Hum-sch| 

它只有三个引脚可供使用：VCC、GND 和 DATA。通信过程由 DATA 线向 DHT11 发送起始信号开始，DHT11 接收信号后返回应答信号。随后主机接收应答信号，并开始接收 40 位温湿度数据（8 位湿度整数 + 8 位湿度小数 + 8 位温度整数 + 8 位温度小数 + 8 位校验和）。

|img_Dht11|

**特性**

    #. 湿度测量范围：20 - 90%RH
    #. 温度测量范围：0 - 60℃
    #. 输出表示温度和湿度的数字信号
    #. 工作电压：DC 5V；PCB 尺寸：2.0 x 2.0 cm
    #. 湿度测量精度：±5%RH
    #. 温度测量精度：±2℃


* `DHT11 数据手册 <http://wiki.sunfounder.cc/images/c/c7/DHT11_datasheet.pdf>`_

**示例**

* :ref:`py_dht11` （适用于 MicroPython 用户）
* :ref:`py_iot_adafruitio` （适用于 MicroPython 用户）
* :ref:`py_iot_sunfounder_controller_plant` （适用于 MicroPython 用户）
* :ref:`py_iot_ble_home` （适用于 MicroPython 用户）
* :ref:`ar_dht11` （适用于 Arduino 用户）