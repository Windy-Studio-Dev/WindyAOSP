# 构建 AOSP 12（Debian 13 / WSL2）

WindyAOSP 提供 AOSP 定制源码，构建在远端 Linux 上进行（20+ 核、24GB+ RAM）。
以下流程已在 Debian 13 (WSL2) 验证。

## 1. 环境准备

```bash
# JDK 11（Temurin）
sudo apt install -y openjdk-11-jdk openjdk-11-jre-headless
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64

# repo 工具
sudo apt install -y repo git python3 curl unzip
```

磁盘要预留 **120GB+**（.repo 同步约 27GB，out/ 约 20GB）。ccache 强烈建议开启：

```bash
sudo apt install -y ccache
export USE_CCACHE=1
export CCACHE_DIR=/tmp/easydroid-ccache
ccache -M 20G
```

## 2. 同步源码（TUNA 镜像）

```bash
mkdir -p ~/aosp && cd ~/aosp
repo init -u https://mirrors.tuna.tsinghua.edu.cn/git/AOSP/platform/manifest \
    -b android-12.0.0_r34 --depth=1 --partial-clone
repo sync -j16
```

> 若需裁剪（省 2-4GB）：应用 `local_manifests/easydroid-trim.xml`

## 3. 部署设备树

```bash
# 从本仓库复制设备树到 AOSP checkout
mkdir -p device/easydroid
cp -r device/easydroid/easydroid_x86_64 device/easydroid/

# 转译层 zip（houdini11.zip / ndk11.zip）放到 nb_research/ 下
mkdir -p nb_research
# ... 放入压缩包 ...
```

## 4. 生成本地补丁与转译层

```bash
# 应用源码补丁（Lawnchair recents/Home）
python3 patches/easydroid-launcher.json --apply
```

## 5. 构建

```bash
. build/envsetup.sh
lunch easydroid_x86_64-userdebug
m -j$(nproc)
```

## 6. 产物收集

构建完成后，`out/target/product/easydroid_x86_64/` 下生成：

```
system.img     vendor.img      product.img      system_ext.img
super.img      userdata.img    ramdisk.img      vbmeta.img
vendor_boot.img  kernel-ranchu
```

打包并发布：

```bash
tar -C out/target/product/easydroid_x86_64 -cf - system.img vendor.img \
    product.img system_ext.img userdata.img ramdisk.img vbmeta.img \
    vendor_boot.img kernel-ranchu | xz -T0 -1 > EasyDroid-aosp12-<bridge>.tar.xz
```

## 常见问题

| 症状 | 原因 | 解决 |
| --- | --- | --- |
| `vbmeta.img` 缺失 | `QEMU_DISABLE_AVB` 声明太晚 | 在 `easydroid_x86_64.mk` 里 **inherit-product 之前**声明 |
| `property_contexts` 违规 | 设备树里标了 `ro.*` 系统属性 | 保持空文件（见 `write_bridge_sepolicy.py` 注释） |
| `python2: No such file` | Ubuntu 24.04+ 无 py2 | 移植 `fs_config_generator.py` 到 py3 |
| `libncurses.so.5` 缺失 | RenderScript clang 依赖 | 装兼容库 + 默认 loader 路径符号链接 |