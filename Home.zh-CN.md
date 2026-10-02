| [English (en-US)](./Home) | **简体中文 (zh-CN)** |
| --- | --- |

<br>

# WinSDK-Diff

[WinSDK-Diff](https://github.com/KNSoft/WinSDK-Diff)记录了每个Windows SDK/WDK自`10.0.14393.0 (Windows 10 1607 Redstone)`以来的主要发布版本，以方便和清晰地比较差异。

## 仓库内容

每个分支名称对应Windows SDK/WDK的主要发布版本号，也就是你在`%ProgramFiles(x86)%\Windows Kits\10\Include`文件夹里看到的版本号。内容包含`Include`及`Source`文件夹。

| 分支 | 契合操作系统 | SDK版本 | WDK版本 |
| :--- | :--- | :--- | :--- |
| 10.0.28000.0 | Windows 11 26H1 | 10.0.28000.2957 | 10.0.28000.2526 |
| 10.0.26100.0 | Windows 11 25H2 | 10.0.26100.7705 | 10.0.26100.6584 |
| 10.0.22621.0 | Windows 11 22H2 | 10.0.22621.5040 | 10.0.22621.2428 |
| 10.0.22000.0 | Windows 11 21H2 | 10.0.22000.832 | 10.0.22000.1 |
| 10.0.20348.0 | Windows Server 2022 (21H2) | 10.0.20348.3330 | 10.0.20348.1 |
| 10.0.19041.0 | Windows 10 1909 (19H2) - 2004 (20H1) | 10.0.19041.5609 | 10.0.19041.685 |
| 10.0.18362.0 | Windows 10 1903 (19H1) | 10.0.18362.1 | 10.0.18362.1 |
| 10.0.17763.0 | Windows 10 1809 (Redstone 5) | 10.0.17763.7010 | 10.0.17763.1 |
| 10.0.17134.0 | Windows 10 1803 (Redstone 4) | 10.0.17134.12 | 10.0.17134.1 |
| 10.0.16299.0 | Windows 10 1709 (Redstone 3) | 10.0.16299.91 | 10.0.16299.15 |
| 10.0.15063.0 | Windows 10 1703 (Redstone 2) | 10.0.15063.468 | 10.0.15063.0 |
| 10.0.14393.0 | Windows 10 1607 (Redstone) | 10.0.14393.685 | 10.0.14393.0 |

> [!CAUTION]
> 后续更新将同步到唯一对应的分支。

## 用法

比较对应分支可得到SDK版本间的差异。

GitHub比较链接：[比较变更](https://github.com/KNSoft/WinSDK-Diff/compare)

Git命令：`git diff BranchOld..BranchNew`

例如，要得到`10.0.17763.0`与`10.0.17134.0`对比的新增变化，参考[https://github.com/KNSoft/WinSDK-Diff/compare/10.0.17134.0...10.0.17763.0](https://github.com/KNSoft/WinSDK-Diff/compare/10.0.17134.0...10.0.17763.0)或运行`git diff 10.0.17134.0..10.0.17763`。

建议使用像[TortoiseGit](https://github.com/TortoiseGit/TortoiseGit)这样本地有图形化界面的Git工具来进行`diff`操作。

## 声明

本项目内容原样来自公开的Windows SDK/WDK，仅供了解其中内容和变化。要使用Windows SDK/WDK，参考Microsoft官方站点和协议。

相关官方链接：

[Windows SDK](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/)  
[Windows SDK downloads](https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads)  
[Download the Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)  
[Other WDK downloads](https://learn.microsoft.com/en-us/windows-hardware/drivers/other-wdk-downloads)
