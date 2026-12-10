# OpenWrt v105 for the Mercusys MR47BE v2 (IPQ5332, Wi-Fi 7)

Community build for the **Mercusys MR47BE v2** — BE9300 tri-band Wi-Fi 7
router on a Qualcomm IPQ5332 SoC.

This is an unofficial community build, not an OpenWrt-supported device.
The `qualcommbe/ipq53xx` subtarget is still an open pull request
(openwrt/openwrt#23161) and the QCA8386 DSA switch driver is not upstream
either, so no official image exists for this board yet. Everything below was
built from OpenWrt master with kernel 6.18.66 and tested on hardware.

---

## What changed since v102

| | v102 | v105 |
|---|---|---|
| Switching WAN protocol in LuCI (DHCP ↔ PPPoE) | needed a reboot before the WAN came back | **applies immediately**, no reboot |
| WAN MAC | re-applied by netifd on every interface "up" | applied once at boot, then left alone |
| `board.d/01_leds` | invalid LED entries for pins that are not LEDs | unused entries removed |

### Why the protocol switch needed a reboot

`/etc/config/network` carried an interface-level `option macaddr` for the WAN.
netifd re-applies that MAC every time the interface goes up, and on this board
the QCA8084 WAN port does not survive the repeated re-configuration: the link
stays up at 2500 Mb/s and the kernel keeps counting transmitted packets, but
nothing leaves the port, so both DHCP and PPPoE go silent until the next boot.

v105 moves the MAC out of UCI: it is written once at boot, before netifd starts,
and kept in `/etc/mr47be-wan.mac`. The MAC value itself is unchanged.

---

## Verified on this hardware (v105)

| Item | Result |
|---|---|
| Stock firmware → transition image | stock web UI update on **1.1.11** and on the newer **1.2.x**, OpenWrt boots at `192.168.1.1` |
| LAN | `br-lan` `192.168.1.1/24`, DHCP server running |
| WAN DHCP | lease from the upstream router, default route installed, ICMP ~26 ms |
| WAN PPPoE | session established during the protocol-switch test (address, DNS, ICMP) |
| DHCP → PPPoE → DHCP in LuCI | applied in seconds, repeated 5× without a reboot; WAN kept transmitting on every cycle |
| WAN MAC | taken from the board's `tp_data` volume, preserved across protocol changes and upgrades |
| sysupgrade | keeps configuration (PPPoE account, LAN settings) |
| Packages | `amneziawg-tools`, `kmod-amneziawg`, `luci-proto-amneziawg`, `sqm-scripts`, `luci-app-sqm`, `miniupnpd-nftables`, `luci-app-upnp`, `etherwake`, `luci-app-wol` |
| AmneziaWG | `modprobe amneziawg` loads |
| Wi-Fi | three radios defined; Wi-Fi interfaces disabled by default (nothing broadcast) |
| Stock slot | untouched, still bootable with `fw_setenv tp_boot_idx 0` |

---

## What the image contains

- `qualcommbe/ipq53xx` device definition, DTS for `mercusys,mr47be-v2`
- QCA8386-family (MHT) switch integrated in the SoC package, four QCA8084
  2.5G PHYs, fixed 2500base-x trunk
- ath12k: 2.4 GHz on-SoC, 5/6 GHz over PCIe, per-board calibration from `0:art`
- `board.d` LED/network rules, `platform.sh` sysupgrade into `rootfs_1`
- MAC addresses from the `tp_data` UBI volume (`ART 0x0` is empty on this board)
- the stock web UI accepts the transition image as a normal firmware update

### Optional packages (not part of device support)

Present because the build recipe includes them, idle by default: **SQM**,
**UPnP**, **Wake-on-LAN**, **AmneziaWG**, **LuCI Vantage**.

---

## Installation

**From stock firmware (no UART):**

1. Download `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-transition.bin`.
2. Connect a PC to a LAN port, open the stock web UI, Firmware Update.
3. Upload the transition image and wait for the reboot (~2 min).
4. OpenWrt comes up at **`http://192.168.1.1`**, user `root`, empty password.

Works from stock **1.1.11** and from the newer **1.2.x** builds. The only thing
Mercusys blocks is a **stock-to-stock** downgrade: a unit already on 1.2.x cannot
install 1.1.11 from the stock web UI. That does not affect this image — it is the
same file on both versions and no downgrade step is needed.

The stock firmware is not erased: OpenWrt is written to `rootfs_1`, the stock
system stays in the other UBI volume.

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

### The `-16 EBUSY` line during the stock update

```
[169.585565] ubi1 error: ubi_io_write: error -16 ... PEB 51:0
[169.588436] reboot: Restarting system
```

Three milliseconds separate the two lines: this is the stock firmware shutting
down while its own UBI background thread is still running, not a failed write.
Do not cut power and do not upload again; the device restarts by itself.

---

## Known limitations

- **One LED per side, not one per port.** The front power LED is green when the
  router can reach the internet and orange when it cannot. On the LAN side a
  single LED (next to LAN3) lights for whichever LAN port has a cable in it and
  blinks while that port carries traffic; there is no separate LED per LAN port.
  The WAN LED follows WAN link. Details and the GPIO table are in
  `docs/MR47BE-V2_GPIO.md`.
- **LAN1-LAN2-LAN3 appear as one `lan` interface.** The switch forwards in
  hardware, but the ports are not exposed as separate interfaces.
- **Country code `BR`** is preset; change it before enabling the radios if you
  are elsewhere.
- **Wi-Fi is disabled by default.** Enable per radio in LuCI.
- **Not upstream.** No official image, no firmware-selector entry, no wiki page.

---

## Upstream status (why this is a community build)

| Dependency | State |
|---|---|
| `qualcommbe/ipq53xx` subtarget | **missing upstream**, open PR openwrt/openwrt#23161 |
| QCA8386 DSA driver | **not upstream**, carried by PR openwrt/openwrt#25902 |
| Device DTS + image definition | prepared, blocked by the two items above |

---

## Files in this release

| File | Use |
|---|---|
| `…-transition.bin` | **first install from stock** (stock web UI, 1.1.11 or 1.2.x) |
| `…-squashfs-sysupgrade.bin` | update from an earlier OpenWrt build, settings kept |
| `…-squashfs-factory.bin` / `.ubi` | factory / UBI write, U-Boot |
| `…-initramfs-uImage.itb` | RAM boot over TFTP, hardware testing |
| `…-uImage.itb` | FIT kernel image |
| `…mercusys_mr47be-v2.manifest` | exact package list of this image |
| `profiles.json`, `config.buildinfo`, `feeds.buildinfo`, `version.buildinfo` | build metadata |
| `sha256sums.txt` | checksums for all of the above |

Board documentation: **`docs/MR47BE-V2_GPIO.md`** in the repository — complete
GPIO map, LED behaviour, MDIO/PHY addressing, UART and reset button.

---

## Verification

```
. /etc/openwrt_release; echo "$DISTRIB_DESCRIPTION"; uname -r
ip -4 -br addr
apk list -I | grep -Ei 'amnezia|sqm|upnp|wol'
logread | grep -iE 'wcss_reset|ath12k.*(fail|error)'
```

Expected: `OpenWrt mr47be-v2`, kernel 6.18.66, `br-lan` `192.168.1.1/24`, WAN
with a lease or a PPPoE session, no `wcss_reset` failure.

---

*Assets and `sha256sums.txt` are attached to this release. OpenWrt is a
registered trademark of Software Freedom Conservancy (SFC). This build is not
affiliated with or endorsed by the OpenWrt project.*
