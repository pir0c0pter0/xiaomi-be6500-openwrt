# Workspace

Open a clone of this repository in Codex:

```bash
cd /path/to/xiaomi-be6500-openwrt
```

Important paths:

- Public repo: `.`
- Ignored OpenWrt tree: `./upstream-openwrt`
- Exported RN02 patch: `./patches/openwrt/`
- Sanitized hardware intel: `./port-intel`
- Build and validation record: `./docs/status/2026-08-12-rn02-initramfs.md`

Start by reading:

1. `AGENTS.md`
2. `PORT_PLAN.md`
3. `docs/status/2026-08-12-rn02-initramfs.md`
4. `port-intel/FINDINGS.md`

Build only the initramfs profile. Do not generate, transfer, or flash an RN02
factory, sysupgrade, UBI, NAND, or persistent rootfs image.
