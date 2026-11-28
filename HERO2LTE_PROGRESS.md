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

## 2026-11-28 — TWRP inventory and BOOT checkpoint (read-only)

- Phone in TWRP: `adb devices` reports `hero2lte` / `Galaxy_S7_Edge` / recovery.
  `getprop` confirms `Galaxy_S7_Edge`, `hero2lte`, bootloader `G935FXXU8EVH3`.
- `sh tools/hero2lte-collect.sh hero2lte-device.txt` completed. The output is
  gitignored and private (serial and full cmdline); **no partition was written**.
- `/proc/cmdline` confirms `s3cfb.bootloaderfb=0xe2a00000`,
  `androidboot.dram_info=01,05,00,4G`, `androidboot.hw_rev=9`,
  `androidboot.hardware=samsungexynos8890`, `bootmode=2` (recovery). It does not
  report panel resolution or MPIDR.
- by-name links: `BOOT=sda5`, `VENDOR=sda16`, `USERDATA=sda18`; sizes: BOOT
  41,943,040 B, VENDOR 590,004,224 B, USERDATA 22,313,934,848 B.
- Pulled the current BOOT to gitignored `boot-stock.img`, sha256
  `2b56e0b00098dd60b341cced6649c771e306abe67cbcdcc9361831178fffcfc3`. It is
  **a Linux/Omarchy BOOT checkpoint, not Samsung Android stock**: arm64 Linux
  kernel 34,765,824 B, cmdline `root=LABEL=omarchy_root rootfstype=ext4 rootwait
  rw console=tty0 console=ttySAC0,115200n8`, ramdisk 933,965 B, DTBH/DTB
  196,608 B. Preserve this file; every candidate is built from a copy.
- Extracted DTB (DTBH v2, chip 8890, hw_rev 8..10) confirms:
  - `memory@80000000` = `0x80000000 + 0x7e400000`; `memory@880000000` =
    `0x880000000 + 0x80000000` (4 GiB total).
  - reserved-memory TIMA at `0xb1000000 + 0x200000`, then ION/media/GPU/camera
    carve-outs; the chosen XNU window `0x90000000 + 0x20000000` ends at
    `0xb0000000`, below TIMA.
  - GIC `0x11001000`, DECON_F `0x13960000`, UFS `0x155a0000` (regs at +0,
    +0x100, +0x1000, +0x2000), chosen initrd `0x82000000..0x820fffff`.
  - `sec,sec_ts` at I2C `0x48` on HSI2C `0x14e10000`, project strings
    `HERO2`/`G935`; power key GPA2 pin 4 active low
    (`gpios=<0x21 0x04 0x0f>`).
- These confirm the hardware rows previously marked assumed in
  `docs/hero2lte-bringup.md`. **Probe text, EL/MPIDR handoff, actual S-Boot FDT
  address, iOS boot and battery reading are still unverified.**
- Packed `probe-boot.img` from `boot-stock.img` plus
  `shim/hero2lte/out/probe.Image`: sha256
  `ee1edb49441b7cb5a49cc3c5a331eb4277a8ad78eb9f01ee071ff41c22ed58c6`,
  1,146,896 B, kernel 10,768 B at `0x10008000`, unchanged ramdisk/DTB.
- Flashed only BOOT with that verified candidate (no EFS/USERDATA/RECOVERY
  writes) and rebooted. The user reports visible probe text and a
  `TWRP EN .. S` countdown; local OCR of the photo confirms the
  `HERO2LTE XNU PROBE 1` header and `16K PAGES: NO`, but screen-photo moiré
  makes the hex digits unreadable. Manual transcription is pending.
- The countdown took longer than the first 180 s ADB wait; the handset is now
  back in TWRP on USB (`988627...`, `recovery`, transport_id 3). No further
  device write has been made.
- Manually transcribed from the first probe photo:
  - `EL = 0x1` — EL1 as expected.
  - `SCTLR = 0x30c5183e` — MMU bit clear, so the handoff is physical-address.
  - `FDT = 0x8a000000` — actual S-Boot FDT pointer on this handset.
  - `IMAGE = 0x800d4000` — runtime `_start` address reported by `adr`; differs
    from the BOOT header's `kernel_addr=0x10008000`, so keep both facts.
  - `MIDR = 0x410fd034` — Cortex-A53 r0p4.
  - `MPIDR = 0x80000100` — boot CPU in the A53 cluster.
  - `MMFR0 = 0x1122` — TGran16=0, matching `16K PAGES: NO`.
- Remaining probe values, transcribed by the user:
  - `PFR0 = 0x2222`
  - `ISAR0 = 0x11120`
  - `CNTFRQ = 0` — same as the flat S7 handoff. The shim uses a 26 MHz fallback
    only for its countdown; the ADT supplies `timebase-frequency=26000000`, so
    this is not a new Edge-specific blocker.
  - `TRIG = 0x12b0` — framebuffer trigger value before `hero_fb_enable()`.
  - `INITRD = 0x89000000`, `INITRD END = 0x890e404d`: length `0xe404d` =
    933,965 B, exactly the BOOT header's ramdisk size. S-Boot relocated the
    initrd from the DTB's original `0x82000000`; the loader's low-window
    check still accepts `0x89000000..0x890e404d` because it is below
    `RAM_BASE`.
  - `16K PAGES: NO` confirmed; countdown line `TWRP EN 24 S` observed.
- BOOT restored from gitignored `boot-stock.img` after the user approved the
  write. SHA-256 readback matched
  `2b56e0b00098dd60b341cced6649c771e306abe67cbcdcc9361831178fffcfc3`.
  The handset stays in TWRP; no EFS/USERDATA/RECOVERY partition was written.

### Remaining next steps

1. Done: wrote `probe-boot.img` to BOOT only, with hash verification, after
   explicit confirmation.
2. Done: transcribed all probe values above; no hex digits were guessed from
   OCR.
3. Done: countdown returned to TWRP, then `boot-stock.img` was restored to BOOT
   with hash verification.
4. Keep using the ADT's 26 MHz `timebase-frequency`; `CNTFRQ = 0` matches the
   flat S7 probe, so do not treat it as an Edge regression.
5. Build the kernel and ADT only after the probe. A real D22AP `/product`
   donor from your IPSW is still required for the ADT.
6. USERDATA flashing remains destructive and needs separate confirmation.

## Local-only path (user choice 2026-11-28)

The user asked to keep everything local. No push, fork, GitHub Actions trigger
or further device write will be made until they change that decision.

Remaining inputs that cannot be produced from this checkout alone:

- `kernel.development.herolte`: the upstream project builds XNU on macOS via
  the `xnu` workflow. There is no macOS XNU toolchain here, so a prebuilt
  artifact or a later CI run is required.
- `d22ap.adt`: the real iPhone X `/product` donor from Apple's IPSW. The local
  ADT syntax test used a synthetic donor only; it is not usable for a payload.
- `root.img.gz.part00..02`: built from Apple's IPSW in a private repository.
- `mesa-ios` artifact: Panfrost/EAGL/helper binaries for the drop zone.
- Wi-Fi firmware from the user's own VENDOR partition and their private
  `network.txt`.

When those inputs exist, the local commands are in
`docs/hero2lte-howto.md` sections 4-7. Nothing in that path writes USERDATA
until the user gives separate confirmation.

## 2026-11-28 — CI builds started (user approved)

- The user authenticated `gh` as `jonte1809` and approved a fork, push and
  workflow triggers. This supersedes the earlier local-only choice.
- Created `https://github.com/jonte1809/ios-a5xelte`, added local remote `mine`
  and pushed `hero2lte` at commit `4608cd1`.
- Changed the fork's default branch from `main` to `hero2lte`:
  `workflow_dispatch` resolves the workflow file from the default branch, and
  upstream `main` has no `xnu.yml`/`mesa-ios.yml`.
- Started `xnu` run `46162321999` (`workflow_dispatch`, `MACHINE_CONFIG=HEROLTE`)
  and `mesa-ios` run `46162323961`. The push also started `xnu` run
  `46162292977`; concurrency on the ref may cancel that duplicate.
- Awaiting artifacts. No kernel/root/payload result yet and no device write.

## 2026-11-28 — mesa-ios artifact downloaded

- Run `46162323961` completed successfully in 8m29s. Downloaded the `mesa-ios`
  artifact (7,046,196 B compressed) into gitignored `artifacts/mesa-ios/`.
- The extracted tree has 22 payload files (28,885,900 B including
  `SHA256SUMS`): Panfrost/OSMesa, EAGL/GL/Metal helpers, `hero-run`,
  `HakiosAudio`, and the test apps. Its `SHA256SUMS` uses `out/`-prefixed paths;
  a local `out -> .` symlink was created inside the gitignored artifact
  directory so `sha256sum -c SHA256SUMS` verifies cleanly.
- These files are ready to be copied into `drop/` when the payload stage
  starts. The XNU build run `46162321999` is still pending; no root image,
  payload, USERDATA write or other device write has been made.

## 2026-11-28 — private iOS root repo created

- The user approved a private root build. Created
  `https://github.com/jonte1809/ios-a5xelte-root` and added local remote
  `root`. Pushed `hero2lte` as `ios-root-build`.
- `gh workflow run ios-root.yml` initially returned 404 because GitHub had not
  indexed workflows on the branch that was first set as default. Pushed the
  same commit as `main` and restored `main` as the default branch; the workflow
  index then appeared. Workflow dispatch now resolves workflows from `main`
  while running on `--ref ios-root-build`.
- Started `ios-root` run `46163378010` (`iPhone10,3`, iOS `16.7.16`, 20,480 MiB
  HFSX). The earlier push also started duplicate run `46163368681`; that
  duplicate was cancelled. No device write.

## 2026-11-28 — XNU build succeeded

- Run `46162321999` completed successfully in 15m5s. Build, packaging, KDK
  library inspection, artifact upload and the `Check Cortex-A53 compatibility
  (no ARMv8.1 LSE atomics)` step all passed. Only the Node.js 20 deprecation
  annotation was reported.
- Downloaded both artifacts into gitignored `artifacts/`:
  `xnu-kernel-macos-15-intel` (62,776,590 B compressed) and
  `xnu-buildtree-macos-15-intel` (23,510,598 B compressed).
- `kernel.development.herolte` is a Mach-O 64-bit arm64 executable
  (17,356,976 B), SHA-256
  `714cedc6b7bc9a79c0183a5389764bb4b21523c4af567df3d5d4036bff2d7910`;
  the artifact's `SHA256SUMS` verifies. Copied to gitignored
  `xnu/out/kernel.development.herolte` for `mkpayload.py`.
- The build tree tgz is kept for local single-file compile replay. No payload,
  ADT donor/root image or device write has been produced yet.
