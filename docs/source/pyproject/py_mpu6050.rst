.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_mpu6050:

6.3 六轴运动跟踪
=====================================


本课中，我们将学习如何将 **MPU-6050** 六轴运动跟踪传感器与 Raspberry Pi Pico 2 W 连接。MPU-6050 集成三轴陀螺仪和三轴加速度计，可通过 I2C 通信协议提供原始传感器数据。

* :ref:`cpn_mpu6050`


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
        - :ref:`cpn_mpu6050`
        - 1
        - 

**认识 MPU-6050 传感器**

**MPU-6050** 传感器广泛用于需要运动跟踪和姿态检测的项目，例如无人机、机器人和游戏设备。

* **加速度计**：测量沿 X、Y、Z 轴的加速度。其中包含重力加速度，因此可以判断传感器的倾斜或姿态。
* **陀螺仪**：测量绕 X、Y、Z 轴的旋转角速度，提供传感器旋转快慢的信息。

**原理图**

|sch_mpu6050_ar|


**接线**

|wiring_mpu6050_ar|

**编写代码**

下面我们编写一个 MicroPython 脚本，从 MPU-6050 传感器读取加速度计和陀螺仪数据。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``6.3_6axis_motion_tracking.py``，或将代码复制到 Thonny 中，然后点击 "Run" 或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
     
    * 这里你需要使用 ``imu.py`` 和 ``vector3d.py``，请检查它们是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。


.. code-block:: python

   from machine import I2C, Pin
   import utime
   from imu import MPU6050

   # Initialize I2C interface (I2C0) with SDA on GP4 and SCL on GP5
   i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=400000)

   # Initialize the MPU-6050 sensor
   mpu = MPU6050(i2c)

   def read_accelerometer():
      """Reads accelerometer data and returns it as a tuple (x, y, z)."""
      accel = mpu.accel
      return accel.x, accel.y, accel.z

   def read_gyroscope():
      """Reads gyroscope data and returns it as a tuple (x, y, z)."""
      gyro = mpu.gyro
      return gyro.x, gyro.y, gyro.z

   def main():
      """Main loop to read and print sensor data."""
      while True:
         # Read accelerometer data
         ax, ay, az = read_accelerometer()
         print("Accelerometer (g) - X: {:.3f}, Y: {:.3f}, Z: {:.3f}".format(ax, ay, az))
         
         # Pause for readability
         utime.sleep(0.5)
         
         # Read gyroscope data
         gx, gy, gz = read_gyroscope()
         print("Gyroscope (°/s) - X: {:.3f}, Y: {:.3f}, Z: {:.3f}".format(gx, gy, gz))
         
         # Pause before the next set of readings
         utime.sleep(0.5)

   # Run the main function
   if __name__ == "__main__":
      main()


脚本每 0.5 秒交替打印加速度计和陀螺仪的读数。

* 加速度计输出：

  .. code-block::

     Accelerometer (g) - X: 0.000, Y: 0.000, Z: 1.000

  静止时，X 轴和 Y 轴的读数应接近 0 g，由于重力的作用，Z 轴的读数约为 1 g。

* 陀螺仪输出：

  .. code-block::

     Gyroscope (°/s) - X: 0.000, Y: 0.000, Z: 0.000

  静止时，陀螺仪各轴的读数应接近 0 °/s。旋转传感器会改变这些数值，反映角速度的变化。

**代码解析**

#. 导入与设置：


   * ``machine.I2C and machine.Pin``：用于硬件接口。
   * ``utime``：用于计时功能。
   * ``MPU6050``：来自 imu.py 库的传感器类。

#. I2C 初始化：

   在 I2C 总线 0 上设置 SDA 为 GP4、SCL 为 GP5。频率设为 400 kHz 以实现快速通信。

   .. code-block:: python

      i2c = I2C(0, sda=Pin(4), scl=Pin(5), freq=400000)


#. 传感器初始化：

   使用 I2C 接口创建 MPU-6050 传感器实例。

   .. code-block:: python

      mpu = MPU6050(i2c)

#. 读取加速度计数据：

   访问加速度计数据并返回 X、Y、Z 的值。

   .. code-block:: python

      def read_accelerometer():
         accel = mpu.accel
         return accel.x, accel.y, accel.z


#. 读取陀螺仪数据：
   
   访问陀螺仪数据并返回 X、Y、Z 的值。

   .. code-block:: python

      def read_gyroscope():
         gyro = mpu.gyro
         return gyro.x, gyro.y, gyro.z


#. 主循环：

   * 读取并打印加速度计数据。
   * 等待 0.5 秒。
   * 读取并打印陀螺仪数据。
   * 再等待 0.5 秒后重复。

   .. code-block:: python

      def main():
         while True:
            # Read and print accelerometer data
            ax, ay, az = read_accelerometer()
            print("Accelerometer (g) - X: {:.3f}, Y: {:.3f}, Z: {:.3f}".format(ax, ay, az))
            
            utime.sleep(0.5)
            
            # Read and print gyroscope data
            gx, gy, gz = read_gyroscope()
            print("Gyroscope (°/s) - X: {:.3f}, Y: {:.3f}, Z: {:.3f}".format(gx, gy, gz))
            
            utime.sleep(0.5)


#. 程序入口：

   确保脚本被直接执行时调用 ``main()``。

   .. code-block:: python

      if __name__ == "__main__":
         main()


**拓展实验**

* **只关注一个传感器**：若只想查看加速度计或陀螺仪的数据，可以将另一个传感器的打印语句注释掉。
* **数据可视化**：使用工具或软件实时绘制传感器数据，以便更直观地观察。
* **计算姿态**：实现算法，根据加速度计数据计算俯仰角和横滚角。
* **运动检测**：编写程序，在超过特定运动阈值时执行相应动作。

**理解传感器数据**

* 加速度计：

  * 以 g（重力加速度）为单位测量加速度。
  * 可用于检测姿态、倾斜和直线运动。

* 陀螺仪：

  * 以度每秒（°/s）为单位测量旋转角速度。
  * 可用于检测旋转和角运动。

**故障排除提示**

* 无输出或报错：

  * 检查接线连接，尤其是 SDA 和 SCL 线。
  * 确保传感器供电正常。

* 读数不变：

  * 如果移动传感器时读数不变，请检查是否存在连接松动。
  * 确认使用的是正确的 I2C 地址。

* 数据不稳定：

  * 环境振动会影响传感器读数。
  * 测试时将传感器放在平稳的表面上。

**小结**

本课你学习了如何将 MPU-6050 加速度计和陀螺仪传感器与 Raspberry Pi Pico 2 W 对接。通过读取传感器的原始数据，你可以探索运动检测、姿态跟踪等诸多应用。
