# ASUS ROG STRIX Z690-A 黑苹果EFI配置

🍎适用于华硕ROG STRIX Z690-A主板的OpenCore EFI配置，支持macOS 26 Tahoe系统。

黑苹果最后一舞，持续打磨，持久使用。🚀

<img width="3304" height="1610" alt="系统信息" src="https://github.com/user-attachments/assets/6e6ae815-27e6-4bd5-b8de-2a45028e4459" />

## 支持的操作系统版本

- macOS Tahoe 26.x

## 硬件配置清单

| 组件         | 型号                                                             |
| ------------ | ---------------------------------------------------------------- |
| CPU          | 英特尔 i9-13900K ES(Q0PU)                                        |
| 主板         | ROG STRIX Z690-A GAMING WIFI D4                                  |
| 显卡         | 蓝宝石 RX6750GRE 12G 黑钻                                        |
| 内存         | 玖合星耀 DDR4 3200MHz 16G × 2                                    |
| SSD1         | 致钛 Plus 7100 1T (MacOS 26)                                     |
| SSD2         | 希捷芯点子 C700 2T (Win11)                                       |
| HDD          | TOSHIBA 3T (NTFS)                                                |
| 无线网卡蓝牙 | 博通 BCM94360CS + 英特尔 AX201（Windows 中使用，macOS 中不驱动） |
| 电源         | 鑫谷 AN750 750W                                                  |
| 散热         | 利民 PA120 SE 塔式                                               |
| 机箱         | 空气                                                             |

## 使用情况

- 系统版本：macOS Tahoe 26.3

- OpenCore 版本：[OpenCore 1.0.7](https://github.com/acidanthera/OpenCorePkg)

- 各项指标工作情况

  | 项目        | 状态                |
  | ----------- | ------------------- |
  | CPU         | 正常                |
  | 显卡        | 正常（NootRX.kext） |
  | 有线网卡    | 正常                |
  | 无线WiFi    | 正常                |
  | 蓝牙        | 正常                |
  | USB2/3 端口 | 正常                |
  | 声卡        | 正常                |
  | 睡眠/唤醒   | 正常                |
  | 隔空投送    | 正常，双向          |
  | 隔空播放    | 正常，双向          |
  | 接力        | 正常，双向          |
  | 通用控制    | 正常，双向          |
  | 随航        | 不支持              |

## BIOS设置

| 选项               | 设置     |
| ------------------ | -------- |
| VT-d               | Enabled  |
| Above 4G Decoding  | Enabled  |
| CSM                | Disabled |
| Resize Bar Support | Enabled  |
| XHCI-Hand-Off      | Enabled  |
| Fast Boot          | Disabled |
| Secure Boot        | Disabled |

[黑苹果之华硕ASUS主板BIOS详细设置篇](https://www.bilibili.com/opus/439170520668179105?spm_id_from=333.999.0.0)

## 🚩使用说明【重要】

1. **修改三码**
   - 教程

     使用OCAuxiliaryTools修改三码 [使用OCAuxiliaryTools修改三码](https://hackintosh.club/d/10000077)

   - 说明

     黑苹果的“三码”是一个泛称。
     具体由SystemSeriaNumber、MLB、SystemUUID构成。
     使用下载的EFI完成安装后，必须对其进行修改。大家使用相同的EFI，在三码一致的情况下，会导致AppleID不可登录，也有可能导致AppleID被锁住（俗称ID黑了）。
     故安装完MacOS后，我们需要使用OCAuxiliaryTools配置工具对config.plist进行修改。

2. **CFG Lock解锁**
   - 在安装黑苹果之前，必须使用 [RU.efi](RU.efi) 解锁 `CFG LOCK`
   - 可以观看 [教学视频](https://www.bilibili.com/video/BV1LV4y1N7jF) 了解详细操作步骤

3. **安装OCLP 补丁**
   - 每次安装或者升级系统后，都需要通过 [OCLP 安装补丁](https://github.com/laobamac/OCLP-Mod) ，用于驱动无线网卡。

## EFI目录结构

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
├── OC/
│   ├── ACPI/           # ACPI补丁
│   ├── Drivers/        # 驱动程序
│   ├── Kexts/          # 内核扩展
│   ├── Resources/      # 资源文件
│   ├── Tools/          # 工具
│   ├── config.plist    # 主配置文件
│   └── OpenCore.efi    # OpenCore引导程序
```

## 系统截图

<<<<<<< HEAD

- OC Kernel配置
  ![PixPin_2026-01-14_23-03-50](https://github.com/user-attachments/assets/70faa986-d925-4c9e-8207-d115268e7a28)
  =======

  > > > > > > > 75cee86 (v1.0.1(20260202)更新)

- OC Kernel配置

- OpenCore引导界面
  <img width="1722" height="1080" alt="image" src="https://github.com/user-attachments/assets/da0eaf52-7735-44f6-8103-764fee613da0" />

- Geekbench 6 + Cinebench R23 性能测试

  ![9d35aa34b7c9163bff95ae196e0b2ef1](https://github.com/user-attachments/assets/afac7133-dff5-4366-9401-8bc8d15161fe)

## 更新日志

- v1.0.1(20260202): 优化 RX 6750 GRE 性能；禁用 SSDT-GPRW；移除调试启动参数；更新 SMBIOS 三码
  - DeviceProperties: 注入 PP_PhmSoftPowerPlayTable 以优化 RX 6750 GRE 性能，关闭显卡风扇自动启停功能，降低显卡温度。

  - ACPI: 禁用 SSDT-GPRW 补丁

  - Boot: 移除 keepsyms=1 与 darkwake=0 启动参数

- v1.0.0(20260114): 初始版本发布
