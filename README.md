# STM32F103 HAL 练习

开发板：ALIENTEK MiniSTM32 V3.3（STM32F103RCT6）。
开发环境：STM32CubeIDE 1.19.0，STM32CubeF1 V1.8.0。

| 目录 | 内容 |
| --- | --- |
| [01_led](01_led/) | GPIO 点灯：PA8 控制 LED0，低电平点亮 |

每个练习目录是一个独立的 CubeIDE 工程。通过 File → Import → General → Existing Projects into Workspace 导入对应目录；不要勾选 Copy projects into workspace，以便直接管理仓库中的工程。

仓库保留源码、HAL/CMSIS 驱动、`.ioc` 和必要的工程配置；编译产物、调试会话、缓存和备份文件由 `.gitignore` 排除。
