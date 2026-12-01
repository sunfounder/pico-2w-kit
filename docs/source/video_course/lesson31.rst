.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第31课：无传感器的远程气象站项目
=============================================================================

本教程介绍如何使用 Raspberry Pi Pico W 制作一个无传感器的气象站：

* **连接 WiFi**：导入库，并使用 WLAN 对象连接 WiFi。
* **获取天气数据**：使用 OpenWeatherMap API 获取实时天气数据，需要 API Key。
* **解析 JSON 数据**：从 JSON 响应中提取温度、湿度、气压、日出和日落时间。
* **代码解析**：使用 ``urequests.get()`` 获取数据、转换 Unix 时间并调整气压单位。
* **显示天气数据**：打印温度、湿度、气压、天气状况和风速。
* **作业**：添加显示屏，制作一个可移动、由电池盒供电的气象站。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/hbcA90S7Jtk?si=mHMxKUEEpqiYM7DA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
