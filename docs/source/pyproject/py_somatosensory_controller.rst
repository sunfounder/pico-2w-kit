.. note::

    你好，欢迎加入 Facebook 上的 SunFounder Raspberry Pi & Arduino & ESP32 爱好者社区！与同好们一起深入探索 Raspberry Pi、Arduino 和 ESP32。

    **为什么加入？**

    - **专家支持**：在我们的社区和团队帮助下，解决售后问题和技术难题。
    - **学习与分享**：交流技巧与教程，提升你的技能。
    - **独家预览**：抢先了解新品发布与内幕消息。
    - **专属折扣**：享受最新产品的独家优惠。
    - **节日活动与赠品**：参与赠品发放和节日促销活动。

    👉 准备好和我们一起探索与创造了吗？点击 [|link_sf_facebook|] 立即加入！

.. _py_somato_controller:


7.11 制作体感控制器
============================================

在这个有趣的项目中，我们将使用 Raspberry Pi Pico 2 W、MPU6050 加速度计与陀螺仪模块以及舵机制作一个 **体感控制器**。该设备采集人体动作——具体说是手的倾斜——并将其转换为舵机的运动。这项技术类似机器人技术和远程操作系统中使用的技术，例如手术机器人或机械臂。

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
    *   - 6
        - :ref:`cpn_servo`
        - 1
        - |link_servo_buy|

**了解各器件**

* **MPU6050 加速度计与陀螺仪**：一款 6 轴运动跟踪器件，可测量沿 X、Y、Z 轴的加速度和角速度。我们将用它检测手的倾斜。
* **舵机**：可以控制其转到指定角度的电机。我们将用它模拟 MPU6050 检测到的动作。

**原理图**

|sch_somato|

MPU6050 根据各方向的加速度值计算姿态角。

随着姿态角变化，程序将控制舵机转到相应的偏转角。

**接线**

|wiring_somatosensory_controller| 


**编写代码**

我们将编写一个 MicroPython 脚本，它可以：

* 从 MPU6050 读取加速度计数据。
* 计算手的倾斜角度。
* 控制舵机模拟该倾斜。

.. note::

    * 从 ``pico-2w-kit-main/micropython`` 打开 ``7.11_somatosensory_controller.py``，或将代码复制到 Thonny 中，然后点击“Run”或按 F5。
    * 确保已选择正确的解释器：MicroPython (Raspberry Pi Pico).COMxx。
    * 这里你需要使用 ``imu.py`` 和 ``vector3d.py``，请检查它们是否已上传到 Pico，详细教程请参考 :ref:`add_libraries_py`。

.. code-block:: python

    from imu import MPU6050
    from machine import I2C, Pin, PWM
    import utime
    import math

    # Initialize I2C communication for MPU6050
    i2c = I2C(1, scl=Pin(7), sda=Pin(6))
    mpu = MPU6050(i2c)

    # Initialize PWM for the servo motor on GP15
    servo = PWM(Pin(15))
    servo.freq(50)  # Set frequency to 50Hz for servo

    # Function to map angle to PWM duty cycle
    def angle_to_duty(angle):
        # Convert angle (0-180) to duty cycle (0.5ms - 2.5ms pulse width)
        # Duty cycle range is from 2% to 12% for 0.5ms to 2.5ms at 50Hz
        duty_cycle = (angle / 18) + 2
        duty_u16 = int(duty_cycle / 100 * 65535)
        return duty_u16

    # Function to get the tilt angle from accelerometer data
    def get_tilt_angle():
        accel = mpu.accel
        x = accel.x
        y = accel.y
        z = accel.z
        angle = math.atan2(y, z) * (180 / math.pi)
        return angle + 90  # Adjust angle to range from 0 to 180

    # Main loop
    try:
        while True:
            angle = get_tilt_angle()
            if angle < 0:
                angle = 0
            elif angle > 180:
                angle = 180
            duty = angle_to_duty(angle)
            servo.duty_u16(duty)
            utime.sleep(0.1)
    except KeyboardInterrupt:
        servo.deinit()
        print("Program stopped.")

程序启动后，上下倾斜你的手。舵机应相应地运动来模拟倾斜。观察舵机如何响应你手部的动作。

**代码解析**

#. 初始化：

   * **I2C 通信**：初始化以从 MPU6050 读取数据。
   * **舵机 PWM**：在 GP15 上初始化，频率为 50Hz。

#. 角度计算：

   * ``get_tilt_angle()``：根据加速度计读数计算倾斜角度。角度被调整到 0 到 180 度之间。

   .. code-block:: python

        def get_tilt_angle():
            accel = mpu.accel
            x = accel.x
            y = accel.y
            z = accel.z
            angle = math.atan2(y, z) * (180 / math.pi)
            return angle + 90  # Adjust angle to range from 0 to 180

#. 舵机控制：

   * ``angle_to_duty(angle)``：将角度转换为舵机合适的 PWM 占空比。
   * 占空比计算：舵机期望在 50Hz 下接收 0.5ms（0 度）到 2.5ms（180 度）的脉冲。

   .. code-block:: python

        def angle_to_duty(angle):
            # Convert angle (0-180) to duty cycle (0.5ms - 2.5ms pulse width)
            # Duty cycle range is from 2% to 12% for 0.5ms to 2.5ms at 50Hz
            duty_cycle = (angle / 18) + 2
            duty_u16 = int(duty_cycle / 100 * 65535)
            return duty_u16

#. 主循环：

   * 读取倾斜角度。
   * 调整角度，确保其在 0 到 180 度之间。
   * 相应地设置舵机位置。
   * 包含一小段延时，防止抖动。
   * 捕获键盘中断，安全地反初始化舵机。

   .. code-block:: python

        try:
            while True:
                angle = get_tilt_angle()
                if angle < 0:
                    angle = 0
                elif angle > 180:
                    angle = 180
                duty = angle_to_duty(angle)
                servo.duty_u16(duty)
                utime.sleep(0.1)
        except KeyboardInterrupt:
            servo.deinit()
            print("Program stopped.")

**故障排除**

* 舵机不转：

  * 检查舵机供电是否正确。
  * 确保信号线连接到 GP15。
  * 确认 Pico 与舵机之间已共地连接。

* 动作不准确：

  * 确保 MPU6050 固定牢靠，不会剧烈晃动。
  * 如有需要，调整角度计算。

* 程序报错：

  * 确保 imu.py 和 vector3d.py 已正确上传。
  * 检查代码中是否有拼写错误或缩进错误。

**拓展与增强**

* 控制多个舵机：

  * 增加更多舵机，以控制更多的运动轴。
  * 扩展代码，以处理绕其他轴的旋转。

* 无线通信：

  使用蓝牙或 Wi-Fi 模块将传感器数据传送到另一台控制舵机的设备。

* 数据平滑：

  实现滤波器（例如卡尔曼滤波）来平滑传感器读数。

* 视觉反馈：

  添加 OLED 或 LCD 显示屏，显示实时角度数据。

**小结**

你已成功制作出一个采集人体动作并将其转换为机械运动的体感控制器。本项目演示了传感器与执行器如何协同工作来构建交互系统，类似机器人和远程操作中使用的系统。

你可以随意通过添加更多功能或将其集成到更大的系统中来增强本项目。
