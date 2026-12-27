# Xiaomi Redmi Note 12S (`sea` / MT6781) — Proprietary Vendor for Linux 6.6 OSS

Base: `YgorBRxx/proprietary_vendor_xiaomi_sea` (`kernel_6.6_A16`)
Maintained in private for `EzerXDA/kernel_xiaomi_mt6781-6.6` bringup by `@EzerMod` (`EzerXDA`).

## Verified 6.6-Ready Blobs Included
- **GPU (Mali-G57 Valhall / Vulkan 1.4):** `libGLES_mali.so`, `vulkan.mali.so`, `mali_platform.config`, `arm.mali.platform-V2-ndk.so`
- **Audio Smart PA (AWINIC):** `/vendor/firmware/aw87xxx_acf.bin`
- **GKI Module Loader Config:** `/vendor/etc/init.insmod.mt6781.cfg` (`modprobe|*` + `vendor.all.modules.ready`)
