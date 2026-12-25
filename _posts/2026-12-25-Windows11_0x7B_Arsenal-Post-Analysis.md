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



- # 挂载 E01 后 Windows 11 蓝屏：从 0x7B 追到磁盘类 UpperFilters

  **事件日期** 2026 年 12 月 24–25 日　｜　**范围** 1 台 Windows 11 主机　｜　**状态** 已恢复启动，安全核查未完成

  **为什么即使拔掉装有镜像的 U 盘，本机仍可能无法启动？** 镜像会话有自己的生命周期，宿主机的驱动注册也有自己的生命周期。调查中，最有解释力的证据只有一行。

  ```text
  UpperFilters    REG_MULTI_SZ    aimwrfltr\0partmgr
  ```

  这行内容来自故障主机的离线 SYSTEM。它说明 Windows 在为磁盘设备构建设备栈时会考虑 Arsenal 的过滤器。它没有记录哪一次 I/O 失败。本文沿着这一区别，说明如何从一次成功恢复推断故障范围，以及如何避免把推断写成定论。

  ## 关键发现 | Key Takeaways

  - 机器在正常启动时报告 `INACCESSIBLE_BOOT_DEVICE`，但恢复环境能识别 SSD、读取 Windows 日志。C 盘未加密且已解锁。
  - 决定排查方向的证据来自注册表。Arsenal 的 `aimwrfltr` 出现在整个磁盘设备类的上层过滤器列表中，影响范围可能超出所挂载的 E01 镜像。
  - 仅从该列表移除 `aimwrfltr`、保留 Windows 的 `partmgr` 后，用户确认成功进入桌面。这是支持故障与过滤器配置相关的最强证据。
  - 主机运行过非官方破解版。现有证据不足以判定程序被篡改、主机遭入侵或镜像内容发生变化。

  ## 事件摘要 | Case Summary

  12 月 24 日，用户在 Windows 11 上使用两款取证工具访问 U 盘中的 Windows 8 镜像。次日开机蓝屏，自动修复未能恢复系统。排查最初集中在两个平时不可见的卷。单盘容量、卷标和分区格式均支持它们属于本机引导与恢复环境，现场没有删除这两个卷。

  调查随后转向正常启动与恢复环境之间的差异。离线 SYSTEM 注册表显示，虚拟控制器和写入过滤器来自同一个驱动包，但只有后者出现在此次磁盘类过滤器查询结果中。修复聚焦于这一项，保留两个驱动文件和其余过滤器。系统随后恢复启动。

  **证据范围**　依据用户口述、命令行截图和恢复结果整理。时间线采用事件先后顺序。没有可供复核的内存转储、完整事件日志、安装样本或网络遥测，无法精确还原夜间活动和停机时长。

  ## 事件时间线 | Timeline

  | 时间            | 操作与现象                                                   |
  | --------------- | ------------------------------------------------------------ |
  | 12 月 24 日     | 先后用 FTK Imager、Arsenal Image Mounter 挂载 U 盘中的 Windows 8 E01 取证镜像。删除早先的 Arsenal 后，印象中重启正常。 |
  | 当晚            | 运行从第三方网站下载的 Arsenal Pro 破解版，可能做过一次只读挂载。睡前是否卸载镜像、夜间是否更新或重启均不确定。 |
  | 12 月 25 日上午 | 开机报 INACCESSIBLE_BOOT_DEVICE，自动修复失败。按 Enter 进入更多恢复选项。 |
  | 排查与恢复      | WinRE 可读系统盘，查到磁盘类过滤器包含 Arsenal。调整该项后成功进入 Windows。 |
  | 恢复后          | 检查驱动包、服务、文件及设备记录。最后一轮检查仍有待核实项。 |

  ## 执行与影响 | Execution and Impact

  Windows 8 是镜像中的系统，发生蓝屏的是 Windows 11 宿主机。恢复环境版本为 10.0.26100.1，进入桌面后 DISM 显示在线系统映像版本为 10.0.26100.4946。

  只读挂载限制对镜像的写入。挂载工具仍可在宿主机安装内核驱动。Arsenal 使用虚拟 SCSI 适配器向 Windows 呈现磁盘，因此排查时要区分镜像、虚拟设备和宿主机磁盘驱动。

  已确认的影响是单机启动中断。没有可验证的数据丢失、外传或横向移动证据。当前记录也没有挂载前后的镜像校验结果，无法对取证材料的完整性作出结论。

  ## 主机证据 | Host Artifacts

  | 证据位置                            | 现场观察                                         | 调查价值                               |
  | ----------------------------------- | ------------------------------------------------ | -------------------------------------- |
  | WinRE 的 DiskPart 与 BitLocker 输出 | 1907 GB GPT 磁盘在线，系统卷可读                 | 降低了整盘不可见或卷锁定的排查优先级   |
  | 离线 SYSTEM 的 Services             | 两项驱动的 Owners 均为 `oem283.inf`              | 将虚拟控制器与过滤器关联到同一个安装包 |
  | DiskDrive 类的 UpperFilters         | `aimwrfltr\0partmgr`                             | 说明过滤器在磁盘类层面注册             |
  | 修复后的用户反馈                    | 成功进入桌面                                     | 支持该配置与本次故障有关               |
  | 桌面环境中的 PnP 与服务查询         | 未匹配到原包，服务仍可查询，虚拟设备状态 Unknown | 不能据此认定已彻底卸载或仍在挂载       |

  ## 技术分析一 · 一次挂载涉及两条存储路径

  ### 物理 SSD 与虚拟磁盘在哪里相交

  Windows 为不同磁盘建立各自的设备栈。磁盘类驱动提供通用磁盘功能，存储端口与微型端口驱动负责控制器相关工作。设备类过滤器可以参与同类多个设备的栈构建。下图仅展示与本案有关的层次，省略文件系统、卷管理和设备对象细节。

  ```mermaid
  flowchart TD
      A["磁盘类配置 DiskDrive"] -.-> B["本机磁盘的上层过滤器"]
      A -.-> C["虚拟磁盘的上层过滤器"]
      B --> D["本机磁盘类驱动 disk.sys"]
      C --> E["虚拟磁盘类驱动 disk.sys"]
      D --> F["本机存储控制器驱动"]
      E --> G["Storport 与 phdskmnt"]
      F --> H["物理 SSD"]
      G --> I["镜像后端"]
  ```

  虚线表示配置作用范围，实线表示简化后的请求路径。图中虚拟磁盘分支描述挂载期间的架构。蓝屏时该分支是否仍存在，现场没有记录。本机控制器具体使用哪个驱动也未核实。

  **只读与写过滤的边界。** 镜像只读描述会话对后端写入的限制。写入覆盖层则可以让上层看到修改，把变化保存在独立位置。安装包可以同时提供这些能力。仅凭一次只读挂载，无法推出本次启用了覆盖层、每块磁盘都被写保护，或过滤器改写了 SSD。确认镜像完整性另需比对采集时的校验信息与复核结果。

  ### 对照官方安装文件，排除一个容易误判的信号

  查阅 Arsenal 开源仓库 [phdskmnt.inf](https://github.com/ArsenalRecon/Arsenal-Image-Mounter/blob/master/Unmanaged%20Source/phdskmnt/phdskmnt.inf)，本次查阅版本的 DriverVer 字段为 `11/23/2026,0.20.20.352`。以下对照针对安装声明，未取得故障主机原始安装包，无法做同版本二进制比对。

  | 对照项     | 官方 INF 声明                           | 主机注册表               | 可以得出的结论                                           |
  | ---------- | --------------------------------------- | ------------------------ | -------------------------------------------------------- |
  | 虚拟控制器 | PhDskMnt_PnP_Service_Inst，DEMAND_START | phdskmnt，Start=3        | 与按需加载配置一致，设备枚举也可能触发                   |
  | 写入过滤器 | AIMWrFltr_Service_Inst，BOOT_START      | aimwrfltr，Start=0       | 启动类型与公开配置一致，单凭此值不能判断恶意持久化       |
  | 加载顺序组 | 二者均为 SCSI Miniport                  | 二者均一致               | 同组并不意味着承担相同的设备角色                         |
  | 注册关系   | 两项服务均有 AddService 声明            | Owners 均指向 oem283.inf | 可以解释两项服务为何一起出现，无法确认是谁写入了类过滤器 |

  **安装声明、类注册、实际加载是三种证据。** INF 说明安装时打算创建哪些服务。离线注册表说明配置在取证时存在。要证明某驱动在失败启动时已加载并附加到目标设备，还要检查当次启动的转储或等效遥测。公开仓库的 master 分支会变化，复核时应同时记录版本号和提交号。

  ### Start、StartOverride 与 UpperFilters 分别回答什么问题

  1. 启动加载器和内核依照启动策略准备早期驱动。Start 表示服务声明的启动类型，不能单独还原实际的加载时间线。
  2. 现场在 `Services\aimwrfltr\StartOverride` 下读到名为 `0` 的 DWORD，数据为 `3`。该值提供了检查启动策略的线索。没有当次生效策略和转储，不能据此认定过滤器被延迟，也不应为了匹配 Start 将它改为 0。
  3. PnP 构建设备栈时还需处理类过滤器引用。若启动盘需要某个过滤器，而相应驱动无法正常参与，设备栈可能无法启动。即使服务配置的 ErrorControl 为 0，也无法保证磁盘设备可用。
  4. 当 Windows 无法继续访问启动卷时可能触发 0x7B。WinRE 从独立环境加载自己的驱动与配置，所以它能读 C 盘与正常系统蓝屏可以同时发生。

  **为什么没有先禁用服务？** 禁用服务会留下磁盘类对该服务的引用。微软在 0x7B 排查文档中特别提示了这种风险。现场选择只解除这一处类引用，保留系统分区管理器及其他配置，尽量让恢复结果可解释。

  ## 技术分析二 · 哪些假设经得起现场证据检验

  | 假设                      | 支持或削弱它的证据                                           | 仍需核实                                         |
  | ------------------------- | ------------------------------------------------------------ | ------------------------------------------------ |
  | 机器启动到了 E01 中的系统 | WinRE 仅见一块 1907 GB GPT 磁盘，可读取宿主系统；隐藏分区布局符合本机用途 | 没有故障时的启动项快照，卷标本身不能证明启动来源 |
  | BitLocker 锁住 C 盘       | Fully Decrypted、0.0%、Unlocked，现场不支持                  | 无需为此关闭其他卷的保护                         |
  | SSD 或控制器间歇故障      | 能读文件且改动过滤器后恢复，优先级下降                       | 若复发，检查存储错误、超时与硬件健康记录         |
  | 过滤器配置参与了故障      | 修改前有类引用，解除后首次正常启动，关联最强                 | 缺少失败时的设备栈、驱动返回状态和重复对照       |
  | 驱动包在故障前就已丢失    | 找不到原 INF 的结果来自恢复后的清理阶段；故障期间两个 SYS 文件都可见 | 需用安装、卸载日志重建包状态变化时间             |
  | 破解版遭篡改或与 FTK 冲突 | 仅有接触史和时间相邻，无法区分版本、安装顺序或其他变更       | 需要样本来源、签名、版本、安装日志和独立对照     |

  **证据时间不能倒置。** 后来查到的 STOPPED、错误 31、错误 1077 只描述恢复后查询时的状态。它们无法证明蓝屏那次启动中的驱动状态。移除引用后一次启动成功，是有价值的干预结果，尚不足以定位到某个函数或某一行代码。

  ## 检测与排查 | Detection Engineering and Threat Hunting

  值得关注的是**磁盘过滤器发生变化后，同一主机首次重启出现 0x7B**。单独出现 Arsenal 名称在取证工作站上可能完全正常。

  | 线索                         | 如何核验                                                     | 避免误判                               |
  | ---------------------------- | ------------------------------------------------------------ | -------------------------------------- |
  | 磁盘类 UpperFilters 发生变化 | 如有注册表审计，比较变更前后列表、写入进程和时间             | 对照授权安装记录与同型号主机基线       |
  | 新增驱动后启动失败           | 在 SetupAPI 安装日志中检索两个驱动名，关联最近一次成功启动和失败时间 | 文件修改时间不等于安装时间             |
  | 非官方安装包曾运行           | 从可信环境核对来源、签名、哈希及安全产品告警                 | 驱动文件有签名也不能证明整个安装包可信 |

  下面是恢复后可运行的只读 PowerShell 查询。它显示当前配置与本机留存的安装记录，不重建已经丢失的历史值。

  ```powershell
  $key = 'HKLM:\SYSTEM\CurrentControlSet\Control\Class\{4d36e967-e325-11ce-bfc1-08002be10318}'
  Get-ItemProperty -Path $key | Select-Object UpperFilters,LowerFilters
  Select-String -Path "$env:windir\INF\setupapi.dev.log" -Pattern 'aimwrfltr|phdskmnt|oem283\.inf' -Context 3,3
  ```

  ### 如何补齐取证时间线

  以下为补证方案，现场未执行。先记录系统时区和采集时间，再将原始记录导出到新目录。示例使用管理员 PowerShell，按提示输入受控证据介质的目录。保留原件，分析与脱敏使用副本。在线采集本身会留下活动记录。

  ```powershell
  $ErrorActionPreference = 'Stop'
  $root = Read-Host '输入已确认存在的证据介质目录'
  if (-not (Test-Path -LiteralPath $root -PathType Container)) { throw '目录不存在' }
  $out = Join-Path $root ('AIM-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
  New-Item -ItemType Directory -Path $out | Out-Null
  Get-Date -Format o | Out-File "$out/time.txt"
  Get-TimeZone | Out-File "$out/time.txt" -Append
  Copy-Item "$env:windir/INF/setupapi.dev.log" $out
  foreach ($log in 'System','Microsoft-Windows-CodeIntegrity/Operational') {
      $name = $log.Replace('/','-')
      wevtutil.exe epl $log "$out/$name.evtx"
      if ($LASTEXITCODE -ne 0) { "导出失败 $log" | Add-Content "$out/errors.txt" }
  }
  Get-ChildItem $out -File | Get-FileHash -Algorithm SHA256 |
      Export-Csv "$out/hashes.csv" -NoTypeInformation -Encoding UTF8
  ```

  | 数据源                    | 要提取的线索                                                 | 解读限制                                                   |
  | ------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
  | setupapi.dev.log          | 从关键词命中行向前后找到同一安装节的起止时间、设备实例、INF 名和结束状态 | 不把日志中的一次文件复制直接算作安装成功                   |
  | System.evtx               | 关联 Kernel-PnP、Service Control Manager、磁盘与存储控制器事件，保留时间、来源、记录号、状态码 | 早期启动可能来不及写日志，意外重启事件只能标记时间边界     |
  | CodeIntegrity/Operational | 检索目标 SYS 路径、签名状态、策略动作，区分审计与阻止        | 没有命中不能证明驱动可信；驱动可能通过目录文件签名         |
  | MEMORY.DMP 或 Minidump    | 按生成时间区分不同崩溃，优先找与本次对应的转储               | 启动盘访问失败可能妨碍写出转储，小型转储也可能缺少设备对象 |

  归一化时间后，按“安装节结束 → 最近正常启动 → 首次失败 → WinRE 修改 → 恢复启动 → 清理查询”排列。缺少时间戳的行标为未知，不用照片上传时间替代事件时间。采集哈希只供后续一致性校验，不能证明采集前文件未被修改。

  ### 如果保留了崩溃转储，如何用 WinDbg 验证

  在可信分析机上打开对应转储，配置匹配的符号后依次执行。以下仅列检查项，没有虚构调试输出。

  ```text
  .symfix
  .reload
  .bugcheck
  !analyze -v
  lmvm aimwrfltr
  lmvm phdskmnt
  !drvobj \Driver\Disk 7
  ```

  先确认停止码及参数类型。若能定位启动盘对应的设备对象，再执行 `!devstack <设备对象地址>`，核对过滤器是否出现在目标栈中。不要直接把未经识别的 0x7B 参数当作设备对象地址。模块已加载、已附加、实际引发失败分别需要不同证据。只有模块名或自动分析中的推测字段，不能直接归责。

  ### 隔离验证设计（未执行）

  使用独立、可回滚的 Windows 11 测试机和自建无敏感数据镜像。固定系统版本、控制器、签名策略及安全软件状态，每组从同一干净快照开始。保留官方版本和哈希，不在生产机重新运行来源不明的程序。

  | 组别 | 操作                                  | 要回答的问题                           |
  | ---- | ------------------------------------- | -------------------------------------- |
  | A    | 未装取证工具，正常重启                | 基线是否稳定，原有过滤器有哪些         |
  | B    | 仅装官方 Arsenal，未挂载即重启        | 安装阶段是否已经添加类过滤器           |
  | C    | 官方 Arsenal 只读挂载，正常卸载后重启 | 挂载与卸载是否改变上层过滤器或服务配置 |
  | D    | 仅用 FTK 完成同一挂载流程             | 单独使用 FTK 会产生哪些差异            |
  | E    | 先 FTK 后官方 Arsenal，重复 C 组流程  | 两款工具共存时是否出现独有变化         |

  每组在安装前、安装后、挂载后、卸载后和重启后保存适用的注册表值、设备清单和事件日志。记录重复次数、成功次数和失败码。若出现 0x7B，先保存失败快照，再从副本验证单项回退。即使全部通过，也只能说明受测版本与条件下未复现。

  ## 指标与 ATT&CK 评估 | Indicators and MITRE ATT&CK

  本案没有确认的恶意哈希、域名或 IP。驱动名可用于资产盘点，`oem283.inf` 只在这台机器的特定时间有意义。不要将它们直接加入恶意指标封禁列表。

  没有足够证据将安装驱动归为攻击者持久化行为，也不能将启动失败归为蓄意破坏。本次不赋予 ATT&CK 技术编号。下文中的注册表写入由用户在恢复期间执行，回溯审计日志时应与故障前的活动分开。

  ## 响应与后续行动 | Response and Recovery

  - [x] WinRE 可读取系统盘，确认 C 盘未被 BitLocker 锁定。
  - [x] 定位磁盘类 UpperFilters 中的 Arsenal 引用，调整后首次启动成功。
  - [ ] 在正常系统中复核 UpperFilters，备份重要文件，再验证一次正常重启。
  - [ ] 用正确路径复查两个 SYS 文件、服务和设备状态，记录完整卸载结果。
  - [ ] 保持可疑程序停用。备份资料后进行 Defender 脱机扫描和全盘扫描，检查安全软件排除项、计划任务及异常启动项。
  - [ ] 如该机存有云平台令牌、SSH 私钥或重要登录会话，从可信设备评估暴露范围，按需撤销会话并轮换凭据。若无法恢复对系统的信任，使用可信安装介质重装。

  **结论边界**　此次结果强烈支持磁盘类过滤器配置与 0x7B 有关。没有崩溃转储分析或样本鉴定，无法确定驱动是否被篡改、是否存在恶意程序，也没有证据证明忘记卸载 E01 或 FTK 冲突是根因。恢复启动、卸载驱动和验证系统可信度是三个独立的验收目标。

  ---

  ## 技术附录 A · 恢复环境排查

  > 以下为本机案例操作记录。附录 B 涉及启动配置写入，切勿在未核对盘符、控制集及完整过滤器列表的情况下照搬。

  关机后拔掉存放 E01 的 U 盘及其他非必要外接存储，保持断网。进入「疑难解答 → 高级选项 → 命令提示符」。以下使用 **CMD**，提示符为 `X:\Windows\System32>`。X 盘属于恢复环境。

  ```cmd
  diskpart
  list disk
  list volume
  exit
  ```

  只看到一块在线 GPT 磁盘 Disk 0，容量 1907 GB。Free 为 0 B 指没有未分配空间，不能据此判断 C 盘已满。

  | 卷   | 盘符与卷标     | 文件系统与容量 | 现场判断                  |
  | ---- | -------------- | -------------- | ------------------------- |
  | 0    | C: Windows-SSD | NTFS 500 GB    | 可读取 Windows 目录       |
  | 1    | D: Data        | NTFS 1405 GB   | 同一块 SSD 上的数据分区   |
  | 2    | SYSTEM_DRV     | FAT32 260 MB   | 符合 EFI 引导分区特征     |
  | 3    | E: WINRE_DRV   | NTFS 2000 MB   | 符合 Windows 恢复分区特征 |

  卷 2、3 的大小和卷标符合本机布局，不能因为平时看不到就把它们当作 E01 残留。需要进一步确认时，在 DiskPart 中依次执行 `select disk 0`、`detail disk`、`list partition`。不要删除这些分区。

  ```cmd
  manage-bde -status C:
  dir C:\Windows\System32\config\SYSTEM
  type C:\Windows\System32\LogFiles\Srt\SrtTrail.txt
  ```

  C 盘显示 Fully Decrypted、0.0%、Protection Off、Unlocked。截图中启动日志诊断等项目返回 0x0，只说明这些测试完成。卷显示 Healthy 也不能排除间歇性硬件故障。

  **判断依据**　WinRE 能读文件，正常启动却在访问启动设备时失败。结合前一晚安装过存储驱动，优先比较原系统的驱动与过滤器配置。如果其他机器在此处看不到 SSD、分区为 RAW 或卷被锁定，应先处理识别、备份或解锁问题，停止套用下文。

  ### 定位驱动与过滤器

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

  | 现场证据                                            | 含义                                                         |
  | --------------------------------------------------- | ------------------------------------------------------------ |
  | phdskmnt，Start=3                                   | Arsenal 虚拟 SCSI 微型端口驱动，按需启动                     |
  | aimwrfltr，Start=0，StartOverride 下名为 0 的值为 3 | 写入过滤驱动有启动覆盖配置，不能仅凭 Start 判定失败时实际加载情况 |
  | 两个服务的 Owners 均为 oem283.inf                   | 当时登记的驱动包名称，仅适用于本机当时的状态                 |
  | DiskDrive 的 UpperFilters 为 `aimwrfltr\0partmgr`   | 两个独立字符串。反斜杠和零是查询输出中的分隔表示             |
  | LowerFilters 为 EhStorClass                         | 本次保持不变                                                 |
  | Control\Class 搜索命中 1 处                         | 命中磁盘设备类，说明该配置可能影响物理系统盘                 |

  **关键判断**　发现驱动文件只能说明文件存在。磁盘设备类引用了它，才解释了挂载工具为什么可能影响宿主机启动。微软的 0x7B 排查指南特别提醒，若只禁用服务却保留过滤器引用，可能导致启动失败。

  ## 技术附录 B · 最小修改与回退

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

  仅当 reg unload 返回成功时才执行 exit，然后选择「继续」。本次实际结果为**成功进入 Windows 桌面**。没有删除 SYS 文件、清空过滤器列表、切换存储控制器模式或重建 BCD。

  ### 仅在刚才修改有误时撤销

  本例恢复成功，未执行回退。若仍在同一窗口且 OFFSYS 已加载，跳过下一段第一行。重新进入 WinRE 时先核对盘符、备份来源及控制集。

  ```cmd
  reg load HKLM\OFFSYS C:\Windows\System32\config\SYSTEM
  reg import D:\DiskClass_backup.reg
  reg unload HKLM\OFFSYS
  ```

  该备份包含整个磁盘类分支，会重新写入原过滤器引用，可能重现蓝屏。仅适合紧接修改后的回退。**驱动包卸载后不要导入旧配置**。若原故障持续，保留日志并评估系统还原、近期更新、存储控制器及 SSD 健康情况。

  ## 技术附录 C · 恢复后的卸载与核验

  下面改用桌面上的**管理员 PowerShell**。先关闭挂载软件，确认没有正在使用的虚拟盘。不要再次运行来源不明的程序。

  ```powershell
  Get-Disk | Format-Table Number,FriendlyName,BusType,Size,OperationalStatus
  sc.exe query aimwrfltr
  sc.exe query phdskmnt
  reg query "HKLM\SYSTEM\CurrentControlSet\Control\Class\{4d36e967-e325-11ce-bfc1-08002be10318}" /v UpperFilters
  dism /online /get-driverinfo /driver:oem283.inf
  pnputil /enum-drivers /files | Select-String 'Arsenal|aimwrfltr|phdskmnt|oem283' -Context 10,3
  ```

  | 已记录结果                                       | 可得结论                                                     |
  | ------------------------------------------------ | ------------------------------------------------------------ |
  | aimwrfltr 为 STOPPED，1077                       | 本次开机以来未尝试启动该服务                                 |
  | phdskmnt 曾显示 Running，后为 STOPPED，31        | 查询时已停止，31 是一般性设备故障，无法确定状态变化原因      |
  | DISM 错误 2，oem283.inf 不存在，驱动包搜索无匹配 | 未找到原包。没有保留 PnPUtil 卸载成功回执，不能声称已完整卸载 |
  | Arsenal Virtual SCSI Disk Device 为 Unknown      | 有设备记录，不能单凭 Unknown 判断镜像是否还在挂载            |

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

  

  ## 参考资料

  - [Arsenal 官方驱动安装声明，检索 AIMWrFltr_Service_Inst](https://github.com/ArsenalRecon/Arsenal-Image-Mounter/blob/master/Unmanaged%20Source/phdskmnt/phdskmnt.inf)
  - [Microsoft Learn：存储驱动与设备对象](https://learn.microsoft.com/en-us/windows-hardware/drivers/storage/storage-drivers-and-device-objects)
  - [Microsoft Learn：驱动加载顺序](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/specifying-driver-load-order)
  - [Microsoft Learn：驱动签名安装故障排查](https://learn.microsoft.com/windows-hardware/drivers/install/troubleshooting-driver-signing-installation)
  - [Microsoft Learn：0x7B 参数与调试](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x7b--inaccessible-boot-device)

  - [Microsoft Learn：0x7B 高级排查，重点参见上下层过滤器](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/stop-error-7b-or-inaccessible-boot-device-troubleshooting)
  - [Arsenal Recon：虚拟 SCSI 适配器工作方式](https://github.com/ArsenalRecon/Arsenal-Image-Mounter/blob/master/MountTool/README.md)
  - [Microsoft Learn：UEFI/GPT 分区布局](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/configure-uefigpt-based-hard-drive-partitions?view=windows-11)
  - [Microsoft Learn：PnPUtil 命令语法](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
  - [Microsoft Learn：系统错误码 0–499](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [1000–1299](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--1000-1299-)。
