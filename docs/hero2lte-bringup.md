# hero2lte (SM-G935F, Exynos 8890): adaptation notes

This branch starts from `herolte` commit `a6ef04ac` (Galaxy S7 SM-G930F). The
S7 Edge is the same Exynos 8890 family, so the boot path, XNU patches and user
image can be reused. The differences are the Edge panel/board identity, battery
capacity, and values that must be confirmed on the real G935F.

**Evidence status:** no XNU boot has been attempted on the Edge. The user has
an SM-G935F with an unlocked bootloader and TWRP. Everything below marked
"assumed" comes from the flat S7 port or Samsung's shared 8890 DTS, not from
the Edge handset.

## Delta from herolte

| Item | herolte value | hero2lte starting value | Verify by |
| --- | --- | --- | --- |
| Model | SM-G930F | **SM-G935F** | `getprop ro.product.model` in TWRP |
| SoC/boot CPU | Exynos 8890, A53 MPIDR `0x100` | same family, assumed same | probe photo (`MIDR`/`MPIDR`) |
| GIC / timer | `0x11001000`, INTID 27 | assumed same | probe + XNU console |
| RAM banks | `0x80000000+~2 GiB`, `0x880000000+2 GiB` | assumed same (G935F has 4 GiB) | stock BOOT DTB, `/proc/cmdline`, ADT bank boot |
| S-Boot framebuffer | `0xe2a00000`, 1440x2560 XRGB8888 | **assumed same** | stage-0 probe photo; override with `CFLAGS_EXTRA` |
| DECON_F trigger | `0x13960000 + 0x70` | assumed same | stage-0 probe photo |
| UFS | `0x155a0000`; BOOT `sda5`, USERDATA `sda18`, VENDOR `sda16` | assumed same | `ls -l /dev/block/platform/*/by-name/` |
| Touch / keys | `sec_ts` HSI2C `0x14e10000`; Power GPA2-4 | assumed same | XNU touch/button test |
| Battery design | 3000 mAh (EB-BG930ABE) | **3600 mAh (EB-BG935ABE)** | patch 0220 changed on this branch |
| Kernel config | `HEROLTE` | **still `HEROLTE`** | see below |
| ADT identity | `samsung,herolte`, `herolte-entry` | adds `samsung,hero2lte`, `hero2lte-entry` | `mkadt_hero2lte.py` |

### Why the kernel is still `HEROLTE`

Nearly every 8890 driver in `xnu/patches/` is guarded by
`ARM64_BOARD_CONFIG_HEROLTE`, set by `MACHINE_FLAGS_ARM64_HEROLTE`. The UFS
driver also looks up the ADT node `/herolte-ufs` by exact name, and
`AppleCLCD` matches `samsung,a5xelte-display`. Introducing a separate
`HERO2LTE` config would require retargeting the whole patch series for no
functional gain. This branch therefore keeps those internal compatibility
identifiers and expresses the device identity in the ADT (`compatible`,
`firmware-version`) and in the loader/`docs`. Do not rename
`/herolte-ufs`, `samsung,a5xelte-display` or `a5xelte-fbcon` in the ADT.

## What changed in this branch

- `shim/hero2lte/`: copy of the S7 stage-0 probe and XNU loader, renamed
  strings, framebuffer definitions overridable with
  `CFLAGS_EXTRA='-DHERO_FB_BASE=0x... -DHERO_DECON_F=0x...'`.
- `tools/mkadt_hero2lte.py`: G935F ADT generator. It keeps the kernel's exact
  lookup names and adds `samsung,hero2lte`.
- `xnu/patches/0220-herolte-battery-and-power-key.patch`: battery design
  capacity changed to 3600 mAh for EB-BG935ABE.
- `.github/workflows/xnu.yml`: builds this branch with `MACHINE_CONFIG=HEROLTE`.
- `docs/hero2lte-howto.md`, `HERO2LTE_PROGRESS.md`: procedure and evidence log.
- `tools/hero2lte-collect.sh`: read-only inventory helper for TWRP.

Local validation done so far: the loader builds with `aarch64-linux-gnu-gcc`
and the ADT generator compiles/parses. No kernel build, no boot image flashed,
no phone evidence collected in this repository.

## Verification checklist before flashing XNU

1. In TWRP, run `sh tools/hero2lte-collect.sh hero2lte-device.txt` and check
   model, partition links, sizes and `/proc/cmdline`.
2. Back up BOOT and EFS to the PC. Keep them off the phone and out of git.
3. Pack and boot `shim/hero2lte/out/probe.Image`. Confirm EL1, MMU off, FDT
   address, MIDR/MPIDR, initrd range, visible probe text and automatic return
   to TWRP. If the Edge's framebuffer differs, rebuild with `CFLAGS_EXTRA`.
4. Confirm the S-Boot DTB RAM reservations (`TIMA`, `ION`, ESS) leave the
   chosen XNU window free. Adjust `DRAM_BASE`/`BANK2_*` in
   `tools/mkadt_hero2lte.py` and the matching constants in
   `shim/hero2lte/xnu_boot.c` before using a payload.
5. Only after the probe and stock BOOT backup are verified, flash a BOOT image
   containing the XNU loader. USERDATA flashing is destructive and requires
   separate confirmation.

Keep build success, probe evidence and iOS runtime behavior as separate
claims in `HERO2LTE_PROGRESS.md`.
