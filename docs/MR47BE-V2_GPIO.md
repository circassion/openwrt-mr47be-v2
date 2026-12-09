# Mercusys MR47BE v2 — GPIO map

Board: **Mercusys MR47BE v2** (BE9300, Wi-Fi 7)
SoC: **Qualcomm IPQ5332** + integrated **QCA8084** 4-port 2.5G switch-PHY
Source of truth: `target/linux/qualcommbe/dts/ipq5332-mr47be-v2.dts`
All numbers below are **TLMM (SoC) GPIO numbers**, not header pin numbers.

There is no GPIO header on this board. Every pin listed here is already
claimed by a device tree consumer; nothing is free for user use.

---

## 1. Pins in use

| GPIO | Direction | Function | Consumer in DTS | Notes |
|---|---|---|---|---|
| 8, 9, 10, 11 | I/O | SPI NAND data (4-bit) | `qspi_nand_pins` | boot storage |
| 12 | out | SPI NAND chip select | `qspi_cs` | |
| 13 | out | SPI NAND clock | `qspi_clk` | |
| 16 | out | QCA8084 reset, active-low | `mdio { reset-gpios }` | assert 100 ms / deassert 100 ms |
| 25 | out | MDIO0 clock (MDC0) | `mdio0_pins` | |
| 26 | I/O | MDIO0 data | `mdio0_pins` | pull-up |
| 27 | out | MDIO1 clock (MDC1) | `mdio1_pins` | |
| 28 | I/O | MDIO1 data | `mdio1_pins` | pull-up |
| 30 | in | Reset button, active-low | `gpio-keys` → `KEY_RESTART` | 8 mA, pull-up |
| 31 | out | WAN LED, active-high | `gpio-leds` → `wan` | see §2 |
| 32 | out | LAN3 LED, active-high | `gpio-leds` → `lan3` | see §2 |
| 33 | out | Power LED, green | `gpio-leds` → `sys_green` | see §2 |
| 34 | out | Power LED, orange | `gpio-leds` → `sys_orange` | see §2 |
| 46 | in | PCIe1 CLKREQ# | `pcie1_default` | 5/6 GHz module |
| 47 | out | PCIe1 PERST#, active-low | `perst-gpios` | Wi-Fi module reset |
| 48 | in | PCIe1 WAKE# | `wake-gpios` | |

**Total: 19 GPIOs** — 6 SPI NAND, 4 MDIO, 4 LED, 1 switch-PHY reset (GPIO16),
1 button, 3 PCIe sideband.

---

## 2. LEDs

| LED class name | GPIO | Default state | Meaning |
|---|---|---|---|
| `wan` | 31 | off | WAN port link/activity |
| `lan3` | 32 | **on** | LAN port link/activity |
| `sys_green` | 33 | on | internet reachable |
| `sys_orange` | 34 | on (DTS), off at runtime | internet unreachable |

### Power LED

Driven by `/usr/sbin/mr47be_ledd` (service `/etc/init.d/mr47be_led`):

* green on, orange off — a default route exists **and** `1.1.1.1` or `8.8.8.8`
  answers ICMP;
* orange on, green off — no route, or two consecutive probe failures
  (about 10 s) so a single lost packet does not toggle the LED.

`sys_orange` is `default-state = "on"` in the DTS only because the bootloader
leaves both power LEDs lit; the service switches it off as soon as the network
check succeeds.

### Port LEDs

There is **one working port LED pin per direction** on this board: GPIO31 for
WAN and GPIO32 for the LAN side. They are driven by `mr47be_ledd`, because the
netdev trigger cannot give per-port state (the DSA driver is not enabled).

Only one LAN LED is physically present: it sits next to LAN3, but it lights for
**any** LAN port that has a cable in it (LAN1, LAN2 or LAN3) and blinks while
that port carries traffic. It is not a per-port indicator. LAN1 and LAN2 have no
LED pin of their own; GPIO24 and GPIO39 are not driven at all (see §6).

`/etc/mr47be_led.map` maps panel LEDs to PHYs:

```
<mdio-address> <led-name> <phy-led-index>
```

Shipped content:

```
1 wan 1
4 lan3 1
3 lan3 1
2 lan3 1
```

Behaviour:

* an LED mapped to several PHYs is **on if any of them has link**;
* traffic on a linked port makes it blink (120 ms off pulse);
* if none of the mapped PHYs can be read, the LED is left untouched instead of
  being forced off.

Change the map at runtime, no rebuild needed:

```
mr47be_ledd map lan3 4
/etc/init.d/mr47be_led restart
mr47be_ledd status
```

### Port LED behaviour

GPIO31 and GPIO32 are both driven whenever their PHY reports link. On the LAN
side all three ports share the one LED, as described above.

---

## 3. MDIO and switch-PHY addressing

Bus: `90000.mdio-1`. Port number equals PHY MDIO address.

| MDIO address | Port | Interface netdev |
|---|---|---|
| 1 | WAN | `wan` |
| 2 | LAN3 | part of `lan` |
| 3 | LAN2 | part of `lan` |
| 4 | LAN1 | part of `lan` |

The QCA8084 is not a separate chip: it is embedded in the IPQ5332 package and
reached over the internal MDIO bus. Reset is GPIO16; there is no QCA8386
discrete switch on this board.

---

## 4. PCIe (Wi-Fi)

`&pcie1` carries a **QCN6274** (MAC0 = 5 GHz, MAC1 = 6 GHz),
`qcom,ath12k-board-id = <4121>`.
The 2.4 GHz radio is on the SoC itself.

Sideband pins: GPIO46 CLKREQ#, GPIO47 PERST#, GPIO48 WAKE#.

---

## 5. UART

Console on **GPIO18/19**, 115200 8N1, 3.3 V TTL.
U-Boot TFTP: load the initramfs image at `0x46000000` (`0x44000000` collides).

---

## 6. Pins referenced but not driven

| GPIO | State |
|---|---|
| 24 | not used — no LED, no button node |
| 29 | not used (the reset button is GPIO30, not GPIO29) |
| 39 | not used — appears only in a comment inherited from the vendor DTS |
| 43, 45 | not used — listed in an old vendor reset array, the driver uses only GPIO16 |

Do not add these pins as `gpio-leds` outputs. They were part of a vendor
reference design for a different board; driving them here has no defined
function and, in the case of the reset-related pins, can keep a PHY in reset.

---

## 7. Verifying on a running device

```sh
# every claimed pin and its consumer (debugfs is not mounted by default)
mount -t debugfs none /sys/kernel/debug
cat /sys/kernel/debug/gpio

# LED class devices
ls /sys/class/leds
for l in /sys/class/leds/*; do echo "$(basename $l) = $(cat $l/brightness)"; done

# PHY link bits (BMCR bit 2)
for p in 1 2 3 4; do echo "phy$p $(mdio 90000.mdio-1 phy $p raw 1)"; done

# port LED service
mr47be_ledd status
/etc/init.d/mr47be_led status
```

Expected on a board with a cable in WAN and in any LAN port:
`sys_green 1`, `sys_orange 0`, `wan 1`, `lan3 1`, and `ledd status` showing
`link=1` for the connected ports. Sample from a real unit:

```
map (/etc/mr47be_led.map):
  phy1 -> wan (gpio) + phy1_led1 (phy) : link=1 tx=4311 gpio_b=1
  phy4 -> lan3 (gpio) + phy4_led1 (phy) : link=1 tx=275 gpio_b=1
  phy3 -> lan3 (gpio) + phy3_led1 (phy) : link=1 tx=9  gpio_b=1
  phy2 -> lan3 (gpio) + phy2_led1 (phy) : link=0 tx=0  gpio_b=1
```

The last line shows the "any port has link" rule: `phy2` is down, but `lan3`
stays lit because `phy3`/`phy4` are up.

---

*This map describes a community port. The device is not upstream in OpenWrt;
values were taken from the working device tree and verified on hardware.
