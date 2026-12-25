# Reproducible build — MR47BE V2 (7.3.11)

This directory is the build recipe/notes for the **7.3.11** kernel port of the
Mercusys MR47BE v2 OpenWrt image.

The `build/` directory in this repo remains the 6.18.71 recipe/history.

## Base

| Item | Value |
|---|---|
| Kernel | **7.3.11** (`target/linux/generic/kernel-7.3`, testing kernel) |
| Base tree | owrt73 `qualcommbe` branch (qualcommbe/ipq53xx target) |
| Target / board | `qualcommbe/ipq53xx` / `mercusys,mr47be-v2` |
| Config | `config.seed` (diffconfig from the 7.3.11 build) |

## What was ported / required

- MR47BE v2 DTS/image/base-files carried to 7.3.11 (`ipq5332-mr47be-v2.dts`, `image/ipq53xx.mk`, ipq53xx base-files, QCA8386 DSA driver).
- `2008` `qcom_scm` IPQ5332 PAS metadata V2/size handling adapted to 7.3.11 API.
- `2090` `mdt_loader`: pass split `.mdt` verbatim for IPQ5332.
- `2091` `qcom_scm`: PAS auth_and_reset failure logging.
- `2012` IPQ5332 q6 bringup DTS nodes (context-adjusted).
- wcss-sec userpd bootargs (SMEM) + tzlog adapted manually for the 7.3.11 `qcom_pas` driver. This fixed the observed `q6wcss` userpd crash (`fatal error without message` / `-5/-110`) on the first 7.3.11 boot test.
- `0463` tag_qca rx-VLAN hunk context-adjusted for 7.3.11.

## Left out in this build (needs clean re-port)

- `0372/0378` PPE/EDMA
- `0374/0379` EDMA tx queue/IRQ spread
- `2094` original 6.18 patch form (replaced by manual 7.3.11 adaptation)
- `2030` duplicate qpic_nand/qpic_bam DTS nodes (already present in 7.3.11)

## Transition image (stock WebUI)

The transition image is a template+UBI package. When rebuilding it, insert the
factory UBI at the template's **actual `UBI#` offset** (detect it from the
template) instead of hardcoding an offset. A wrong fixed offset corrupts the
template header and stock WebUI reports firmware check failure.

## Notes

- No personal data, credentials, MAC/IP/PPPoE secrets, or tokens are included.
- Build is a snapshot/testing-kernel port; verify on-device before relying on it.
