# BE6500 RN02 OpenWrt Port Plan

Status date: 2026-08-12.

## Current Ground Truth

- Device: Xiaomi BE6500, model RN02, stock MiWiFi/QSDK firmware, rooted.
- Live DT compatible: `qcom,ipq5332-ap-mi01.2`, `qcom,ipq5332`.
- Stock runtime: kernel 5.4.213, 32-bit armv7 userland, but silicon is ARMv8. OpenWrt should target aarch64.
- Flash: 128 MiB NAND, dual rootfs A/B:
  - `rootfs` at `0x01040000`, size `0x02a00000`
  - `rootfs_1` at `0x03a40000`, size `0x02a00000`
  - `0:ART` at `0x00e00000`, size `0x00200000`
  - `bdata` at `0x06440000`, size `0x00080000`
- Wi-Fi exposed by stock:
  - IPQ5332 built-in radio: 2.4 GHz, `phy4`
  - Active QCN9224 PCIe endpoint: vendor/device `17cb:1109`, 5 GHz 160 MHz, `phy5`
  - MLO virtual phy: `mld-phy0`
  - The live DT also has a second QCN9224 node, but it is `disabled` on this unit.
- Ethernet/switch: QCA8386 + QCA SSDK + proprietary NSS/PPE offload in stock.
- Buttons:
  - reset: GPIO 43, active-low, stock keycode `KEY_RESTART`
  - mesh: GPIO 16, active-low, stock keycode `BTN_9`
- LED:
  - stock exposes one RGB LED at `/sys/class/leds/rgb`
  - DT uses `pwm-rgb`; orange = PWM channel 0, white = PWM channel 2, period 50000 ns.

## Upstream Status Checked

- OpenWrt `main` at `a27a3fea752e12b68253baafb93864b29fa46896` uses kernel 6.18 for both `qualcommax` and `qualcommbe`.
- Official `qualcommax` has subtargets `ipq807x ipq60xx ipq50xx`; official `qualcommbe` has only `ipq95xx` and no RN02 profile.
- Open PR #23161 adds a CI-passing `qualcommbe/ipq53xx` subtarget plus IPQ5332 PCIe, NSSCC, PPE, and Ubiquiti U7 Pro XGS support. RN02 development uses this series without waiting for merge.
- Official OpenWrt has no QCA8386 driver, QCN9224/RN02 board-data package, or `qcom,ipq5332-nand` path matching the live RN02 DT.
- Downstream TIP/WLAN-AP carries QCA8386/MHT MDIO and DSA work for kernel 6.6; it is reference material for the later Ethernet phase, not part of the first boot.

## Implementation Status

- OpenWrt PR #23161 was rebased as ten unchanged patches onto pinned `main` commit `a27a3fea752e12b68253baafb93864b29fa46896`.
- RN02 source commit `b36bff1602da3ed6d31605a5ab621fc90ecabb23` adds only the serial-first DTS and initramfs-only profile. Its public export is under `patches/openwrt/`.
- The final local FIT is 8,257,536 bytes with SHA-256 `f51974b685145cf8d035e8cf680e2e6efb16e42f8ce1c8ee44118bb3e0b9cc9f` and internal revision `r35209+555-1a289c47a8`.
- FIT, embedded initramfs, compiled DTB, metadata, and checksums pass local validation. Exactly one RN02 initramfs image exists and no RN02 persistent image exists.
- The standard initramfs contains generic maintenance binaries, but the compiled RN02 DTB exposes no NAND/QPIC node, the qualcommbe upgrade handler rejects RN02, and no gate invokes those tools.
- Hardware boot remains unproven. A passive capture found the USB UART adapter but received no bytes; no command was sent to the router.

## Safety Rule

Do not flash NAND until initramfs boot is proven.

The first boot target must be an initramfs image over U-Boot/TFTP/serial. If there is no working serial/U-Boot recovery path, stop before any write to `rootfs` or `rootfs_1`.

## Hardware Validation Gate

After a read-only `printenv bootargs` confirms the stock `ubi.mtd=...`, `root=mtd:...`, and `rootwait` arguments, the separately authorized first RAM-only test must set only `setenv bootargs 'console=ttyMSM0,115200n8'` in volatile memory. Run `printenv bootargs` again and require that `ubi.mtd`, `root=mtd`, and `rootwait` are absent. Never run `saveenv`.

This section documents the hardware gate only; this documentation change authorizes neither booting nor flashing.

## Port Phases

### 1. Build Tree

Create the ignored `upstream-openwrt/` checkout on its own `rn02-port` branch.

Initial staging choice:

- start from current OpenWrt `main`;
- rebase the ten commits from open PR #23161 to obtain `qualcommbe/ipq53xx` and the IPQ5332 dependency stack;
- keep each RN02 change as a separate commit on top so the dependency series can be dropped after upstream merge;
- build only the RN02 initramfs FIT in the first cycle.

### 2. Serial-Only RN02 DTS

Create `ipq5332-xiaomi-rn02.dts` with only:

- model and compatible chain;
- 512 MiB memory and the fixed live reserved-memory regions;
- the stock console UART at `0x078af000`;
- 32 kHz sleep and 24 MHz XO clocks.

Leave NAND/UBI, PPE/EDMA, MDIO/QCA8386, PCIe, Wi-Fi, buttons, and PWM LED disabled or absent. The first DTS proves CPU, memory, timers, interrupts, and serial; it does not prove storage or networking.

### 3. Serial Initramfs Gate

Build only an initramfs FIT. Do not define RN02 factory, sysupgrade, UBI, raw NAND, or persistent rootfs images.

Pass condition:

- stock U-Boot accepts the FIT loaded into RAM;
- the kernel produces a stable serial log;
- an interactive initramfs root shell is available;
- a power cycle returns to untouched stock firmware.

Fail condition:

- U-Boot rejects the FIT;
- no kernel serial output;
- kernel panic before the root shell;
- any automatic UBI attach or persistent write path appears.

### 3.1 Read-Only NAND Gate

Only after the serial initramfs gate passes:

- port the smallest IPQ5332 NAND support required by the RN02;
- expose every fixed partition from `port-intel/intel/mtd.txt` as read-only;
- compare `/proc/mtd` offsets and sizes byte-for-byte with stock;
- keep UBI detached and forbid erase/write operations.

### 4. Ethernet Gate

Ethernet is likely the hardest early blocker.

Start with the simplest target:

- get one copper port working without NSS/PPE
- do not chase 2.5G or hardware offload first
- QCA8386 may require downstream QCA SSDK or new driver work, because official OpenWrt tree currently has no obvious QCA8386 support

Pass condition:

- link up on one LAN port
- ping from host to initramfs
- no switch resets/panics under light traffic

### 5. Wi-Fi Gate

Only after initramfs + Ethernet:

- internal IPQ5332 2.4 GHz first
- active QCN9224 PCIe 5 GHz second
- MLO last

Use `wifi-board-data/` from `port-intel/` as reference. Do not publish or depend on per-unit ART/bdata unless a porter specifically needs structure, not values.

### 6. Persistent Install

Only after repeated initramfs boots and recovery are proven:

- write OpenWrt to the inactive A/B rootfs bank
- preserve the known-good stock bank
- switch `flag_boot_rootfs` only after verifying the inactive bank image layout
- document exact rollback command before first write

## Immediate Next Step

Power-cycle the RN02 while capturing UART at 115200 8N1, interrupt U-Boot only when explicitly authorized, and collect the read-only output of `version`, `bdinfo`, `printenv bootargs`, `help tftpboot`, `help bootm`, and `help iminfo`. Use that evidence to choose safe transient load/server addresses. Do not start RAM/TFTP boot, write NAND, or save the U-Boot environment until this gate is reviewed.
