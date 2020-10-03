# 使用手册

## 入门

这个程序需要一定的计算机基础，如果有疑问可以问问专业人士。  
同时，这个程序需要一定的CPU性能，以保证能顺畅地进行图像匹配，以流畅地刷关。

### 初次配置

1. 本程序需要连接目标设备的ADB。请编辑 `Auto Arknights CLI.config.json` 中的 `AdbExecutable` 至你想要的地址。  
各大模拟器的ADB地址不同，请自行搜索，或在下面的*常见ADB地址列表*查找。同时，也可以连接开启了局域网调试的手机等Android设备。
2. 打开选关界面（带蓝色作战开始按钮的），并**确保**你勾选了代理作战。
3. 输入模式 `2`，然后按 `Enter` 运行。

### 常见模拟器ADB地址列表

注意，MuMu手游助手是**没有**ADB的，只有MuMu模拟器有。
名称|地址
-|-
MuMu|127.0.0.1:7555
Memu Play（逍遥）|127.0.0.1:21503
Nox|127.0.0.1:62001
雷电|127.0.0.1:5555

## 功能

### 注意事项

1. **目前暂不支持剿灭作战！**
2. 如果刷关过程中博士等级升级了会卡住。

### 模式

启动本程序会让你输入模式。
  
* 这是一个示例模式：`02`  
*它代表用刷关任意次模式，来刷关两次。*  
* 这是另一个示例模式：`2es`  
*它代表用刷关直到理智耗尽模式，刷关完毕后关闭模拟器，随后使计算机睡眠。*  

所有的任意次模式都是需要输入刷关次数的。

### 刷关模式列表

功能|说明
-|-
任意次|`Mode.SpecifiedTimes`，请注意如果理智不够会卡住
任意次，当理智耗尽时等待恢复|`Mode.SpecTimesWithWait`，功能同上且不会出现上列问题
直到理智耗尽|`Mode.UntilNoSanity`
当理智耗尽时等待恢复|`Mode.WaitWhileNoSanity`

## 配置文件

这里有一份完整的配置文件示例。

```json
{
  "Remote": {
    "AdbExecutable": "adb/adb.exe",
    "Address": "127.0.0.1:7555",
    "ShutdownCommand": "C:\\Progra~2\\MuMu\\emulator\\nemu\\Hypervisor\\NemuManage.exe controlvm myandrovm_vbox86 poweroff & taskkill /im NemuPlayer.exe"
  },
  "Log": {
    "Level": "Info"
  },
  "ForcedSuspend": false
}
```

### 说明

#### 根

`ForcedSuspend`: 参见[后续操作文档](https://github.com/CCRcmcpe/Auto-Arknights/wiki/%E5%90%8E%E7%BB%AD%E6%93%8D%E4%BD%9C)

#### `Remote`

值标识符|说明
-|-
`AdbExecutable`|ADB的可执行文件路径
`Address`|远端的ADB地址
`ShutdownCommand`|参见[后续操作文档](https://github.com/CCRcmcpe/Auto-Arknights/wiki/%E5%90%8E%E7%BB%AD%E6%93%8D%E4%BD%9C)

#### `Log::Level`

一共有 `None`, `Debug`, `Info`, `Warning`, `Error` 五个可选的值。具体我懒得说。
