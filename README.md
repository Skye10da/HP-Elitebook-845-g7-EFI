# 🍏 EFI — HP EliteBook 845 G7 (Ryzen 5 4650U)

**macOS Sequoia (Tahoe)** • OpenCore • AMD Hackintosh

[![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.2-blue?style=flat-square&logo=apple)](https://developer.apple.com)
[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.x-9cf?style=flat-square)](https://github.com/acidanthera/OpenCorePkg)
[![CPU](https://img.shields.io/badge/CPU-AMD%20Ryzen%205%204650U-ED1C24?style=flat-square&logo=amd)](https://www.amd.com)
[![Release](https://img.shields.io/badge/Release-Initial-success?style=flat-square)]()

---

## 📋 System Specs

| Component | Model |
|-----------|-------|
| **Laptop** | HP EliteBook 845 G7 |
| **CPU** | AMD Ryzen 5 PRO 4650U (Renoir, 6C/12T) |
| **GPU** | AMD Radeon Graphics (Vega) |
| **RAM** | 16 GB DDR4 |
| **Storage** | NVMe SSD |
| **WiFi / BT** | Intel AX200 |
| **Audio** | Realtek ALC285 |
| **Trackpad** | Synaptics I2C |

---

## ✅ What's Working

| Feature | Status | Notes |
|---------|--------|-------|
| 🌐 **WiFi** | ✅ | Intel AX200 via HeliPort + itlwm |
| 🖥️ **Graphics** | ✅ | NootedRed — full acceleration |
| 🔊 **Audio** | ✅ | VoodooHDA — speakers + mic |
| 🖱️ **Trackpad** | ✅ | VoodooI2C — multi-finger gestures |
| ☀️ **Brightness Keys** | ✅ | Native hotkeys |
| 🔊 **Volume Control** | ✅ | Native hotkeys |
| 🔋 **Battery** | ✅ | SMCBatteryManager |
| 💤 **Sleep / Wake** | ✅ | |
| 🧊 **USB** | ✅ | USBToolBox mapped |
| 🌀 **Bluetooth** | ✅ | Intel + BlueToolFixup |

---

## 🧩 Kexts Highlights

| Kext | Purpose |
|------|---------|
| [NootedRed](https://github.com/NootInc/NootedRed) | AMD GPU acceleration |
| [itlwm](https://github.com/OpenIntelWireless/itlwm) | Intel WiFi (use with HeliPort app) |
| [VoodooHDA](https://sourceforge.net/projects/voodoohda/) | Audio support |
| [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | I2C HID trackpad + gestures |
| [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | Brightness hotkeys |
| [VirtualSMC](https://github.com/acidanthera/VirtualSMC) | SMC emulation |
| [Lilu](https://github.com/acidanthera/Lilu) | Patching engine |
| [ForgedInvariant](https://github.com/NootInc/ForgedInvariant) | AMD TSC sync |
| [NVMeFix](https://github.com/acidanthera/NVMeFix) | NVMe power management |

---

## ⚙️ Installation

1. **Format a USB** as FAT32 with GUID Partition Table (GPT)
2. **Copy** the entire `EFI` folder to the USB's EFI partition
3. **Set up BIOS:**
   - Disable Secure Boot
   - Enable UEFI boot mode (disable Legacy/CSM)
   - Disable TPM 2.0
   - Enable XHCI Hand-off
4. **Boot** from the USB and select the macOS installer in OpenCore's picker
5. After installation, **copy** this EFI to the installed drive's EFI partition

> ⚠️ **Generate your own SMBIOS** (Serial, MLB, ROM) before daily use.

---

## 💻 BIOS Settings

| Setting | Value |
|---------|-------|
| Secure Boot | Disabled |
| TPM | Disabled |
| UEFI Boot | Enabled |
| Legacy Support | Disabled |
| Fast Boot | Disabled |
| XHCI Hand-off | Enabled |
| VT-d | Disabled (or add `dart=0`) |

---

## 📁 Project Structure

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/          # SSDT hotpatches
    ├── Drivers/       # UEFI drivers
    ├── Kexts/         # Kernel extensions
    ├── Resources/     # OpenCanopy GUI theme
    ├── Tools/         # OpenCore tools
    └── config.plist   # Main configuration
```

---

## 🙏 Credits

- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, and more
- [NootInc](https://github.com/NootInc) — NootedRed
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — itlwm + HeliPort
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) — Trackpad support
- [AMD OS X](https://amd-osx.com) — AMD community patches
- [Dortania](https://dortania.github.io) — Amazing Hackintosh guides

---

<p align="center">
  <sub>Built with ❤️ for the AMD Hackintosh community</sub>
</p>
