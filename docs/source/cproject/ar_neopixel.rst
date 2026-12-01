.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_neopixel:

3.3 控制 RGB 灯带
===========================================================

本课中，我们将学习如何使用 Raspberry Pi Pico 2 W 和 MicroPython 控制 **RGB 灯带** （具体为 WS2812 型号）。

WS2812 是一种智能 LED，它将控制电路和 RGB 芯片集成在 5050 尺寸的 LED 封装中。每个 LED 都有内置控制器，因此我们可以用一根数据线单独控制每个 LED。这意味着可以独立改变灯带上每个 LED 的颜色和亮度。



* :ref:`cpn_ws2812`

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
        - :ref:`cpn_ws2812`
        - 1
        - |link_ws2812_buy|

**原理图**

|sch_ws2812|

**接线**

|wiring_ws2812|

注意电流消耗。Pico 的 VBUS 引脚可以为少量 LED（例如 8 个）供电，但使用更多 LED 时可能需要外部电源，以免使 Pico 过载。


**编写代码**

.. note::

    * 你可以在 ``pico-2w-kit-main/arduino/3.3_rgb_led_strip`` 路径下打开文件 ``3.3_rgb_led_strip.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``Adafruit_NeoPixel`` 库，你可以在 **Library Manager** 中安装它。

      .. image:: img/lib_neopixel.png

.. code-block:: arduino

  #include <Adafruit_NeoPixel.h>

  #define PIXEL_PIN    0    // Digital IO pin connected to the NeoPixels
  #define PIXEL_COUNT  8    // Number of NeoPixels

  // Declare our NeoPixel strip object
  Adafruit_NeoPixel strip(PIXEL_COUNT, PIXEL_PIN, NEO_GRB + NEO_KHZ800);

  void setup() {
    strip.begin();           // Initialize the NeoPixel library
    strip.show();            // Turn OFF all pixels ASAP
  }

  void loop() {
    // Set the color of each pixel
    strip.setPixelColor(0, strip.Color(255, 0, 0));   // Red
    strip.setPixelColor(1, strip.Color(0, 255, 0));   // Green
    strip.setPixelColor(2, strip.Color(0, 0, 255));   // Blue
    strip.setPixelColor(3, strip.Color(255, 255, 0)); // Yellow
    strip.setPixelColor(4, strip.Color(0, 255, 255)); // Cyan
    strip.setPixelColor(5, strip.Color(255, 0, 255)); // Magenta
    strip.setPixelColor(6, strip.Color(255, 255, 255)); // White
    strip.setPixelColor(7, strip.Color(0, 0, 0));     // Off

    strip.show();  // Update the strip with new contents
    delay(1000);   // Wait for a second

    // Turn off all pixels
    strip.clear();
    strip.show();
    delay(1000);   // Wait for a second
  }

上传代码后，应能看到 LED 以不同颜色点亮，保持 1 秒后再熄灭 1 秒。

**代码解析**

#. 引入库：

   .. code-block:: arduino
    
      #include <Adafruit_NeoPixel.h>

#. 定义常量：

   * ``PIXEL_PIN``：连接到灯带数据输入的 GPIO 引脚（GP0）。
   * ``PIXEL_COUNT``：灯带上 LED 的数量。

#. 初始化灯带：

   ``NEO_GRB + NEO_KHZ800``：指定颜色顺序和通信速率。

   .. code-block:: arduino
    
      Adafruit_NeoPixel strip(PIXEL_COUNT, PIXEL_PIN, NEO_GRB + NEO_KHZ800);
      
#. 在 ``setup()`` 函数中：

   * ``strip.begin()``：初始化 NeoPixel 库。
   * ``strip.show()``：确保所有像素关闭。

#. 在 ``loop()`` 函数中：

   * ``strip.setPixelColor(index, color)``：设置指定像素的颜色。
   * ``strip.Color(r, g, b)``：由红、绿、蓝分量（0-255）生成 24 位颜色值。
   * ``strip.show()``：将更新后的颜色数据发送到灯带。
   * ``strip.clear()``：清除内存中的像素数据（在下一次 ``show()`` 时关闭像素）。

**进阶示例：颜色擦除动画**

我们来制作一个简单的动画，让每个 LED 依次点亮。

* ``colorWipe()``：以指定颜色依次点亮每个像素。
* 用不同颜色调用 ``colorWipe()``，形成动画效果。

.. code-block:: arduino
    
  #include <Adafruit_NeoPixel.h>

  #define PIXEL_PIN    0
  #define PIXEL_COUNT  8

  Adafruit_NeoPixel strip(PIXEL_COUNT, PIXEL_PIN, NEO_GRB + NEO_KHZ800);

  void setup() {
    strip.begin();
    strip.show(); // Initialize all pixels to 'off'
  }

  void loop() {
    colorWipe(strip.Color(255, 0, 0), 50); // Red
    colorWipe(strip.Color(0, 255, 0), 50); // Green
    colorWipe(strip.Color(0, 0, 255), 50); // Blue
  }

  void colorWipe(uint32_t color, int wait) {
    for(int i=0; i<strip.numPixels(); i++) {
      strip.setPixelColor(i, color);
      strip.show();
      delay(wait);
    }
  }

上传代码后，应能看到 LED 依次以红色、绿色、蓝色逐个点亮。

**进阶示例：彩虹循环动画**

* ``rainbowCycle()`` 函数：在所有像素上循环显示彩虹的各种颜色。
* 嵌套循环使颜色平滑过渡。
* ``Wheel()`` 函数：在 0-255 位置上生成彩虹颜色。

.. code-block:: arduino
    
  #include <Adafruit_NeoPixel.h>

  #define PIXEL_PIN    0
  #define PIXEL_COUNT  8

  Adafruit_NeoPixel strip(PIXEL_COUNT, PIXEL_PIN, NEO_GRB + NEO_KHZ800);

  void setup() {
    strip.begin();
    strip.show(); // Initialize all pixels to 'off'
  }

  void loop() {
    rainbowCycle(20); // Rainbow cycle with 20ms delay per step
  }

  void rainbowCycle(int wait) {
    uint16_t i, j;

    for(j=0; j<256*5; j++) { // 5 cycles of all colors on the wheel
      for(i=0; i< strip.numPixels(); i++) {
        strip.setPixelColor(i, Wheel(((i * 256 / strip.numPixels()) + j) & 255));
      }
      strip.show();
      delay(wait);
    }
  }

  // Input a value 0 to 255 to get a color value.
  // The colors are a transition r - g - b - back to r.
  uint32_t Wheel(byte WheelPos) {
    if(WheelPos < 85) {
      return strip.Color(WheelPos * 3, 255 - WheelPos * 3, 0);
    } else if(WheelPos < 170) {
      WheelPos -= 85;
      return strip.Color(255 - WheelPos * 3, 0, WheelPos * 3);
    } else {
      WheelPos -= 170;
      return strip.Color(0, WheelPos * 3, 255 - WheelPos * 3);
    }
  }

上传代码后，灯带应平滑循环显示彩虹色。

**进一步探索**

* 制作自定义动画：

  * 尝试不同的颜色和动画。
  * 组合多个动画函数。

* 响应传感器：

  利用传感器的输入改变 LED 的颜色或图案。

* 制作可视化效果：

  制作一个音乐可视化程序，根据声音输入改变 LED。

**供电注意事项**

* 电流消耗：

  * 每个 LED 在全亮时最多可消耗 60mA。
  * 8 个 LED 最多可达 480mA。
  * 确保电源能够提供所需电流。

* 外部电源：

  * 对于更长的灯带或更高亮度，请使用外部 5V 电源。
  * 将外部电源的接地端连接到 Pico 的接地。

**小结**

本课中，你学习了如何使用 Raspberry Pi Pico 和 Adafruit NeoPixel 库控制 WS2812 RGB 灯带。通过操作单个像素，你可以为项目制作出色的视觉效果。

