.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

第32课：可移动气象站项目
=============================================================================

本教程介绍如何使用 Raspberry Pi Pico W 制作一个可移动的气象站：

* **连接 WiFi**：导入库、创建 WLAN 对象并连接 WiFi。
* **获取天气数据**：使用 OpenWeatherMap API 获取实时天气数据，需要 API Key。
* **解析 JSON 数据**：从 JSON 响应中提取温度、湿度、气压、日出和日落时间。
* **在 OLED 上显示数据**：设置并连接 OLED 显示屏，使用 ``ssd1306`` 库，在循环中更新屏幕上的天气数据。
* **为设备供电**：使用电池盒为 Raspberry Pi Pico W 供电，以便随身携带。
* **代码解析**：初始化 OLED、连接 WiFi、获取并显示天气数据，并设置循环定时更新。
* **作业**：添加一个 RGB LED，根据温度、湿度或风速指示天气状况。



**视频**

.. raw:: html

    <iframe width="700" height="500" src="https://www.youtube.com/embed/zovC4CvR1Hw?si=d_lhJvfzTC3pR5cS" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
