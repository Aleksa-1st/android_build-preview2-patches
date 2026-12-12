# SM-T560 Preview 2 changes for build/make

This repository supplies the Preview 2 source patch for the Wi-Fi Samsung Galaxy Tab E SM-T560, running LineageOS 19.1 on Android 12L. Allow the shared TWRP device alias with the SM-T560 bootloader guard.

Apply preview2.patch at build/make on upstream commit ec4184bcd771e59d3d108115507587444697be38. The patch reconstructs Git tree fda06cdcc27d99d642978d0c1f889e919a4b035f. The manifest pins the original upstream checkout and the helper validates the patch digest and reconstructed tree before applying it. [Upstream repository](https://github.com/LineageOS/android_build) · [Pinned manifest](https://github.com/NikeDudeeGAMER/android_manifest_gtelwifi_preview2).

AOSP, LineageOS and the Preview 2 port contributors retain attribution. ORIGIN.json records the upstream revision and the published Preview 2 source series that supplied these updates. Upstream commits and file-level notices remain available in the pinned source. The Apache 2.0 license and relevant upstream notice files accompany the patch. File-specific terms continue to apply to the corresponding source.

The patch is intended for the published Preview 2 source baseline. A fresh Android build and hardware qualification remain pending. [Preview 2 release and source archive](https://github.com/NikeDudeeGAMER/lineage-19.1-gtelwifi/releases/tag/preview-2).
