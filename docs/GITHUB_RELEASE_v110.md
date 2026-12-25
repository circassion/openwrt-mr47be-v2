# MERCUSYS MR47BE V2 BE9300 Tri-Band Wi-Fi 7 Router - OpenWrt (Snapshots) 7.3.11

**v110** - Linux kernel **7.3.11** port (owrt73 qualcommbe tabanı) for Mercusys MR47BE v2. Prebuilt images attached.

Target: `qualcommbe/ipq53xx` (`mercusys,mr47be-v2`) - Kernel **7.3.11** - OpenWrt snapshot (testing kernel)

## On-device verification (SSH, 2026-12-25)

Verified on device after sysupgrade to this image:

- `uname -r` = `7.3.11`
- WAN up (`wan@eth0` got DHCP), LAN1/LAN2/LAN3 up (DSA)
- Wi-Fi 2.4/5/6 GHz enabled and MLO connected (user report)
- LuCI standard menus present (Vantage removed from this build; bootstrap/luci-light modules included)

Not fully verified in this report: long-duration stability, PPPoE session in production, USB/peripheral matrix beyond reported 5G USB 2.5G link test.

## Images

| Asset | SHA-256 |
|---|---|
| `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-squashfs-sysupgrade.bin` | `edb7f8330db4d9645e907c4e596f8f5df321d5b49e0cf939b5b2c37b849d7562` |
| `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-squashfs-factory.ubi` | `712c4a9c292cc8983b24dfe13957a1918e5d9fdae6b56d480e91ee94db83a5dc` |
| `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs.itb` | `6f8c5883a45a14a2ece24fcf0c38d76c68105f4323711d4f181e379e86a4566d` |
| `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-uImage.itb` | `6701648932d70279900bad3560e13a2f962b71c74c89eb1a1d737dbfff6e5f6a` |
| `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-transition.bin` | `3bf9c23cd9204e26d06d902bf5cdeb837e82e823a62807e66ff0dd68bfd5dca4` |
| `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2.manifest` | (attached) |
| `sha256sums` | (attached) |

Already on OpenWrt: use `...-squashfs-sysupgrade.bin`.
Stock firmware (MR47BE v2): use `...-transition.bin` from stock WebUI, then wait for reboot.

## What changed

- Kernel moved to **7.3.11** (owrt73 qualcommbe base, testing kernel).
- Ported MR47BE v2 device support to 7.3.11 (DTS/image/base-files/QCA8386 DSA + WiFi/boot fixes).
- Fixed WiFi bringup crash seen on first 7.3.11 test (`q6wcss` userpd crash / `-5/-110`): adapted wcss-sec userpd bootargs (SMEM) + tzlog handling for the 7.3.11 `qcom_pas` driver; `mdt_loader` gained `qcom_mdt_get_file_size()` needed by bootargs preparation.
- Standard LuCI selected (`luci-light` + admin/network/status/system/firewall + bootstrap). Vantage theme/app not included in this build.
- `kmod-nf-conntrack-netlink` and `kmod-nft-tproxy` kept enabled.

## Patches / porting notes (important)

Base: owrt73 qualcommbe 7.3.11 patch set + MR47BE-specific patches carried forward.

Applied/ported for 7.3.11:
- `2008` qcom_scm IPQ5332 PAS metadata V2/size handling (adapted to 7.3.11 API)
- `2090` mdt_loader: pass split `.mdt` verbatim for IPQ5332
- `2091` qcom_scm: PAS auth_and_reset failure logging
- `2012` IPQ5332 q6 bringup DTS nodes (context-adjusted)
- wcss-sec userpd bootargs/tzlog adapted manually for 7.3.11 `qcom_pas` driver (fix for observed userpd crash)
- `0463` tag_qca rx-VLAN hunk context-adjusted for 7.3.11

Dropped/left out in this build (7.3.11 context mismatch; needs clean re-port before enabling):
- `0372/0378` PPE/EDMA
- `0374/0379` EDMA tx queue/IRQ spread
- `2094` original 6.18 patch form (replaced by manual 7.3.11 adaptation above)
- `2030` duplicate qpic_nand/qpic_bam DTS nodes (already present in 7.3.11)

Known limitation: some of the above manual source fixes were applied in the build tree; a clean rebuild requires patch-file cleanup for 0463/2008-style context drift.

## Transition image note

The stock-WebUI transition image is a template+UBI package. The UBI must be inserted at the template's actual `UBI#` offset (do not hardcode an offset). The attached transition was rebuilt from the new factory.ubi using the template's detected `UBI#` offset.

## Release line

- **v26** - first release attempt; AmneziaWG kernel module source could not be fetched, so image was incomplete.
- **v27** - corrected build; SQM, UPnP, WoL packages actually in image.
- **v100** - kernel 6.18.66, WAN/PPPoE stability and power-LED fixes.
- **v101** - LuCI 255 dBm display fix.
- **v108** - 6.18.67, real MLO/MLD, regulatory/TX power fixes.
- **v109** - 6.18.71, LuCI Vantage 1.4.1.
- **v110** - this tag: **7.3.11 kernel port** (WiFi/LAN/WAN verified on device; transition image offset fixed).
