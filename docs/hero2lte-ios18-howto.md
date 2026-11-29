# iOS 18 on the Galaxy S7 Edge (SM-G935F): `hero2lte-ios18`

Experimental fork of upstream `wardevsa/ios-a5xelte` branch `herolte-ios18`
(commit `5f3c6f24574c0fb99d2a2ecf54ea7325a6b606da`, XNU 11215) with the
`hero2lte` Edge adaptations overlaid. It targets the same Exynos 8890 handset
as `hero2lte`: **SM-G935F / hero2lte**, not the flat S7, G935FD or Snapdragon
G9350.

This document is host-side bring-up only. Nothing here has been built by CI or
booted on the handset yet. Keep `boot-stock.img`, EFS, modem, persist,
RECOVERY and the bootloader untouched; BOOT writes and USERDATA writes need
separate explicit approval.

## What is inherited and what was ported

From upstream `herolte-ios18`:

- XNU 11215 (macOS 15.3 / iOS 18 generation) and the `xnu/patches-11215/`
  series. The `xnu` workflow selects that patch directory automatically.
- Bergamota's iOS 18 compatibility work and the flat-S7 HEROLTE patches
  `9001`–`9198`, including Wi-Fi, power management, VGR0 and widget caps.

From this repository's `hero2lte` branch:

- `shim/hero2lte/` stage-0 probe and XNU loader, with the Edge framebuffer
  defaults and DECON definitions.
- `tools/mkadt_hero2lte.py` and `tools/herolte-adt-ram-banks.py`: Edge identity
  (`samsung,hero2lte`, `hero2lte-entry`) plus the extra RAM banks. Internal
  kernel lookup names (`/herolte-ufs`, `samsung,a5xelte-display`,
  `a5xelte-fbcon`) stay unchanged.
- Edge GPU/EAGL/SpringBoard userland, the camera and Metal plug-in sources,
  and the iOS 18 root tooling under `tools/ios18/`.
- `.github/workflows/ios18-root.yml`, which builds an iOS 18.7.8 (iPhone XR,
  `22H352`) root with Renegade + `v80strip` and a private release.

Missing Edge kernel fixes were added to `xnu/patches-11215/` after upstream
`9198`:

| Patch | Port of | Purpose |
| --- | --- | --- |
| `9199` | `0220` Edge delta | 3600 mAh battery design (EB-BG935ABE), not 3000 mAh |
| `9200`–`9203` | `0326`–`0329` | extra RAM banks, compact page indexes, congruent VA |
| `9204` | `0332` | wrap only the real IOSurface pixel bytes |
| `9205` | `0346` | MAX77854 charger state, fast 5 s HEROLTE poll |
| `9206` | `0347` | standalone brightness control / `notefe_bl` |

The skipped Note FE `0342`/`0343`/`0344` patches were deliberately **not**
ported. The flat-S7 `0321` UI-thread rebalance is also still dropped from the
iOS 18 series, as upstream `herolte-ios18` decided.

## 1. Kernel (public GitHub Actions)

Push `hero2lte-ios18` to your fork and let the `xnu` workflow run, or dispatch
it manually with `macos_version=15.3`, `kernel_config=DEVELOPMENT` and
`machine_config=HEROLTE`. The workflow now recognises this branch name, copies
only `xnu/patches-11215/*.patch` into the macOS 15.0 patch set, and treats a
failed application of any `sweet-*` patch as fatal. It also keeps the
Cortex-A53 no-LSE check. Download `kernel.development.herolte` from the
`xnu-kernel-<runner>` artifact.

Because the 11215 source differs from the 8796 source used by `hero2lte`,
patches `9199`–`9206` are **unverified until CI applies them**. A skip or
compile failure must be fixed before any boot image is built.

## 2. iOS 18 root image (private repository only)

Create a private repository, push this branch as `ios-root-build`, and run
`ios18-root`. It downloads the iPhone XR iOS 18.7.8 IPSW, applies Renegade's
PAC/v80 rewrites plus `tools/ios18/v80strip*.py`, runs
`tools/herolte-tune-ios-root.sh`, and publishes a private release with
`root18.img.gz.part*`, `SHA256SUMS` and the ADT. The iOS IP/SW and Wi-Fi
credentials must never be committed to this public repository.

## 3. GPU userland

Run `mesa-ios` as on `hero2lte`. Use the Edge sources in `gpu/` from this
branch; do not replace them with the flat-S7 versions from `herolte-ios18`.

## 4. Loader, ADT and payload

Build the Edge loader and ADT exactly as described in
[hero2lte-howto.md](hero2lte-howto.md):

```sh
cd shim/hero2lte && CROSS=aarch64-none-elf- sh build.sh && cd ../..
python3 tools/mkadt_hero2lte.py hero2lte.adt --bank2 --bank2-mb 2048 --iphone8
python3 tools/herolte-adt-ram-banks.py hero2lte.adt hero2lte-3g.adt
```

Pack with `tools/herolte-pack-boot.py` from the preserved `boot-stock.img`
checkpoint and `tools/mkpayload.py` with the 11215 kernel. The cmdline must
stay at or below 607 characters because `mkpayload.py` truncates silently.
The validated iOS 16 Edge line from `hero2lte-howto.md` is a starting point:
390 MHz GPU, 1976 MHz CPU, eight CPUs, 60 Hz, console, `herosb=1`, `glsb3=1`,
`herowidgetcap=10`, `herovgr=0` and `notefe_bl=1`. iOS 18 behaviour must be
re-observed; do not assume the iOS 16 artifact findings carry over.

## Status

- Branch created from upstream `5f3c6f2`; Edge-only files overlaid; workflow
  merged; Edge fixes added as `9199`–`9206`.
- Patch files parse with `git apply --numstat`; `tools/validate-repo.py`
  reports only the same four pre-existing numbering gaps as `hero2lte`.
- No CI kernel build, no payload, no flashing and no reboot yet.
