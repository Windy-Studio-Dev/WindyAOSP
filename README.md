<p align="center">
  <img src="logo.png" alt="WindyAOSP logo" width="180" height="180">
</p>

# WindyAOSP

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![AOSP 12](https://img.shields.io/badge/AOSP-12%20(android--12.0.0_r34)-orange.svg)](#)
[![Platform: x86_64](https://img.shields.io/badge/platform-x86__64-4B5563.svg)](#)

实验性的 AOSP 定制 Android 操作系统。为 [EasyDroid](https://github.com/Windy-Xiaofei/EasyDroid)（Windows 桌面 Android 模拟器）提供系统镜像，后续计划适配真机。

**一句话：EasyDroid 负责「跑」，WindyAOSP 负责「系统」。**

本仓库存的是 AOSP 的**定制源码与配置**——设备树、源码补丁、构建清单、品牌资源；
构建产物（镜像）通过 **GitHub Releases** 发布，见下方「获取镜像」。

---

## 特性

- **AOSP 12（android-12.0.0_r34）** 基础，goldfish x86_64 仿真设备树
- **ARM 转译层**：libndk（Google）与 houdini（Intel）双版本，按主机 CPU 自动选择
  - AMD 主机 → libndk；Intel 主机 → houdini
- **Lawnchair 桌面**：替换默认 Launcher，接管 recents / Home
- **品牌定制**：自绘开机动画、默认壁纸、产品化 build.prop
- **源头裁剪**：`local_manifests/easydroid-trim.xml` 剪掉内核预编译与上游 CI 工具，省 2-4GB

### crosvm 兼容（virtio-gpu）

默认图形栈绑定 QEMU/goldfish 专有通道，在 crosvm 下 SurfaceFlinger 会崩在
`no suitable EGLConfig found`。本仓库改为 **virtio-gpu + minigbm**：

- `patches/easydroid-crosvm-graphics.json` 设置 `ro.boot.qemu.gltransport.name`，
  让 goldfish-opengl 走 virtio-gpu 而非 `/dev/goldfish_pipe`
- 产品改为 `gralloc.minigbm` / `mapper@4.0-impl.minigbm` /
  `allocator@4.0-service.minigbm` / `hwcomposer.drm_minigbm`
  （与 Cuttlefish 相同组合，只依赖 `/dev/dri/renderD128`）
- 可用内核参数覆盖：`androidboot.qemu.gltransport.name=virtio-gpu-pipe`

### KernelSU（可选 root）

内核从源码编译（`kernel/common` @ `5b153f18`，5.10.43），KernelSU 以**模块**方式内置，
默认不加载：

```bash
insmod /vendor/etc/kernelsu/kernelsu.ko   # 启用 root
rmmod kernelsu                            # 关闭
```

`:m` 模式需要导出 54 个内核内部符号（SELinux 内部符号为主），并开启
`CONFIG_KSU_X86_PATCH_SYSCALL_DISPATCHER`。

### Google 服务安装器

`easydroid-image-patcher --gapps-url <url> --gapps-sha256 <hash>` 把 GApps 注入
system 分区。Play 商店与 GMS 必须在 `/system/priv-app` 且权限白名单齐备，
运行期无法安装（镜像设了 `ro.control_privapp_permissions=enforce`，`/system` 只读）。

---

## 项目结构

```
device/
  easydroid/easydroid_x86_64/   AOSP 设备树（直接铺进 AOSP checkout 的 device/easydroid/）
    AndroidProducts.mk          注册产品：lunch easydroid_x86_64-userdebug
    easydroid_x86_64.mk         产品定义：继承 goldfish、移除 Launcher3、接入 Lawnchair
    BoardConfig.mk              板级配置：goldfish 基座、转译层 ABI、AVB 关闭、sepolicy
    config.fs                   复制 blob 的文件模式
    lawnchair/                  Lawnchair 模块（Android.bp + 特权权限）
    nativebridge/               转译层接入点（copy 列表由脚本生成）
local_manifests/
  easydroid-trim.xml            repo 本地清单（裁剪）
patches/
  easydroid-launcher.json       源码补丁（Lawnchair 设为 recents/Home，幂等）
pictures/
  壁纸.png / 标志.png            品牌源图（prepare 生成开机动画/壁纸）
docs/
  build-aosp12.md               从零构建完整教程
```

> 构建时自动生成的产物不入库：`branding/`（开机动画/壁纸）、`prebuilts/`（转译层二进制）、
> `copy_files_*.mk`、`sepolicy/`、`Lawnchair.apk`。它们由构建脚本从 `pictures/` 与
> 转译层 zip 生成。

---

## 获取镜像

现成镜像发布在 GitHub Releases，每个 Release 附 `SHA256SUMS`：

| 资产 | 转译层 | 适用主机 |
| --- | --- | --- |
| `EasyDroid-aosp12-libndk.tar.xz` | libndk | AMD CPU |
| `EasyDroid-aosp12-houdini.tar.xz` | houdini | Intel CPU |

下载后解压到 EasyDroid 的图像目录，EasyDroid 自动识别
`kernel-ranchu` / `system.img` / `vendor.img` / `product.img` / `userdata.img`。
校验命令：

```powershell
cd <解压目录>
sha256sum -c SHA256SUMS   # 或 Get-FileHash 逐个比对
```

---

## 从源码构建

完整教程见 [docs/build-aosp12.md](docs/build-aosp12.md)。要点：

1. **同步源码**：`repo init`（TUNA 镜像，`android-12.0.0_r34`）→ `repo sync -j16`
2. **铺设备树**：把 `device/` 复制进 AOSP checkout 的 `device/easydroid/`
3. **配置转译层**：把 `houdini11.zip` / `ndk11.zip` 放进 `nb_research/`
4. **打补丁**：应用 `patches/easydroid-launcher.json`
5. **构建**：`lunch easydroid_x86_64-userdebug && m`

推荐配置：Debian 13 / WSL2，20+ 核、24GB+ RAM、120GB+ 磁盘，ccache 加速二次构建。

---

## 与 EasyDroid 的关系

```
                构建 (远端 Linux)                    运行 (Windows)
WindyAOSP ────────────────► 镜像 (GitHub Release) ────► EasyDroid
设备树/补丁/品牌                 tar.xz + SHA256SUMS           QEMU/crosvm 启动
```

- **WindyAOSP**：系统的「源头」，产出镜像
- **EasyDroid**：系统的「消费者」，只下载并运行镜像

---

## 路线图

- [x] AOSP 12 设备树 + 品牌定制
- [x] ARM 转译层（libndk / houdini）
- [x] 镜像 GitHub Release 发布
- [ ] crosvm 后端直载启动（替代 QEMU）
- [ ] 真机适配（骁龙平台）

---

## 许可

[Apache License 2.0](LICENSE)。
上游 AOSP 及其组件遵循各自许可证（Apache-2.0 / GPL-2.0 / BSD 等）；本仓库的定制内容以 Apache-2.0 发布。