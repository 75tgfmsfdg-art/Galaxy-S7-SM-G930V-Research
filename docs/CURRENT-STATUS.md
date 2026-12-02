# Galaxy S7 continuation check — 2026-12-01

## Read-only device state

- Authorized ADB detects a connected handset: Samsung SM-G930V / product heroqltevzw.
- Android reports 8.0.0 / API 26.
- Persona Galaxy Companion reports version 0.1.6, version code 7, minimum API 26.
- ADB shell is unprivileged (uid=2000 shell).
- The Wi-Fi radio is enabled and Android reports a connected Wi-Fi network agent. Tailscale currently lists the Galaxy peer online.
- Persona Galaxy was not the foreground activity during this check. No chat content, account information, serial number, SSID, local IP, or tailnet address was collected into this report.
- No phone settings, apps, boot partitions, or firmware were changed.

## Exact-device ROM research refresh

A fresh public search pass did not find a source set or documented installation/rollback route that establishes a safe rooted replacement for the installed SM-G930V B:11 state.

- The LineageOS herolte device configuration is for the Exynos family and does not list SM-G930V / heroqltevzw: https://github.com/LineageOS/android_device_samsung_herolte
- The Safestrap device-tree project includes Qualcomm heroqlte material, but does not by itself prove a B:11 ROM, partition plan, verified recovery package, trusted flasher, or rollback path: https://github.com/afaneh92/android_device_samsung
- Current community search results remain conflicting and do not provide device-specific validation for this handset. Forum posts are discovery leads, not package integrity evidence or proof that a boot image is compatible.
- Firmware catalogs again list the VZW Android 8 build history around G930VVRSBCTC1; these catalogs are secondary sources and do not authenticate a downloaded package.

Decision remains NO-GO for root, unlock, wipe, repartition, or flash until exact device/revision compatibility, a complete integrity-verified stock recovery package, a validated flashing/partition plan, and a credible rollback path are independently documented.

## Build-host fit

Current AOSP build guidance specifies a 64-bit x86 Linux environment and at least 64 GB RAM and 400 GB free disk for a full current checkout/build. Check the requirements for the chosen Android branch before provisioning a host: https://source.android.com/docs/setup/start/requirements. ARMADILLO's known 8 GB RAM is below this current full-build guidance; it remains suitable for app development and read-only inspection, not a full modern AOSP build.

## Remaining owner action

Open Persona Galaxy on the phone, pass the normal fingerprint gate, navigate to Network Diagnostics, and tap **Check router + Persona**. This exercises only the app's disclosed TCP handshake to the configured gateway and authenticated HTTPS health GET to the configured Persona service. It does not change router configuration or send chat content. The phone-side interaction is still needed to verify this screen; biometric security was not bypassed.
