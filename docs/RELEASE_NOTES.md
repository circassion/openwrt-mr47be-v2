# Mercusys MR47BE V2 — Release Notes

**Device:** Mercusys MR47BE V2 (BE9300) — Qualcomm IPQ5332, dual-band + 6 GHz Wi-Fi 7 (QCN6274), 2.5 GbE ×4
**Target:** `qualcommbe/ipq53xx` — device profile `mercusys_mr47be-v2`

---

## 0. v105 in one paragraph

v105 is the current OpenWrt-column image. Its headline change is that switching
the WAN protocol in LuCI (**DHCP ↔ PPPoE**) now takes effect within seconds and
needs **no reboot**: the WAN MAC is written once at boot into
`/etc/mr47be-wan.mac` instead of being re-applied by netifd on every interface
"up". The MAC value itself is unchanged and survives `sysupgrade`. LED handling
was trimmed to what this board actually has — two power LEDs, a WAN link LED
and one LAN link LED — and the stale entries for pins that are not LED outputs
were removed.
Measured on hardware: 5× DHCP → PPPoE → DHCP without a reboot, WAN transmitting
on every cycle, ICMP ~27 ms. Earlier releases (v100 – v102) are described below.

---

## 1. About this release

This release is a complete, from-scratch port of the Mercusys MR47BE V2 to modern
OpenWrt-family firmware, including the Qualcomm PPE (IPQ5332) networking stack,
the QCA8386-family (MHT) Ethernet switch with four QCA8084 2.5G PHYs, the QCN6274
Wi-Fi 7 radios and the device tree for the retail board.

Two independent build columns are maintained for this device:

| | **OpenWrt column** | **ImmortalWRT column** |
|---|---|---|
| Base tree | OpenWrt master | `VIKINGYFY/immortalwrt`, branch `owrt` |
| Kernel | 6.18.66 | 6.18.60 |
| Release tag | `v105` (`v100` – `v102` images remain valid) | `v37` (and later tags) |
| Character | Closest possible match to upstream master | Newer PPE driver series, more packages, more device support |
| LuCI | `luci` (master) | `luci` (master) |

Both columns ship the **same MR47BE hardware port** (device tree, board scripts,
Ethernet bring-up, Wi-Fi calibration and defaults). They are separate products
with separate version tags; they are not interchangeable and are never mixed
in a single image.

---

## 2. What works

| ✔ | Function | Notes |
|---|---|---|
| ✅ |  WAN (DHCP client, Internet) | 2.5 GbE, DSA port wan@eth0 (switch port 1, QCA8084 PHY1) | 
| ✅ | LAN 1/2/3 | 2.5 GbE copper, DSA lan1/lan2/lan3 (switch ports 4/3/2) |
| ✅ | LuCI web UI | `http://192.168.1.1` (LAN) |
| ✅ | SSH | dropbear, key/password |
| ✅ | Wi-Fi 6 GHz | QCN6274, up to 2401.9 Mbit/s measured |
| ✅ | Wi-Fi 5 GHz | QCN6274 |
| ⚠️ | Wi-Fi 2.4 GHz | radio present, firmware load blocked by the SoC security zone (see §7) |
| ✅ | LED / button handling | `etc/board.d/01_leds`, board.json generation |
| ✅ | Stock recovery path | stock firmware is never erased |

---

## 3. How Ethernet actually works on this board (important)

The MR47BE Ethernet is a **QCA8386 switch core (id 0x17) + four QCA8084 2.5G
PHYs** behind a 2.5G SerDes CPU port. The switch must be in *switch mode* (not
bypass) or the ports stay silent — the most common source of "the image boots
but there is no Internet" reports.

### Current path — qca8386 DSA (v110 / kernel 7.3.11, current 6.18 DTS)

The current device tree describes the switch as a DSA device and the **qca8386
DSA driver** does the bring-up in-kernel (no userland flip needed):

* `switch@10` (`qcom,qca8386`, id 0x17) on `90000.mdio`, PHYs at MDIO 1–4
  (`ethernet-phy-id004d.d180`).
* CPU port `port@0` is a **2500base-x fixed-link** (2500/full/pause) to PPE
  port1 (`eth0`, `pcs0_ch0`). PPE port2 (`eth1`) is also 2500base-x and
  available; the current DSA setup uses port1 only (stock attaches both).
* User ports are DSA netdevs: **`wan`** (port@1, PHY1), **`lan3`** (port@2,
  PHY2), **`lan2`** (port@3, PHY3), **`lan1`** (port@4, PHY4). `wan` is
  `wan@eth0`; `lan1–3` are bridged into `br-lan`.
* The driver puts the switch in switch mode (`WORK_MODE` `0x90f030` = `0x10`),
  programs the CPU port and initialises the sibling EPHYs so every front-panel
  jack decodes symbols. Per-port CPU RX VLANs (VID 4081–4084) feed PPE RSS
  (`rx_vlan_rss` module param; set 0 for software 802.1Q VLANs).

WAN is **not** wired directly to a PHY any more — it is switch port@1.

### Switch mode vs bypass (debugging background)

The QCA8084 ("Manhattan") package can run as a plain PHY (bypass, `WORK_MODE`
`0x20`) or as a switch (`0x10`). Only in switch mode does the SerDes/PCS pair
bridge the IPQ5332 MACs to the copper PHYs. In bypass mode frames leave the MAC
but are never delivered:

* `ip -s link show wan` → **RX packets = 0** while TX keeps counting,
* `udhcpc: broadcasting discover` with **no OFFER**,
* `ifstatus wan` → `up:false, pending:true`.

Verify the mode with the patched `mdio` tool (`mdio BUS qca ADDRESS [VALUE [MASK]]`):

mdio 90000.mdio-1 qca 0xc90f030      # expect 0x00000010 (switch mode)

### Historical — v100–v105 userland path (superseded)

Earlier OpenWrt-column images (v100–v105) did **not** use DSA. A userland
service `/etc/init.d/mr47be-die-switch` flipped `WORK_MODE` from `0x20` to
`0x10` via the patched `mdio` tool and kept a watchdog; the visible interfaces
were plain `lan` and `wan` (no `lan1/lan2/lan3`). DSA was intentionally off
because an early DSA attempt relocated WAN to a port that never opened and
killed WAN/DHCP. That early problem is resolved in the current qca8386 DSA
path — v110 is verified with `wan@eth0` (DHCP) and `lan1–3` up. The
`mr47be-die.dsa` runtime flag and the userland flip belong to that older path.
---
## 4. Fixes in this release

| # | Symptom | Measured evidence | Fix |
|---|---|---|---|
| 1 | Ethernet dead on WAN **and** LAN (RX = 0) | `mdio … qca 0xc90f030` → `0xffffffff` (switch register space unreachable) | Kernel switch-mode bring-up + userland `WORK_MODE` flip |
| 2 | The flip could never be executed | image manifest: `mr47be-die-switch` absent | package enabled and installed |
| 3 | `mdio` could not address the switch at all | manifest: `mdio-tools 1.3.2-r1` (no `qca` object) | `100-qca8084-atomic.patch` → `1.3.2-r3` (`Usage: mdio BUS qca`) |
| 4 | Wrong distribution identification | image reported the wrong vendor string | release tag and `VERSION_DIST` taken from the correct tree |
| 5 | No network configuration at all | `etc/board.d/01_leds` aborted → `board_detect` failed → no interfaces | shell syntax corrected, `board.json` produced again |

### v100: WAN stability

Measured on hardware (kernel 6.18.66), on the same line, switching protocols
without touching the cable:

| # | Symptom | Measured evidence | Fix |
|---|---|---|---|
| 6 | PPPoE/DHCP worked after a cold boot but died after switching protocol or after a PHY flap | `p1_tx` collapsed `1554 → 2`, `phy5 0x18` stuck at `0x0180`, no PADO reply | `serdes_fix()` now runs on the 2500base-x CPU trunk (the old guard required 1000 Mb/s, so it never ran here), verifies the `0x0080` write and only then falls back to `reg 0x00 = 0x1340` |
| 7 | After the watchdog's PHY1 full reset the copper link returned but nothing was transmitted | `p1_tx` frozen while `BMSR=0x796d`, `reg17=0xbd0c` (link up) | new `sgmii_rebind()` re-establishes `UNIPHY0 0x11b = 0x0820`, pulses the UNIPHY reset and re-applies `MUX` after every PHY1 reset |
| 8 | WAN dead after `sysupgrade` / warm reboot | `init.d stop()` called `revert`; a warm reboot does not reset the die, so the next boot started from a half-configured switch (`WORK_MODE=0x10`, `p1_tx=0`, device unreachable) | `stop()` no longer reverts; the applied state is kept until power-on |
| 9 | Power LED: green **and** orange lit at the same time | DTS declares `sys_green` (gpio33) and `sys_orange` (gpio34) both `default-state = "on"`, and `/etc/config/system` contains no LED rule, so nothing ever cleared orange | `mr47be_ledd` now drives both: internet reachable → green on / orange off, no internet → orange on / green off. Measured: WAN down → `green=0 orange=1`, WAN up → `green=1 orange=0` |

### v101: LuCI transmit-power display

| # | Symptom | Measured evidence | Fix |
|---|---|---|---|
| 10 | The *Maximum transmit power* dropdown shows `255 dBm (2147483647 mW)` | On the 6 GHz VIF (`phy1.1-ap0`), `ubus call iwinfo txpowerlist` returns a single entry `{"dbm": 255, "mw": 2147483647}` while `iwinfo phy1.1-ap0 txpowerlist` (CLI) returns the correct `0…30 dBm` list and `iwinfo … info` reports the real 24 dBm. `rpcd-mod-iwinfo` converts the driver's `-1` "unknown" sentinel to an unsigned byte (`255`) and overflows the mW conversion to `INT_MAX` | `files/etc/uci-defaults/99-luci-txpower-filter` drops out-of-range `dbm` entries from the dropdown at first boot; idempotent and safe when the LuCI file does not match |

The fix is display-only. Real Tx-Power is unchanged and was measured on hardware:
**26 dBm (2.4 GHz), 23 dBm (5 GHz), 24 dBm (6 GHz)**. No RF, regulatory, channel
or country setting is modified; the same filter applies whatever country is
selected, because it evaluates every list entry at render time and discards any
`dbm` outside `0…100` (which includes the `255` sentinel).

Hardware verification of the patched file:

```
original 86683 bytes  sha256 9abe152df4e5ca14bbf15fe3a2bb8b10dcf6c04c694ad34de62530f2ffb9ddf6
patched  86707 bytes  sha256 96d27a62f75ecbcaa26f6c041e0a13c8f7c8cd0a8e3abc13c492886d227d9fcd
```

### v102: safe defaults

| # | Change | Why |
|---|---|---|
| 11 | LAN address `192.168.1.1/24` (was `192.168.5.1`) | OpenWrt default |
| 12 | radios disabled, no preset key (was `12345678`) | a downloadable image must not ship a known key |
| 13 | default LuCI theme bootstrap (was Vantage) | upstream default; Vantage stays installed |

### v105: WAN protocol switch without a reboot

| # | Symptom | Measured evidence | Fix |
|---|---|---|---|
| 14 | Changing DHCP ↔ PPPoE in LuCI left the WAN silent until a reboot | after `ubus call network reload`, link up at 2500 Mb/s and kernel `tx_packets` still rising, but the QCA8084 per-port TX counter (MMD7 `0x802e`) stuck at 0 — nothing left the port | the interface-level `option macaddr` was removed from UCI; the MAC is written once at boot from `/etc/mr47be-wan.mac` before netifd starts |
| 15 | 5× DHCP → PPPoE → DHCP without a reboot | `phy1_tx 0x041a → 0x0609`, `carrier=1`, MAC unchanged, no `WAN-DEAD` event in the die log | verified on hardware |
| 16 | A single LAN cable lit several "port" LEDs at once | `board.d` and the DTS described pins that are not LED outputs on this board; all LAN LEDs followed one event | entries removed; one LAN LED now follows **any** LAN port link (`docs/MR47BE-V2_GPIO.md`) |

---

## 5. Installation

### 5.1 From stock firmware (recommended)

1. Boot the device into its stock firmware (`192.168.1.1`).
2. **System → Firmware Upgrade** and upload
   `transition_1_1_11_to_openwrt_6_18_66_FINAL_v100.bin`.
   This file keeps the original vendor header, so the stock bootloader accepts
   it. **The stock firmware is not erased** and remains available for recovery.
3. The device reboots into the new firmware. If the bootloader still points at
   the stock slot, select the new slot once from the U-Boot console:

```
setenv tp_boot_idx 1
saveenv
reset
```

### 5.2 From a previous OpenWrt/ImmortalWRT build

The `…-squashfs-sysupgrade.bin` image can be flashed directly with
`sysupgrade`; the target, partition layout and bootloader expectations are
identical.

### 5.3 Recovery

* Stock firmware: boot into U-Boot (`IPQ5332#` prompt) and run

```
setenv tp_boot_idx 0
saveenv
reset
```

* Serial console: **COM3, 115200 8N1** (FTDI). Higher baud rates are not
  supported by this board.
* If the board does not enumerate on the bootloader bus, hold a key during the
  "Hit any key to stop autoboot" window.

---

## 6. Verifying a flash

```
# 1. switch mode reached?
mdio 90000.mdio-1 qca 0xc90f030        # expect 0x00000010

# 2. frames arriving on WAN?
ip -s link show wan                    # RX packets must increase
ip -s link show br-lan

# 3. lease obtained?
ifstatus wan                           # up:true, pending:false
ip route | grep default                 # default via … dev wan

# 4. Wi-Fi radios
iw dev                                 # APs present
iw phy1.1-ap0 station dump             # real signal values when a client is associated
```

---

## 7. Known limitations

* **2.4 GHz radio (ImmortalWRT column only).** In the ImmortalWRT tree the WCSS
  firmware image can be refused by the SoC security zone during the SCM PAS
  authentication step (`-22 / EINVAL`), which keeps 2.4 GHz down; that tree is
  missing the `q6_fw0.mdt` hash-segment patch. The OpenWrt column (v100 and
  v101) carries the patch and 2.4 GHz is up (26 dBm measured).
* **"255 dBm" in the LuCI wireless overview (fixed in v101).** Earlier
  images showed `255 dBm (2147483647 mW)` in the *Maximum transmit power*
  dropdown. This was not a signal or RF value: `rpcd-mod-iwinfo` returned the
  driver's `-1` "unknown" sentinel for the 6 GHz VIF and it was printed as an
  unsigned byte. v101 filters that entry out of the dropdown; the interface
  still reports the correct real Tx-Power (24 dBm on 6 GHz).
* **Boot time.** The first boot runs the board detection and network defaults,
  so interfaces appear a few seconds after the kernel is up.

---

## 8. Files in a release

> **v105 ships prebuilt images** (12 assets) on top of the build recipe.

| File | Purpose |
|---|---|
| `…-transition.bin` | **stock → OpenWrt, one step** (stock web UI, 1.1.11 / 1.2.x) |
| `…-squashfs-sysupgrade.bin` | Flash from a previous OpenWrt build (config preserved) |
| `…-squashfs-factory.bin` / `.ubi` | Raw UBI image for U-Boot / factory use |
| `…-uImage.itb` / `…-initramfs-uImage.itb` | Kernel / initramfs images |
| `…-mercusys_mr47be-v2.manifest` | Exact package list of the image |
| `…profiles.json`, `…config.buildinfo`, `…feeds.buildinfo`, `…version.buildinfo` | Build metadata |
| `sha256sums.txt` | Checksums for all files above |

Stock-to-OpenWrt transition **is** attached to this release: it is the same
`…-transition.bin` for stock 1.1.11 and for the newer 1.2.x builds, so nobody has
to downgrade first. The block is a **stock-to-stock** downgrade only: a unit on
1.2.x cannot install 1.1.11 from the stock web UI. It does not affect this image,
and it is not a one-way door — stock is never erased, `fw_setenv tp_boot_idx 0`
boots it again.

Verified on hardware (2026-12-09): boot OK on 6.18.66, all three radios up
(2.4 GHz 26 dBm, 5 GHz 23 dBm, 6 GHz 24 dBm / 320 MHz), first-boot filter
applied by the image itself (`/etc/uci-defaults/99-luci-txpower-filter` runs and
removes itself), `255` dropped from the dropdown, WAN/LAN/internet working,
5× DHCP ↔ PPPoE switch in LuCI without a reboot, power/LAN LEDs following link,
AmneziaWG/SQM/UPnP/WoL packages installed and `modprobe amneziawg` OK.

---

## 9. Credits and licensing

* Firmware base: **OpenWrt** and **ImmortalWRT** (GPL-2.0-only).
* Qualcomm PPE / QCA8084 / QCN6274 drivers and the ath12k stack come from the
  upstream kernel plus the MR47BE port patches in this repository.
* Wi-Fi regulatory data and calibration are shipped with the ath12k firmware
  packages.

---

*OpenWrt* is a registered trademark owned by Software Freedom Conservancy (SFC).
This is an unofficial community build, not affiliated with or endorsed by the
OpenWrt project.
