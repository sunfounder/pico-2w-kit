.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_mpr121:

4.3 使用 MPR121 的电极键盘
========================================================

本课中，我们将学习如何使用 **MPR121 电容式触摸传感器** 配合 Raspberry Pi Pico 2 W 制作触摸键盘。MPR121 可检测最多 12 个电极上的触摸输入，这些电极可以连接到导线、铝箔，甚至香蕉等导电物体上！

* :ref:`cpn_mpr121`

**所需器件**

本项目需要以下器件。

购买整套套件会更方便，链接如下：

.. list-table::
    :widths: 20 20 20
    :header-rows: 1

    *   - 名称
        - 套件中的物品
        - 购买链接
    *   - Pico 2 W 入门套件
        - 450+
        - |link_pico2w_kit|

也可以在下方链接中单独购买。

.. list-table::
    :widths: 5 20 5 20
    :header-rows: 1

    *   - 序号
        - 元件说明
        - 数量
        - 购买链接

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
        - :ref:`cpn_mpr121`
        - 1
        - 

**认识 MPR121 传感器**

**MPR121** 是一款通过 I2C 接口通信的电容式触摸传感器控制器，最多可处理 12 路触摸输入，非常适合制作具有多个触摸点的互动项目。

MPR121 传感器检测其电极上电容的变化。当你触摸某个电极时，电容发生变化，传感器便记录为一次触摸。传感器通过 I2C 把这些信息传送到 Raspberry Pi Pico 2。


**原理图**

|sch_mpr121_ar|



**接线**

|wiring_mpr121_ar|

* 将导线或导电材料连接到 MPR121 上的电极引脚（标注为 **E0** 至 **E11**）。
* 可以把导线的另一端接到导电物体上，如水果、铝箔造型或触摸板。

**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/4.3_electrode_keyboard`` 下的文件 ``4.3_electrode_keyboard.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``Adafruit MPR121`` 库，你可以在 **Library Manager** 中安装它。

      .. image:: img/lib_mpr121.png

.. code-block:: arduino

    #include <Wire.h>
    #include <Adafruit_MPR121.h>

    // Create an instance of the MPR121 sensor
    Adafruit_MPR121 cap = Adafruit_MPR121();

    // Array to hold the touch states of each electrode
    bool touchStates[12] = { false };

    // Variables to store current and last touch states
    uint16_t currtouched = 0;
    uint16_t lasttouched = 0;

    void setup() {
      Serial.begin(115200); // Initialize serial communication at 115200 baud
      while (!Serial);    // Wait for Serial Monitor to open

      // Initialize the MPR121 sensor with I2C address 0x5A
      if (!cap.begin(0x5A)) {
        Serial.println("MPR121 not found, check wiring?");
        while (1);
      }
      Serial.println("MPR121 found!");
    }

    void loop() {
      // Get the currently touched pads
      currtouched = cap.touched();

      // Check if there is a change in touch state
      if (currtouched != lasttouched) {
        // Update the last touched state
        lasttouched = currtouched;

        // Iterate through each electrode
        for (int i = 0; i < 12; i++) {
          // Check if the electrode is touched
          if (currtouched & (1 << i)) {
            touchStates[i] = true;
          } else {
            touchStates[i] = false;
          }
        }

        // Print the touch states as a binary string
        for (int i = 0; i < 12; i++) {
          Serial.print(touchStates[i] ? "1" : "0");
        }
        Serial.println();
      }

      delay(100); // Small delay to stabilize readings
    }

上传代码后，触摸与 MPR121 传感器相连的电极。

* 观察串口监视器中输出的二进制数据，判断哪些电极被触摸。
* 例如，触摸第 1 个和第 11 个电极会显示 ``100000000010``。


**代码解析**

#. 引入库：


   * ``Wire.h``：处理 I2C 通信。
   * ``Adafruit_MPR121.h``：提供与 MPR121 传感器交互的函数。

#. 初始化 MPR121 传感器：

   创建一个 MPR121 传感器实例。

   .. code-block:: arduino

      Adafruit_MPR121 cap = Adafruit_MPR121();

#. Setup 函数：

   * 启动串口通信，用于调试。
   * 使用 I2C 地址 0x5A 初始化 MPR121 传感器。
   * 如果找不到传感器，就打印错误信息并停止程序。

   .. code-block:: arduino

      void setup() {
        Serial.begin(115200); // Initialize serial communication
        while (!Serial);    // Wait for Serial Monitor to open

        // Initialize the MPR121 sensor with I2C address 0x5A
        if (!cap.begin(0x5A)) {
          Serial.println("MPR121 not found, check wiring?");
          while (1);
        }
        Serial.println("MPR121 found!");
      }

#. ``loop()`` 函数：

   * 从 MPR121 传感器读取当前触摸状态。 ``currtouched`` 变量中的每一位表示一个电极的触摸状态（1 表示被触摸，0 表示未被触摸）。

     .. code-block:: arduino
  
        currtouched = cap.touched();

   * 检查自上一次循环迭代以来触摸状态是否发生了变化。

     .. code-block:: arduino

        if (currtouched != lasttouched) {
          // Update touch states
        }

   * 遍历每个电极，并根据每个电极是否被触摸更新 ``touchStates`` 数组。

     .. code-block:: arduino

        for (int i = 0; i < 12; i++) {
          if (currtouched & (1 << i)) {
            touchStates[i] = true;
          } else {
            touchStates[i] = false;
          }
        }

   * 以 12 位二进制字符串的形式将触摸状态打印到串口监视器。例如，如果第 1 个和第 11 个电极被触摸，将打印 100000000010。

     .. code-block:: arduino

        for (int i = 0; i < 12; i++) {
          Serial.print(touchStates[i] ? "1" : "0");
        }
        Serial.println();

   * 加入短暂延时以稳定读数，并避免刷屏串口监视器。

     .. code-block:: arduino

        delay(100);

**扩展电极**

你可以将电极连接到各种导电材料，让项目更丰富：

* **水果**：将杜邦线接到香蕉、苹果或其他水果上，把它们变成触摸输入。
* **锡箔造型**：用铝箔剪出各种形状，再把它们接到电极上。
* **导电涂料**：用导电墨水或导电涂料绘制图案。

.. note::
    
    如果更换了电极（例如连接了不同材料），可能需要复位传感器以重新校准基准值。

**进一步探索**

* 制作互动项目：

  搭建一个触摸控制的 LED 点阵，让每个电极控制一个 LED。

* 实现按键消抖：

  通过实现消抖技术过滤误触，提升触摸检测的可靠性。

* 与其他传感器结合：

  将 MPR121 与温度传感器或光敏传感器等其他传感器结合，构建更复杂的互动系统。

* 开发触摸式游戏手柄：

  用触摸输入控制游戏元素，例如移动角色或选择选项。

**小结**

本课中，你学习了如何将 MPR121 电容触摸传感器与 Raspberry Pi Pico 配合，制作触摸键盘。通过检测多个电极上的触摸输入，你可以为自己的项目搭建互动界面，例如自定义矩阵键盘、控制面板或创意输入设备。掌握读取和处理触摸输入的方法，是开发响应灵敏、易用的电子项目的重要技能。
