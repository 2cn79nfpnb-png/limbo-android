<div align="center">

# limbo-android

**A QEMU-based emulator for Android — UTM-style dark UI fork. Emulates x86/x86_64, ARM/ARM64, PowerPC/PowerPC64, and SPARC guests on Android devices.**

**基于 QEMU 的安卓模拟器 —— UTM 风格深色主题改造版。在 Android 设备上模拟 x86/x86_64、ARM/ARM64、PowerPC/PowerPC64、SPARC 客户机。**

[English](#english) · [中文](#中文) · [日本語](#日本語) · [한국어](#한국어)

[![QEMU](https://img.shields.io/badge/QEMU-5.1.0-blue.svg)](https://www.qemu.org)
[![Platform](https://img.shields.io/badge/Android-arm64--v8a-47848F.svg)](#已编译组合)

</div>

---

## English

### Overview

Limbo is a QEMU-based emulator for Android. It can emulate these guest architectures:

- x86 / x86_64
- ARM / ARM64
- PowerPC / PowerPC64
- SPARC

For developer build instructions, see `README.developers`.

### This fork: UTM-style dark theme

This repo is a second-stage fork based on the upstream `limboemu/limbo` master branch. Main changes:

- **UI theme**: UTM / macOS-inspired dark style — charcoal background, dark-gray rounded cards, three-level light text, restrained blue accent; the main form, buttons, inputs, dialogs and dividers are unified.
- **Native build chain**: cross-compile QEMU and its dependencies on a Linux host with the NDK, producing a full installable APK.

### Toolchain

| Component | Version |
|---|---|
| JDK | 11 |
| Android SDK | platform-29 / build-tools 29.0.3 |
| NDK | r23b (clang toolchain) |
| QEMU | 5.1.0 |
| GLib | 2.56.1 |
| libffi | 3.3 |
| pixman | 0.40.0 |
| SDL2 | 2.0.8 |

### Built combinations

The current prebuilt target is:

- Host ABI (Android device): `arm64-v8a`
- Guest architecture (emulated system): `x86_64-softmmu`

Other host ABIs (`armeabi-v7a` / `x86` / `x86_64`) and other guests (`aarch64` / `ppc64` / `sparc`) require changing the variables and rebuilding per the steps below.

### Build steps

1. Prepare external sources (**not committed**): download and extract them under `limbo-android-lib/src/main/jni/`, with fixed directory names `qemu` / `glib` / `libffi` / `pixman` / `SDL2`, and apply the matching patches from `patches/` as described in `README.developers`.
2. Set `NDK_ROOT` in `limbo-android-lib/src/main/jni/android-config/android-limbo-config.mak` to your local NDK r23b path (or override on the command line with `NDK_ROOT=...`).
3. Build the native library from the jni directory:

   ```bash
   cd limbo-android-lib/src/main/jni
   export BUILD_HOST=arm64-v8a
   export BUILD_GUEST=x86_64-softmmu
   make limbo
   ```

4. Build the module APK with Android Studio or Gradle (e.g. `limbo-android-x86`).

### Layout & artifacts

- Build outputs (`build/`, `obj/`, `libs/`, `jniLibs/`, `*.so`, `*.a`) and the external source directories are excluded in `.gitignore`.
- Firmware, keymaps and other runtime assets are copied by the QEMU `pc-bios` stage into each module's `assets/roms/`.

---

## 中文

> Limbo 是基于 QEMU 的安卓模拟器，支持模拟以下客户机架构：x86/x86_64、ARM/ARM64、PowerPC/PowerPC64、SPARC。开发者编译说明见 `README.developers`。

### 本分支说明（UTM 风格深色改造版）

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

---

## 日本語

### limbo-android について

Limbo は QEMU ベースの Android エミュレータです。ゲストアーキテクチャは x86/x86_64、ARM/ARM64、PowerPC/PowerPC64、SPARC をエミュレートできます。開発者向けビルド手順は `README.developers` を参照してください。

### このフォーク（UTM 風ダークテーマ）

上流 `limboemu/limbo` master からの二次改造ブランチです。主な変更：

- **UI テーマ**：UTM / macOS 風のダーク配色。炭黒背景・ダークグレーの角丸カード・三段階の淡い文字・抑えた青アクセント。フォーム・ボタン・入力欄・ダイアログ・区切り線を統一。
- **ネイティブビルド**：Linux ホストで NDK を使い QEMU と依存ライブラリをクロスコンパイルし、インストール可能な APK を生成。

### ツールチェーン

| コンポーネント | バージョン |
|---|---|
| JDK | 11 |
| Android SDK | platform-29 / build-tools 29.0.3 |
| NDK | r23b（clang） |
| QEMU | 5.1.0 |
| GLib | 2.56.1 |
| libffi | 3.3 |
| pixman | 0.40.0 |
| SDL2 | 2.0.8 |

### ビルド構成

- ホスト ABI（Android 端末）：`arm64-v8a`
- ゲスト：`x86_64-softmmu`

その他の ABI / ゲストは変数を切り替えて再ビルドしてください。

### ビルド手順

1. 外部ソースを `limbo-android-lib/src/main/jni/` に展開（ディレクトリ名 `qemu` / `glib` / `libffi` / `pixman` / `SDL2`）。`patches/` を適用。
2. `NDK_ROOT` を NDK r23b のパスに設定。
3. jni ディレクトリでネイティブライブラリをビルド：

   ```bash
   cd limbo-android-lib/src/main/jni
   export BUILD_HOST=arm64-v8a
   export BUILD_GUEST=x86_64-softmmu
   make limbo
   ```

4. Android Studio / Gradle でモジュール APK をビルド。

> 詳細な手順は「中文」セクションを参照してください。

---

## 한국어

### limbo-android 소개

Limbo는 QEMU 기반의 Android 에뮬레이터입니다. x86/x86_64, ARM/ARM64, PowerPC/PowerPC64, SPARC 게스트를 에뮬레이션할 수 있습니다. 개발자 빌드 방법은 `README.developers`를 참고하세요.

### 이 포크(UTM 스타일 다크 테마)

업스트림 `limboemu/limbo` master 기반의 2차 개조 분기입니다. 주요 변경:

- **UI 테마**: UTM/macOS 스타일 다크. 차콜 배경·짙은 회색 라운드 카드·3단계 밝은 글자·절제된 파란색 강조. 폼·버튼·입력·대화상자·구분선 통일.
- **네이티브 빌드**: Linux 호스트에서 NDK로 QEMU와 의존 라이브러리를 크로스 컴파일해 설치 가능한 APK 생성.

### 도구 체인

| 구성 요소 | 버전 |
|---|---|
| JDK | 11 |
| Android SDK | platform-29 / build-tools 29.0.3 |
| NDK | r23b(clang) |
| QEMU | 5.1.0 |
| GLib | 2.56.1 |
| libffi | 3.3 |
| pixman | 0.40.0 |
| SDL2 | 2.0.8 |

### 빌드 구성

- 호스트 ABI(Android 기기): `arm64-v8a`
- 게스트: `x86_64-softmmu`

다른 ABI/게스트는 변수를 바꿔 재빌드하세요.

### 빌드 절차

1. 외부 소스를 `limbo-android-lib/src/main/jni/`에 압축 해제(디렉터리명 `qemu`/`glib`/`libffi`/`pixman`/`SDL2`). `patches/` 적용.
2. `NDK_ROOT`을 NDK r23b 경로로 설정.
3. jni 디렉터리에서 네이티브 라이브러리 빌드:

   ```bash
   cd limbo-android-lib/src/main/jni
   export BUILD_HOST=arm64-v8a
   export BUILD_GUEST=x86_64-softmmu
   make limbo
   ```

4. Android Studio/Gradle로 모듈 APK 빌드.

> 전체 절차는 「中文」섹션을 참고하세요.
