# Building LiveKit Unity SDK from Source (macOS)

## Prerequisites

### Required Tools
```bash
# Install Rust and cargo
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Install cargo-ndk for Android builds
cargo install cargo-ndk

# Add required Rust targets
rustup target add aarch64-linux-android
rustup target add armv7-linux-androideabi
rustup target add aarch64-apple-darwin
rustup target add x86_64-apple-darwin
```

### Android NDK Setup

```bash
# Download Android NDK 27 for macOS
cd ~
curl -o android-ndk-r27c-darwin.zip https://dl.google.com/android/repository/android-ndk-r27c-darwin.zip
unzip android-ndk-r27c-darwin.zip

# Set environment variables (add to ~/.zshrc or ~/.bash_profile)
export ANDROID_NDK_HOME=~/android-ndk-r27c
export ANDROID_NDK_ROOT=~/android-ndk-r27c
export CLIENT_SDK_UNITY_PATH=~/path/to/client-sdk-unity
```

## Build Commands

### Navigate to rust-sdks directory
```bash
cd ~/path/to/rust-sdks
git submodule update --init --recursive
cd livekit-ffi
```

### Android ARM64 (aarch64)
```bash
ANDROID_NDK_HOME=~/android-ndk-r27c ANDROID_NDK_ROOT=~/android-ndk-r27c \
cargo ndk --target aarch64-linux-android build --release --no-default-features --features "rustls-tls-webpki-roots"

cp target/aarch64-linux-android/release/liblivekit_ffi.so \
$CLIENT_SDK_UNITY_PATH/Runtime/Plugins/ffi-android-armv64/
```

### Android ARMv7
```bash
ANDROID_NDK_HOME=~/android-ndk-r27c ANDROID_NDK_ROOT=~/android-ndk-r27c \
cargo ndk --target armv7-linux-androideabi build --release --no-default-features --features "rustls-tls-webpki-roots"

cp target/armv7-linux-androideabi/release/liblivekit_ffi.so \
$CLIENT_SDK_UNITY_PATH/Runtime/Plugins/ffi-android-armv7/
```

### macOS ARM64
```bash
cargo build --target aarch64-apple-darwin --release --no-default-features --features "rustls-tls-webpki-roots"

cp target/aarch64-apple-darwin/release/liblivekit_ffi.dylib \
$CLIENT_SDK_UNITY_PATH/Runtime/Plugins/ffi-macos-arm64/
```

### macOS x86_64 (Intel)
```bash
cargo build --target x86_64-apple-darwin --release --no-default-features --features "rustls-tls-webpki-roots"

cp target/x86_64-apple-darwin/release/liblivekit_ffi.dylib \
$CLIENT_SDK_UNITY_PATH/Runtime/Plugins/ffi-macos-x64/
```

## Sideloading Changes

For testing on Android devices without rebuilding the APK:

```bash
# Get current APK path
adb shell pm path com.your.app

# Push new library to device
adb push target/armv7-linux-androideabi/release/liblivekit_ffi.so \
/data/app/[app-path]/lib/arm/liblivekit_ffi.so

# Restart app
adb shell am force-stop com.your.app
adb shell am start -n com.your.app/.MainActivity
```

## Clean Builds

If you encounter issues, clean the build:

```bash
cargo clean -p webrtc-sys-build
cargo clean -p webrtc-sys
rm -rf /tmp/livekit_webrtc
```
