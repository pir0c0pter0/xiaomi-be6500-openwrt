# Xiaomi BE6500 RN02 Initramfs Bring-Up Record

Date: 2026-08-12

Status: source and local build validation complete; hardware boot not yet tested.

## Safety Result

- No router command was run.
- No NAND, UBI, U-Boot environment, or A/B flag was written.
- Stock rootfs A/B remains untouched.
- The final output contains one RN02 initramfs FIT and no RN02 factory,
  sysupgrade, UBI, NAND, or persistent rootfs image.
- No per-unit MAC, ART, bdata, serial, SSID, private address, key, or secret was
  added.

## Source Baseline

| Component | Revision |
| --- | --- |
| OpenWrt pinned `main` | `a27a3fea752e12b68253baafb93864b29fa46896` |
| PR #23161 old base | `1a289c47a817ab2e202f25854e1893d21b6dd483` |
| PR #23161 original head | `9b2c9d215cc2becb94aa800f8f06bf8798ac68db` |
| Rebased ten-patch dependency head | `51883814830472865246ca327a1daa62aafd4214` |
| RN02 source commit | `b36bff1602da3ed6d31605a5ab621fc90ecabb23` |
| OpenWrt internal revision | `r35209+555-1a289c47a8` |

`git range-diff` reports `=` for all ten dependency patches. The PR carries one
pre-existing trailing space in `target/linux/qualcommbe/ipq53xx/target.mk`; the
rebase and RN02 change did not introduce another whitespace error.

The RN02 commit is exported as
`patches/openwrt/0001-qualcommbe-ipq53xx-add-Xiaomi-BE6500-RN02-initramfs.patch`.
Generated firmware is intentionally not committed.

## RN02 Change

The patch creates `target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts` and
adds `Device/xiaomi_rn02` to
`target/linux/qualcommbe/image/ipq53xx.mk`.

The DTS enables only the stock console path needed for first boot. It defines:

- compatible chain `xiaomi,rn02`, `qcom,ipq5332-ap-mi01.2`, `qcom,ipq5332`;
- 512 MiB RAM at `0x40000000`;
- the fixed sanitized reserved-memory regions;
- UART `serial@78af000`, pinctrl, and 115200 8N1 console;
- 32 kHz sleep and 24 MHz XO clocks.

NAND/UBI, PPE/EDMA, MDIO/QCA8386, PCIe, Wi-Fi, buttons, and PWM RGB LED are
absent or disabled in this phase.

The device profile explicitly sets the DTS name because the qualcommbe default
derived the nonexistent `ipq5332-rn02.dts`. `FILESYSTEMS :=` is intentionally
empty: qualcommbe otherwise inherits `IMAGES := sysupgrade.bin` and generated a
forbidden persistent image during the negative safety test.

The standard OpenWrt initramfs includes generic `sysupgrade`, MTD/UBI, and
U-Boot environment maintenance tools. They are inert in this gate: the compiled
RN02 DTB exposes no NAND/QPIC controller, the qualcommbe `platform.sh` contains
no `xiaomi,rn02` case and returns “Sysupgrade is not supported on your board
yet” from both default check/upgrade paths, and no boot script invokes these
tools. Never run them on the router.

## Reproducing the Source Tree

From the coordination repository:

```bash
git clone https://github.com/openwrt/openwrt.git upstream-openwrt
git -C upstream-openwrt fetch origin a27a3fea752e12b68253baafb93864b29fa46896
git -C upstream-openwrt fetch origin 9b2c9d215cc2becb94aa800f8f06bf8798ac68db
test "$(git -C upstream-openwrt rev-parse FETCH_HEAD)" = \
  9b2c9d215cc2becb94aa800f8f06bf8798ac68db
git -C upstream-openwrt switch -c rn02-port \
  9b2c9d215cc2becb94aa800f8f06bf8798ac68db
git -C upstream-openwrt rebase --onto \
  a27a3fea752e12b68253baafb93864b29fa46896 \
  1a289c47a817ab2e202f25854e1893d21b6dd483
git -C upstream-openwrt am \
  ../patches/openwrt/0001-qualcommbe-ipq53xx-add-Xiaomi-BE6500-RN02-initramfs.patch
```

The recorded feed revisions are:

| Feed | Revision |
| --- | --- |
| packages | `95875218de25e6340251910a8c996e5a811c69b8` |
| luci | `31748dcc2aea830ab360e88448a29906596fef64` |
| routing | `4b9891b9136259f93294a424507ed24c5e8c1cbd` |
| telephony | `5d68d53c160a325ea9d03fce393e051573bcc736` |
| video | `a951381b6c58b9b1eb087f09c9a20cff4ffe8063` |

After `./scripts/feeds update -a`, check out those commits in their respective
`feeds/<name>` repositories, run `./scripts/feeds update -i`, then
`./scripts/feeds install -a`.

Seed `.config` with:

```text
CONFIG_TARGET_qualcommbe=y
CONFIG_TARGET_qualcommbe_ipq53xx=y
CONFIG_TARGET_qualcommbe_ipq53xx_DEVICE_xiaomi_rn02=y
CONFIG_TARGET_ROOTFS_INITRAMFS=y
```

The successful Fedora toolbox build used GNU `patch` and `ncurses-devel`, then:

```bash
make defconfig
make download -j"$(nproc)"
make -j"$(nproc)" V=s
```

## Problems Found and Resolved

1. The immutable host lacked GNU `patch` and ncurses development files. The
   existing `kernel-build` toolbox was reused and only `ncurses-devel` was
   installed there.
2. The default qualcommbe DTS derivation looked for `ipq5332-rn02.dts`.
   `DEVICE_DTS := ipq5332-xiaomi-rn02` fixes the source name.
3. `Device/Default` inherited a squashfs sysupgrade output. Empty
   `FILESYSTEMS` suppresses that image loop while preserving initramfs.
4. qualcommbe embeds initramfs in the kernel and does not enable
   `separate_ramdisk`; validation therefore checks `CONFIG_INITRAMFS_SOURCE`
   instead of requiring a standalone FIT RAMDisk node.
5. The negative sysupgrade test left stale `profiles.json` metadata. Final
   metadata and checksums were regenerated from the single current image JSON.
6. The first repack used a cached pre-commit `base-files` package and embedded
   revision `+554`. Rebuilding `base-files`, package rootfs, kernel/FIT,
   metadata, and checksums produced coherent revision `+555` throughout.
7. Stock U-Boot bootargs request `ubi.mtd`, `root=mtd`, and `rootwait` without
   the serial console. A later authorized RAM-only boot must replace them only
   in volatile memory and must never run `saveenv`.

## Final Artifact and Checks

Local artifact:

```text
upstream-openwrt/bin/targets/qualcommbe/ipq53xx/
openwrt-qualcommbe-ipq53xx-xiaomi_rn02-initramfs.itb
```

| Property | Value |
| --- | --- |
| Size | `8257536` bytes |
| SHA-256 | `f51974b685145cf8d035e8cf680e2e6efb16e42f8ce1c8ee44118bb3e0b9cc9f` |
| Kernel | Linux 6.18.41, AArch64, LZMA |
| Load/entry | `0x41000000` |
| FIT configuration | `config-rn02` |
| DTB | `fdt-1`, 18,774 bytes |
| Rootfs | initramfs embedded in `kernel-1` |

Fresh validation confirmed:

- all entries in `sha256sums` pass;
- `profiles.xiaomi_rn02.images` contains exactly one kernel/initramfs entry;
- rootfs, `version.buildinfo`, `profiles.json`, and extracted firmware identity
  strings all report revision `r35209+555-1a289c47a8`;
- the FDT extracted from the FIT is byte-identical to the compiled RN02 DTB;
- the compiled DTB contains the expected compatible chain, RAM, UART, clocks,
  and reserved-memory values;
- the compiled DTB contains no NAND/QPIC node and the platform upgrade handler
  rejects RN02 through both default paths;
- no final RN02 filename or metadata contains factory, sysupgrade, UBI, or NAND;
- the exported patch applies over the pinned dependency head and reproduces the
  RN02 source tree.

## UART State and Next Gate

The host detected a CH340-class adapter as `/dev/ttyUSB0` at 115200 8N1. A
passive capture received zero bytes, so the router was not booting or its TX/GND
path was inactive. No key or command was transmitted.

On the next powered boot, capture the complete log and, after separately
authorizing interruption of U-Boot, collect only read-only capability output:

```text
version
bdinfo
printenv bootargs
help tftpboot
help bootm
help iminfo
```

Before any later RAM/TFTP boot, confirm safe load/server addresses. If stock
bootargs contain `ubi.mtd`, `root=mtd`, or `rootwait`, set only this volatile
value and verify it before booting:

```text
setenv bootargs 'console=ttyMSM0,115200n8'
printenv bootargs
```

Never run `saveenv`, `nand write`, `ubi write`, `mtd`, `sysupgrade`, or
`fw_setenv`. The next pass condition is a stable serial log and interactive
initramfs shell followed by a power cycle back to untouched stock firmware.

## Remaining Port Work

The complete port is not finished. After the serial initramfs gate:

1. add the smallest read-only IPQ5332 NAND support and compare `/proc/mtd` to
   stock byte-for-byte;
2. port PPE/EDMA and QCA8386 DSA Ethernet;
3. add buttons and RGB PWM LED;
4. bring up the integrated IPQ5332 2.4 GHz radio;
5. bring up the active QCN9224 PCIe 5 GHz radio, then MLO;
6. design persistent A/B installation only after recovery is proven.
