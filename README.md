# iphone6splus-ios16 (adapted from iphonese-ios16)
iOS 16.1 on iPhone 6s Plus (`iPhone8,2`, `N66AP`/`N66mAP`)!

This creates a custom iOS 16.1 restore IPSW for iPhone 6s Plus for tether upgrading unofficially.

# Requirements

A Mac/Hackintosh on a modern macOS version (preferably, macOS 14 and up).

At least 40-50GB of free space.

`python3` (used by the audio driver port, the one shipped with macOS / Xcode Command Line Tools is fine).

Common sense

# IPSWs needed

iPhone 6s Plus 15.8.8 IPSW (`iPhone_5.5_15.8.8_19H422_Restore.ipsw`)

iPhone 8 Plus 16.1 IPSW (`iPhone_5.5_P3_16.1_20B82_Restore.ipsw`)

[iPad 5 16.1 IPSW](https://updates.cdn-apple.com/2022FallFCS/fullrestores/012-93170/0E98AA01-052C-470B-9A14-7D610C1A97C6/iPad_64bit_TouchID_ASTC_16.1_20B82_Restore.ipsw)

Place these inside the downloaded repo.

# Usage

Assuming all IPSWs are present, here is the usage!

`chmod +x build-ipsw.sh`

`./build-ipsw.sh`

# What works

- Baseband (cellular functionality is NOT fully tested, as my SE 1 is carrier locked to AT&T)
- Camera (thanks to [awazustamin](https://github.com/awazustamin) for [the PR!](https://github.com/pwnerblu/iphonese-ios16/pull/4))
- Wallpaper (thanks to [awazustamin](https://github.com/awazustamin) for [the PR!](https://github.com/pwnerblu/iphonese-ios16/pull/2))
- Jailbreaking (must use palera1n, Dopamine does not work and causes a kernel panic when exploiting the kernel)
- Flashlight
- Bluetooth
- Device audio (speaker)
- Wi-Fi
- Apple services
- SEP
- Touch ID

# What does not work

- Microphone
- Other things I have not tested. They may have issues.

This is an incomplete project, and still has issues. Do not try this on a main device. Proof Of Concept.

After `iPhone_5.5_16.1_20B82_Restore.ipsw` is created, tether restore this with [turdus merula](https://sep.lol).
