# Reproducible build — MR47BE V2 (v109 · 6.18.71 · QCA8386 DSA)

This directory contains the recipe and the device-specific changes needed to
rebuild the OpenWrt image for the **Mercusys MR47BE V2** (Qualcomm IPQ5332,
Wi-Fi 7).

The v109 image was built from:

| Item | Value |
|---|---|
| OpenWrt base commit | `8966964a68f59da94792d61421d2b991891e659d` |
| Kernel | 6.18.71 |
| Target / board | `qualcommbe/ipq53xx` / `mercusys,mr47be-v2` |
| Version stamp | `OpenWrt mr47be-v2` (`VERSION_CODE=mr47be-v2`, no invented version number) |
| LuCI feed | `5599f42b0eb861cd0414391fb412b0947b1e4e13` |
| Packages feed | `0d5f51b58e878508ff2df6189b98c6511c33ae51` |

The image includes LuCI, `sysupgrade` support, the MR47BE boot selector, the
MR47BE port setup, Wi-Fi 2.4/5/6 GHz and SSH.

> **Data path:** the current patch series (`build/patches/0002`) describes the
> switch as **qca8386 DSA** (also verified on the 7.3.11 / v110 port). Earlier
> revisions of this file described the v27–v105 userland `mr47be-die-switch`
> path; that is preserved as history below. The version-history tables are
> historical records, not the current data path. The 7.3.11 (v110) recipe lives
> in `build_7.3.11/`; this directory remains the 6.18.71 recipe.

## What the image contains

- **QCA8386 DSA data path.** The switch is `switch@10` (`qcom,qca8386`, id 0x17),
  driven by the qca8386 DSA driver. The CPU port (port@0) is a 2500base-x
  fixed-link (2500/full/pause) to PPE port1 (`eth0`); the four QCA8084 PHYs
  (MDIO 1–4) are the user ports. The driver brings the switch up in switch mode
  (`WORK_MODE 0x90f030 = 0x10`) in-kernel — no userland `WORK_MODE` flip needed.
- **WAN and LAN are DSA ports.** `wan` (switch port@1, PHY1) is `wan@eth0`;
  `lan1`/`lan2`/`lan3` (ports@4/@3/@2) are bridged into `br-lan`. Each copper
  port negotiates its own line rate (100M / 1G / 2.5G); the SoC↔switch trunk
  stays a fixed 2500base-x.
- **PPPoE.** `ppp-mod-pppoe`, `kmod-pppoe` and `luci-proto-ppp` are enabled.
- **Clean port list.** LuCI shows `wan` and `lan1`/`lan2`/`lan3` (DSA) — no dead
  `gmac1` card. The pre-DSA `wan-rename` / `mr47be-polish` board.json rewrite is
  superseded: DSA names the ports directly.
- **Working `apk`.** The 404 target-feed line is dropped at boot from
  `/etc/apk/repositories.d/distfeeds.list` (the file `apk` actually reads —
  earlier revisions patched `/etc/apk/repositories`, which does not exist on
  this image, so the fix never had any effect).
- **Extra kernel modules, built in:** `kmod-nf-tproxy`, `kmod-nft-tproxy`,
  `kmod-amneziawg` (AmneziaWG 3.1), `amneziawg-tools`, `luci-proto-amneziawg`.
- **Extra LuCI apps:** `luci-app-mr47be-boot` (stock ⇄ OpenWrt boot
  selector), `luci-app-sqm`, `luci-app-upnp` + `miniupnpd-nftables`,
  `luci-app-wol`, `luci-app-vantage` and `luci-theme-vantage`.
- **LuCI txpower display fix.** `libiwinfo` is patched to bound the reported
  TX power list per band (2.4 GHz up to 30 dBm, 5 GHz up to 36 dBm, 6 GHz up
  to 30 dBm), and `iwinfo.uc` clamps the `25500 mBm` sentinel to `3000 mBm`.
  The *Maximum transmit power* dropdown in LuCI shows real dBm values with no
  `255 dBm (2147483647 mW)` entry. Display-only: no RF, regulatory or channel
  setting is changed.

## Changes in this revision (v108 → v109)

| Area | Change |
|---|---|
| Kernel | `target/linux/generic/kernel-6.18` moves from **6.18.67** to **6.18.71** (matching kernel.org SHA-256); base commit is `8966964a68f59da94792d61421d2b991891e659d`. |
| Generic patches | `786-01` (`phy_detach_internal`) rebased for 6.18.71; `856-02` and `856-03` (xHCI) removed because their changes are already upstream in 6.18.71. |
| LuCI Vantage | `luci-app-vantage` and `luci-theme-vantage` updated from **1.0.20** to **1.4.1**. |
| Files overlay | Obsolete `31-mr47be-theme` and `99-luci-txpower-filter` uci-defaults removed; the theme default and TX power list are handled in-tree. |
| Wi-Fi defaults | Unchanged from v108: MLO (`MercuWRT`, `12345678`, 5 GHz 160 MHz + 6 GHz 320 MHz) ships enabled so a wireless-only client can reach the device on first boot; per-band APs (2.4/5/6 GHz) stay disabled and the 2.4 GHz radio stays off until configured by the user. |

## Changes in this revision (v102 → v105, historical)

| Area | Change |
|---|---|
| WAN protocol switch | The WAN no longer carries an interface-level `option macaddr` in `/etc/config/network`. `wan-rename.init` (`START=19`) writes the factory WAN MAC once per boot from `/etc/mr47be-wan.mac` and applies it before netifd starts. netifd re-applied the MAC on every interface "up", and on this board that re-application killed the QCA8084 port-1 face (link UP, carrier=1, `phy1` TX frozen), so switching DHCP ↔ PPPoE in LuCI needed a reboot. The MAC value itself is unchanged and survives `sysupgrade`. |
| LED map | `board.d/01_leds` now lists only the LEDs this board has: power green/orange, WAN link and one LAN link LED. Entries for pins that are not LED outputs are gone. `mr47be_ledd` turns a panel LED on when **any** PHY mapped to it reports link, and leaves the LED alone when a PHY cannot be read. |

## Changes in this revision (v101 → v102)

| Area | Change |
|---|---|
| Default LAN address | **`192.168.1.1/24`**, the OpenWrt default. `board.d/02_network` now calls `ucidef_set_interface_lan "lan"` / `ucidef_set_interface_wan "wan"`; the `95-mr47be-lan-ip` uci-defaults script that forced `192.168.5.1` was removed. |
| Wi-Fi defaults | `MercuWRT_2G/_5G/_6G` are still defined, but the radios are **disabled** and carry **no key** (`mr47be-wifi-defaults.sh`). Stock OpenWrt behaviour; the user enables a band and sets a key. The fixed `12345678` key is gone. |
| LuCI default theme | `build/files/etc/uci-defaults/31-mr47be-theme` puts the default back to `bootstrap` after the Vantage script runs. A user who selected Vantage keeps it across sysupgrade (`PKG_UPGRADE=1` is skipped). |

## Changes in this revision (v100 → v101)

| Area | Change |
|---|---|
| LuCI txpower display | `files/etc/uci-defaults/99-luci-txpower-filter` drops the bogus `255 dBm (2147483647 mW)` entry that `rpcd-mod-iwinfo` reports for the 6 GHz VIF. Display-only; no RF, regulatory or channel change. |
| Build recipe | `build/files/` is copied into the image rootfs and `uci-defaults` scripts are marked executable, so the filter is applied on first boot. |

## Changes in this revision (v27 → v100)

| Area | Change |
|---|---|
| Kernel | `target/linux/generic/kernel-6.18` moves from **6.18.62** to **6.18.66** (with the matching kernel.org SHA-256). |
| Generic patches | Patches whose content is already upstream in 6.18.66 are no longer applied: `439` (macronix), `500` / `504` (ksmbd), `706-04` (flowtable VLAN id), `793-01` … `793-04` (mtk_wed) and `880` (st1202 blink). They are removed by `0003-target-generic.patch`. |
| Rebased patches | `452` (EFI code style), `710` (bridge BPDU knob) and `736-03` (mtk_ppe) were regenerated against the 6.18.66 sources; the bridge one follows the new `BR_BPDU_FILTER_BIT` enum. |
| mac80211 | New build patch `211-wireless_nlevent_flush-netns.patch`: backports-7.2 is adapted to the 6.18.66 API (`wireless_nlevent_flush(struct net *)`, `class.namespace` returning `const struct ns_common *`). |
| Wi-Fi defaults | Default SSIDs are `MercuWRT_2G`, `MercuWRT_5G` and `MercuWRT_6G`. Channels (5 / 48 / 49), widths (EHT40 / EHT80 / EHT160) and encryption are unchanged. |
| WAN SerDes repair | `serdes_fix()` in `mr47be-die-switch` only ran when the CPU link reported **1000 Mb/s**, but on this board the CPU link is the fixed 2500base-x trunk, so the repair never executed (measured: `phy5 0x18` stuck at `0x0180`, `p1_tx` frozen). It now accepts 1000 and 2500, verifies the `0x0080` write and only restarts SerDes autonegotiation (`reg 0x00 = 0x1340`) when clearing `0x18` does not stick. |
| PHY1 reset recovery | A PHY1 reset (the watchdog's "WAN full reset") tears down the PHY1 ↔ switch port-1 SGMII binding: the copper link comes back, but the die transmits nothing (`p1_tx` frozen). New `sgmii_rebind()` re-establishes `UNIPHY0 0x11b = 0x0820`, pulses the UNIPHY reset and re-applies `MUX` after every reset. |
| Shutdown | `init.d stop()` no longer calls `revert`. Restoring the pre-flip register set while the die is in switch mode (`0x10`) leaves it half-configured — CPU face ↔ LAN path dead, device unreachable — and a warm reboot does **not** reset the die, so the next boot started from that broken state. Only a power cycle cleared it. |
| Power LED | The device tree sets `sys_green` and `sys_orange` both to `default-state = "on"` and `/etc/config/system` has no LED rule, so both lamps stayed lit. `mr47be_ledd` now drives them from connectivity: internet reachable → green on / orange off, no internet → orange on / green off. |

## Changes in this revision (v26 → v27)

| Area | Change |
|---|---|
| AmneziaWG | `package/amneziawg/kmod-amneziawg/Makefile` gets a custom `Build/Prepare`: the upstream tarball keeps the module in `<root>/src`, and OpenWrt's default prepare step moves that directory up one level, which left `M=` without a Makefile ("Makefile: No such file or directory"). The tarball is now extracted with `--strip-components=2` straight into `$(PKG_BUILD_DIR)/src`. |
| Feed packages | `luci-app-sqm`, `luci-app-upnp`, `luci-app-wol`, `miniupnpd-nftables` and `etherwake` live in the packages feed but were never linked, so the v26 install stage failed with "no such package". `build.sh` now runs `./scripts/feeds install -a` (all feeds, not a subset) before `make defconfig`. |
| WAN device name | `mr47be-polish` moved from `START=19` to `START=25` so it runs after `wan-rename`, and it patches both `/etc/board-base.json` and `/tmp/sysinfo/board.json` instead of only the former. |
| `apk` feed | The 404 target-feed line is now removed from `/etc/apk/repositories.d/distfeeds.list`. |
| WAN LED | `01_leds` uses the netdev trigger `wan` instead of `gmac1`, matching the renamed interface. |
| `96-mr47be-wan-fix` | The v13 hack that rewrote `"device": "wan"` → `"device": "gmac1"` in `/etc/board-base.json` is gone; it was the reason the WAN port showed up as a dead `gmac1` tile in LuCI. |

## WAN / PPPoE notes

WAN is a DSA port (`wan@eth0`, switch port@1). The qca8386 DSA driver puts the
switch in switch mode at probe, so the WAN jack comes up with the rest of the
switch — there is no separate userland flip to wait for. PPPoE
(`ppp-mod-pppoe`, `kmod-pppoe`, `luci-proto-ppp`) negotiates on `wan` like on
any DSA port.

If PPPoE reports an error and then stays down, recover in order of least effort:

1. **Toggle the WAN interface** — LuCI → Network → Interfaces → WAN → *Disable*,
   wait a few seconds, then *Enable* (or `ifdown wan && ifup wan`).
2. **Reboot** — the switch is re-initialised and WAN comes back with a fresh
   DHCP lease / PPPoE session.

Verify the switch is in switch mode (the DSA driver sets this):

```
mdio 90000.mdio-1 qca 0xc90f030      # expect 0x00000010 (switch mode)
```

### Historical — v27–v105 userland die-switch path (superseded)

Earlier images did not use DSA. `/etc/init.d/mr47be-die-switch` flipped the
integrated QCA8084 die from bypass (`WORK_MODE 0x20`) to switch mode (`0x10`)
at `START=21`, so a cold boot needed roughly a minute before WAN was usable;
the visible interfaces were plain `lan` and `wan`. That path also carried:

* `serdes_fix()` — repaired the 2500base-x CPU trunk (the old guard only ran at
  1000 Mb/s, so it never fired on this board);
* `sgmii_rebind()` — re-established `UNIPHY0 0x11b = 0x0820` after a PHY1 reset
  (otherwise copper link came back but `p1_tx` stayed frozen);
* a watchdog for dead jacks, and a `stop()` that no longer reverted the register
  set (a warm reboot does not reset the die).

Known gap in that old path: `PS1` (port-1 `PORT_STATUS`, `0x80`) and the port-1
RCG/CBCR block were never programmed (only `PS0/PS2/PS3/PS4/PS5`), which is why
a PHY1 reset needed `sgmii_rebind()`. Programming `PS1` was an open task there.
The current qca8386 DSA driver handles port bring-up in-kernel; the userland
flip, `serdes_fix()` and `sgmii_rebind()` belong to the superseded path.

Measured on the old path (v27 / v100), kept for reference:

| Item | Result |
|---|---|
| LAN1 (`lan`) | `Speed: 2500Mb/s`, link detected |
| LAN2 / LAN3 (die ports 3/4) | link up at 1000M |
| WAN | link up, PPPoE session established, default route in place |
| Internet | ping / DNS / HTTP all OK |

## Requirements

- Ubuntu 24.04 (or a similar recent x86_64 Linux)
- ~35 GB free disk space
- 16 GB RAM recommended; use `JOBS=8` on smaller machines
- Build dependencies:

```sh
sudo apt update
sudo apt install build-essential clang flex bison g++ gawk gcc-multilib \
  g++-multilib gettext git libncurses-dev libssl-dev python3 \
  python3-setuptools rsync unzip zlib1g-dev file wget
```

The AmneziaWG kernel module is downloaded from GitHub during the build, so the
build machine needs network access to `github.com`.

## Quick start

```sh
git clone https://github.com/circassion/openwrt-mr47be-v2.git
cd openwrt-mr47be-v2
./build/build.sh
```

By default the OpenWrt tree is created in `./openwrt-mr47be-v109` and the
images end up there, under `bin/targets/qualcommbe/ipq53xx/`.

Useful overrides:

```sh
WORK=/srv/openwrt-mr47be JOBS=8 ./build/build.sh
OPENWRT_REPO=https://git.openwrt.org/openwrt/openwrt.git ./build/build.sh
```

## Vendor Wi-Fi firmware (not included)

The Qualcomm `ath12k` firmware is proprietary and is **not** part of this
repository. Without it the image still builds, but Wi-Fi will not work.

Extract the firmware from your own device or stock firmware dump and arrange it
like this:

```text
ath12k-firmware/
├── IPQ5332/
│   └── hw1.0/      # q6_fw1.mdt, iu_fw.mtd, ...
└── QCN9274/
    └── hw2.0/      # board-2.bin, firmware-2.bin, regdb.bin, ...
```

Then build with:

```sh
ATH12K_FW_DIR=/path/to/ath12k-firmware ./build/build.sh
```

The per-device calibration file `cal-ahb-c000000.wifi.bin` is also not
distributed. The hotplug script `12-ath12k-caldata` extracts the calibration
data from the router's ART partition at boot. If you have a local copy you can
place it in `package/firmware/mr47be-wifi-cal/files/` before building.

The `ipq-wifi` board file for this board is device specific as well and is not
distributed; drop it into `package/firmware/ipq-wifi/files/` if you have it.

See ../LICENSING.md for the firmware license terms.

## Output files

After a successful build:

```text
openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs-uImage.itb
openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-squashfs-factory.bin
openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-squashfs-factory.ubi
openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-squashfs-sysupgrade.bin
openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-uImage.itb
openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2.manifest
```

The stock-WebUI transition image is published as a release asset
(`…-transition.bin`). How that image is produced is not part of this
repository; the build here produces the OpenWrt images listed above.

## Configuration notes

- `config.seed` is the exact `.config` (target, packages, LuCI apps).
- `feeds.conf` lists only the two feeds used by the build.
- `feeds.lock` pins both feeds to the exact commits.
- `patches/` contains the complete diff against the base commit:
  - `0001-openwrt-core.patch` — packages, LuCI apps, include files, tools
  - `0002-target-qualcommbe.patch` — DTS, drivers, target files, kernel patches
  - `0003-target-generic.patch` — generic kernel backports

Wi-Fi defaults: the MLD `MercuWRT` (5 GHz 160 MHz + 6 GHz 320 MHz, key
`12345678`) ships **enabled on purpose** so a client without an Ethernet cable
can still re-associate and reach the device after a Wi-Fi-only flash. The
per-band APs (`MercuWRT_2G`, `MercuWRT_5G`, `MercuWRT_6G`) and the 2.4 GHz radio
stay disabled with no key; enable them and set your own key in LuCI → Network →
Wireless. **Change the `MercuWRT` key after first login** — it is a known
default, not a secret.

## Difference from the published v26 image

The published `v26` release was cut before the last package additions were
made, and two of its boot-time fixes never fired:

* `kmod-amneziawg`, `amneziawg-tools` and `luci-proto-amneziawg` are **not** in
  the v26 image — the module source download failed during that build;
* `luci-app-sqm`, `luci-app-upnp`, `luci-app-wol` and `miniupnpd-nftables` are
  **not** in the v26 image either — the packages feed was only partially
  linked, so the install stage aborted;
* v26's `mr47be-polish` ran before `wan-rename`, so `/etc/board.json` kept the
  stale `gmac1` device name, and its `apk` fix patched a file that does not
  exist on this image.

Building from this recipe gives you the current DSA data path **plus** all of
the above, correctly wired.

## What is intentionally not in this repository

- OpenWrt, Linux and LuCI source trees (fetched during the build)
- Qualcomm `ath12k` firmware and the device calibration blobs
- Stock Mercusys firmware images and the stock-WebUI transition container
- Personal credentials, SSH keys, Wi-Fi passwords, MAC addresses or build logs

## License

The build recipe and patches are covered by the component map in
../LICENSING.md.
