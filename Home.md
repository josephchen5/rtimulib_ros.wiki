Welcome to the rtimulib_ros wiki!

# 1.0 Install Qt Creator on NVIDIA Jetson TX2
[參考jetsonhacks](http://www.jetsonhacks.com/2017/01/31/install-qt-creator-nvidia-jetson-tx1/)
## Installation
* `sudo apt-get install qt5-default qtcreator -y`
![1](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-09-41.png)
![2](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-10-10.png)
![3](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-10-53.png)
![4](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-11-35.png)
![5](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-12-56.png)
![6](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-13-34.png)
## Examples
* `sudo apt-get install qt5-doc qt5-doc-html qtbase5-doc-html qtbase5-examples -y`

# 1.1 IMU and PWM Driver over I2C for NVIDIA Jetson TX1
[參考jetsonhacks](http://www.jetsonhacks.com/2016/01/11/imu-and-pwm-driver-over-i2c-for-nvidia-jetson-tx1/)
![pin](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-29-21.png)

* 執行檔位置 `/usr/local/bin`
![執行檔位置](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-21-19.png)
* ![執行畫面](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-18%2019-25-19.png)

# 2. Bosch IMU under ROS on NVIDIA Jetson TX2
[參考jetsonhacks](http://www.jetsonhacks.com/2015/07/01/bosch-imu-under-ros-on-nvidia-jetson-tk1/)
## First install ccmake,which will be used later to edit the cmake file.
* `sudo apt-get install cmake-curses-gui`
## Then get RTIMULib.

* `git clone https://github.com/jetsonhacks/RTIMULib.git`

By default, I2C devices are owned by root. To change this, create a file /etc/udev/rules.d/90-i2c.rules and add the line:KERNEL==”i2c-[0-7]”,MODE=”0666

* `sudo bash -c 'echo KERNEL==\"i2c-[0-7]\",MODE=\"0666\" > /etc/udev/rules.d/90-i2c.rules'`

1. Press enter
2.  ‘c’ to configure and 
3. then ‘g’ to generate and exit.
* `cmake ..`
* `make -j4`
* `sudo make install`
* `sudo ldconfig`

## Install rtimulib_ros
* `cd ~/catkin_ws/src/`
* `git clone https://github.com/jetsonhacks/rtimulib_ros.git`
# NVIDIA Jetson TX2 J21 Header Pinout
[參考jetsonhacks](http://www.jetsonhacks.com/nvidia-jetson-tx2-j21-header-pinout/)
* wire the IMU header pins to the Jetson TX2 J21 connector as follows:
* > GND --＞ J21-20  (GND)
* > Vin --＞ J21-17 (+3.3V)
* > SCL --＞ J21-5  (I2C_GP_DAT  General I2C #0 Data 3.3.V)
* > SDA --＞ J21-3  (I2C_GP_CLK  General I2C #0 Clock 3.3.V)
* `sudo apt-get install libi2c-dev i2c-tools`
* `sudo i2cdetect -y -r 1`
![1](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-03%2010-44-12.png)
## 設定~/catkin_ws/src/rtimulib_ros/config/RTIMULib.ini 參數
* I2C Bus (between 0 and 7) 
* 設定 I2CBus=1
* 因為 BNO055 I2C addresses 為 0x28
* I2C slave address (filled in automatically by auto discover) 
* 所以設定 I2CSlaveAddress=40
* `roslaunch rtimulib_ros rtimulib_ros.launch`
## 結果有問題，目前尚未找到答案
![2](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-03%2010-46-06.png)
![3](https://github.com/josephchen5/rtimulib_ros/blob/master/image/Screenshot%20from%202018-03-03%2010-46-44.png)