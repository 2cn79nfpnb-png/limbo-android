# Limbo Emulator (QEMU) for Android
#
# For APK Downloads, Guides, and Help visit:
# https://virtualmachinery.weebly.com

Limbo is a QEMU-based emulator for Android supports emulation for these architectures:
	x86/x86_64
	ARM/ARM64
	PowerPC/PowerPC64
	Sparc

For developers read file README.developers for instructions on how to compile on your own
	and other useful information.

---

## 本分支说明（UTM 风格深色改造版）

基于上游 `limboemu/limbo` master 分支二次改造，主要变更：

- **界面主题**：参考 UTM / macOS 深色风格，炭黑底色 + 深灰圆角卡片 + 三级浅色文字 + 克制蓝色强调，统一了主表单、按钮、输入框、弹窗与分隔线样式。
- **原生构建链路**：在 Linux 主机上通过 NDK 交叉编译 QEMU 及依赖库，产出可安装的完整 APK。

### 工具链版本

| 组件 | 版本 |
|---|---|
| JDK | 11 |
| Android SDK | platform-29 / build-tools 29.0.3 |
| NDK | r23b（clang 工具链） |
| QEMU | 5.1.0 |
| GLib | 2.56.1 |
| libffi | 3.3 |
| pixman | 0.40.0 |
| SDL2 | 2.0.8 |

### 已编译组合

当前预编译产物对应：

- 宿主架构（Android 设备）：`arm64-v8a`
- 客户机架构（模拟系统）：`x86_64-softmmu`

其余宿主 ABI（`armeabi-v7a` / `x86` / `x86_64`）与其余客户机（`aarch64` / `ppc64` / `sparc`）需按下方步骤切换变量重新编译。

### 构建步骤

1. 准备外部源码（**不入库**，需自行下载解压到 `limbo-android-lib/src/main/jni/` 下，目录名固定为 `qemu` / `glib` / `libffi` / `pixman` / `SDL2`），并按 `README.developers` 应用 `patches/` 下对应补丁。
2. 修改 `limbo-android-lib/src/main/jni/android-config/android-limbo-config.mak` 中的 `NDK_ROOT` 为本机 NDK r23b 路径（也可在命令行用 `NDK_ROOT=...` 覆盖）。
3. 进入 jni 目录编译原生库：

   ```bash
   cd limbo-android-lib/src/main/jni
   export BUILD_HOST=arm64-v8a
   export BUILD_GUEST=x86_64-softmmu
   make limbo
   ```

4. 用 Android Studio 或 Gradle 编译对应模块 APK（如 `limbo-android-x86`）。

### 目录与产物约定

- 编译产物（`build/`、`obj/`、`libs/`、`jniLibs/`、`*.so`、`*.a`）与外部源码解压目录均已在 `.gitignore` 中排除，不纳入版本库。
- 固件、keymaps 等运行时资源由 QEMU `pc-bios` 在构建阶段拷贝到各模块 `assets/roms/`。
