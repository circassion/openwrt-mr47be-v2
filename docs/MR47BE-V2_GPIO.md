# Mercusys MR47BE v2 — GPIO / MDIO / hardware map

Board: **Mercusys MR47BE v2** (BE9300, Wi-Fi 7)
SoC: **Qualcomm IPQ5322** (IPQ5332 / Miami family, 4× Cortex-A53, aarch64)
Wi-Fi: on-SoC 2.4 GHz (AHB) + **QCN6274** 5/6 GHz (PCIe, dual-MAC)
Ethernet: **QCA8386 switch core (id 0x17) + four QCA8084 2.5G PHYs**, qca8386 DSA

This map reflects the current device tree
(`target/linux/qualcommbe/dts/ipq5332-mr47be-v2.dts`) and the qca8386 DSA path
(v110 / kernel 7.3.11, and the 6.18 column). It supersedes the earlier
"DSA disabled / single LAN LED" revision of this file.

## 1. Pins in use

| GPIO | Dir | Function | Consumer in DTS | Notes |
|---|---|---|---|---|
| 8–11 | I/O | SPI-NAND data (4-bit) | `qspi_data` | boot storage |
| 12 | out | SPI-NAND chip select | `qspi_cs` | |
| 13 | out | SPI-NAND clock | `qspi_clock` | |
| 18 / 19 | I/O | UART0 TX / RX | `blsp1_uart0` (`serial_0_pins`) | console, 115200 8N1 |
| 27 | out | MDIO1 clock (MDC1) | `mdio1_pins` | active MDIO bus |
| 28 | I/O | MDIO1 data | `mdio1_pins` | pull-up |
| 25 / 26 | — | MDIO0 (MDC0 / data) | *not selected* | present in SoC; current DTS uses MDIO1 only — reserved |
| 30 | in | Reset button, active-low | `gpio-keys` → `KEY_RESTART` | pull-up, debounce 60 ms |
| 31 | out | WAN LED, green | `gpio-leds` → `led-wan` | netdev trigger `wan` |
| 32 | out | LAN1 LED, green | `gpio-leds` → `led-lan-1` | netdev trigger `lan1` |
| 39 | out | LAN2 LED, green | `gpio-leds` → `led-lan-2` | netdev trigger `lan2` |
| 24 | out | LAN3 LED, green | `gpio-leds` → `led-lan-3` | netdev trigger `lan3` |
| 33 | out | Power LED, green | `led_status_green` | `led-running` |
| 34 | out | Power LED, orange/red | `led_status_red` | `led-boot`/`failsafe`/`upgrade`, default on |
| 46 | in | PCIe1 CLKREQ# | `pcie1_default` | 5/6 GHz module |
| 47 | out | PCIe1 PERST#, active-low | `perst-gpios` | Wi-Fi module reset |
| 48 | in | PCIe1 WAKE# | `wake-gpios` | |
| 16 | — | QCA8084 package reset (earlier revisions) | *not claimed by current DTS* | was assert/deassert ~100 ms; treat as reserved, do not drive |

> Do not repurpose the NAND (8–13), UART (18/19), MDIO (27/28) or PCIe
> (46–48) pins. Writing to the NAND pins crashes the system.

## 2. LEDs

* **Power** (`sys_green` 33 / `sys_orange` 34) is driven by `mr47be_ledd`
  (`/etc/init.d/mr47be_led`): internet reachable → green on / orange off;
  no route or repeated probe failure → orange on / green off. The bootloader
  leaves both lit, so the DTS sets orange `default-state = "on"` and the
  service clears it once the network check succeeds.
* **Port LEDs** follow link via the netdev trigger on the DSA netdevs:
  `wan` (31), `lan1` (32), `lan2` (39), `lan3` (24).

> The previous revision of this file claimed only one LAN LED existed and that
> GPIO24/39 were not driven. The current DTS drives three per-port LAN LEDs
> (32/39/24); that older claim is superseded.

## 3. MDIO and switch addressing

Bus: `90000.mdio` (`mdio@90000`, `qcom,ipq4019-mdio`), MDIO1 pins (27/28).
PHY compatible: `ethernet-phy-id004d.d180` (QCA8084 family).

| MDIO addr | Device | Switch port | Label / netdev |
|---|---|---|---|
| 1 | `qca8386_phy1` | port@1 | `wan` |
| 2 | `qca8386_phy2` | port@2 | `lan3` |
| 3 | `qca8386_phy3` | port@3 | `lan2` |
| 4 | `qca8386_phy4` | port@4 | `lan1` |
| 0x10 | `switch@10` (`qcom,qca8386`, id 0x17) | port@0 = CPU | → `eth0` (PPE port1) |

* CPU port (switch port@0) is a **2500base-x fixed-link** (2500/full/pause) to
  PPE port1 (`eth0`, `pcs0_ch0`). PPE port2 (`eth1`, `pcs1_ch0`) is also
  2500base-x fixed-link and available; stock attaches both PPE MACs to the
  switch (`switch_cpu_bmp=0x21`), the current DSA setup uses port1 only.
* The switch must be in **switch mode**, not bypass. `WORK_MODE` register
  `0x90f030`: `0x20` = bypass, `0x10` = switch. The qca8386 DSA driver sets
  this; verify with the patched `mdio` tool:


* MAC addresses come from the **`tp_data` UBI volume** (the ART MAC area at
  `0x0` is blank on this unit). Calibration is still read from ART.

## 4. NAND and partitions

Winbond **W25N01GW** 128 MiB SPI-NAND, 2048-byte pages, `nand-ecc-strength = <4>`,
step 512, QPIC @ 24 MHz. 17 fixed partitions:

| Label | Offset | Size | Attr |
|---|---|---|---|
| 0:sbl1 | 0x000000 | 0x180000 | ro |
| 0:mibib | 0x180000 | 0x100000 | ro |
| 0:bootconfig | 0x280000 | 0x80000 | ro |
| 0:bootconfig1 | 0x300000 | 0x80000 | ro |
| 0:qsee | 0x380000 | 0x240000 | ro |
| 0:devcfg | 0x5c0000 | 0x80000 | ro |
| 0:tme | 0x640000 | 0x80000 | ro |
| 0:cdt | 0x6c0000 | 0x80000 | ro |
| 0:appsblenv | 0x740000 | 0x80000 | **rw** (U-Boot env, `tp_boot_idx`) |
| 0:appsbl | 0x7c0000 | 0x140000 | ro (U-Boot) |
| 0:art | 0x900000 | 0x200000 | ro (calibration) |
| secure-binary | 0xb00000 | 0x80000 | ro |
| rootfs | 0xb80000 | 0x34c0000 | rw (A) |
| rootfs_1 | 0x4040000 | 0x34c0000 | rw (B) |
| tp_data | 0x7500000 | 0xa00000 | ro (MAC / factory data) |
| data | 0x7f00000 | 0x80000 | rw |
| reserved_data | 0x7f80000 | 0x80000 | rw |

A/B layout: OpenWrt lands in `rootfs_1` (B) via the transition image; stock
stays in the other slot. `fw_setenv tp_boot_idx 0` boots stock again.

## 5. UART and boot

* Console: 4-pin **J1** (top side), `NC – GND – RX – TX`, **115200 8N1**, 3.3 V TTL.
  Never connect the adapter VCC; never use RS-232 levels.
* `Secure Boot: Off` → unsigned FIT accepted. FIT config **`config@mi01.6`**.
* TFTP RAM boot: load at **`0x46000000`** (`0x44000000` collides with the kernel
  load address):
setenv serverip 192.168.1.10
  setenv ipaddr 192.168.1.1
  tftpboot 0x46000000 openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs-uImage.itb
  bootm 0x46000000#config@mi01.6


* NAND boot args append: `ubi.block=0,ubi_rootfs root=/dev/ubiblock0_1 rootwait`.

## 6. Wi-Fi

* `wifi0`: on-SoC 2.4 GHz AHB, `qcom,board-id = <0x12>`, WSI controller.
* `wifi1`: PCIe `17cb:1109` (QCN6274 / QCN9274 family), `qcom,board-id = <0x1019>`,
  `qcom,num-radios = <2>` → one phy with two MACs (`phy1.0-ap0` = 5 GHz,
  `phy1.1-ap0` = 6 GHz). WSI graph + `mlo-global-mem` (`mlo_mem`).
* Calibration: hotplug `12-ath12k-caldata` extracts it from ART at boot.
  Board data / firmware are device-specific and not redistributed.

## 7. Changelog vs the previous revision of this file

* DSA is **enabled** (qca8386, `wan`/`lan1`/`lan2`/`lan3`); removed the
  "DSA not required / not enabled" text.
* Three per-port LAN LEDs (32/39/24) are driven; removed "only one LAN LED,
  GPIO24/39 not driven".
* Active MDIO bus is MDIO1 (27/28); MDIO0 (25/26) marked reserved.
* GPIO16 no longer claimed by the DTS → marked reserved (historical package
  reset, ~100 ms). Verify on hardware before repurposing.
* Added the full 17-partition map, switch port↔PHY↔netdev table, and the
  current Wi-Fi board-id (0x1019).

