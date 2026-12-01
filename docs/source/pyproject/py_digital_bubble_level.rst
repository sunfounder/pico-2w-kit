.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_bubble_level:

7.12 制作数字气泡水平仪
==========================================

在本项目中，我们将使用 Raspberry Pi Pico 2 W、MPU6050 加速度计和陀螺仪模块，以及由两片 74HC595 移位寄存器控制的 8x8 LED 点阵显示屏，制作一个 **数字气泡水平仪**。该设备的功能类似于传统的水准仪，用于指示表面的倾斜程度。当你倾斜 MPU6050 时，点阵上由 LED 表示的 “气泡” 会相应移动，让你可以直观地看到表面的水平程度。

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
        - :ref:`cpn_dot_matrix`
        - 1
        - 
    *   - 6
        - :ref:`cpn_74hc595`
        - 2
        - |link_74hc595_buy|
    *   - 7
        - :ref:`cpn_mpu6050`
        - 1
        - 

**了解各器件**

* **MPU6050 加速度计和陀螺仪**：提供沿三个轴（X、Y、Z）的加速度和角速度数据，我们将用它来计算倾斜角度。
* **8x8 LED 点阵显示屏**：由 8 行 8 列排列的 LED 阵列，通过控制单个 LED 来显示图案或图像。
* **74HC595 移位寄存器**：让我们可以用更少的 Pico GPIO 引脚控制多个输出（在本例中是 LED 点阵的行和列）。

**原理图**

|sch_bubble_level|

MPU6050 获取各方向的加速度值，并计算姿态角。

因此，程序根据两片 74HC595 芯片的数据，在点阵上绘制一个 2x2 的点。

随着姿态角的变化，程序向 74HC595 芯片发送不同的数据，点的位置随之改变，从而形成气泡效果。

**接线**


|wiring_digital_bubble_level| 


**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 从 MPU6050 读取加速度数据。
* 计算沿 X 轴和 Y 轴的倾斜角。
* 将倾斜角映射到 8x8 LED 点阵上的位置。
* 显示一个随倾斜而移动的 “气泡”（2x2 像素的表示）。

.. note::

    * 打开 ``7.12_digital_bubble_level.py`` （位于 ``pico-2w-kit-main/micropython``），或将代码复制到 Thonny 中，然后点击“运行”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里你需要使用 ``imu.py`` 和 ``vector3d.py``，请检查它们是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python

    import machine
    from machine import I2C, Pin
    import time
    import math
    from imu import MPU6050
    
    # Initialize I2C communication with MPU6050 sensor
    i2c = I2C(1, sda=Pin(6), scl=Pin(7), freq=400000)
    mpu = MPU6050(i2c)
    
    # Function to calculate the distance between two points
    def dist(a, b):
        return math.sqrt((a * a) + (b * b))
    
    # Function to calculate rotation along the y-axis
    def get_y_rotation(x, y, z):
        radians = math.atan2(x, dist(y, z))
        return -math.degrees(radians)
    
    # Function to calculate rotation along the x-axis
    def get_x_rotation(x, y, z):
        radians = math.atan2(y, dist(x, z))
        return math.degrees(radians)
    
    # Function to get the current angles from the MPU6050 sensor
    def get_angle():
        y_angle = get_y_rotation(mpu.accel.x, mpu.accel.y, mpu.accel.z)
        x_angle = get_x_rotation(mpu.accel.x, mpu.accel.y, mpu.accel.z)
        return x_angle, y_angle
    
    # Initialize shift register pins for controlling the LED matrix
    sdi = machine.Pin(18, machine.Pin.OUT)
    rclk = machine.Pin(19, machine.Pin.OUT)
    srclk = machine.Pin(20, machine.Pin.OUT)
    
    # Function to shift data into the shift register
    def hc595_in(dat):
        for bit in range(7, -1, -1):
            srclk.low()
            time.sleep_us(30)
            sdi.value(1 & (dat >> bit))
            time.sleep_us(30)
            srclk.high()
    
    # Function to output the data from the shift register to the LED matrix
    def hc595_out():
        rclk.high()
        time.sleep_us(200)
        rclk.low()
    
    # Function to display a glyph (8x8 matrix) on the LED matrix
    def display(glyph):
        for i in range(0, 8):
            hc595_in(glyph[i])
            hc595_in(0x80 >> i)
            hc595_out()
    
    # Convert a 2D matrix to a glyph that can be displayed on the LED matrix
    def matrix_2_glyph(matrix):
        glyph = [0 for i in range(8)]
        for i in range(8):
            for j in range(8):
                glyph[i] += matrix[i][j] << j
        return glyph
    
    # Clamp a value between a specified minimum and maximum
    def clamp_number(val, min_val, max_val):
        return min_val if val < min_val else max_val if val > max_val else val
    
    # Map a value from one range to another
    def interval_mapping(x, in_min, in_max, out_min, out_max):
        return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min
    
    # Calculate the position of the bubble in the matrix based on the MPU6050 readings
    sensitivity = 4  # Sensitivity of the bubble movement
    matrix_range = 7  # The matrix size is 8x8, so the range is 0-7
    point_range = matrix_range - 1  # Bubble's position should be between 0 and 6
    
    # Function to calculate the position of the bubble based on sensor data
    def bubble_position():
        y, x = get_angle()  # Get the current rotation angles
        x = int(clamp_number(interval_mapping(x, 90, -90, 0 - sensitivity, point_range + sensitivity), 0, point_range))
        y = int(clamp_number(interval_mapping(y, -90, 90, point_range + sensitivity, 0 - sensitivity), 0, point_range))
        return [x, y]
    
    # Drop the bubble (represented by turning off 2x2 LEDs) into the matrix
    def drop_bubble(matrix, bubble):
        matrix[bubble[0]][bubble[1]] = 0
        matrix[bubble[0] + 1][bubble[1]] = 0
        matrix[bubble[0]][bubble[1] + 1] = 0
        matrix[bubble[0] + 1][bubble[1] + 1] = 0
        return matrix
    
    # Main loop
    while True:
        matrix = [[1 for i in range(8)] for j in range(8)]  # Create an empty matrix (all LEDs on)
        bubble = bubble_position()  # Get the current bubble position based on sensor data
        matrix = drop_bubble(matrix, bubble)  # Drop the bubble into the matrix
        display(matrix_2_glyph(matrix))  # Display the matrix on the LED grid
        time.sleep(0.1)  # Add a small delay to slow down updates

运行代码后，将该装置放在水平表面上。气泡（2x2 像素区域）应出现在 LED 点阵的中心。倾斜面包板或 MPU6050 模块，观察气泡沿倾斜方向在 LED 点阵上移动，模拟真实的气泡水平仪。

**代码解析**

这段代码从 MPU6050 加速度计和陀螺仪传感器读取数据，以确定设备的倾斜度，并在 8x8 LED 点阵上显示一个 “气泡”，模拟数字气泡水平仪。

#. 导入与初始化：

   * ``machine``：访问微控制器的硬件组件。
   * ``I2C``、``Pin``：用于 I2C 通信和 GPIO 引脚操作。
   * ``time``：用于延时的定时函数。
   * ``math``：用于计算的数学函数。
   * ``MPU6050`` （来自 ``imu``）：与 MPU6050 传感器对接的库。

#. I2C 初始化：

   * 在总线 1 上设置 I2C 通信，SDA 在引脚 6，SCL 在引脚 7。
   * 频率设为 400 kHz，以实现快速数据传输。
   * 创建一个 ``mpu`` 对象，用于与 MPU6050 传感器交互。

#. 数学函数：

   * ``dist(a, b)`` 函数：

     * 计算两个值之间的欧几里得距离。
     * 用于计算角度计算中的幅值分量。

   * ``get_y_rotation(x, y, z)``:
     
     * 计算绕 Y 轴的旋转角度（以度为单位）。
     * 使用 ``math.atan2`` 计算 x 的反正切以及 y 与 z 之间的距离。
     * 结果取负，以匹配所需的朝向。

   * ``get_x_rotation(x, y, z)``:

     * 计算绕 X 轴的旋转角度（以度为单位）。
     * 与 ``get_y_rotation`` 类似，但计算 y 的反正切以及 x 与 z 之间的距离。

   * ``get_angle()``:

     * 从 MPU6050 传感器获取当前加速度数据。
     * 使用加速度计数据计算 X 和 Y 旋转角。

#. 移位寄存器函数：

   * 引脚定义：

     * ``sdi``：移位寄存器的串行数据输入引脚（引脚 18）。
     * ``rclk``：移位寄存器的寄存器时钟（锁存）引脚（引脚 19）。
     * ``srclk``：移位寄存器的移位寄存器时钟引脚（引脚 20）。

   * ``hc595_in(dat)`` 函数：

     * 将 8 位数据字节移入移位寄存器。
     * 从 MSB 到 LSB 遍历每一位。
     * 控制 ``srclk`` 和 ``sdi`` 将数据位时钟输入。

   * ``hc595_out()``:

     * 将移位后的数据锁存到移位寄存器的输出引脚。
     * 翻转 ``rclk`` 引脚，将数据从移位寄存器传送到存储寄存器。

#. LED 点阵显示函数：

   * ``display(glyph)`` 函数：

     * 在 LED 点阵上显示 8x8 字形。
     * 遍历字形的每一行。
     * 移入行数据以及相应的列选择信号。
     * 调用 ``hc595_out()`` 更新显示。

   * ``matrix_2_glyph(matrix)`` 函数：

     * 将 8x8 的 0 和 1 二维矩阵转换为 8 字节字形。
     * 字形中的每个字节代表 LED 点阵中的一行。
     * 每个字节中的位对应该行中的 LED。

#. 工具函数：

   * ``clamp_number(val, min_val, max_val)`` 函数：

     * 确保 ``val`` 保持在指定的 ``min_val`` 和 ``max_val`` 范围内。
     * 防止气泡移出 LED 点阵的边界。

   * ``interval_mapping(x, in_min, in_max, out_min, out_max)`` 函数：

     * 将值 ``x`` 从一个数值范围映射到另一个范围。
     * 用于将角度测量值转换为点阵位置。

#. 气泡位置计算：

   * 灵敏度设置：

     * ``sensitivity = 4``：决定气泡对倾斜变化的响应程度。
     * ``matrix_range = 7``：8x8 点阵的最大索引（0 到 7）。
     * ``point_range = matrix_range - 1``：调整后的范围，用于将气泡保持在边界内（0 到 6）。

   * ``bubble_position()`` 函数：

     * 获取当前的 X 和 Y 旋转角。
     * 使用 ``interval_mapping`` 将角度映射到 LED 点阵上的位置。
     * 对位置进行限幅，确保它们保持在点阵范围内。

#. 气泡显示函数：

   * ``drop_bubble(matrix, bubble)`` 函数：

     * 修改 LED 点阵，以在指定位置表示气泡。
     * 关闭以气泡坐标为中心的 2x2 LED 块。
     * 更新点阵，形成气泡移动的视觉效果。

#. 主循环

   * 持续运行，根据传感器输入更新显示。
   * 初始化一个全新的 8x8 点阵，所有 LED 均点亮（值为 ``1``）。
   * 从 ``bubble_position()`` 获取当前气泡位置。
   * 使用 ``drop_bubble()`` 更新点阵，以反映气泡的新位置。
   * 使用 ``matrix_2_glyph()`` 将点阵转换为字形。
   * 使用 ``display()`` 在 LED 点阵上显示该字形。
   * 等待 0.1 秒后重复，以控制更新速率。

**故障排除**

* LED 点阵显示不正确：

  * 检查移位寄存器与 LED 点阵之间的所有接线连接。
  * 确保移位寄存器与 Pico 连接正确。
  * 确认你的 LED 点阵的共阳极或共阴极配置与代码逻辑一致。

* 气泡移动不正确：

  * 确保 MPU6050 连接正确且工作正常。
  * 检查 MPU6050 的朝向是否正确。

* 程序报错：

  * 确保 ``imu.py`` 和 ``vector3d.py`` 已正确上传。
  * 检查代码中是否有拼写错误或缩进错误。

**拓展实验**

* 调整灵敏度：

  修改角度到位置的映射，以改变气泡移动的灵敏度。

* 显示增强：

  * 改变气泡的大小或形状。
  * 添加视觉效果，例如拖尾或不同的图案。

* 校准：

  实现一个校准程序，在设备置于不平整表面时设置零点。

* 替代显示：

  除可视化气泡外，使用 OLED 或 LCD 显示屏显示角度数值。

**小结**

你已经成功使用 Raspberry Pi Pico 2 W 制作了一个数字气泡水平仪！本项目演示了如何使用加速度计数据来实现朝向与倾斜的可视化，以及如何使用移位寄存器控制 LED 点阵显示屏。

欢迎通过添加新功能或将其集成到更大的系统中来扩展这个项目。

