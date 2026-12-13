<img width="1432" height="431" alt="resim" src="https://github.com/user-attachments/assets/68bf91fa-3c1c-4ed6-a913-b23c5b513231" />


# MERCUSYS MR47BE V2 BE9300 Tri-Band Wi-Fi 7 Router. OpenWrt (Snapshots) 6.18.66


**OpenWrt master port for the Mercusys MR47BE V2 (Qualcomm IPQ5332 · Wi-Fi 7)**

> **Status:** 🟢 Verified on hardware — WAN, LAN1–LAN3 and the Wi-Fi 5/6 GHz
> radios are up, and the QCA8084 PHY is confirmed in switch mode
> (`mdio … qca 0xc90f030` → `0x00000010`).
> Switching the WAN protocol (DHCP ↔ PPPoE) in LuCI applies without a reboot
> since **v105**. Keep the UART/U-Boot recovery procedure at hand before flashing.

---
        MERCUSYS MR47BE V2 (2.4 GHz - 5GHz - 6GHz Wi-Fi 7). OpenWrt (snapshots)
v103
<img width="1077" height="967" alt="resim" src="https://github.com/user-attachments/assets/71241c75-d8fc-406f-8b68-e4d7c1969480" />

        
v100 and v101
<img width="1902" height="861" alt="resim" src="https://github.com/user-attachments/assets/c1f8f0a2-b4aa-4d5d-9541-32a22f21b0e1" />

| Band | SSID | Channel | Channel width | State | State |
|---|---|---|---|---|---|
| 2.4 GHz | `MercuWRT_2G` | 5 | 40 MHz | (v100/101) on, 12345678 | (v102) disabled, no key | 
| 5 GHz | `MercuWRT_5G` | 48 | 80 MHz | (v100/101) on, 12345678 | (v102) disabled, no key | 
| 6 GHz | `MercuWRT_6G` | 49 | 160 MHz | (v100/101) on, 12345678 | (v102) disabled, no key |

The radios are defined but **disabled**, exactly like stock OpenWrt. Open
**Network → Wireless**, enable the band, choose WPA3-SAE and set your own key.
The image ships **no preset Wi-Fi password** and no fixed key in the source.


🎯  Current Status 

| □ | Current | Status |
|-----|-----------------------|---------------------------|
| ✅ | WAN (DHCP + Internet  |  2.5G/1G Working (QCA8084) |
| ✅ | WAN (PPPoE session)   |  Up, ICMP ~43 ms (QCA8084) |
| ✅ | LAN1 (Ethernet)       | 2.5G/1G Working (QCA8084)  |
| ✅ | LuCI (Web UI )        |  Working                   |
| ✅ | Wi-Fi 5/6GHz (QCN6274)| QCN6274 WiFi 7 firmware    |
| ✅ | LAN2/3 (Ethernet)     | 2.5/1G Working             |
| ✅ | Wi-Fi 2.4GHz (Soc/Q6) | WiFi 7 firmware            |


---

| 📌 ROADMAP | - | □ |
|-----|---------------------|-----|
| ☑  | WAN (DHCP + Internet | ✅ |
| ☑  | LuCI                 | ✅ |
| ☑  | Wi-Fi 2.4GHz         | ✅ |
| ☑  | Wi-Fi 5/6GHz         | ✅ |
| ☑  | LED support          | ✅ power (green/orange) + LAN link LED |
| ☑  | LAN 1-2-3            | ✅ |



---

MERCUSYS MR47BE V2 (5GHz - 6GHz Wi-Fi 7). OpenWrt (snapshots)

| | |
|--------------------|----------------------------------------------------|
| **Kernel**         | 6.18.39/44/52/54/55/60/62/66(OpenWrt qualcommbe )  |
| **Target / Board** | `qualcommbe/ipq53xx` / `mercusys_mr47be-v2`        |
| **Boot**           | Unsigned FIT, `config@mi01.6` → U-Boot RAM-boot OK |
| **LED / Button**   | gpio-leds + gpio-keys (reset)                      |
| **USB**            | Disabled (no physical port)                        |

---

### Other docs
— full hardware audit (photo + boot-log + GPL)

Do not touch:(gpio)
8–13: NAND. Writing here will cause the system to crash.
18/19: UART.
25–28: MDIO.
29, 35: Button.
30, 39, 43, 45: PHY reset lines.
16: Used as an MDIO reset in the DTS.
38, 44, 46–51: PCIe/BT

---

## 🛠️ Hardware (confirmed, evidence-based)

| Component    | Detail                                         | Evidence                      |
|--------------|------------------------------------------------|-------------------------------|
| **SoC**      | Qualcomm **IPQ5322** (Miami, 4× A53, 6-stream) | Chip-top photo, JTAG mfg 0x70 |
| **5/6 GHz**  | **QCN6274** over PCIe (`board-id 0x1015`)      | Chip-top photo + boot log     |
| **2.4 GHz**  | on-SoC (`wifi0`, ath12k, `board-id 0x12`)      | Vendor DTS / boot log         |
| **Ethernet** | **QCA8386+QCA8084** switch-PHY | Boot log `QCA8084-switch` + GPL+Chip-top photo|
| **Flash**    | Winbond W25N01GW 128 MiB SPI-NAND              | Photo + boot log (exact)      |
| **DRAM**     | Samsung K4A8G165WC 1 GiB DDR4                  | Photo + boot log (exact)      |
| **UART**     | 4-pin J1, 115200 8N1, `Secure Boot: Off`       | Working capture               |
| **Antennas** | 6× (2.4GHz×2, 5GHz×2, 6GHz×2)                  | Photos                        |

> Note: the boot log prints `IPQ5332` as a **BSP compiler string**, not a hardware read.
> The physical die is **IPQ5322**. The DTS uses `qcom,ipq5332` compatible
> (same Miami family/package — boots fine); confirm with `socinfo` after RAM-boot.


### 🔧 Hardware Architecture & Known Limitations

**Chipset Configuration:**
- **CPU:** Qualcomm IPQ5332 (2x 2.5G MAC only)
- **Switch:** QCA8386 (4-port 2.5G switch with 2 HSGMII interfaces) (Kernel 6.18.55/60/62)
- **PHY:** QCA8084 (2.5G multi-gig PHY)

**⚠️ Critical Bandwidth Limitation:** (Only 6.18.39 Kernel)
The QCA8386 switch chip has only **2 HSGMII interfaces**, limiting total switch-to-CPU bandwidth to **5 Gbps**. While all 4 ports support 2.5G physically, they share this 5 Gbps aggregate bandwidth

**Port Behavior:**
- ✅ All 4 ports negotiate at 2.5G link speed
- ️ Total throughput capped at 5 Gbps (hardware limitation)

**Why QCA8386 instead of QCA8084?**  (Only 6.18.39 Kernel)
The IPQ5332 CPU lacks 4x 2.5G MACs required for QCA8084 (which would provide 10 Gbps via USXGMII). QCA8386 is a cost-effective solution but sacrifices total bandwidth [[1]].

**Reference:** Detailed analysis at [ACWIFI.NET - TP-LINK 7DR6560 teardown](https://www.acwifi.net/26503.html) (Chinese, technical deep-dive)

#### 🔌 Physical Port Map & Link Requirements

```
   [ BACK PANEL VIEW (Left to Right) ]
|  LAN 1  |  LAN 2  |  LAN 3  |   WAN   |
|  2.5G   |   2.5G  |   2.5G  |  2.5G   |

```

#### 🛠️ Strict Port Negotiation Rules (Current Build)
*   **WAN Port:** **MUST** be connected to a 2.5G upstream source. Connecting to a 2.5/1G modem/router 
*   **LAN 1:** **MUST** be connected to a 2.5G client device. 
*   **LAN 2 & LAN 3:** **MUST** be connected to 2.5/1G client devices. Multi-gig (2.5G/5G/10G) 

```

#### 🌐 LAN address
The image uses the **standard OpenWrt LAN address, `192.168.1.1/24`**, for the
normal NAND boot and for the RAM (TFTP/UART) boot. There is no device-specific
remap any more: v101 used `192.168.5.1`, v102 and later use `192.168.1.1`.
1.  **During boot:** the router answers on `192.168.1.1`. If your PC does not get
    a DHCP lease, set a static `192.168.1.2/24` on its NIC.
2.  **Afterwards:** remove that static address and go back to DHCP, otherwise
    you will see false "no IP / no internet" symptoms on your PC.

```

✅ Working Features
**Wi-Fi 5/6GHz (QCN6274)| QCN6274 WiFi 7 firmware
WAN (DHCP + Internet) —  successful
LAN1 (Ethernet) — SSH + ping accessible
LAN2 (Ethernet) — SSH + ping accessible
LAN3 (Ethernet) — SSH + ping accessible
LuCI (Web UI) — http://192.168.1.1
PCIe — QCN6274 Wi-Fi 7 chip detected (17cb:1109)
SOC - 2.4GHz 
LEDs POWER — ( Red/Orange/ Green)
LEDs(Ethernet) — LAN3

```
- **LuCI Port Status Visibility (QCA8386/QCA8084):** 
  LAN2 and LAN3 ports are fully functional at the hardware level (clients successfully obtain DHCP leases and pass traffic). However, they do not appear in the LuCI "Port Status" widget. 
  **Root Cause:** The current Device Tree (DTS) configuration aggregates the switch ports under a single `lan` interface without exposing them as individual labeled DSA slave ports (e.g., `lan1`, `lan2`). The QCA8386 switch handles Layer-2 traffic in hardware transparently. 
  **Impact:** UI display limitation only. No impact on actual routing, switching, or DHCP functionality. Future DTS updates will add proper `label` properties to restore per-port visibility in LuCI.
**LuCI Port Status Widget Shows No LAN Ports**

- **Hardware:** Qualcomm IPQ5332 + QCA8386 Switch + QCA8084 2.5G PHY
- **Issue:** LAN/WAN ports do not appear in LuCI Port Status widget
- **Root Cause:** QCA8386 DSA (Distributed Switch Architecture) slave interfaces are not properly defined in the Device Tree configuration. The switch operates in hardware bridging mode, exposing only a single `lan` interface to the kernel instead of individual port interfaces (lan1, lan2, lan3, wan).
- **Impact:** 
  - ✅ Ports are **fully functional** at hardware level (DHCP, routing, switching work)
  - ❌ LuCI cannot display per-port statistics or link status
  - ⚠️ Port-specific configurations (VLAN, speed limits) cannot be managed via LuCI

- **Workaround:** 
  - Verify port activity via SSH: `cat /sys/class/net/lan/statistics/rx_packets`
          'ubus call network.device status'

  - Check DHCP leases to confirm client connectivity
  - Physical port functionality is not affected

- **Fix Required:** Device Tree Source (DTS)

```
📥 Installation (TFTP RAM Boot)
⚠️ Warning: This method is temporary. The device will revert to stock firmware after reboot. Permanent flashing is not recommended yet.

Download this image: openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs-uImage.itb
Set your PC IP to 192.168.1.10 and start a TFTP server. Place the image in the TFTP root directory.
Connect to the device via UART (115200 8N1) and stop autoboot in U-Boot.
Run the following commands:
```

---

## 📥 Images

Uploaded to GitHub Releases 
(`MERCUSYS MR47BE V2  (2.4GHz - 5GHz - 6GHz Wi-Fi 7). OpenWrt ((snapshots))`):

| File | Purpose |
|---|---|
| `*-initramfs-uImage.itb` | RAM-boot / hardware testing (TFTP) |
| `*-squashfs-factory.bin` | Factory / UBI write |
| `*-squashfs-factory.ubi` | UBI image |
| `*-squashfs-sysupgrade.bin` | OpenWrt sysupgrade |
| `*-uImage.itb` | FIT kernel image |
| `*-manifest`, `sha256sums` | Package list + checksums |

*(file prefix: `openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2`)*

---
📥 INSTALLATION
⚠️  WARNING :  / Temporary.  Permanent flashing not recommended 
## 🚀 Quick start (UART → TFTP → RAM boot)
```Download the Image /  → Releases
setenv serverip 192.168.1.10
setenv ipaddr 192.168.1.1
U-Boot> tftpboot 0x46000000 openwrt-qualcommbe-ipq53xx-mercusys_mr47be-v2-initramfs-uImage.itb
U-Boot> bootm 0x46000000

```

**UART:** GPIO18=TX, GPIO19=RX, GND @ 115200 8N1. 
**Boot address:** `0x46000000` (`0x44000000` collides — do not use). 
`Secure Boot: Off` → unsigned image accepted.

```
UART pinout
uart
             V
o   o   o    o
Nc -Gnd -Rx -Tx

UART pinout

Viewed from above using the board's pin-1 triangle:

       pin-1 triangle
                         v
AP header:  [1] [2] [3] [4]
             NC  GND  RX  TX
                  |    |   |
USB-UART:        GND  TX  RX

AP pin 	Signal 	Connect to
1 	NC 	Leave unconnected
2 	GND 	Adapter GND
3 	RX 	Adapter TX
4 	TX 	Adapter RX

Warning

3.3 V means TTL logic level, not a power connection. Power the AP through PoE and connect only RX, TX, and GND. Never connect the adapter's VCC, 3V3, or 5V lead to pin 1 or any other AP header pin. Never use RS-232 voltage levels.

---

## ⚠️ Flash / recovery warnings

- **Back up the ART partition** (Wi-Fi calibration + MAC) before touching anything. Do **not** erase/overwrite it.
- Vendor firmware uses **RSA-signed, AES-CBC** cloud format → `_nosign_` and renamed files are **rejected** by stock web recovery.
- A/B layout: `rootfs` (A) / `rootfs_1` (B).

---

## 🔨 Build from source

The image is reproducible from the sources, `config.seed` and pinned feeds in
[`lede/`](build/README.md):

```sh
git clone https://github.com/circassion/Lede-mr47be-v2.git
cd openwrt-mr47be-v2
./lede/build.sh
```

Vendor Wi-Fi firmware and the stock 1.1.11 transition payload are not
distributed; see [build/README.md](build/README.md) for details.

---

## 🔁 Changes in v105

| Area | v102 – v104 | v105 |
|---|---|---|
| Switching WAN protocol in LuCI (DHCP ↔ PPPoE) | WAN stayed silent until the next reboot | **applies within seconds, no reboot** |
| WAN MAC | netifd re-applied it on every interface "up"; the QCA8084 WAN port could stop forwarding | written once at boot into `/etc/mr47be-wan.mac`, applied before netifd starts |
| `board.d/01_leds` | entries for pins that are not LED outputs on this board | removed; power LEDs + LAN link LED only |
| `sysupgrade` | — | `/etc/mr47be-wan.mac` is preserved, so the MAC survives upgrades |

The MAC value itself does not change; only the moment it is written does.
Protocol changes, cable re-plugs and `network reload` no longer leave the WAN
port in a state where it links at 2.5 Gb/s but forwards nothing.

The transition image is accepted by the stock web UI on **1.1.11** and on the
newer **1.2.x** builds — no downgrade step. What Mercusys blocks is a
**stock-to-stock** downgrade (a unit on 1.2.x cannot install 1.1.11 from the
stock web UI); the transition image is not affected. Stock stays in its own UBI
slot, so `fw_setenv tp_boot_idx 0` boots it again. The upgrade and recovery procedures
are in [INSTALL_EN.md](INSTALL_EN.md) / [KURULUM_TR.md](KURULUM_TR.md).

---

## 🔁 Changes in v102

| Area | v101 | v102 |
|---|---|---|
| Default LAN | `192.168.5.1/24` | **`192.168.1.1/24`** (OpenWrt default) |
| Wi-Fi on first boot | on, WPA3, shared key `12345678` | **off, no key**; enable the band and set your own key |
| LuCI default theme | Vantage | **bootstrap** (Vantage stays installed and selectable) |

The default LAN address is now the OpenWrt standard. The `95-mr47be-lan-ip`
uci-defaults script that forced `192.168.5.1` was removed, and
`board.d/02_network` uses `ucidef_set_interface_lan "lan"`, so
`config_generate` supplies `192.168.1.1`.

A fixed, publicly known Wi-Fi key must not ship in a downloadable image, so the
radios are now defined but disabled. Enabling a radio without setting a key
would create an open network; LuCI asks for the key when you enable it.

---

## 📚 Documentation

| File | Content |
|---|---|
| [docs/RELEASE_NOTES.md](docs/RELEASE_NOTES.md) | full release notes, version history, what works |
| [docs/MR47BE-V2_GPIO.md](docs/MR47BE-V2_GPIO.md) | GPIO map: LEDs, button, MDIO, PCIe, UART, LED service |
| [INSTALL_EN.md](INSTALL_EN.md) · [KURULUM_TR.md](KURULUM_TR.md) · [INSTALL_RU.md](INSTALL_RU.md) | installation from stock (1.1.11 / 1.2.x) |
| [FLASH_RECOVERY_EN.md.md](FLASH_RECOVERY_EN.md.md) · [GECIS_KURTARMA_TR.md.md](GECIS_KURTARMA_TR.md.md) | UART / TFTP recovery |
| [build/README.md](build/README.md) | how the image is produced (patch series, config, feeds) |

---

## ⚖️ Trademark notice

This is an unofficial community build and is **not affiliated with, produced by
or endorsed by the OpenWrt project**. *OpenWrt* is a registered trademark owned
by Software Freedom Conservancy (SFC).

---

## 📄 License / Lisans

| İçerik | Lisans |
|---|---|
| Özgün betikler ve hedef dosyalar | **GPL-2.0-or-later** |
| Linux/OpenWrt yamaları | **GPL-2.0-only** |
| Device tree kaynakları (`*.dts`) | **GPL-2.0-or-later OR BSD-3-Clause** |
| Belgeler (`*.md`) | **CC BY-SA 4.0** |
| Qualcomm Wi-Fi firmware | **Repo'da yok** (proprietary; [LICENSING.md](LICENSING.md)) |
| OpenWrt / Linux / LuCI | Kendi lisansları (build sırasında indirilir, repo'da tutulmaz) |

Tam metinler: [LICENSES](LICENSES) · Bileşen eşlemesi: [LICENSING.md](LICENSING.md)


********************************************************************************************************

https://openwrt.org/toh/mercusys/mr47be_v2

https://forum.openwrt.org/t/openwrt-on-the-mercusys-mr47be-v2-ipq5332-be9300-community-build-v102/256145

********************************************************************************************************

## 🙏 Credits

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
- https://github.com/LycorisWave/openwrt-mr47be-v2
---

📄 LICENSE
See [LICENSING.md](LICENSING.md) for the exact per-component terms.

## ⚠️ Disclaimer

Experimental community port. Flashing custom firmware can permanently damage the device. 
Always keep a backup of the original firmware, NAND partitions, and especially the ART calibration data. 
**Use UART recovery whenever possible.**

🤝 CONTRIBUTING
Please open an Issue or submit a Pull Request for bug reports, test results, and contributions.

✍️ NOTE 
This port is still in development. Wi-Fi and all Ethernet ports are not yet fully functional. 
Your feedback is highly valuable.






