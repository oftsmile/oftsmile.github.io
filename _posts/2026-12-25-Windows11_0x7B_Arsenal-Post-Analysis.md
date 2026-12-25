---
layout: post
title: Windows 11 启动蓝屏 0x7B 排查实录：从 E01 挂载到磁盘过滤驱动修复
date: 2026-12-25 10:00:00 +0800
updated: 2026-12-25
categories:
  - 系统运维
tags:
  - Windows
  - 电子数据取证
excerpt: E01 镜像错误挂载、WinRE 环境下的逐步排查、离线注册表分析与故障定位、UpperFilters 修复及回退方案
published: true
---



# Windows 11 启动蓝屏 0x7B 排查实录：从 E01 挂载到磁盘过滤驱动修复

2026-12-25｜Windows 11 · WinRE · Arsenal Image Mounter · 数字取证

**结果**　从离线注册表的磁盘类 `UpperFilters` 中移除 `aimwrfltr`、保留 `partmgr` 后，电脑成功进入桌面。未重装系统，未重建引导。后续检查仍能查到驱动服务和虚拟设备记录，完整卸载及系统安全性尚未验证。

> 本文记录一台电脑的故障。第 4 节含写入启动配置的命令，仅适用于逐项核对后与本例一致的环境。其他电脑不要照抄盘符、控制集、驱动包编号或过滤器列表。

## 1. 现场与时间线

| 时间 | 操作与现象 |
|---|---|
| 12 月 24 日 | 先后用 FTK Imager、Arsenal Image Mounter 挂载 U 盘中的 Windows 8 E01 取证镜像。删除早先的 Arsenal 后，印象中重启正常。 |
| 当晚 | 运行从第三方网站下载的 Arsenal Pro 破解版，可能做过一次只读挂载。睡前是否卸载镜像、夜间是否更新或重启均不确定。 |
| 12 月 25 日上午 | 开机报 INACCESSIBLE_BOOT_DEVICE，自动修复失败。按 Enter 进入更多恢复选项。 |
| 排查与恢复 | WinRE 可读系统盘，查到磁盘类过滤器包含 Arsenal。调整该项后成功进入 Windows。 |
| 恢复后 | 检查驱动包、服务、文件及设备记录。最后一轮检查仍有待核实项。 |

Windows 8 是镜像中的系统，发生蓝屏的是 Windows 11 宿主机。恢复环境版本为 10.0.26100.1，进入桌面后 DISM 显示在线系统映像版本为 10.0.26100.4946。

只读挂载限制对镜像的写入。挂载工具仍可在宿主机安装内核驱动。Arsenal 使用虚拟 SCSI 适配器向 Windows 呈现磁盘，因此排查时要区分镜像、虚拟设备和宿主机磁盘驱动。

## 2. WinRE 能否访问系统盘

关机后拔掉存放 E01 的 U 盘及其他非必要外接存储，保持断网。进入「疑难解答 → 高级选项 → 命令提示符」。以下使用 **CMD**，提示符为 `X:\Windows\System32>`。X 盘属于恢复环境。

```cmd
diskpart
list disk
list volume
exit
```

只看到一块在线 GPT 磁盘 Disk 0，容量 1907 GB。Free 为 0 B 指没有未分配空间，不能据此判断 C 盘已满。

| 卷 | 盘符与卷标 | 文件系统与容量 | 现场判断 |
|---|---|---|---|
| 0 | C: Windows-SSD | NTFS 500 GB | 可读取 Windows 目录 |
| 1 | D: Data | NTFS 1405 GB | 同一块 SSD 上的数据分区 |
| 2 | SYSTEM_DRV | FAT32 260 MB | 符合 EFI 引导分区特征 |
| 3 | E: WINRE_DRV | NTFS 2000 MB | 符合 Windows 恢复分区特征 |

卷 2、3 的大小和卷标符合本机布局，不能因为平时看不到就把它们当作 E01 残留。需要进一步确认时，在 DiskPart 中依次执行 `select disk 0`、`detail disk`、`list partition`。不要删除这些分区。

```cmd
manage-bde -status C:
dir C:\Windows\System32\config\SYSTEM
type C:\Windows\System32\LogFiles\Srt\SrtTrail.txt
```

C 盘显示 Fully Decrypted、0.0%、Protection Off、Unlocked。截图中启动日志诊断等项目返回 0x0，只说明这些测试完成。卷显示 Healthy 也不能排除间歇性硬件故障。

**判断依据**　WinRE 能读文件，正常启动却在访问启动设备时失败。结合前一晚安装过存储驱动，优先比较原系统的驱动与过滤器配置。如果其他机器在此处看不到 SSD、分区为 RAW 或卷被锁定，应先处理识别、备份或解锁问题，停止套用下文。

## 3. 定位驱动与过滤器

```cmd
dir C:\Windows\System32\drivers\*aim*.sys
dir C:\Windows\System32\drivers\*phd*.sys
dir C:\Windows\System32\drivers\*ftk*.sys
```

找到 `aimwrfltr.sys`（53,400 字节）和 `phdskmnt.sys`（65,800 字节）。两者修改时间均显示 2026-04-21 02:29，无法由此推断安装时间。没有匹配 *ftk* 的文件也不能排除其他命名的 FTK 组件。若要追溯安装过程，可在 `C:\Windows\INF\setupapi.dev.log` 中搜索驱动名和安装日期。

现场 WinRE 找不到 findstr，改为直接查原系统的 SYSTEM 注册表。以下命令在同一个 CMD 窗口执行。若 OFFSYS 已加载，先确认来源，避免重复加载。

```cmd
reg load HKLM\OFFSYS C:\Windows\System32\config\SYSTEM
reg query HKLM\OFFSYS\Select
```

本例查到相关配置的位置是 ControlSet001。原始截图未保留 Select 的输出。复现时须确认 Default 与 Current 均为 0x1 才继续下列示例。不同或无法确认时，卸载 OFFSYS 后暂停，先确定下次启动使用的控制集。

```cmd
set "K=HKLM\OFFSYS\ControlSet001"
set "P=%K%\Control\Class\{4d36e967-e325-11ce-bfc1-08002be10318}"
reg query "%K%\Services\phdskmnt"
reg query "%K%\Services\aimwrfltr"
reg query "%K%\Services\aimwrfltr\StartOverride"
reg query "%P%" /v UpperFilters
reg query "%P%" /v LowerFilters
reg query "%K%\Control\Class" /s /f aimwrfltr /d
```

| 现场证据 | 含义 |
|---|---|
| phdskmnt，Start=3 | Arsenal 虚拟 SCSI 微型端口驱动，按需启动 |
| aimwrfltr，Start=0，StartOverride 下名为 0 的值为 3 | 写入过滤驱动有启动覆盖配置，不能仅凭 Start 判定失败时实际加载情况 |
| 两个服务的 Owners 均为 oem283.inf | 当时登记的驱动包名称，仅适用于本机当时的状态 |
| DiskDrive 的 UpperFilters 为 `aimwrfltr\0partmgr` | 两个独立字符串。反斜杠和零是查询输出中的分隔表示 |
| LowerFilters 为 EhStorClass | 本次保持不变 |
| Control\Class 搜索命中 1 处 | 命中磁盘设备类，说明该配置可能影响物理系统盘 |

**关键判断**　发现驱动文件只能说明文件存在。磁盘设备类引用了它，才解释了挂载工具为什么可能影响宿主机启动。微软的 0x7B 排查指南特别提醒，若只禁用服务却保留过滤器引用，可能导致启动失败。

## 4. 最小修改与回退

先把重要资料备份到独立介质。D 盘与 C 盘同属一块 SSD，下面的注册表备份仅用于撤销配置变更。现场没有保留备份成功的截图，复现时必须自行核验。以下沿用上一节窗口中的变量。

```cmd
reg save HKLM\OFFSYS D:\SYSTEM_AIM_backup.hiv
reg export "%P%" D:\DiskClass_backup.reg
reg query "%P%" /v UpperFilters
```

两份备份都应成功，已有同名文件时换新文件名。**仅当 UpperFilters 类型为 REG_MULTI_SZ，且完整内容恰好为 aimwrfltr 和 partmgr 两项时**，才适用下面的写入命令。它会覆盖整个值，若还有其他条目就停止。

```cmd
reg add "%P%" /v UpperFilters /t REG_MULTI_SZ /d partmgr /f
reg query "%P%" /v UpperFilters
reg query "%P%" /v LowerFilters
```

预期上层仅保留 `partmgr`，下层仍是 `EhStorClass`。核对后执行：

```cmd
reg unload HKLM\OFFSYS
exit
```

确认卸载注册表成功后选择「继续」。本次实际结果为**成功进入 Windows 桌面**。没有删除 SYS 文件、清空过滤器列表、切换存储控制器模式或重建 BCD。

### 仅在刚才修改有误时撤销

本例恢复成功，未执行回退。若仍在同一窗口且 OFFSYS 已加载，跳过下一段第一行。重新进入 WinRE 时先核对盘符、备份来源及控制集。

```cmd
reg load HKLM\OFFSYS C:\Windows\System32\config\SYSTEM
reg import D:\DiskClass_backup.reg
reg unload HKLM\OFFSYS
```

该备份包含整个磁盘类分支，会重新写入原过滤器引用，可能重现蓝屏。仅适合紧接修改后的回退。**驱动包卸载后不要导入旧配置**。若原故障持续，保留日志并评估系统还原、近期更新、存储控制器及 SSD 健康情况。

## 5. 恢复后的卸载与核验

下面改用桌面上的**管理员 PowerShell**。先关闭挂载软件，确认没有正在使用的虚拟盘。不要再次运行来源不明的程序。

```powershell
Get-Disk | Format-Table Number,FriendlyName,BusType,Size,OperationalStatus
sc.exe query aimwrfltr
sc.exe query phdskmnt
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e967-e325-11ce-bfc1-08002be10318}" /v UpperFilters
dism /online /get-driverinfo /driver:oem283.inf
pnputil /enum-drivers /files | Select-String 'Arsenal|aimwrfltr|phdskmnt|oem283' -Context 10,3
```

| 已记录结果 | 可得结论 |
|---|---|
| aimwrfltr 为 STOPPED，1077 | 本次开机以来未尝试启动该服务 |
| phdskmnt 曾显示 Running，后为 STOPPED，31 | 查询时已停止，31 是一般性设备故障，无法确定状态变化原因 |
| DISM 错误 2，oem283.inf 不存在，驱动包搜索无匹配 | 未找到原包。没有保留 PnPUtil 卸载成功回执，不能声称已完整卸载 |
| Arsenal Virtual SCSI Disk Device 为 Unknown | 有设备记录，不能单凭 Unknown 判断镜像是否还在挂载 |

**本机到此不应重复删除 oem283.inf。** 若其他现场仍能确认该编号确属 Arsenal、磁盘类已无相关引用、镜像已卸载，可用 `pnputil /delete-driver oem283.inf /uninstall` 正常移除。不要添加 /force，也不要猜测其他编号。

### 待完成的只读检查

```powershell
'aimwrfltr','phdskmnt' | ForEach-Object {
    [pscustomobject]@{
        Driver = $_
        FileExists = Test-Path "$env:windir\System32\drivers\$_.sys"
        ServiceExists = Test-Path "HKLM:\SYSTEM\CurrentControlSet\Services\$_"
    }
}
Get-PnpDevice -PresentOnly | Where-Object FriendlyName -Match 'Arsenal|Image Mounter|phdskmnt'
pnputil /enum-devices /disconnected /class DiskDrive
```

此前两条文件检查误用了 `Windows\System\drivers`，返回的 False 无法证明文件已删除。以这里的 System32 路径为准。

如确认 Arsenal 虚拟磁盘仅出现在已断开列表，可在设备管理器勾选「查看 → 显示隐藏的设备」，按实例 ID 核对后卸载对应的灰色虚拟设备。不要删除物理 SSD。若仍有服务或文件，保留结果进一步核对，避免直接删除内核服务或文件。

## 6. 验收与安全处置

- [x] WinRE 可读取系统盘，确认 C 盘未被 BitLocker 锁定。
- [x] 定位磁盘类 UpperFilters 中的 Arsenal 引用，调整后首次启动成功。
- [x] 在正常系统中复核 UpperFilters，备份重要文件，再验证一次正常重启。
- [x] 用正确路径复查两个 SYS 文件、服务和设备状态，记录完整卸载结果。
- [x] 保持可疑程序停用。备份资料后进行 Defender 脱机扫描和全盘扫描，检查安全软件排除项、计划任务及异常启动项。
- [x] 如该机存有云平台令牌、SSH 私钥或重要登录会话，从可信设备评估暴露范围，按需撤销会话并轮换凭据。若无法恢复对系统的信任，使用可信安装介质重装。

**结论边界**　此次结果强烈支持磁盘类过滤器配置与 0x7B 有关。没有崩溃转储分析或样本鉴定，无法确定驱动是否被篡改、是否存在恶意程序，也没有证据证明忘记卸载 E01 或 FTK 冲突是根因。恢复启动、卸载驱动和验证系统可信度是三个独立的验收目标。

## 参考资料

- [Microsoft Learn：0x7B 高级排查，重点参见上下层过滤器](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/stop-error-7b-or-inaccessible-boot-device-troubleshooting)
- [Arsenal Recon：虚拟 SCSI 适配器工作方式](https://github.com/ArsenalRecon/Arsenal-Image-Mounter/blob/master/MountTool/README.md)
- [Microsoft Learn：UEFI/GPT 分区布局](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions?view=windows-11)
- [Microsoft Learn：PnPUtil 命令语法](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
- [Microsoft Learn：系统错误码 0–499](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [1000–1299](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--1000-1299-)
