# macOS-runner

Minimal GitHub Actions workflow (`macos-26`) to build only the macOS-required stages of [UniXNU-sheng](https://github.com/UniXNU/UniXNU-sheng) (`runtime`, `kernel` + LTO fileset + `prelink`, and `payload.img`).

UEFI firmware (`SILICIUM_UEFI.fd`), `package/*.efi`, device tree (`hardware.dtb`), and final `boot.img` assembly are built locally on Linux/WSL2 and combined via:

```bash
./unixnu bootimg --uefi ../uefi-sheng --ramdisk path/to/payload.img
```

## Setup

Set repository secret `UNIXNU_UNIQUE_CHIP_ID` (8 hex digits), then run the **Build Sheng iPadOS macOS Artifacts** workflow via `workflow_dispatch`.

After downloading the artifact, keep `data.dbr` locally and delete the run/artifacts if desired since artifacts carry the device chip ID.
