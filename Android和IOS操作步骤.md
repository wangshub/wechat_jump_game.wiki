# Android和IOS操作步骤

### 安卓手机操作步骤
- 安卓手机打开 USB 调试，设置》开发者选项》USB 调试
- 电脑与手机 USB 线连接，确保执行`adb devices`可以找到设备 ID
- 界面转至微信跳一跳游戏，点击开始游戏
- 运行`python wechat_jump_auto.py`，如果手机界面显示 USB 授权，请点击确认
- 请按照你的手机分辨率从`./config/`文件夹找到相应的配置，拷贝到 *.py 同级目录`./config.json`（如果屏幕分辨率能成功探测，会直接调用 config 目录的配置，不需要复制）

### iOS 手机操作步骤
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