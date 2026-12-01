.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _ar_mpu6050:

6.3 读取 MPU-6050
===============================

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

我们将编写一个程序，初始化 MPU-6050 传感器，读取加速度和陀螺仪数据，并将数值打印到串口监视器。


.. note::

    * 你可以在 ``pico-2w-kit-main/arduino/6.3_6axis_motion_tracking`` 路径下打开文件 ``6.3_6axis_motion_tracking.ino``。
    * 或者把这段代码复制到 **Arduino IDE** 中。
    * 然后选择 Raspberry Pi Pico 开发板和正确的端口，再点击“上传”按钮。
    * 这里使用了 ``Adafruit MPU6050`` 库，你可以在 **Library Manager** 中安装它。

      .. image:: img/lib_mpu6050.png


.. code-block:: arduino

    #include <Adafruit_MPU6050.h>
    #include <Wire.h>

    // Create an MPU6050 object
    Adafruit_MPU6050 mpu;

    void setup(void) {
      // Initialize Serial Communication
      Serial.begin(115200);

      Serial.println("Adafruit MPU6050 test!");

      // Try to initialize the MPU6050
      if (!mpu.begin()) {
        Serial.println("Failed to find MPU6050 chip");
        while (1) {
          delay(10);
        }
      }
      Serial.println("MPU6050 Found!");

      // Set accelerometer range
      mpu.setAccelerometerRange(MPU6050_RANGE_8_G);
      Serial.print("Accelerometer range set to: ");
      switch (mpu.getAccelerometerRange()) {
        case MPU6050_RANGE_2_G:
          Serial.println("+-2G");
          break;
        case MPU6050_RANGE_4_G:
          Serial.println("+-4G");
          break;
        case MPU6050_RANGE_8_G:
          Serial.println("+-8G");
          break;
        case MPU6050_RANGE_16_G:
          Serial.println("+-16G");
          break;
      }

      // Set gyroscope range
      mpu.setGyroRange(MPU6050_RANGE_500_DEG);
      Serial.print("Gyro range set to: ");
      switch (mpu.getGyroRange()) {
        case MPU6050_RANGE_250_DEG:
          Serial.println("+-250 deg/s");
          break;
        case MPU6050_RANGE_500_DEG:
          Serial.println("+-500 deg/s");
          break;
        case MPU6050_RANGE_1000_DEG:
          Serial.println("+-1000 deg/s");
          break;
        case MPU6050_RANGE_2000_DEG:
          Serial.println("+-2000 deg/s");
          break;
      }

      // Set filter bandwidth
      mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);
      Serial.print("Filter bandwidth set to: ");
      switch (mpu.getFilterBandwidth()) {
        case MPU6050_BAND_260_HZ:
          Serial.println("260 Hz");
          break;
        case MPU6050_BAND_184_HZ:
          Serial.println("184 Hz");
          break;
        case MPU6050_BAND_94_HZ:
          Serial.println("94 Hz");
          break;
        case MPU6050_BAND_44_HZ:
          Serial.println("44 Hz");
          break;
        case MPU6050_BAND_21_HZ:
          Serial.println("21 Hz");
          break;
        case MPU6050_BAND_10_HZ:
          Serial.println("10 Hz");
          break;
        case MPU6050_BAND_5_HZ:
          Serial.println("5 Hz");
          break;
      }

      Serial.println("");
      delay(100);
    }

    void loop() {
      // Get new sensor events with the readings
      sensors_event_t a, g, temp;
      mpu.getEvent(&a, &g, &temp);

      // Print acceleration values
      Serial.print("Acceleration X: ");
      Serial.print(a.acceleration.x);
      Serial.print(" m/s^2, Y: ");
      Serial.print(a.acceleration.y);
      Serial.print(" m/s^2, Z: ");
      Serial.print(a.acceleration.z);
      Serial.println(" m/s^2");

      // Print gyroscope values
      Serial.print("Rotation X: ");
      Serial.print(g.gyro.x);
      Serial.print(" rad/s, Y: ");
      Serial.print(g.gyro.y);
      Serial.print(" rad/s, Z: ");
      Serial.print(g.gyro.z);
      Serial.println(" rad/s");

      delay(500); // Adjust delay as needed
    }


上传代码后，串口监视器应持续显示加速度和旋转数值。

.. code-block::

    Adafruit MPU6050 test!
    MPU6050 Found!
    Accelerometer range set to: +-8G
    Gyro range set to: +-500 deg/s
    Filter bandwidth set to: 21 Hz

    Acceleration X: 0.00 m/s^2, Y: 0.00 m/s^2, Z: 9.81 m/s^2
    Rotation X: 0.02 rad/s, Y: -0.01 rad/s, Z: 0.00 rad/s
    Acceleration X: 0.10 m/s^2, Y: 0.05 m/s^2, Z: 9.76 m/s^2
    Rotation X: 0.15 rad/s, Y: -0.05 rad/s, Z: 0.02 rad/s

轻轻旋转或移动 MPU-6050 传感器模块，观察加速度和旋转数值随动作发生的变化。

**代码解析**

#. 引入库并定义常量：


   * ``Adafruit_MPU6050.h``：引入 MPU6050 库，便于与传感器交互。
   * ``Wire.h``：引入 I2C 通信库。
   * ``mpu``：创建一个 MPU6050 对象，用于与传感器交互。

#. Setup 函数：

   * 初始化 MPU6050：
   
     尝试初始化 MPU6050 传感器。如果失败，就打印错误信息并停止程序。
   
     .. code-block:: arduino
   
         Serial.println("Adafruit MPU6050 test!");
   
         // Try to initialize the MPU6050
         if (!mpu.begin()) {
           Serial.println("Failed to find MPU6050 chip");
           while (1) {
             delay(10);
           }
         }
         Serial.println("MPU6050 Found!");

   * 加速度计量程：
   
     将加速度计量程设置为 ±8G，并打印当前量程。
   
     .. code-block:: arduino
   
         mpu.setAccelerometerRange(MPU6050_RANGE_8_G);
         Serial.print("Accelerometer range set to: ");
         switch (mpu.getAccelerometerRange()) {
           case MPU6050_RANGE_2_G:
             Serial.println("+-2G");
             break;
            ...
           case MPU6050_RANGE_16_G:
             Serial.println("+-16G");
             break;
         }
   
   * 陀螺仪量程：
   
     将陀螺仪量程设置为 ±500 度/秒，并打印当前量程。
   
     .. code-block:: arduino
   
         mpu.setGyroRange(MPU6050_RANGE_500_DEG);
         Serial.print("Gyro range set to: ");
         switch (mpu.getGyroRange()) {
           case MPU6050_RANGE_250_DEG:
             Serial.println("+-250 deg/s");
             break;
            ...
           case MPU6050_RANGE_2000_DEG:
             Serial.println("+-2000 deg/s");
             break;
         }
   
   * 设置滤波带宽：
   
     将滤波带宽配置为 21 Hz 以降低噪声，并打印当前设置。
   
     .. code-block:: arduino
   
         mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);
         Serial.print("Filter bandwidth set to: ");
         switch (mpu.getFilterBandwidth()) {
           case MPU6050_BAND_260_HZ:
             Serial.println("260 Hz");
             break;
            ...
           case MPU6050_BAND_5_HZ:
             Serial.println("5 Hz");
             break;
         }

#. Loop 函数：

   * 读取传感器数据：
   
     * ``sensors_event_t a, g, temp;``：创建事件对象，用于存储加速度计、陀螺仪和温度数据。
     * ``mpu.getEvent(&a, &g, &temp);``：获取最新的传感器数据。
   
     .. code-block:: arduino
   
         sensors_event_t a, g, temp;
         mpu.getEvent(&a, &g, &temp);
   
   * 打印传感器数据：
   
     * **加速度**：以米每二次方秒（m/s²）为单位，打印沿 X、Y、Z 轴的加速度值。
     * **旋转**：以弧度每秒（rad/s）为单位，打印绕 X、Y、Z 轴的陀螺仪数值（旋转角速度）。
   
     .. code-block:: Arduino
   
       // Print acceleration values
       Serial.print("Acceleration X: ");
       Serial.print(a.acceleration.x);
       ...
       Serial.print(g.gyro.y);
       Serial.print(" rad/s, Z: ");
       Serial.print(g.gyro.z);
       Serial.println(" rad/s");


**故障排除**

* 不显示读数：

  * 检查所有接线，尤其是 I2C 线路（SCL 和 SDA）。
  * 确认 MPU-6050 传感器已通电（VCC 和 GND 连接正常）。
  * 确认代码中定义的是正确的 GPIO 引脚。

* 读数不正确：

  * 确认 MPU-6050 传感器已正确插入面包板。
  * 确认传感器的量程和滤波设置符合实际应用需求。
  * 检查接线中是否有松动或短路。

* 传感器干扰：

  * 避免将传感器放在其他可能造成干扰的电子设备附近。
  * 确认没有物理障碍物阻挡传感器运动。

**进一步探索**

* 与其他传感器结合：

  将 MPU-6050 与 GPS 模块、磁力计或其他传感器结合，构建完整的跟踪系统。

* 制作体感游戏手柄：

  使用 MPU-6050 检测运动和姿态，从而制作体感控制的游戏设备。

* 制作自平衡机器人：

  利用加速度计和陀螺仪数据，在机器人应用中保持平衡与稳定。

* 实现传感器融合算法：

  结合加速度计和陀螺仪数据，使用卡尔曼滤波或互补滤波等算法计算姿态角。

**小结**

本课中，你学习了如何将 MPU-6050 六轴运动跟踪传感器与 Raspberry Pi Pico 连接。借助 Adafruit MPU6050 库，你可以轻松获取并解读加速度计和陀螺仪数据，从而实现各种基于运动和姿态的应用。可选的 LED 指示灯提供了一种简单的方式，可根据传感器读数给出视觉反馈，增强了项目的互动性。
