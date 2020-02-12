这里随便写点东西...

## 如何使用？
首先设备必须要能启动（废话），推荐使用 [raspbian lite](https://downloads.raspberrypi.org/raspbian_lite_latest) 镜像。

全程在 pi 用户下操作。

因为已经预装了 [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) 库，所以无需再安装。

进行必要的设置后，克隆本项目：
```
git clone https://github.com/Sucaretto/RPI_GPIO_HID_Keyboard.git
```
启用 USB HID 设备：
```
cd RPI_GPIO_HID_Keyboard/Setup
sudo bash USB_Setup.sh
```
如无错误，重启即可使用。

直接运行：
```
python sdvx_controller.py
```
或者，配置开机自动运行：
```
cd RPI_GPIO_HID_Keyboard
sudo cp sdvx_headless.service /etc/systemd/system/sdvx_headless.service
sudo systemctl enable sdvx_headless.service
sudo cp sdvx_controller.py /opt/
sudo chmod +x /opt/sdvx_controller.py
```
默认启用了 headless 模式，可按需修改 sdvx_headless.service 文件。

这就完了...如有问题请查看 [README.md](https://github.com/Sucaretto/RPI_GPIO_HID_Keyboard/blob/master/README.md) 或开 issues...