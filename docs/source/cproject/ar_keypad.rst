.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_keypad:

4.2 使用 4x4 矩阵键盘
=================================================

本课中，我们将学习如何将 **4x4 矩阵键盘** 与 Raspberry Pi Pico 2 W 连接，检测哪些按键被按下。矩阵键盘常用于计算器、电话、自动售货机和安防系统等设备中进行数字输入。

* :ref:`cpn_keypad`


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
        - :ref:`cpn_resistor`
        - 4(10KΩ)
        - |link_resistor_buy|
    *   - 6
        - :ref:`cpn_keypad`
        - 1
        - |link_keypad_buy|

**认识 4x4 矩阵键盘**

4x4 矩阵键盘由以下部分组成：

* **16 个按键**，按 4 行 4 列排列。
* **8 个引脚**：4 个连接行，4 个连接列。

按下某个按键时，它会连通特定的行和列，我们就能根据行号和列号确定是哪个按键。

按键的排列方式如下：

|img_keypad|

**原理图**

|sch_keypad_ar|

将键盘的各行（G2 ~ G5）依次置为高电平；如果读到 G6 ~ G9 中某一个为高电平，就能知道按下的是哪个按键。

例如，如果读到 G6 为高电平，说明数字键 1 被按下；这是因为数字键 1 的控制引脚是 G2 和 G6，按下数字键 1 时 G2 与 G6 连通，G6 也就变为高电平。


**接线**

|wiring_keypad_ar|

**编写代码**


.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/4.2_4x4_keypad`` 下的文件 ``4.2_4x4_keypad.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``Adafruit Keypad`` 库，可以在 **库管理器** 中安装。

      .. image:: img/lib_ad_keypad.png

.. code-block:: arduino

    #include "Adafruit_Keypad.h"

    // Define the number of rows and columns
    const byte ROWS = 4;
    const byte COLS = 4;

    // Define the keymap for the keypad
    char keys[ROWS][COLS] = {
      { '1', '2', '3', 'A' },
      { '4', '5', '6', 'B' },
      { '7', '8', '9', 'C' },
      { '*', '0', '#', 'D' }
    };

    // Connect to the row pinouts of the keypad
    byte rowPins[ROWS] = { 2, 3, 4, 5 };

    // Connect to the column pinouts of the keypad
    byte colPins[COLS] = { 6, 7, 8, 9 };

    // Create the Keypad object
    Adafruit_Keypad myKeypad = Adafruit_Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

    void setup() {
      // Initialize Serial communication
      Serial.begin(115200);

      // Initialize the keypad
      myKeypad.begin();
    }

    void loop() {
      // Update the state of keys
      myKeypad.tick();

      // Check if there are any new keypad events
      while (myKeypad.available()) {
        // Read the keypad event
        keypadEvent e = myKeypad.read();

        // Check if the event is a key press
        if (e.bit.EVENT == KEY_JUST_PRESSED) {
          // Print the key value to the Serial Monitor
          Serial.println((char)e.bit.KEY);
        }
      }

      delay(10); // Short delay to improve stability
    }

上传代码后，按下键盘上的任意按键。串口监视器中应显示对应的按键标签（如 '1'、'A'）。

确保每次按键都能被准确检测并显示。逐一测试所有按键，确认功能正常。

**代码解析**

#. 引入库：

   这一行引入了 Adafruit Keypad 库，它提供了与键盘交互的函数。

   .. code-block:: arduino

      #include "Adafruit_Keypad.h"

#. 定义键盘布局：

   ``ROWS`` 和 ``COLS`` 定义键盘的尺寸。 ``keys`` 是一个二维数组，表示键盘上每个按键的标签。

   .. code-block:: arduino

      const byte ROWS = 4;
      const byte COLS = 4;

      char keys[ROWS][COLS] = {
        { '1', '2', '3', 'A' },
        { '4', '5', '6', 'B' },
        { '7', '8', '9', 'C' },
        { '*', '0', '#', 'D' }
      };

#. 将键盘连接到 GPIO 引脚：

   ``rowPins`` 和 ``colPins`` 分别是保存键盘行、列所连 GPIO 引脚的数组。

   .. code-block:: arduino

      byte rowPins[ROWS] = { 2, 3, 4, 5 };
      byte colPins[COLS] = { 6, 7, 8, 9 };

#. 初始化键盘对象：

   这一行创建 ``Adafruit_Keypad`` 类的实例，并用按键映射表和引脚配置进行初始化。

   .. code-block:: arduino

      Adafruit_Keypad myKeypad = Adafruit_Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

#. Setup 函数：

   初始化串口通信用于调试，并启动键盘。

   .. code-block:: arduino

      void setup() {
        Serial.begin(115200);    // Initialize serial communication at 115200 baud
        myKeypad.begin();        // Initialize the keypad
      }

#. Loop 函数：

   * 持续检测按键事件。
   * 当有按键按下时，把键值打印到串口监视器。

   .. code-block:: arduino

      void loop() {
        myKeypad.tick(); // Update the state of keys

        while (myKeypad.available()) {
          keypadEvent e = myKeypad.read(); // Read the keypad event

          if (e.bit.EVENT == KEY_JUST_PRESSED) {
            Serial.println((char)e.bit.KEY); // Print the pressed key
          }
        }
        delay(10); // Short delay to improve stability
      }

**进一步探索**

* 实现按键消抖：

  通过消抖技术滤除机械噪声引起的误触发，提高按键检测的可靠性。

* 制作密码输入系统：

  使用键盘输入密码，控制对项目中某些功能的访问权限。

* 与其他器件结合：

  将键盘与 LCD 显示屏、LED 或蜂鸣器结合，实现更复杂的用户界面。

* 制作简易计算器：

  使用键盘输入数字，执行基本算术运算并显示在 LCD 上。

**小结**

本课中，你学会了如何使用 Adafruit Keypad 库将 4x4 矩阵键盘与 Raspberry Pi Pico 连接。通过检测按键按下，你可以制作键盘输入系统、密码输入装置等互动项目。掌握如何读取和处理键盘输入，是制作易用界面所必需的。
