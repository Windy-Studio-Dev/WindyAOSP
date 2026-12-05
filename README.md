# WindyAOSP

实验性 AOSP 定制 Android 操作系统项目。为 [EasyDroid](https://github.com/Windy-Xiaofei/EasyDroid) 提供系统镜像，后续计划适配真机。

![logo](logo.png)

## 定位

| 仓库 | 职责 |
| --- | --- |
| **EasyDroid** | Windows 桌面模拟器（Rust + Tauri），负责把系统跑起来：QEMU/crosvm 后端、显示、输入、ADB |
| **WindyAOSP** | AOSP 系统本身：设备树、构建配置、补丁、开机动画/壁纸等定制内容 |

两者通过固定版本的 **AOSP 12（android-12.0.0_r34）** 镜像产物衔接。

## 当前产物（AOSP 12）

- 目标：`easydroid_x86_64-userdebug`
- 架构：x86_64（含 ARM 翻译层支持，libndk / houdini 可选）
- 基座：`device/generic/goldfish/64bitonly/product/sdk_phone64_x86_64.mk`
- 定制：Lawnchair 桌面、EasyDroid 品牌开机动画/壁纸、精简系统应用

镜像产物（system / super / vendor / product / vbmeta / kernel-ranchu 等）**不入库**，
由远端构建机生成，经校验（SHA256SUMS）后发布。

## 目录规划

```
docs/          构建、适配真机笔记
device/        设备树（goldfish x86_64 定制）
patches/       AOSP 源码补丁（声明式 JSON，apply 幂等）
branding/      开机动画、壁纸、Logo
scripts/       构建辅助脚本
```

> 注：设备树与 EasyDroid 的 `system/aosp12/` 存在历史重叠，正在规划迁移：WindyAOSP 成为
> AOSP 定制内容的唯一来源，EasyDroid 只消费构建产物。

## 构建

完整的远端构建流程见 EasyDroid 的 `docs/aosp12-wsl.md` 与 `scripts/aosp12-build.sh`。
要点：

- 环境：Debian 13 (WSL2) + JDK 11 (Temurin) + repo 2.71
- 源码同步：TUNA 镜像 `android-12.0.0_r34`（trim manifest 减 78 个无关项目）
- 产物输出：`artifacts/` + `SHA256SUMS`

## 许可

Apache License 2.0