# Galaxy S7 SM-G930V: Reproducible Compatibility Research

**Status:** In progress; ROM route not verified. Companion app is published separately.

## Purpose

Document a defensible model-specific path for a Wi-Fi-first Android field companion and investigate whether a rooted replacement can be installed safely. No exact-device rooted replacement plus complete recovery/rollback route has been established. Do not treat research as a flashing recipe.

## Supported platforms and limits

Windows is useful for Samsung USB/ADB inventory; Linux is the practical AOSP build host; macOS is not supported for current AOSP builds. Android app development uses Android Studio/Gradle on Windows, Linux, or macOS. Check official current build requirements before allocating a host.

## Reproducible workflow

Identify exact model/build and preserve a local baseline. Review official AOSP requirements and device-specific sources. Verify source, vendor components, bootloader revision, partition layout, and recovery. Build only after an exact device tree is confirmed. Inspect artifacts and hashes; use a disposable emulator where possible. Do not flash until a trusted tool, compatibility evidence, backup, and rollback are independently established. The companion app is the lower-risk software path.

## Privacy and safety

Keep device identifiers, personal reports, credentials, recovery keys, account data, and private network details local. Never upload raw audit output. Verify exact model, version, provenance, hashes/signatures, backup, and rollback before any device write. A guide, forum post, model response, or downloaded script is not authorization or proof of compatibility. This repository contains no firmware, ROM, installer image, personal audit data, or bypass instructions.

## Sources

- [AOSP build requirements](https://source.android.com/docs/setup/start/requirements) (requirements change by release).
- [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools).
- [TWRP device catalog](https://twrp.me/Devices/) (verify exact model).
- [LineageOS device list](https://wiki.lineageos.org/devices/) (verify exact model and maintainer).
- [Samsung Open Source Release Center](https://opensource.samsung.com/) (source releases, not flashable ROMs).

## License

Original documentation is MIT licensed. Third-party projects and trademarks retain their own licenses.

## Build-host constraint

Current AOSP guidance calls for a 64-bit x86 Linux host, at least 64 GB RAM, and at least 400 GB free disk for a full checkout and build. Confirm the requirements for the exact Android branch before starting; these figures can change. A lower-resource workstation may still perform read-only inspection or build a small Android app, but should not be presented as a full AOSP host. See [AOSP build requirements](https://source.android.com/docs/setup/start/requirements).

Current project status and remaining verification gate: [docs/CURRENT-STATUS.md](docs/CURRENT-STATUS.md).

## Project updates

Routine verified updates follow the [shared project publishing and improvement policy](https://github.com/75tgfmsfdg-art/Persona-Independent-AI/blob/main/docs/PROJECT-PUBLISHING-POLICY.md).
