## LineageOS 24.0 GSI — Android 17
**AIZNER · December 10, 2026**

### Changes
- Rebuilt on current LineageOS 24.0 sources (security patch 2026-12-01).
- Device compatibility patches from RestlessOS and TrebleDroid.
- One universal build instead of separate Vanilla, GApps and microG images: the services are chosen in the setup wizard.
- New processor choice in the setup wizard (Qualcomm Snapdragon, MediaTek, Unisoc or Other). The processor is detected automatically and the matching IMS service for VoLTE and Wi‑Fi calling is installed.
- Both EXT4 and EROFS images.

### Available builds
Both images contain the same system and differ only in the filesystem. ARM64, A/B (system-as-root), no bundled SU.

- **EXT4:** lineage-24.0-20261210-UNOFFICIAL-EXT4-arm64_buN4.img.xz
- **EROFS:** lineage-24.0-20261210-UNOFFICIAL-EROFS-arm64_buNE.img.xz — smaller, read-only. Use it if your kernel supports EROFS; otherwise use EXT4.

### First setup
The setup wizard asks two questions:

1. **Processor:** Qualcomm Snapdragon, MediaTek, Unisoc or Other. The matching IMS service is installed at the end of setup. With Other, calls use the standard telephony stack.
2. **Services:**
   - **Vanilla:** no Google services.
   - **microG:** GmsCore, FakeStore and GsfProxy, installed during setup. FakeStore is a compatibility component, not the Google Play Store.
   - **GApps:** Google Play services and the Google Play Store. The device restarts once after setup to turn them on.

Unofficial LineageOS GSI builds for compatible ARM64 Project Treble devices. Device compatibility may vary.

### Extraction
Run the command for your chosen build:

    xz -dk lineage-24.0-20261210-UNOFFICIAL-EXT4-arm64_buN4.img.xz

    xz -dk lineage-24.0-20261210-UNOFFICIAL-EROFS-arm64_buNE.img.xz

### SHA-256 verification
Download SHA256SUMS.txt into the same directory as the archive:

    sha256sum -c --ignore-missing SHA256SUMS.txt

### Credits and upstream projects
- LineageOS: https://github.com/LineageOS
- TrebleDroid: https://github.com/TrebleDroid
- PHH: https://github.com/phhusson
- Android 17 Treble device tree: https://github.com/cawilliamson/android_device_phh_treble
- RestlessOS: https://github.com/cawilliamson/treble_restlessos
- microG: https://github.com/microg
- MindTheGapps: https://github.com/MindTheGapps

Maintainer: Aizner / eyzner.

This is a community build, not an official LineageOS release.
