# Xiaomi BE6500 RN02 OpenWrt Port

Public work-in-progress repo for bringing OpenWrt to the Xiaomi BE6500, model
RN02.

Current status (2026-08-12):

- Sanitized hardware intel is included in `port-intel/`.
- The first RN02-specific OpenWrt initramfs FIT builds successfully on kernel
  6.18 using the rebased IPQ53xx dependency series from OpenWrt PR #23161.
- The public RN02 source change is exported in `patches/openwrt/`; the local
  OpenWrt checkout and generated firmware remain ignored by git.
- Local FIT, DTB, embedded-initramfs, metadata, checksum, and privacy checks
  pass. Hardware boot is not proven yet.
- UART is available for the next read-only U-Boot capability capture.
- NAND flashing remains forbidden until initramfs boot and recovery are proven.

Read `AGENTS.md`, `PORT_PLAN.md`,
`docs/status/2026-08-12-rn02-initramfs.md`, and `port-intel/FINDINGS.md` first.
