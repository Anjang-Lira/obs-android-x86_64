# OBS for Android → x86_64

把 [Keee7/OBS-for-Android](https://github.com/Keee7/OBS-for-Android) `v0.3.1`（OBS Studio 33.0.3 基线的纯原生移植）重编成 **x86_64** 版，投产于 Bliss OS / Android-x86 / Waydroid / Android Studio x86_64 模拟器。

## 为什么不能直接把 APK 改一下

原包 25 个 `.so`（Qt6 + libobs + 20 个插件）全是 ARM aarch64，x86 上一个都加载不了，只能整包重编。好消息是上游源码本来就没锁死 arm64：`deps-android/build.sh` 有 `x86_64-linux-android` triple，ffmpeg 走 `--enable-x86asm`、aom 走 `android-x86_64`、x264 会 `unset AS` 自己找 nasm，`os-android.cmake` 连 x86_64 特有的 `R_X86_64_PC32` 重定位都处理了。缺的只是构建/验包脚本里写死的 `arm64-v8a`。

## 仓库内容

- `patches/0001-x86_64-abi.patch.b64` — base64 的补丁（4 个文件、149 行 diff）
- `scripts/build.sh.gz.b64` — gzip+base64 的构建入口（~200 行）
- `.github/workflows/build-x86_64.yml` — 推 main 或手动 Run workflow

补丁改了什么：

1. `scripts/ci-build-android.sh`：`ABI=${ABI:-arm64-v8a}`；新增 `QT_ANDROID_DIR=$QT/android_${ABI//-/_}`，`check_qt`、`CMAKE_PREFIX_PATH`、`--qt-android-dir` 全部改用它
2. `scripts/verify-android-apk.py`：新增 `--abi`，`lib/arm64-v8a/`、`libobs_arm64-v8a.so` 改为按 ABI 生成
3. `scripts/package-android-apk.py`：把 `--abi` 透传给两个验包脚本
4. `scripts/qt-android-ime/verify-runtime-apk.py`：QPA 插件路径按 ABI 拼

解码看：

```sh
base64 -d patches/0001-x86_64-abi.patch.b64 > 0001.patch
base64 -d scripts/build.sh.gz.b64 | gunzip > build.sh
```

## 跑法

Actions → Build x86_64 APK → Run workflow，约 60~100 分钟。产物：

- Release `x86_64-v0.3.1` 里的 `OBS-Android-x86_64-release.apk`（用仓库内 `scripts/signing/debug.keystore` 签名，alias `androiddebugkey` / 口令 `android`）
- Actions artifact `obs-android-x86_64-<run>`

安装：`adb install -r OBS-Android-x86_64-release.apk`。与 arm64 原包签名不同，覆盖安装要先卸载（会丢配置）。

本地跑（Ubuntu 24.04，40 GB 盘 / 8 GB 内存起）：`bash build.sh`。

## 已知风险

- **Qt 6.12 的 `android_x86_64` 套件**：如果官方没发布，第 4 步会直接失败并打印可用架构，那就要降 Qt 版本或自己编 Qt。
- **LuaJIT**：这套依赖里最容易在 Android x86_64 上翻车的一个（走 x64 后端）。
- **磁盘**：runner 只有约 14 GB，脚本第一步会删 dotnet/ghc/CodeQL/system-images 腾空间。
- **没在真机验证**：MediaCodec 硬编、MediaProjection 屏幕采集、USB UVC 与 SoC/驱动强相关，x86 上要看宿主（Bliss 的 Mesa/Intel 驱动、Waydroid 的 gralloc）给不给面。

## 回退

补丁只动 4 个脚本文件、不碰 `obs-studio/` 源码，`git apply -R` 即回到 arm64 原状。
