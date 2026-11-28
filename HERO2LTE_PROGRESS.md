# HERO2LTE (Galaxy S7 Edge SM-G935F, Exynos 8890): progreso

Separate build success, probe evidence, screen observations and iOS runtime
behavior. Hardware plan and assumptions: `docs/hero2lte-bringup.md`.

## 2026-11-28 — branch prepared, no device evidence yet

- Base: `herolte` commit `a6ef04acffac1bad7572f5b50979091c2a2070ac`, copied
  locally into the new `hero2lte` branch. Nothing has been pushed, flashed or
  tested on a phone yet.
- User confirmed: **SM-G935F with an unlocked bootloader and TWRP** is
  available for read-only inventory, probing and later test flashes.
- Added `shim/hero2lte/` (stage-0 probe + XNU loader). Strings now say
  HERO2LTE/SM-G935F; framebuffer base/size and DECON_F block can be overridden
  with `CFLAGS_EXTRA` if the Edge differs from the flat S7.
- Added `tools/mkadt_hero2lte.py`. It adds `samsung,hero2lte` and
  `hero2lte-entry`, but deliberately keeps the kernel's exact lookup names
  (`/herolte-ufs`, `samsung,a5xelte-display`, `a5xelte-fbcon`) because the
  kernel is still built as `MACHINE_CONFIG=HEROLTE`.
- Changed patch `0220` battery design capacity from 3000 mAh (G930F) to
  **3600 mAh (G935F, EB-BG935ABE)**. This is a source-level change only; no
  battery reading from the Edge has been taken.
- Added `docs/hero2lte-howto.md`, `docs/hero2lte-bringup.md` and
  `tools/hero2lte-collect.sh` (read-only TWRP inventory).
- Workflow now accepts pushes to `hero2lte`; `MACHINE_CONFIG` remains HEROLTE
  by design.
- Local validation: `shim/hero2lte` builds both Images with
  `aarch64-linux-gnu-gcc`; `mkadt_hero2lte.py` generates a parseable ADT when
  given a D22AP `/product` donor (a synthetic donor was used only for the local
  syntax test); `tools/validate-repo.py` passes all Python/shell syntax checks.
  Its patch-number check still reports the pre-existing `herolte` gaps at
  0106/0112/0115/0129 (patches moved to `patches-pending` upstream), not a new
  break. **Kernel not built. Probe not run. No boot image flashed.**

### Next evidence to collect

1. Run `sh tools/hero2lte-collect.sh hero2lte-device.txt` in TWRP: model,
   `/proc/cmdline`, BOOT/USERDATA/VENDOR symlinks and sizes.
2. Back up the stock BOOT and EFS to the PC; keep them out of git.
3. Pack `shim/hero2lte/out/probe.Image` into a copy of the stock BOOT and boot
   it. Photograph EL/SCTLR/FDT/IMAGE/MIDR/MPIDR/CNTFRQ/initrd values and the
   framebuffer text; confirm the countdown returns to TWRP.
4. Compare the stock BOOT DTB RAM reservations against the XNU window and
   second bank before generating a payload.
5. Only then build the kernel and flash a real XNU BOOT image. USERDATA is
   destructive; confirm separately before flashing the iOS root.
