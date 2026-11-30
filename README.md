# OpenWrt support for MikroTik SXT Lite2 r2

This repository contains a local device-support patch for the NAND-equipped MikroTik RBSXT2nDr2 (SXT Lite2 r2). The patch targets OpenWrt `v24.10.5` at commit `4f7e6e554be2aef6a55be36f9f954d56705eb2ee`.

## Apply

In a clean OpenWrt checkout at `v24.10.5`, run the following commands. Replace the path with the location of the downloaded patch.

```sh
git apply --check /path/to/openwrt-v24.10.5-sxt2ndr2.patch
git apply /path/to/openwrt-v24.10.5-sxt2ndr2.patch
```

Select `ath79` → `mikrotik` → `MikroTik RouterBOARD SXT 2nD r2 (SXT Lite2)` before building. The profile ID is `mikrotik,routerboard-sxt-2nd-r2`. The SXT Lite5 and NOR-only SXT2nDr3 are different devices.

## Validation status

- Patch application, OpenWrt checkpatch, shell syntax, DTS compilation and profile selection passed locally. DTS compilation produced the same AR9344 PCIe interrupt-map warning as baseline Lite5.
- An earlier experimental build using the Lite5 identity with corrected RouterBoot geometry booted via TFTP and from NAND. The device-specific firmware still needs to be built and tested.
- Start with TFTP initramfs. Check the reported board ID, RouterBoot partition flags, NAND and UBI, Ethernet, WLAN calibration and MAC, and image acceptance with `sysupgrade -T`. Test NAND installation and repeat upgrade separately.
- For an experimental installation that reports the Lite5 identity, verify that the new image is rejected. Test migration separately through the Lite2 initramfs. Keep the SPI NOR and NAND booter read-only during testing.
