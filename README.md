<a href="https://nonbiri.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
    <img alt="Ilia Snezhkov, backend and platform engineer" src="assets/header-light.png">
  </picture>
</a>

<p align="center">
  <a href="https://nonbiri.dev">nonbiri.dev</a>
  &nbsp;&middot;&nbsp;
  <a href="https://nonbiri.dev/ja" lang="ja">日本語</a>
  &nbsp;&middot;&nbsp;
  <a href="https://nonbiri.dev/pockd">pockd WebUSB</a>
  &nbsp;&middot;&nbsp;
  <a href="https://nonbiri.dev/mindone/install">MindOne Installer</a>
  &nbsp;&middot;&nbsp;
  <a href="https://nonbiri.dev/mindone/case">Kumi Configurator</a>
  &nbsp;&middot;&nbsp;
  <a href="https://linkedin.com/in/iasnezhkov">LinkedIn</a>
</p>

### Linux on Android

| Project | Stack | What it does |
|---|---|---|
| **[pockd](https://github.com/iasnezhkov/pockd)** | Rust, Kotlin, WebUSB | Native Linux container daemon and agent terminal for rooted Android 12+ (Debian 13 / Alpine 3.22, no VM or `proot`), persistent workspace restore, QR handoff, USB OTG passthrough, two-way notification bridge, and [browser installer](https://nonbiri.dev/pockd). |

### iKKO MindOne

Independent bring-up for the iKKO MindOne (MediaTek MT6789 / Helio G99), built without vendor sources or support.

| Project | Stack | What it does |
|---|---|---|
| **[android_kernel_ikko_mindone](https://github.com/iasnezhkov/android_kernel_ikko_mindone)** | C, Linux 6.18 GKI | Out-of-tree device modules, DTB/DTBO, and Kleaf DDK build over Google `android17-6.18` GKI, forward-ported from stock 5.10 through 6.1 and 6.12. |
| **[android_device_ikko_mindone](https://github.com/iasnezhkov/android_device_ikko_mindone)** | C++, Android 17 | Unofficial LineageOS 24 device tree (64-bit only) with custom AIDL audio, sensors, GNSS, and camera services, plus [WebUSB installer](https://nonbiri.dev/mindone/install). |
| **[kumi](https://github.com/iasnezhkov/kumi)** | Rust `no_std`, Kotlin | Custom RV32 firmware, Ed25519-verified A/B bootloader, CS43198 DAC/DSP engine, open `postcard-rpc` protocol, CLI, [WebUSB configurator](https://nonbiri.dev/mindone/case), and no-root Android app + Strip IME for the Snap keyboard case. |
| **[xnu-mindone](https://github.com/iasnezhkov/xnu-mindone)** | C, ARM64 | Experimental clean-room XNU / Darwin (iOS 16 and iPadOS 18) bring-up patches and tooling for MT6789. |

### Japan &amp; Language

| Project | Stack | What it does |
|---|---|---|
| **[sudachi-swift](https://github.com/iasnezhkov/sudachi-swift)** | Rust, Swift, UniFFI | On-device Swift bindings for [Sudachi](https://github.com/WorksApplications/sudachi.rs) Japanese morphological analysis on iOS and macOS. |
| **[Gokaku 合格](https://nonbiri.dev/gokaku)** | Swift, iOS | Offline trainer for Japan's written driving exam, available on the [App Store](https://apps.apple.com/app/id6799978043). |
