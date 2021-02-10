# 后续动作

后续动作是在执行完主任务（比如刷关）后进行的动作。  
它们的代表符号分别是：

动作|符号
-|-
关机|c
重启|r
睡眠|s
休眠|h
关闭远端|e

如计划 `03es` 代表刷关三次后，关闭远端，并且使电脑睡眠。  
其中前四个都是不需要自己配置的，而关闭远端动作需要自己配置。

## “关闭远端”动作

关闭远端动作可以实现关闭模拟器，关闭手机等功能。  
如 [用户手册](Home.md) 所说，配置中的 `Remote:ShutdownCommand` 是关闭远端的命令行。  
正确设定命令行后，关闭远端动作可以正确运行。

### 示例

直接复制粘贴进配置文件时，别忘了修改模拟器安装路径。

#### MuMu

```cmd
\"C:\\Program Files\\MuMu\\emulator\\nemu\\Hypervisor\\NemuManage.exe\" controlvm myandrovm_vbox86 poweroff & taskkill /f /im NemuPlayer.exe
```

#### Memu Play（逍遥）

```cmd
\"C:\\Program Files\\Microvirt\\MEmu\\memuc.exe\" stop -i 0
```

## “睡眠”和“休眠”问题

如果无法使电脑睡眠或休眠，或电脑莫名其妙被唤醒，设置 `ForcedSuspend` 为 `true`。这会强制睡眠或休眠，并且尽可能阻止你电脑上的一些应用唤醒你的电脑。
