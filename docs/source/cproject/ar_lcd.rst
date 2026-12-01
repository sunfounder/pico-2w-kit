.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_lcd:

3.4 液晶显示屏（LCD1602）
=====================================

本课中，我们将学习如何将 **1602 LCD** 与 Raspberry Pi Pico 2 W 配合使用来显示文字。LCD1602 是一种字符型液晶显示屏，可在 2 行上显示 16 个字符，非常适合需要显示消息、传感器读数或状态更新等信息的项目。

直接将 LCD 连接到微控制器通常需要大量 GPIO 引脚，会限制项目功能的发挥。为解决这个问题，我们可以使用带有 **I2C 接口** 的 LCD1602 模块。I2C 协议只使用两根数据线（SDA 和 SCL），因此只需两个 GPIO 引脚就能控制 LCD，把其他引脚留给额外的传感器或设备。

**认识 Raspberry Pi Pico 2 W 上的 I2C**

Raspberry Pi Pico 2 W 支持通过多个 GPIO 引脚进行 I2C 通信，为项目提供灵活性。它有两个 I2C 总线，I2C0 和 I2C1，每个总线都可以映射到多组引脚。

Pico 2 上可用于 I2C 的引脚如下：

|pin_i2c|

你可以为 I2C0 或 I2C1 选择任意一组匹配的 SDA 和 SCL 引脚。这种灵活性让你可以避免与项目中外设的引脚冲突。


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
        - :ref:`cpn_i2c_lcd`
        - 1
        - |link_i2clcd1602_buy|

**原理图**

|sch_lcd_ar|

**接线**

|wiring_lcd_ar|

**编写代码**

.. note::

    * 可以打开路径 ``pico-2w-kit-main/arduino/3.4_liquid_crystal_display`` 下的文件 ``3.4_liquid_crystal_display.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``LiquidCrystal I2C`` 库，可以在 **库管理器** 中安装。

      .. image:: img/lib_i2c_lcd.png

.. code-block:: arduino

  #include <Wire.h>
  #include <LiquidCrystal_I2C.h>

  // Set the LCD I2C address (usually 0x27 or 0x3F)
  #define LCD_ADDRESS 0x27
  #define LCD_COLUMNS 16
  #define LCD_ROWS    2

  // Initialize the library with the I2C address and dimensions
  LiquidCrystal_I2C lcd(LCD_ADDRESS, LCD_COLUMNS, LCD_ROWS);

  void setup() {
    // Initialize the LCD
    lcd.init();
    lcd.backlight();  // Turn on the backlight

    // Print messages to the LCD
    lcd.setCursor(0, 0);  // Column 0, Row 0
    lcd.print("Hello, World!");
    lcd.setCursor(0, 1);  // Column 0, Row 1
    lcd.print("LCD1602 with I2C");
  }

  void loop() {
    // Nothing to do here
  }


将代码上传到 Raspberry Pi Pico 后，LCD 应显示以下内容：

* 第一行："Hello, World!"
* 第二行："LCD1602 with I2C"

如果屏幕上没有任何显示，试着转动 LCD 模块背面的小电位器（旋钮）调节对比度，直到文字清晰可见。

**代码解析**

#. 引入库：

   * ``Wire.h``：处理 I2C 通信。
   * ``LiquidCrystal_I2C.h``：简化与 I2C LCD 的交互。

#. 定义 LCD 参数：

   * ``LCD_ADDRESS``：LCD 模块的 I2C 地址。常见地址为 0x27 或 0x3F。如果不确定，可以用 I2C 扫描示例程序查找地址。

   .. code-block:: arduino

      #define LCD_ADDRESS 0x27
      #define LCD_COLUMNS 16
      #define LCD_ROWS    2

#. 初始化 LCD：

   .. code-block:: arduino

      LiquidCrystal_I2C lcd(LCD_ADDRESS, LCD_COLUMNS, LCD_ROWS);

#. 在 ``setup()`` 函数中：

   .. code-block:: arduino

      lcd.init();         // Initializes the LCD
      lcd.backlight();    // Turns on the backlight

#. 显示文字：

   .. code-block:: arduino

      lcd.setCursor(0, 0);  // Sets cursor to column 0, row 0
      lcd.print("Hello, World!");

      lcd.setCursor(0, 1);  // Sets cursor to column 0, row 1
      lcd.print("LCD1602 with I2C");

**用串口输入在 LCD 上显示文字**

我们可以改进程序，让它从串口监视器读取输入并显示到 LCD 上。

* 修改后的代码：

  .. code-block:: arduino

    #include <Wire.h>
    #include <LiquidCrystal_I2C.h>

    #define LCD_ADDRESS 0x27
    #define LCD_COLUMNS 16
    #define LCD_ROWS    2

    LiquidCrystal_I2C lcd(LCD_ADDRESS, LCD_COLUMNS, LCD_ROWS);

    void setup() {
      lcd.init();
      lcd.backlight();

      Serial.begin(115200);
      lcd.setCursor(0, 0);
      lcd.print("Enter text:");
    }

    void loop() {
      if (Serial.available() > 0) {
        lcd.clear();
        lcd.setCursor(0, 0);
        lcd.print("You typed:");

        String inputText = Serial.readStringUntil('\n');
        lcd.setCursor(0, 1);
        lcd.print(inputText);
      }
    }

  上传代码后，输入一条消息并按 ``Enter``。该消息将显示在 LCD 上。

* 说明：

  * 读取串口输入：检查串口是否有可用数据，并读取输入字符串，直到遇到换行符。


   .. code-block:: arduino

      if (Serial.available() > 0) {
        String inputText = Serial.readStringUntil('\n');
        // ...
      }
    

  * 在 LCD 上显示串口输入：

    .. code-block:: arduino

      lcd.clear();
      lcd.setCursor(0, 0);
      lcd.print("You typed:");
      lcd.setCursor(0, 1);
      lcd.print(inputText);

**故障排除**

* LCD 无显示：

  * 调节 LCD 模块背面的对比度电位器。
  * 检查接线连接。
  * 确保使用了正确的 I2C 地址。你可以扫描 I2C 总线上的设备，如果 I2C LCD1602 连接正确，就会显示其地址。默认地址通常是 0x27，有时也可能是 0x3F。
  
  .. code-block:: arduino

      #include <Wire.h>

      void setup() {
          Wire.begin();
          Serial.begin(115200);
          while (!Serial); // Wait for the serial connection to be established
          Serial.println("\nI2C Scanner");
      }

      void loop() {
          byte error, address;
          int nDevices;

          Serial.println("Scanning...");

          nDevices = 0;
          for (address = 1; address < 127; address++) {
              Wire.beginTransmission(address);
              error = Wire.endTransmission();

              if (error == 0) {
                  Serial.print("I2C device found at address 0x");
                  if (address < 16) {
                      Serial.print("0");
                  }
                  Serial.println(address, HEX);

                  nDevices++;
              }else if (error == 4) {
                  Serial.print("Unknown error at address 0x");
                  if (address < 16) {
                      Serial.print("0");
                  }
                  Serial.println(address, HEX);
              }
          }
          if(nDevices == 0) {
              Serial.println("No I2C devices found\n");
          }else {
              Serial.println("done\n");
          }
          delay(5000); // Wait 5 seconds before scanning again
      }

* 显示乱码：

  * 检查连接是否松动。
  * 确认 LCD 已正确初始化。

**进一步探索**

* 自定义字符：

  在 LCD 上创建并显示自定义字符或符号。

* 显示传感器数据：

  从传感器读取数据（如温度、湿度），并把读数显示在 LCD 上。

* 多个 I2C 设备：

  将多个 I2C 设备连接到 Pico 并同时管理它们。

**小结**

本课中，你学会了如何使用 I2C LCD1602 显示屏配合 Raspberry Pi Pico 显示文字。借助 I2C 接口，我们大幅减少了所需的 GPIO 引脚数量，从而可以制作包含更多传感器和外设的更复杂项目。

