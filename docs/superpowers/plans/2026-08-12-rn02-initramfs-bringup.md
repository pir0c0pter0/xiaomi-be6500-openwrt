# Xiaomi BE6500 RN02 Initramfs Bring-up Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and locally validate an RN02-specific OpenWrt initramfs FIT that can be loaded through stock U-Boot without producing or automatically invoking a persistent installation image.

**Architecture:** Use OpenWrt `main` at `a27a3fea752e12b68253baafb93864b29fa46896`, rebase the ten commits from PR `openwrt/openwrt#23161` head `9b2c9d215cc2becb94aa800f8f06bf8798ac68db`, and keep the RN02 change as one commit on top. The RN02 DTS enables only RAM, protected reserved-memory, clocks, and the stock UART; the image profile exposes only an initramfs FIT.

**Tech Stack:** OpenWrt build system, Linux 6.18, ARM64 Device Tree, U-Boot FIT, POSIX shell validation commands.

## Global Constraints

- Do not flash NAND or run any router command that writes flash, U-Boot environment, UBI, MTD, `rootfs`, `rootfs_1`, ART, or bdata.
- The only firmware artifact for RN02 in this cycle is an initramfs `.itb`; no RN02 factory, sysupgrade, UBI, raw NAND, or persistent root filesystem image may exist.
- Keep NAND, UBI, PPE/EDMA, MDIO, QCA8386, PCIe, Wi-Fi, buttons, and PWM LED disabled or absent from the first RN02 DTS.
- Use `port-intel/` as the source of truth for RAM, reserved-memory, compatible strings, UART, and later hardware phases.
- Never add per-unit ART, bdata, MACs, serials, SSIDs, private addresses, keys, or secrets.
- The coordination repository is this repository (`.`) on branch `rn02-port` during implementation.
- The ignored OpenWrt checkout is `upstream-openwrt/` inside that worktree and must use its own branch named `rn02-port`.
- Do not wait for PR `#23161`: rebase it onto the pinned main commit; if that rebase conflicts, use its CI-passing head unchanged and continue.

---

### Task 1: Refresh the port source of truth

**Files:**
- Modify: `PORT_PLAN.md`

**Interfaces:**
- Consumes: the approved design at `docs/superpowers/specs/2026-08-12-rn02-initramfs-bringup-design.md`.
- Produces: a current `PORT_PLAN.md` that later tasks and future port phases can trust.

- [ ] **Step 1: Run the checks that expose the stale plan**

Run:

```bash
test "$(sed -n '3p' PORT_PLAN.md)" = "Status date: 2026-08-12."
! rg -n 'temporary `qualcommax/ipq53xx`|kernel 6\.12|at least one LAN path' PORT_PLAN.md
rg -n 'qualcommbe/ipq53xx|PR #23161|serial-only|read-only NAND' PORT_PLAN.md
```

Expected: at least the first command fails because the current status date is `2026-06-29`.

- [ ] **Step 2: Apply the exact plan corrections**

Use `apply_patch` to make these changes without rewriting unrelated verified hardware facts:

1. Replace the status line with:

```markdown
Status date: 2026-08-12.
```

2. Replace `## Upstream Status Checked` with:

```markdown
## Upstream Status Checked

- OpenWrt `main` at `a27a3fea752e12b68253baafb93864b29fa46896` uses kernel 6.18 for both `qualcommax` and `qualcommbe`.
- Official `qualcommax` has subtargets `ipq807x ipq60xx ipq50xx`; official `qualcommbe` has only `ipq95xx` and no RN02 profile.
- Open PR #23161 adds a CI-passing `qualcommbe/ipq53xx` subtarget plus IPQ5332 PCIe, NSSCC, PPE, and Ubiquiti U7 Pro XGS support. RN02 development uses this series without waiting for merge.
- Official OpenWrt has no QCA8386 driver, QCN9224/RN02 board-data package, or `qcom,ipq5332-nand` path matching the live RN02 DT.
- Downstream TIP/WLAN-AP carries QCA8386/MHT MDIO and DSA work for kernel 6.6; it is reference material for the later Ethernet phase, not part of the first boot.
```

3. Replace the implementation bullets in `### 1. Build Tree` with:

```markdown
Create the ignored `upstream-openwrt/` checkout on its own `rn02-port` branch.

Initial staging choice:

- start from current OpenWrt `main`;
- rebase the ten commits from open PR #23161 to obtain `qualcommbe/ipq53xx` and the IPQ5332 dependency stack;
- keep each RN02 change as a separate commit on top so the dependency series can be dropped after upstream merge;
- build only the RN02 initramfs FIT in the first cycle.
```

4. Replace `### 2. Minimal RN02 DTS` with:

```markdown
### 2. Serial-Only RN02 DTS

Create `ipq5332-xiaomi-rn02.dts` with only:

- model and compatible chain;
- 512 MiB memory and the fixed live reserved-memory regions;
- the stock console UART at `0x078af000`;
- 32 kHz sleep and 24 MHz XO clocks.

Leave NAND/UBI, PPE/EDMA, MDIO/QCA8386, PCIe, Wi-Fi, buttons, and PWM LED disabled or absent. The first DTS proves CPU, memory, timers, interrupts, and serial; it does not prove storage or networking.
```

5. Replace `### 3. Initramfs Gate` with:

```markdown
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
```

6. Replace `## Immediate Next Step` with:

```markdown
## Immediate Next Step

Rebase PR #23161 onto the pinned OpenWrt main commit, add the serial-only RN02 DTS and initramfs-only device profile, build the `.itb`, and inspect the FIT/DTB locally. Then collect read-only U-Boot capability output over UART before the first RAM/TFTP boot. Do not write NAND or save the U-Boot environment.
```

- [ ] **Step 3: Verify the corrected plan**

Run:

```bash
test "$(sed -n '3p' PORT_PLAN.md)" = "Status date: 2026-08-12."
! rg -n 'temporary `qualcommax/ipq53xx`|kernel 6\.12|at least one LAN path' PORT_PLAN.md
rg -n 'qualcommbe/ipq53xx|PR #23161|Serial-Only RN02 DTS|Read-Only NAND Gate' PORT_PLAN.md
git diff --check
```

Expected: all commands pass.

- [ ] **Step 4: Commit the plan refresh**

```bash
git add PORT_PLAN.md
git commit -m "docs: refresh RN02 port plan"
```

---

### Task 2: Establish the OpenWrt IPQ53xx dependency baseline

**Files:**
- Create: `upstream-openwrt/` as an ignored independent Git checkout.
- No tracked coordination-repository file changes.

**Interfaces:**
- Consumes: OpenWrt main commit `a27a3fea752e12b68253baafb93864b29fa46896`, PR old base `1a289c47a817ab2e202f25854e1893d21b6dd483`, and PR head `9b2c9d215cc2becb94aa800f8f06bf8798ac68db`.
- Produces: `upstream-openwrt/` on branch `rn02-port`, with the ten PR commits rebased on the pinned main commit or the exact CI-passing PR head as the documented fallback.

- [ ] **Step 1: Verify the checkout is absent**

Run from the coordination worktree:

```bash
test ! -e upstream-openwrt
```

Expected: PASS. If the directory exists, report `NEEDS_CONTEXT` rather than deleting or overwriting it.

- [ ] **Step 2: Clone the official OpenWrt repository and fetch the pinned PR**

```bash
git clone https://github.com/openwrt/openwrt.git upstream-openwrt
git -C upstream-openwrt fetch origin a27a3fea752e12b68253baafb93864b29fa46896
git -C upstream-openwrt fetch origin 9b2c9d215cc2becb94aa800f8f06bf8798ac68db
test "$(git -C upstream-openwrt rev-parse FETCH_HEAD)" = "9b2c9d215cc2becb94aa800f8f06bf8798ac68db"
```

Expected: clone and fetch succeed; `FETCH_HEAD` equals the researched CI-passing PR head.

- [ ] **Step 3: Rebase the dependency series without inventing conflict resolutions**

```bash
git -C upstream-openwrt switch --create rn02-port 9b2c9d215cc2becb94aa800f8f06bf8798ac68db
git -C upstream-openwrt rebase --onto a27a3fea752e12b68253baafb93864b29fa46896 1a289c47a817ab2e202f25854e1893d21b6dd483
```

Expected: the ten PR commits replay cleanly.

If the rebase conflicts, run exactly:

```bash
git -C upstream-openwrt rebase --abort
git -C upstream-openwrt switch --force-create rn02-port 9b2c9d215cc2becb94aa800f8f06bf8798ac68db
```

Record the fallback in the task report and continue; do not wait for upstream and do not resolve semantic conflicts speculatively.

- [ ] **Step 4: Verify the baseline**

Run:

```bash
test "$(git -C upstream-openwrt branch --show-current)" = "rn02-port"
test "$(git -C upstream-openwrt rev-list --count a27a3fea752e12b68253baafb93864b29fa46896..HEAD)" = "10" || test "$(git -C upstream-openwrt rev-parse HEAD)" = "9b2c9d215cc2becb94aa800f8f06bf8798ac68db"
git -C upstream-openwrt diff --check a27a3fea752e12b68253baafb93864b29fa46896..HEAD
git -C upstream-openwrt status --short --branch
```

Expected: branch is `rn02-port`, the rebased path has ten commits or fallback HEAD is exact, diff check is clean, and the working tree has no changes.

There is no synthetic setup commit: the rebased upstream commits are this task's commit range.

---

### Task 3: Add and build the serial-only RN02 initramfs profile

**Files:**
- Create: `upstream-openwrt/target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts`
- Modify: `upstream-openwrt/target/linux/qualcommbe/image/ipq53xx.mk`
- Generated, ignored: `upstream-openwrt/.config`, `upstream-openwrt/build_dir/`, `upstream-openwrt/staging_dir/`, `upstream-openwrt/bin/`, `upstream-openwrt/dl/`

**Interfaces:**
- Consumes: the clean `upstream-openwrt` `rn02-port` baseline from Task 2 and mainline labels `blsp1_uart0`, `sleep_clk`, and `xo_board`.
- Produces: device `xiaomi_rn02`, FIT config `config-rn02`, and one locally validated RN02 initramfs `.itb`.

- [ ] **Step 1: Run the source checks before implementation**

Run:

```bash
test -f upstream-openwrt/target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts
rg -n '^define Device/xiaomi_rn02$|^TARGET_DEVICES \+= xiaomi_rn02$' upstream-openwrt/target/linux/qualcommbe/image/ipq53xx.mk
```

Expected: both checks fail because the RN02 files do not exist yet.

- [ ] **Step 2: Create the RN02 DTS exactly**

Create `upstream-openwrt/target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts` with:

```dts
/dts-v1/;

#include <arm64/qcom/ipq5332.dtsi>

/ {
	model = "Xiaomi BE6500 (RN02)";
	compatible = "xiaomi,rn02", "qcom,ipq5332-ap-mi01.2", "qcom,ipq5332";

	aliases {
		serial0 = &blsp1_uart0;
	};

	chosen {
		bootargs = "console=ttyMSM0,115200n8";
		stdout-path = "serial0:115200n8";
	};

	memory@40000000 {
		device_type = "memory";
		reg = <0x0 0x40000000 0x0 0x20000000>;
	};

	reserved-memory {
		wcnss@4a900000 {
			reg = <0x0 0x4a900000 0x0 0x02300000>;
			no-map;
		};

		m3-dump@4cc00000 {
			reg = <0x0 0x4cc00000 0x0 0x00100000>;
			no-map;
		};

		q6-etr-dump@4cd00000 {
			reg = <0x0 0x4cd00000 0x0 0x00100000>;
			no-map;
		};

		q6-caldb@4ce00000 {
			reg = <0x0 0x4ce00000 0x0 0x00500000>;
			no-map;
		};

		mlo-global@4db00000 {
			reg = <0x0 0x4db00000 0x0 0x01100000>;
			no-map;
		};

		qcn9224-pcie0@4ec00000 {
			reg = <0x0 0x4ec00000 0x0 0x02500000>;
			no-map;
		};

		qcn9224-pcie1@51100000 {
			reg = <0x0 0x51100000 0x0 0x02500000>;
			no-map;
		};

		reserved@54800000 {
			reg = <0x0 0x54800000 0x0 0x00080000>;
			no-map;
		};
	};
};

&blsp1_uart0 {
	pinctrl-0 = <&serial_0_pins>;
	pinctrl-names = "default";
	status = "okay";
};

&sleep_clk {
	clock-frequency = <32000>;
};

&xo_board {
	clock-frequency = <24000000>;
};
```

- [ ] **Step 3: Add the initramfs-only device profile exactly**

Append this device block to `upstream-openwrt/target/linux/qualcommbe/image/ipq53xx.mk`:

```make
define Device/xiaomi_rn02
	DEVICE_VENDOR := Xiaomi
	DEVICE_MODEL := BE6500
	DEVICE_VARIANT := RN02
	DEVICE_DTS := ipq5332-xiaomi-rn02
	DEVICE_DTS_CONFIG := config-rn02
	FILESYSTEMS :=
	SOC := ipq5332
	SUPPORTED_DEVICES += xiaomi,rn02
	KERNEL := kernel-bin | lzma
	KERNEL_INITRAMFS := kernel-bin | lzma | \
		fit lzma $$(KDIR)/image-$$(firstword $$(DEVICE_DTS)).dtb with-initrd | pad-to 64k
	KERNEL_INITRAMFS_SUFFIX := .itb
endef
TARGET_DEVICES += xiaomi_rn02
```

These overrides avoid the nonexistent default DTS and suppress the inherited sysupgrade loop.

Do not add `IMAGES`, `IMAGE/*`, `IMAGE_SIZE`, `NAND_SIZE`, UBI, factory, sysupgrade, upgrade scripts, or device packages.

- [ ] **Step 4: Run source-level checks**

Run:

```bash
test -f upstream-openwrt/target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts
rg -n '^define Device/xiaomi_rn02$|^TARGET_DEVICES \+= xiaomi_rn02$' upstream-openwrt/target/linux/qualcommbe/image/ipq53xx.mk
! sed -n '/^define Device\/xiaomi_rn02$/,/^endef$/p' upstream-openwrt/target/linux/qualcommbe/image/ipq53xx.mk | rg -n 'IMAGES|factory|sysupgrade|ubi|nand|ath12k|wifi|qcom-ppe'
! rg -n 'mac-address|local-mac-address|serial-number|ssid|password|private-key' upstream-openwrt/target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts
git -C upstream-openwrt diff --check
```

Expected: all commands pass.

- [ ] **Step 5: Seed the OpenWrt configuration and prepare feeds**

Create ignored `upstream-openwrt/.config` with exactly:

```text
CONFIG_TARGET_qualcommbe=y
CONFIG_TARGET_qualcommbe_ipq53xx=y
CONFIG_TARGET_qualcommbe_ipq53xx_DEVICE_xiaomi_rn02=y
CONFIG_TARGET_ROOTFS_INITRAMFS=y
```

Then run:

```bash
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
```

from `upstream-openwrt/`.

Expected: feeds and configuration complete without errors, and `.config` retains the three RN02 target selections plus initramfs.

- [ ] **Step 6: Build the RN02 initramfs**

Run from `upstream-openwrt/`:

```bash
make download -j"$(nproc)"
make -j"$(nproc)" V=s
```

Expected: build succeeds. On failure, rerun only the failed build once with `make -j1 V=s` to capture the first actionable error; fix root cause in the two RN02 files only when the error is RN02-specific. Report unrelated baseline failures as `BLOCKED`.

- [ ] **Step 7: Validate the generated FIT, DTB, filenames, and privacy contract**

Run from `upstream-openwrt/`:

```bash
test "$(find bin/targets/qualcommbe/ipq53xx -maxdepth 1 -type f -name '*xiaomi_rn02*initramfs*.itb' | wc -l)" = "1"
artifact="$(find bin/targets/qualcommbe/ipq53xx -maxdepth 1 -type f -name '*xiaomi_rn02*initramfs*.itb' -print -quit)"
dumpimage -l "$artifact" | tee /tmp/rn02-dumpimage.txt
rg -n 'Architecture:.*(ARM64|AArch64)' /tmp/rn02-dumpimage.txt
rg -n 'Kernel Image' /tmp/rn02-dumpimage.txt
rg -n 'Configuration.*config-rn02|Default Configuration.*config-rn02' /tmp/rn02-dumpimage.txt
rg -n 'Flat Device Tree' /tmp/rn02-dumpimage.txt
test "$(rg -c '^CONFIG_TARGET_ROOTFS_INITRAMFS=y$' .config)" = "1"
kernel_config="$(find build_dir -type f -path '*/linux-*/.config' -print -quit)"
test -n "$kernel_config"
rg -n '^CONFIG_INITRAMFS_SOURCE=.*root-qualcommbe' "$kernel_config"
rg -n '^CONFIG_INITRAMFS_SOURCE=.*initramfs-base-files' "$kernel_config"
python3 - <<'PY'
import json
import re

with open('bin/targets/qualcommbe/ipq53xx/profiles.json') as stream:

	data = json.load(stream)
images = data['profiles']['xiaomi_rn02']['images']
assert len(images) == 1
image = images[0]
assert image['filesystem'] == 'initramfs'
assert image['type'] == 'kernel'
assert 'xiaomi_rn02' in image['name']
assert 'initramfs' in image['name']
assert not re.search(r'factory|sysupgrade|ubi|nand', json.dumps(image), re.I)
PY
(cd bin/targets/qualcommbe/ipq53xx && sha256sum -c sha256sums)
dtb="$(find build_dir -type f -name 'image-ipq5332-xiaomi-rn02.dtb' -print -quit)"
test -n "$dtb"
dtc -I dtb -O dts -o /tmp/rn02-built.dts "$dtb"
rg -n 'xiaomi,rn02|qcom,ipq5332-ap-mi01\.2|serial@78af000|0x20000000|wcnss@4a900000|qcn9224-pcie0@4ec00000' /tmp/rn02-built.dts
! rg -n 'nand@|qcom,ipq5332-nand|qpic' /tmp/rn02-built.dts
platform_upgrade="build_dir/target-aarch64_cortex-a53_musl/root-qualcommbe/lib/upgrade/platform.sh"
test -f "$platform_upgrade"
! rg -n 'xiaomi,rn02' "$platform_upgrade"
test "$(rg -c 'Sysupgrade is not supported on your board yet\.' "$platform_upgrade")" = "2"
if find bin/targets/qualcommbe/ipq53xx -maxdepth 1 -type f -name '*xiaomi_rn02*' | rg -i 'factory|sysupgrade|ubi|nand'; then exit 1; fi
sha256sum "$artifact"
stat -c '%n %s bytes' "$artifact"
git diff --check
git status --short --branch
```

Expected: exactly one RN02 initramfs ITB; FIT and DTB checks pass; no persistent RN02 image filename exists; SHA-256 and size are recorded; only the two intended source files are modified.

- [ ] **Step 8: Commit the RN02 source change**

```bash
git add target/linux/qualcommbe/dts/ipq5332-xiaomi-rn02.dts target/linux/qualcommbe/image/ipq53xx.mk
git commit -m "qualcommbe: ipq53xx: add Xiaomi BE6500 RN02 initramfs"
```

- [ ] **Step 9: Record the build handoff in the task report**

The report must include:

- pinned OpenWrt main SHA;
- original PR head SHA;
- rebased dependency head SHA or fallback statement;
- RN02 commit SHA;
- exact build command and result;
- artifact path relative to the OpenWrt checkout, byte size, and SHA-256;
- `dumpimage -l` summary;
- built DTB validation summary;
- confirmation that no RN02 factory/sysupgrade/UBI/NAND image exists;
- confirmation that no router command was run.
