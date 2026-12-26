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
