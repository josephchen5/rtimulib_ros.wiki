Welcome to the rtimulib_ros wiki!

[參考jetsonhacks](http://www.jetsonhacks.com/2015/07/01/bosch-imu-under-ros-on-nvidia-jetson-tk1/)
# Bosch IMU under ROS on NVIDIA Jetson TK2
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

Install rtimulib_ros
Setup rtimulib next. “catkin_ws” is the example workspace name and should be replaced by your own catkin workspace name where you are doing development.

 cd ~/catkin_ws/src/

git clone https://github.com/jetsonhacks/rtimulib_ros.git
# NVIDIA Jetson TX2 J21 Header Pinout
[參考jetsonhacks](http://www.jetsonhacks.com/nvidia-jetson-tx2-j21-header-pinout/)
* wire the IMU header pins to the Jetson TX2 J21 connector as follows:
* > GND --＞ J21-20  (GND)
* > Vin --＞ J21-17 (+3.3V)
* > SCL --＞ J21-5  (I2C_GP_DAT  General I2C #0 Data 3.3.V)
* > SDA --＞ J21-3  (I2C_GP_CLK  General I2C #0 Clock 3.3.V)
* BNO055 I2C addresses 0x28
* `sudo apt-get install libi2c-dev i2c-tools`
* `sudo i2cdetect -y -r 1`
