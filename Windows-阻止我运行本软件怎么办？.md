### 问题描述
- 从网络下载压缩包，使用系统自带的资源管理器，解压后运行exe，弹出了：
> Windows 已保护你的电脑
Microsoft Defender SmartScreen 阻止了无法识别的应用启动。运行此应用可能会导致你的电脑存在风险。

如下图所示：
![](https://odysseusyuan.gitee.io/lky_officetools/Q&A/windows_defender_stop_running/img/running_protected_form.png)
- 出现上述问题与软件自身无关，是 Windows 系统的自动保护。

### 解决方法
1. 找到运行的exe文件，右键 -> 属性。
2. 勾选“解除锁定”，如下图所示：
![输入图片说明](https://odysseusyuan.gitee.io/lky_officetools/Q&A/windows_defender_stop_running/img/fileinfo_attribute_unlocked-flag.png "在这里输入图片标题")
3. 点击“确定”按钮后，重新运行exe，即可解除上述报警。