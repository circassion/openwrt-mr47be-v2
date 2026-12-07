# OpenWrt v102 for the Mercusys MR47BE v2 (IPQ5332, Wi-Fi 7)

Community build for the **Mercusys MR47BE v2** — BE9300 tri-band Wi-Fi 7
router on a Qualcomm IPQ5332 SoC.

This is an unofficial community build, not an OpenWrt-supported device.
The `qualcommbe/ipq53xx` subtarget is still an open pull request
(openwrt/openwrt#23161) and the QCA8386 DSA switch driver is not upstream
either, so no official image exists for this board yet. Everything below was
built from OpenWrt master (`83384b8`, kernel 6.18.66) and tested on hardware.

---

## What changed since v101

| | v101 | v102 |
|---|---|---|
| Default LAN address | `192.168.5.1/24` | **`192.168.1.1/24`** — the OpenWrt default |
| Wi-Fi on first boot | enabled, WPA3, shared key `12345678` | **disabled, no key** |
| Default LuCI theme | Vantage | bootstrap (Vantage remains installed and selectable) |

Nothing else in the networking code changed. The LAN address now comes from
`board.d/02_network` (`ucidef_set_interface_lan "lan"`) instead of a
device-specific override, and the uci-defaults script that forced
`192.168.5.1` was removed. A fixed Wi-Fi key is a bad default for a public
download, so the radios are now defined but disabled, as in stock OpenWrt.

---

## Verified on this hardware (v102)

| Item | Result |
|---|---|
| LAN | `br-lan` `192.168.1.1/24`, DHCP server running |
| WAN | DHCP client, lease from upstream router, default route, ICMP to 8.8.8.8 OK |
| Wi-Fi 2.4 / 5 / 6 GHz | all three brought up: `phy0-ap0` (ch 5, EHT40), `phy1.0-ap0` (ch 48, EHT80), `phy1.1-ap0` (ch 49, EHT160) |
| Wi-Fi defaults | `MercuWRT_2G/_5G/_6G`, channels 5/48/49, EHT40/EHT80/EHT160, disabled, no key, country `BR` |
| LuCI | reachable at `http://192.168.1.1`, default theme `bootstrap` |
| sysupgrade | `-n` install from the previous build, clean boot, configuration regenerated |
| LuCI txpower | the bogus `255 dBm (2147483647 mW)` entry is gone from *Maximum transmit power*; display-only fix, verified on hardware |
| Packages | `amneziawg-tools`, `kmod-amneziawg`, `luci-proto-amneziawg`, `sqm-scripts`, `luci-app-sqm`, `miniupnpd-nftables`, `luci-app-upnp`, `etherwake`, `luci-app-wol` all present |
| AmneziaWG | `modprobe amneziawg` → loads, no error |
| PPPoE | live session: CHAP auth OK, address + two DNS servers from the ISP, `fw4` MSS clamp installed, ICMP ~47 ms |

**PPPoE, tested live.** A session was brought up on the WAN port: CHAP
authentication succeeded, IPCP assigned an address and two DNS servers, `fw4`
installed its zone-wan MSS clamp, and echo to `8.8.8.8` ran at 5/5, ~48 ms. A
controlled `ifdown wan && ifup wan` re-established the session in **25 s**
(measured), so a reboot is not part of the recovery path.

One caveat worth knowing: killing `pppd` without a clean `PADT` can leave the
old session held at the ISP side for a few minutes, during which new
discovery packets get no answer. That looks like "PPPoE broke until reboot".
Disconnect and reconnect — do not re-dial on top of a half-dead process.

---

## What the image contains

Device support only — no branding, no vendor blobs beyond the required
ath12k firmware:

- `qualcommbe/ipq53xx` device definition, DTS for `mercusys,mr47be-v2`
- QCA8386 switch in DSA mode, QCA8084 PHYs, fixed 2500base-x trunk
- ath12k: 2.4 GHz on-SoC, 5/6 GHz over PCIe, per-board calibration from `0:art`
- `board.d` LED/network rules, `platform.sh` sysupgrade into `rootfs_1`
- MAC addresses from the `tp_data` UBI volume (ART `0x0` is empty on this board)
- `mercusys-fwup` wrapper so the stock web UI accepts the image

### Optional packages (not part of device support)

These are in the image because the build recipe includes them, not because the
device needs them. None runs by default:

- **SQM** (`sqm-scripts`, `luci-app-sqm`) — no queue configured, service idle
- **UPnP** (`miniupnpd-nftables`, `luci-app-upnp`) — disabled (`upnpd.config.enabled=0`)
- **Wake-on-LAN** (`etherwake`, `luci-app-wol`) — tools only
- **AmneziaWG** (`kmod-amneziawg`, `amneziawg-tools`, `luci-proto-amneziawg`) — module not loaded until used
- **LuCI Vantage** (`luci-theme-vantage`, `luci-app-vantage`) — installed, not the default

Removing any of them is a config edit plus a rebuild; adding them to a plain
OpenWrt build is `apk add <package>`. They do not affect routing, firewall or
radio behaviour while they are idle.

---

## Installation

**From stock firmware (recommended, no UART):**

1. Download `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-transition.bin`.
2. Connect a PC to a LAN port, open the stock web UI, Firmware Update.
3. Upload the transition image and wait for the reboot (~2 min).
4. OpenWrt comes up at **`http://192.168.1.1`**, user `root`, empty password.

The stock firmware is not erased: OpenWrt is written to `rootfs_1`, the stock
system stays in the other UBI volume. Set a root password and enable the Wi-Fi
band you need on first login.

**From OpenWrt:**

```
sysupgrade openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-squashfs-sysupgrade.bin
```

**If the web UI refuses the image (UART + TFTP):**

```
U-Boot> setenv ipaddr 192.168.1.1
U-Boot> setenv serverip 192.168.1.2
U-Boot> tftpboot 0x46000000 openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs-uImage.itb
U-Boot> bootm 0x46000000
```

`0x44000000` collides, use `0x46000000`. UART is 115200 8N1, 3.3 V TTL.

---

## Known limitations

- **LAN1–LAN3 appear as one `lan` interface.** The QCA8386 switch forwards in
  hardware, but the ports are not exposed as separate DSA slave interfaces in
  this build, so LuCI's port-status widget shows a single `lan` entry. Routing,
  switching and DHCP are unaffected; per-port VLAN/statistics are not available
  from the UI. Upstream submission needs the DSA driver first.
- **Country code `BR`** is preset to the regulatory domain the build was tested
  with. Change it before enabling the radios if you are elsewhere.
- **Not upstream.** No official image, no firmware-selector entry, no wiki page.
  See below.

---

## Upstream status (why this is a community build)

| Dependency | State |
|---|---|
| `qualcommbe/ipq53xx` subtarget | **missing upstream**, open PR openwrt/openwrt#23161 |
| QCA8386 DSA driver | **not upstream**, carried by PR openwrt/openwrt#25902 |
| Device DTS + image definition | prepared, blocked by the two items above |

The device tree still carries vendor boot arguments and test remnants; cleaning
them is part of the upstream preparation, not of this release. When the two
dependencies land, the device support (DTS, image definition, `board.d`,
`platform.sh`, calibration case) can be submitted as a normal device PR.

---

## Verification

```
. /etc/openwrt_release; echo "$DISTRIB_DESCRIPTION"; uname -r
ip -4 -br addr
iw dev
apk list -I | grep -Ei 'amnezia|sqm|upnp|wol'
logread | grep -iE 'wcss_reset|ath12k.*(fail|error)'
```

Expected: `OpenWrt mr47be-v2`, kernel 6.18.66, `br-lan` `192.168.1.1/24`, WAN
with a lease, three `phy` entries, no `wcss_reset` failure.

---

*v102 assets and `sha256sums` are attached to this release. OpenWrt is a
registered trademark of Software Freedom Conservancy (SFC). This build is not
affiliated with or endorsed by the OpenWrt project.*
