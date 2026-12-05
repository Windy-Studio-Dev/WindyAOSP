# WindyAOSP

实验性 AOSP 定制 Android 操作系统项目。为 [EasyDroid](https://github.com/Windy-Xiaofei/EasyDroid)（Windows 桌面 Android 模拟器）提供系统镜像，后续计划适配真机。

![logo](logo.png)

## 定位

| 仓库 | 职责 |
| --- | --- |
| **EasyDroid** | Windows 桌面模拟器（Rust + Tauri）：负责把系统跑起来 —— QEMU/crosvm 后端、显示、输入、ADB |
| **WindyAOSP** | AOSP 系统本身：设备树、构建配置、补丁、品牌资源、镜像发布 |

两者通过 **AOSP 12（android-12.0.0_r34）** 镜像产物衔接。本仓库存储 AOSP 定制的**源码与配置**，镜像产物通过 **GitHub Releases** 发布（见下方"镜像"）。

## 目录结构

```
device/
  easydroid/easydroid_x86_64/   AOSP 设备树（放入 AOSP checkout 的 device/ 下）
    AndroidProducts.mk          注册产品：lunch easydroid_x86_64-userdebug
    easydroid_x86_64.mk         产品定义：继承 goldfish、移除 Launcher3、Lawnchair、品牌
    BoardConfig.mk              板级配置：goldfish 基座、ARM 转译层、AVB 关、sepolicy
    config.fs                   复制 blob 的文件模式（PRODUCT_COPY_FILES 丢失它们）
    lawnchair/                  Lawnchair 桌面（Android.bp + 特权权限）
    nativebridge/               转译层接入（nativebridge.mk，copy 列表由脚本生成）
local_manifests/
  easydroid-trim.xml            repo 本地清单：裁剪内核预编译与上游 CI 工具
patches/
  easydroid-launcher.json       源码补丁（声明式 JSON，apply 幂等）
pictures/
  壁纸.png / 标志.png           品牌源图（prepare 阶段生成 bootanimation/壁纸）
docs/                           构建、适配笔记
```

> **自动生成的文件不入库**：`branding/`（开机动画/壁纸）、`prebuilts/`（转译层 blob）、
> `copy_files_*.mk`、`sepolicy/`、`Lawnchair.apk` 都由构建脚本从 `pictures/` 和
> `nb_research/` 生成。见下方"构建"。

## 构建

构建在远端 Linux（WSL2/Debian 13）上进行，完整流程见 EasyDroid 的
`docs/aosp12-build.md` 与 `scripts/aosp12-build.sh`。要点：

1. **同步源码**：`repo init` + TUNA 镜像 `android-12.0.0_r34`，应用 `local_manifests/easydroid-trim.xml` 裁剪
2. **准备设备树**：把 `device/` 复制进 AOSP checkout 的 `device/easydroid/`，运行 prepare 生成品牌资源与转译层
3. **打补丁**：应用 `patches/easydroid-launcher.json`（Lawnchair 设为 recents/Home）
4. **构建**：`lunch easydroid_x86_64-userdebug && m`（ccache 加速二次构建）

### 环境要求

- Debian 13 / WSL2，20+ 核、24GB+ RAM、120GB+ 磁盘
- JDK 11（Temurin）、repo、Python 3、libncurses5 兼容层
- 可选的 `nb_research/`：转译层 zip（houdini11.zip / ndk11.zip）

## 镜像

构建产物通过 **GitHub Releases** 发布，按设备型号提供，每个 Release 附带 `SHA256SUMS`：

| 资产 | 转译层 | 适用主机 |
| --- | --- | --- |
| `EasyDroid-aosp12-libndk.tar.xz` | libndk（Google ARM 转译） | AMD CPU |
| `EasyDroid-aosp12-houdini.tar.xz` | houdini（Intel ARM 转译） | Intel CPU |

> EasyDroid 根据主机 CPU 自动选择转译层：AMD 用 libndk，Intel 用 houdini。

下载后解压到 EasyDroid 的图像目录（默认 `artifacts/`），EasyDroid 会按
`kernel-ranchu`、`system.img`、`vendor.img`、`product.img`、`userdata.img`
自动识别。

## 路线图

- [x] AOSP 12 设备树 + 品牌定制
- [x] ARM 转译层（libndk / houdini）镜像
- [ ] crosvm 后端直载启动（替代 QEMU）
- [ ] 真机适配（Realme/一加等骁龙设备）

## 许可

Apache License 2.0