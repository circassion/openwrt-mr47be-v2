# OpenWrt port for the Mercusys MR47BE V2 (work in progress)

> **Status: experimental. Nothing here has been flashed. All tests were done by TFTP-booting an
> initramfs image (the LuCI banner shows "System running in recovery (initramfs) mode").**
> Do not flash anything from this repository to a device you care about.

> > **Update (v110):** the port is no longer initramfs-only. NAND install via the
> stock-WebUI transition image and `sysupgrade` are verified on hardware
> (kernel 6.18.x and 7.3.11); WAN/LAN now use qca8386 DSA. The bring-up notes
> below are kept as the original hardware audit / history.

Device: Mercusys MR47BE V2 ("BE9300 Tri-Band Wi-Fi 7 Router", product_ver 2.0.0).
Target: OpenWrt `qualcommbe/ipq53xx`, Linux 6.18.x (tests run on 6.18.39/44/52/53/54/55/56 build output).

## What works / what does not (test MR47BE_XXX)

| Area | State | Evidence |
|---|---|---|
| Boot via TFTP initramfs, UART console | works | UART logs |
| 5 GHz + 6 GHz (PCIe radio) | **works**  | LuCI screenshot, UART |
| 2.4 GHz (on-SoC Q6 / ath12k AHB) | **works** | UART  |


### 2.4 GHz progress
* Q6 rootPD / PAS `-22` is fixed by passing the whole `.mdt` as metadata (idea from
  [perceival/openwrt-flint3#93](https://github.com/perceival/openwrt-flint3/issues/93)); rootPD and userPD come up, QMI connects.
* The stock board data is `bdwlan.b12` (63488 B). Sending a 131080 B blob as "board data" crashed the Q6
  (that blob was calibration data, not board data). With the stock board file the board download completes.
* Current blocker: the calibration data (131072 B) is sent as a single 64-byte segment (`seg 0 len 64 end 1`),
  followed by a Q6 crash. Stock sends the full `caldata.bin` (131072 B).

### Ethernet
* The kernel reports a QCA8386-family (MHT) switch (`qca8386 ... detected QCA8386 (id 0x17)`), four QCA808x PHYs on MDIO 1-4.
* * Stock firmware attaches **both** PPE MACs to the switch (`dp1: Switch attached to macid 2`, `dp2: ... macid 1`)
  and uses `switch_cpu_bmp=0x21, lan_bmp=0x1c, wan_bmp=0x2`.
* The current DTS uses the **qca8386 DSA** driver: `switch@10` (id 0x17), CPU
  port@0 is a 2500base-x fixed-link to PPE port1 (`eth0`). WAN is switch port@1
  (`wan@eth0`, PHY1); LAN1/2/3 are ports@4/@3/@2 (PHY4/3/2). **WAN is no longer
  wired directly to a PHY.** The current DSA setup uses PPE port1 only; port2
  (`eth1`) is available (stock uses both).

## Hardware (verified from photos and UART logs)

| Component | Detail | Evidence |
|---|---|---|
| SoC | Qualcomm **IPQ5322** (4x Cortex-A53, up to 1.1 GHz) | die marking `IPQ5322 003 FK5134HJ`; stock kernel prints `CPU: IPQ5322, SoC Version: 1.1`. The string `IPQ5332LA` in the boot log is only the SBL image variant name. |
| DRAM | Samsung K4A8G165WC-BCTD, 1 GiB DDR4 | photo, kernel `Memory: ...1048576K` |
| Flash | Winbond W25N01GWZEIG, 128 MiB SPI-NAND (17 MTD partitions in stock) | photo, UART |
| 5/6 GHz radio | marking `Qualcomm QCN6274`, PCI ID 17cb:1109; ath12k binds it as `qcn9274 hw2.0` | photo, UART |
| 2.4 GHz radio | on-SoC Q6 (ath12k AHB, board-id 0x12); stock firmware `WLAN.WBE.1.1-03321` (build 2025-09-30) | UART |
| Ethernet | QCA8386-family (MHT) switch + 4x QCA8084 2.5G PHYs | UART (kernel + stock ssdk) |
| Secure boot | Off (`Secure Boot: Off`), unsigned RAM boot accepted | stock UART |
| UART | 4-pin J1, 115200 8N1 | photo, UART |

Note: LuCI / vendor drivers label the PCIe radio "QCN6224/9224/9274"; that is a generic driver string,
the chip marking is QCN6274.

## Boot (RAM only)

```
setenv serverip 192.168.1.100
setenv ipaddr 192.168.1.1
tftpboot 0x46000000 openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs-uImage.itb
bootm 0x46000000
```

## Not included
Vendor binaries (stock firmware, board data, calibration/ART dumps) and device identifiers are not published.
Hashes and sizes of the files used are listed in the repository root.

## Credits
- perceival/openwrt-flint3 (issue #93 and the Flint 3 tree), JiaY-shi's IPQ5332 work.
- [OpenWrt](https://openwrt.org) (qualcommbe/ipq53xx target)
- https://github.com/perceival/openwrt-flint3
- https://github.com/luckkyboy/SBE1V1K
- https://github.com/VIKINGYFY/OpenWRT-CI
- https://github.com/kwrum1/ebpf-honk-ImmortalWRT-CI
- https://github.com/anothaDev/luci-theme-vantage
- Mercusys MR47BE V2 GPL source
- D-Link M95A1 GPL source (Openwrt Kernel 5.4)(IPQ5332+QCA8386+QCA8081+QCA6274)
- Community IPQ53xx OpenWrt work (Perceival / GL iNet)
- Hardware teardown & reverse-engineering analysis
- https://github.com/morluto/rea reverse-engineering analysis
- ACWIFI.NET - TP-LINK 7DR6560 teardown https://www.acwifi.net/26503.html
