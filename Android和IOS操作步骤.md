# Android和IOS操作步骤

## 一、安卓手机或模拟器操作步骤

### 环境安装

1. Android或Android模拟器使用ADB进行连接

    - [ADB](https://developer.android.com/studio/releases/platform-tools.html) 驱动，可以到[这里](https://adb.clockworkmod.com/)下载

2. 如果你是 `Android` + MacOS，请参考下面的配置：
    - Python 3
    - 使用brew进行安装 `brew cask install android-platform-tools`
    - 安装完后插入安卓设备且安卓已打开usb调试模式（部分新机型可能需要再另外勾上 允许模拟点击 权限），终端输入 `adb devices` ,显示如下表明设备已连接
        ```
        List of devices attached
        6934dc33    device
        ```

3. 如果你是 `Android` + Windows，请参考下面的配置：
    - Python 3
    - 安装 [ADB](https://adb.clockworkmod.com/) 后，请在 环境变量 里将 adb 的安装路径保存到 PATH 变量里，确保 `adb` 命令可以被识别到。
    - 同 `Android` + MacOS 测试连接

### 操作步骤

1. 安卓手机打开 USB 调试，设置》开发者选项》USB 调试
2. 电脑与手机 USB 线连接，确保执行`adb devices`可以找到设备 ID
3. 界面转至微信跳一跳游戏，点击开始游戏
4. 运行`python wechat_jump_auto.py`，如果手机弹出界面显示 USB 授权，请点击确认
5. 请按照你的手机分辨率从`./config/`文件夹找到相应的配置，拷贝到 *.py 同级目录`./config.json`（如果屏幕分辨率能成功探测，会直接调用 config 目录的配置，不需要复制）

## 二、iOS 手机操作步骤

### 环境安装

- 如果你是`iOS` + MacOS，请参考下面的配置

    - 使用真机调试 WDA，参考 iOS 真机如何安装[WebDriverAgent · TesterHome](https://testerhome.com/topics/7220)
    - 安装[openatx/facebook-wda](https://github.com/openatx/facebook-wda)

### 操作步骤

1. 运行安装好的 `WebDriverAgentRunner`

2. 将手机点击到《跳一跳》小程序界面

3. 运行脚本。有两种模式可供选择：手动辅助跳 和 自动连续跳

    * 手动辅助跳
        * 命令行运行`python3 wechat_jump_iOS_py3.py`
        * 依次点击弹出的窗口中的起始位置和目标位置，会自动计算距离后起跳
        * 根据起跳的精准情况更改`python3 wechat_jump_iOS_py3.py`中的`time_coefficient`参数，直到获得最佳取值

    * 自动连续跳
        * 拷贝`./config/iPhone`目录下对应的设备配置文件，重命名并替换到`./config.json`
        * 命令行运行`python3 wechat_jump_auto_iOS.py`
        * 会自动计算坐标并连续起跳，根据起跳的精准情况更改`./config.json` 中的`press_coefficient`参数，直到获得最佳取值