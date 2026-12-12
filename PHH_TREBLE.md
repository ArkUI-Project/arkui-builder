# ArkUI ARM64 GSI 与 PHH Treble

目标 1 为 Vanilla，目标 2 为 GMS。两者共用 `targets.json` 的 `phh_treble` 配置，保留各自的输出目录。设备 ROM 和模拟器不启用这组组件。

在 Windows 工作区根目录用 PowerShell 准备依赖。下列命令只同步缺少的仓库并核对版本，不编译。

```powershell
python .\builder\build.py --prepare-dependencies --select 1,2
```

单独准备 Vanilla 时用 `--select 1`，无需 GMS 依赖。工具通过 WSL 在源码树的 `.repo/local_manifests` 中登记依赖。已有仓库版本不一致时会停止，保留本地分支和改动。直接使用 Android 构建环境时也需先准备依赖，并使用同一套 ArkUI 的 build/make、vendor/lineage、frameworks/base 和 Settings。

## 组件与版本

| 源码 | 用途 |
| --- | --- |
| [TrebleDroid/device_phh_treble](https://github.com/TrebleDroid/device_phh_treble/tree/ad694645eb591f00b3acced10b546397812435ec) | MTK 通话服务、共享库声明、权限及系统配置 |
| [TrebleDroid/vendor_hardware_overlay](https://github.com/TrebleDroid/vendor_hardware_overlay/tree/bb0bbb9e1314e5312f718ca1d3ea320137d14370) | 设备资源覆盖包和预编译的 TrebleApp |
| [TrebleDroid/vendor_interfaces](https://github.com/TrebleDroid/vendor_interfaces/tree/a2271d260e226e8de5cb1e8c15a229dc90c007dd) | 华为指纹与触控、小米显示接口 |
| [AndyCGYan/android_packages_apps_QcRilAm](https://github.com/AndyCGYan/android_packages_apps_QcRilAm/tree/dc599b67cc1e7e9a62ca15eef605e3b2546d0d42) | 高通通话音频服务及其接口 |

构建前核对各仓库的提交和 TrebleApp 输入文件的 SHA-256。该 APK 由上游构建规则使用平台证书签名并安装为特权应用。升级时需同时审查 APK 来源、权限、版本和摘要。对外分发前应逐项核实第三方组件和预编译文件的许可、署名及源码提供要求。

导出时读取本次 system 镜像的文件清单，检查 PHH 应用、接口库、配置、初始化脚本、导航栏覆盖包和 GMS 组件。缺少必要组件会停止导出。文件清单无法证明设备已启动或驱动可用。

## 使用范围

在设置的 Android 版本页打开 **PHH Treble 设置**，摘要会显示当前的 GSI 类型。仅当系统应用可用且产品启用 PHH 时显示入口。设备资源覆盖按系统属性匹配。导航键、图形背压和动态刷新率偏好由 init 处理，部分选项需要重启，已有的只读显示属性仍以设备配置为准。

本配置保留 ArkUI 的启动流程、ADB 与 SELinux 策略。未引入上游的 root 服务、分区改写脚本、旧 VNDK 兼容包或独立 OTA。依赖这些组件或厂商专用 HAL 的选项可能不可用。
