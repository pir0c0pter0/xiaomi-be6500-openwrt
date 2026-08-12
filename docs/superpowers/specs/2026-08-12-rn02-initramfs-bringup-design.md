# Xiaomi BE6500 RN02 Initramfs Bring-up Design

**Date:** 2026-08-12

**Program goal:** Complete the OpenWrt port for all hardware exposed by the Xiaomi BE6500 RN02, without waiting for upstream IPQ53xx support to merge.

**This cycle:** Produce and locally validate the first RN02-specific OpenWrt initramfs FIT image. It must boot from RAM through the stock U-Boot console and must not generate, enable, or automatically invoke an RN02 persistent installation path.

## Program decomposition

The complete port is split into ordered subprojects because each depends on evidence produced by the previous one:

1. Initramfs serial boot.
2. Read-only NAND enumeration with the stock partition map.
3. PPE/EDMA plus QCA8386 DSA Ethernet, starting with one LAN port and then all exposed ports and speeds.
4. Reset/mesh buttons and the RGB PWM LED.
5. IPQ5332 integrated 2.4 GHz radio.
6. Active QCN9224 PCIe 5 GHz radio, followed by MLO.
7. Recovery-proven persistent A/B installation while retaining a known-good stock bank.

Each subproject gets its own implementation plan and review gate. A later subproject cannot weaken an earlier safety gate.

## Upstream baseline

The implementation uses `openwrt/openwrt` `main` and kernel 6.18. It does not wait for an OpenWrt release or merge.

The open `openwrt/openwrt#23161` series is treated as a temporary dependency because it already supplies the `qualcommbe/ipq53xx` subtarget and the IPQ5332 PCIe, NSSCC, PPE, and image plumbing required by later phases. The local OpenWrt branch rebases that series onto the current `main`, then carries RN02 commits on top. If a rebase is temporarily impossible, its last CI-passing head `9b2c9d215cc2becb94aa800f8f06bf8798ac68db` is the fallback baseline; development still does not wait for the PR.

The RN02-specific diff remains separate from the dependency commits so the series can be dropped cleanly after equivalent support lands upstream.

## Repository layout

- The public coordination repository remains this repository.
- The OpenWrt checkout lives at `upstream-openwrt/`, as already declared by the project, and stays ignored by the coordination repository.
- The OpenWrt checkout uses its own `rn02-port` branch; implementation is never performed on OpenWrt `main`.
- No generated firmware, downloads, build directories, or per-unit data are committed to the public coordination repository.

## First RN02 device definition

The first device definition adds only:

- `target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts`
- an RN02 device entry in `target/linux/qualcommbe/image/ipq53xx.mk`

The DTS contains:

- `model = "Xiaomi BE6500 (RN02)"`;
- `compatible = "xiaomi,rn02", "qcom,ipq5332-ap-mi01.2", "qcom,ipq5332"`;
- 512 MiB RAM at `0x40000000`;
- the fixed reserved-memory regions from the sanitized live DT that protect bootloader, TrustZone, SMEM, WCSS, Q6, and QCN9224 memory;
- `serial0` mapped to the mainline `blsp1_uart0` node at `0x078af000`;
- `stdout-path = "serial0:115200n8"` and `console=ttyMSM0,115200n8`;
- 32 kHz sleep and 24 MHz XO clock frequencies;
- only `blsp1_uart0` enabled.

The first DTS deliberately omits or leaves disabled NAND, UBI, PPE/EDMA, MDIO, QCA8386, PCIe, both Wi-Fi paths, buttons, and the PWM RGB LED. None is required to prove CPU, memory, interrupt, timer, and serial initialization.

## Initramfs-only image contract

The RN02 device entry builds an ARM64 FIT containing the compressed kernel, RN02 DTB, and initramfs. Its FIT configuration has a stable RN02-specific name so stock U-Boot can select it explicitly.

The RN02 entry defines no `factory`, `sysupgrade`, UBI, or raw NAND image. It adds no upgrade script, U-Boot environment script, A/B flag logic, or persistent root filesystem recipe.

The standard OpenWrt initramfs still contains generic maintenance commands such as `sysupgrade`, `mtd`, UBI tools, and U-Boot environment tools. They are not an RN02 installation path: the RN02 DT exposes no NAND controller, the qualcommbe platform upgrade handler rejects `xiaomi,rn02`, and this gate never invokes them. Their presence does not authorize their use on the router.

The build selects only `qualcommbe/ipq53xx`, the RN02 device, and initramfs. Wi-Fi firmware and board data are excluded from this image.

## Local validation

The build passes only when all of these checks succeed:

1. The rebased OpenWrt baseline applies without unresolved conflicts.
2. Kernel patches and the `qualcommbe/ipq53xx` target compile successfully.
3. The RN02 DTS compiles without new errors.
4. `dumpimage -l` shows one AArch64 kernel image, the RN02 FDT, the initramfs embedded in that kernel image, and the RN02 FIT configuration.
5. Decompiling the built DTB confirms the compatible chain, 512 MiB memory, reserved regions, and UART selection.
6. The compiled DTB exposes no NAND/QPIC node and the qualcommbe platform upgrade handler has no RN02 case, so its default path rejects the board.
7. The RN02 output directory contains no filename matching `factory`, `sysupgrade`, `ubi`, or `nand`.
8. The OpenWrt branch contains no per-unit MAC, ART, bdata, serial, SSID, private address, key, or secret.

The build report records the OpenWrt base SHA, dependency PR head SHA, RN02 commit SHA, build command, artifact path, size, and SHA-256.

## Hardware validation gate

The user has confirmed physical UART access. Before loading the image, collect the stock U-Boot output of `version`, `bdinfo`, `printenv bootargs`, `help tftpboot`, `help bootm`, and `help iminfo`. These commands are read-only.

After a read-only `printenv bootargs` confirms the stock `ubi.mtd=...`, `root=mtd:...`, and `rootwait` arguments, the separately authorized first RAM-only test must set only `setenv bootargs 'console=ttyMSM0,115200n8'` in volatile memory. Run `printenv bootargs` again and require that `ubi.mtd`, `root=mtd`, and `rootwait` are absent. Never run `saveenv`, `nand write`, `ubi write`, `mtd`, `sysupgrade`, or `fw_setenv`, and do not execute any command that changes flash or the A/B flags.

This section documents the hardware gate only; this documentation change authorizes neither booting nor flashing.

The hardware pass condition is a stable serial log and an interactive initramfs shell. NAND and Ethernet are not part of this first pass. A power cycle must return directly to the untouched stock firmware.

## Failure handling

- FIT rejected by U-Boot: preserve the complete UART log and adjust only FIT layout/configuration.
- No kernel output: verify load address, FIT selection, UART alias, and early console before enabling another peripheral.
- Panic before shell: preserve the complete log and fix the minimal DTS or kernel configuration.
- Any indication of an automatic UBI attach or persistent write path: stop the boot attempt and remove that path before retrying.

Failures do not justify enabling NAND, Ethernet, or Wi-Fi early.

## Out of scope for this cycle

NAND support is separate because Linux/OpenWrt 6.18 lacks an official `qcom,ipq5332-nand` path matching the live RN02 DT. The next subproject will port the smallest necessary downstream support, expose every stock partition as read-only, and compare `/proc/mtd` byte-for-byte before permitting UBI inspection.

QCA8386 support is separate because it is absent from official OpenWrt. The Ethernet subproject will adapt the existing downstream QCA8386/MHT MDIO and DSA work to kernel 6.18 rather than introducing QCA SSDK or proprietary NSS offload into the initial boot.

Wi-Fi board data is separate and will use only the board-generic sanitized files already present in `port-intel/`; per-unit ART and bdata remain private and uncommitted.
