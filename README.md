# Minisforum Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Minisforum Desktop** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Minisforum BD790i ITX Motherboard** | - | - | macOS | [Download 7z](https://github.com/ocboot/Minisforum-Desktop-Hackintosh-EFI/releases/download/latest/Minisforum-BD790i-ITX-Motherboard-EFI.7z) · [Details](https://ocboot.com/minisforum-bd790i-efi/) |
| **Minisforum Neptune HX90G Mini PC** | - | - | macOS | [Download 7z](https://github.com/ocboot/Minisforum-Desktop-Hackintosh-EFI/releases/download/latest/Minisforum-Neptune-HX90G-Mini-PC-EFI.7z) · [Details](https://ocboot.com/minisforum-neptune-hx90g-efi/) |
| **Minisforum UM480XT** | - | - | macOS | [Download 7z](https://github.com/ocboot/Minisforum-Desktop-Hackintosh-EFI/releases/download/latest/Minisforum-UM480XT-EFI.7z) · [Details](https://ocboot.com/minisforum-um480xt-efi/) |
| **Minisforum UM560XT Mini PC** | - | - | macOS | [Download 7z](https://github.com/ocboot/Minisforum-Desktop-Hackintosh-EFI/releases/download/latest/Minisforum-UM560XT-Mini-PC-EFI.7z) · [Details](https://ocboot.com/minisforum-um560xt-efi/) |

## Model Notes & BIOS Settings

### Minisforum BD790i ITX Motherboard

Note: A native/OOB AMD dGPU is required for installation; CPU iGPU-only configurations are not supported.

### Minisforum UM480XT

AMD iGPU Hackintosh build. Although macOS Monterey is an older release, it is very stable and avoids the Bluetooth issues seen on Ventura 13. Tested with all features and benchmarks working normally.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Minisforum-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
