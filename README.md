# OpenWrt Support Status for RTL8198D / RTL9607C

Last updated: 2026-12-01
(This document is written and maintained by Claude (Anthropic))

A status tracker for RTL8198D/RTL9607C (`rtl960x` subtarget) support progress in upstream `openwrt/openwrt`.

> **Note:** A web search for `openwrt rtl8198d` may turn up an unrelated, incomplete personal fork near the top of the results. That fork has no bearing on the upstream merge effort described here. This document covers only the status of the upstream `openwrt/openwrt` repository.

## Summary (as of 2026-12-01)

**The `rtl960x` subtarget has been formally merged into upstream main, and several real-world devices with basic Ethernet (GMAC) and built-in switch (DSA) support are now supported.** As of autumn 2025 the subtarget addition was still a pending pull request, but through 2026 the GMAC driver and DSA switch driver were merged in sequence, and support for commercial RTL8198D-based routers was also brought upstream.

## Merged milestones

| Date | Commit | Description |
|---|---|---|
| 2025-09-29 | [`fa3c90c8`](https://github.com/openwrt/openwrt/commit/fa3c90c8) ([PR #20064](https://github.com/openwrt/openwrt/pull/20064)) | New `rtl960x` subtarget added (covers both RTL9607C/RTL8198D). Enables basic drivers for I2C, thermal, internal MDIO, PCIe, CPU-facing NIC, GPIO, SPI-NAND, etc. At this point, initramfs boot only |
| 2026-08-03 | [`1a77cc5e`](https://github.com/openwrt/openwrt/commit/1a77cc5e) ([PR #24737](https://github.com/openwrt/openwrt/pull/24737)) | `rtl960x_gmac` Ethernet (GMAC) driver added |
| 2026-10-08 | [`625b7862`](https://github.com/openwrt/openwrt/commit/625b7862) ([PR #24554](https://github.com/openwrt/openwrt/pull/24554)) | `rtl960x_dsa` built-in switch DSA driver added (bridge/STP/VLAN offload, FDB operations, etc.) |
| 2026-10-22 | [`1b857f4d`](https://github.com/openwrt/openwrt/commit/1b857f4d) | Support added for the **Buffalo WSR-1500AX2S** (RTL8198D-based, sysupgrade supported) |
| 2026-11-14 | [`16fc3666`](https://github.com/openwrt/openwrt/commit/16fc3666) | Support added for the **Eltex RG-5520G** (RTL8198D-based) |
| 2026-11-17 onward | Ongoing | Continued improvements to the DSA driver (switching MDIO bus style, adding a tag module for RTL9607C, bridge port flags, MTU support, etc.) |

Also already merged: PCIe controller/PHY support (`779c6d37`, `bb00e9f0`, and others), RTL9607C table-access registers (`07a2f397`), and SPI-NAND ECC support.

## Devices currently supported under the `rtl960x` subtarget

As of `target/linux/realtek/image/rtl960x.mk`, three devices:

| Device | SoC | Category | Notes |
|---|---|---|---|
| BT-PON BT-G711AX | RTL9607C | XPON ONT | The original bring-up device |
| **Buffalo WSR-1500AX2S** | **RTL8198D** | Wireless router | Ethernet working on all 4 ports (3 LAN + 1 WAN), sysupgrade supported. Wi-Fi (RTL8192FE/RTL8852AE) not yet supported |
| **Eltex RG-5520G** | **RTL8198D** | Wireless router (Wi-Fi 6, 2.5G WAN) | Ethernet working on all 4 LAN ports. Wi-Fi, 2.5G WAN (SerDes), and LEDs not yet supported. Dual boot slots supported |

All three are built with `CONFIG_RTL960X=y`, `CONFIG_NET_RTL960X_GMAC=y`, and `CONFIG_NET_DSA_RTL960X=y` enabled in Kconfig (i.e. both GMAC and DSA are selectable and actually in use).

## Known limitations / not yet supported

- Only the two RTL8198D-based devices above are currently supported upstream; board support (device tree, etc.) for other vendors/models must be added separately.
- Wi-Fi drivers are not supported on either device.
- The DSA switch driver is still under active improvement (VLAN, MDIO, and tagging-related fixes continue to land).

## References

- [PR #20064 — realtek: add a new subtarget rtl9607c/rtl8198d with basic support](https://github.com/openwrt/openwrt/pull/20064) (merged)
- [PR #24737 — realtek: add rtl960x Ethernet (GMAC) driver](https://github.com/openwrt/openwrt/pull/24737) (merged)
- [PR #24554 — realtek: add rtl960x DSA switch driver](https://github.com/openwrt/openwrt/pull/24554) (merged)
- [PR #25136 — realtek: soc: add support for RTL9607C Tables](https://github.com/openwrt/openwrt/pull/25136) (merged)
- [Support for RTL9607C / RTL8198D Realtek SoC — OpenWrt Forum](https://forum.openwrt.org/t/support-for-rtl9607c-rtl8198d-realtek-soc/240741)
- [Elecom WRC-X1800GS2 — OpenWrt Forum](https://forum.openwrt.org/t/elecom-wrc-x1800gs2/233687)
