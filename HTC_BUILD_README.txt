1.Get the full AOSP source code from android open source site (http://source.android.com).
  Our platform source code is based on the full AOSP source code build_id:QKQ1.200927.002.

2.defconfig file: htc_thudugl-perf_defconfig

Download:
========
Download the corresponding official android toolchain:

linux-x86:
git clone https://android.googlesource.com/platform/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9

Build the kernel:
=================
set the following environment variables:

$ make -C kernel ARCH=arm64 CROSS_COMPILE=<path-to-toolchain>bin/aarch64-linux-android-      O=out -j16 DTC_EXT=<path-to-toolchain>/dtc DTC_OVERLAY_TEST_EXT=<path-to-toolchain>ufdt_apply_overlay CONFIG_BUILD_ARM64_DT_OVERLAY=y REAL_CC=<path-to-toolchain>/llvm-arm-toolchain-ship/8.0/bin/clang CLANG_TRIPLE=aarch64-linux-gnu- vendor/htc_thudugl-perf_defconfig
$ make -C kernel ARCH=arm64 CROSS_COMPILE=<path-to-toolchain>bin/aarch64-linux-android-      O=out -j16 DTC_EXT=<path-to-toolchain>/dtc DTC_OVERLAY_TEST_EXT=<path-to-toolchain>ufdt_apply_overlay CONFIG_BUILD_ARM64_DT_OVERLAY=y REAL_CC=<path-to-toolchain>/llvm-arm-toolchain-ship/8.0/bin/clang CLANG_TRIPLE=aarch64-linux-gnu- headers_install
$ make -C kernel ARCH=arm64 CROSS_COMPILE=<path-to-toolchain>bin/aarch64-linux-android-      O=out -j16 DTC_EXT=<path-to-toolchain>/dtc DTC_OVERLAY_TEST_EXT=<path-to-toolchain>ufdt_apply_overlay CONFIG_BUILD_ARM64_DT_OVERLAY=y REAL_CC=<path-to-toolchain>/llvm-arm-toolchain-ship/8.0/bin/clang CLANG_TRIPLE=aarch64-linux-gnu- 

Output binary files:
====================
After the build process finishes, the kernel image will be located at out/arch/arm64/boot/Image
