# Samsung Galaxy S23 (`dm1q` / `SM-S911B`)

Project Mu UEFI port for the **Samsung Galaxy S23** (`SM-S911B` / `dm1q`, `SM8550-AC`), part of [s23-windows-11](https://github.com/MahanYTT/s23-windows-11).

## Highlights

- **Reuses upstream Qualcomm XBL DXEs directly:** `Platforms/Samsung/dm1qPkg/Include/{APRIORI,DXE,RAW}.inc` reference upstream `Project-Silicium/Device-Binaries` (`Binaries/dm2q/...`), which are byte-for-byte identical to `dm1q`.
- **`S23DisplayFixDxe`:** Keeps the Samsung `S6E3FAC` command-mode AMOLED DSI panel refreshed during UEFI and Windows boot (`0xB8000000` framebuffer handoff).
- **`S23Pcie0Dxe`:** Brings up PCIe0 RC (`0x01C00000`) for Qualcomm `QCA6490` Wi-Fi 6E and installs the `s23_pcie0_wlan` ACPI SSDT (`s23_pcie0_wlan.asl`).
- **`MemoryMapLib`:** Exact Galaxy S23 (`S911BXXS8DYI3`) DDR & Gunyah/Windows reserve map (`0xA7100000` UEFI FD, `0xB8000000` Display Reserved, `0x89800000` PIL Reserved, PCIe0/DISP_CC/GPU_CC/MDSS MMIO windows).
- **`AcpiTables`:** S23 `DSDT.aml` (source reference `DSDT.dsl`) paired with upstream `Project-Silicium/Silicium-ACPI` `Common/SSDT.aml` and `Kailua/*.aml`.

## Building on Linux (Ubuntu 24.04)

```bash
sudo apt-get update
bash ./setup_env.sh -p apt
export CLANGPDB_AARCH64_PREFIX=aarch64-linux-gnu-
python3 ./build_uefi.py -d dm1q -r RELEASE
```

The output Android boot image `Mu-dm1q.img` (`header_version = 2`) flashes strictly to `sda25` (`/dev/block/by-name/boot`). Prebuilt CI images are also published on [GitHub Releases](https://github.com/MahanYTT/Mu-Silicium/releases).
