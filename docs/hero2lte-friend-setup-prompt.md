# Friend setup prompt

Paste everything inside the fence below into a **new OpenCode chat** whose working
directory is a fresh clone of this repository. It is written from the friend's
point of view (“my phone”) and is self-contained.

~~~text
Set up the validated iOS 16 / XNU 8796 port on my Galaxy S7 Edge from scratch, using this repository as the source of truth.

Repository:
  git clone --branch hero2lte-current --single-branch https://github.com/jonte1809/ios-a5xelte.git

The old `hero2lte-ios18` branch is preserved, but the active validated setup here is iOS 16 / XNU 8796. iOS 18 work is stopped; docs/hero2lte-ios18-howto.md is historical only. Do not switch branches or create a flashable ZIP.

First read AGENTS.md, HERO2LTE_PROGRESS.md, docs/hero2lte-howto.md, docs/hero2lte-bringup.md, and docs/hero2lte-friend-setup-prompt.md. Run `git diff --check` before any device work. You may also run `python3 tools/validate-repo.py`, but on this branch it is known to report pre-existing iOS 18 patch-number gaps at 0106/0112/0115/0129; report them, do not renumber patches. Do not push to GitHub unless I explicitly ask.

Device check — stop if anything does not match:
- Exact model SM-G935F, Exynos 8890, unlocked bootloader, TWRP available.
- Not G9350, not G935FD, not the flat SM-G930F/S7.
- Confirm the model, BOOT/USERDATA/VENDOR by-name links and sizes with the read-only `tools/hero2lte-collect.sh`. Do not assume the publisher's partition numbers.

Hard safety rules:
- Never write EFS, modem, persist, RECOVERY or the bootloader. Keep a TWRP/EFS backup and my own stock BOOT backup on the PC, outside git.
- No assistant adb/flash/reboot/device writes without my explicit approval.
- BOOT writes require explicit approval. Reboots require separate approval. USERDATA writes require separate approval and erase Android.
- At every write gate, show me the exact image path, SHA-256, target partition and readback plan, then wait. Never combine a write and reboot in one step.
- Keep private dumps, IPSWs, Wi-Fi firmware, Wi-Fi credentials and Apple-derived artifacts out of git. `drop/wifi/network.txt` must not be committed. Use Wi-Fi firmware and network credentials from my own phone/network, never the publisher's.
- Do not reuse the publisher's stock BOOT, ADT, artifacts or hashes except as public evidence. Build from my own stock BOOT and my own private root image.

Validated target:
- iOS 16.7.16 iPhone10,3 / D22AP root, XNU 8796, `MACHINE_CONFIG=HEROLTE`.
- Keep the Edge identity in the ADT (`samsung,hero2lte`, `hero2lte-entry`); do not rename `/herolte-ufs`, `samsung,a5xelte-display` or `a5xelte-fbcon`.
- Keep console enabled, 60 Hz (`a5fb_hz=60`), brightness and charging working. Reject 30 Hz.
- Keep `herovgr=0`, `herosb=1`, `glsb3=1`, `herowidgetcap=10`.
- Preferred GPU rate is 419 MHz. Valid rates are only 338/390/419/546/600/650. 100 and 450 MHz are invalid. 650 MHz is an explicitly approved risky diagnostic, not a default. Plain 546 MHz is the stable fallback.
- Do not add `sweetfb_tick=1`, `sweetfb_gpu=0`, `herofb2=0`, `sweetfb_nosync=1`, or a `scaledCopy` factor change without new diagnosis and fresh approval.
- The motion-only top status-bar band is unresolved. A clean iOS screenshot plus a dirty physical panel is the key evidence. Before another display-kernel change, ask for a simultaneous screenshot + physical-camera capture or scanout/panel evidence.
- Patch `0059-sweet-iphone-identity.patch` is a source-only, unbuilt/unflashed HEROLTE identity fix. Do not claim the iPad misdetection is fixed unless it is rebuilt, flashed and observed.

Cmdline — keep it at or below 607 characters because `tools/mkpayload.py` truncates at 607. Use this validated 601-character line for the 419 MHz BOOT:

heroaudio=3 heroquantum=500 debug=0xc keepsyms=1 -noprogress rd=ufsroot0 ufsroot=USERDATA ufsrw=1 rootrw=1 cs_enforcement_disable=1 unentitled_ios_sim_launch=1 ignition_level=1 launchd_unsecure_cache=1 wdt=-1 -wdt_no_pmu wdt_test=no_user_checkin a5fb_keep_on=1 a5fb_perf=1 a5fb_hz=60 sweetfb_native=1 sweetfb_scale=1 sweetfb_lw=750 sweetfb_lh=1334 sweetfb_gpu=1 cpus=8 herogl=1 sweettop=1 vm_compression_limit=98304 vm_compressor=2 heronoexec=vmd,searchd,ReportCrash,aggregated,analyticsd,cloudd,homed,driverkitd glsb3=1 herocpu_mhz=1976 herosb=1 herowidgetcap=10 notefe_bl=1 herovgr=0 herogpu_mhz=419

Workflow:
1. Read the docs, validate the repo, and summarize what will be built before touching the phone.
2. With my phone in TWRP, run the read-only inventory and verify model and partition links. Have me make/offload EFS + BOOT backups.
3. Build the kernel with the public `xnu` GitHub Actions workflow using `MACHINE_CONFIG=HEROLTE`; build the iOS root with the private `ios-root` workflow; build the `mesa-ios` artifact. Download and SHA-check all artifacts.
4. Build the stage-0 probe and XNU loader from `shim/hero2lte`. Pack the probe into a copy of my stock BOOT first if a handoff check is needed; ask before flashing it.
5. Generate the Edge ADT and payload. Verify cmdline length, payload hash and that the stock DTBH entry is preserved.
6. Pack the 419 MHz BOOT from my stock BOOT. Show me its path, size and SHA-256. Wait for my explicit BOOT-write approval, then write only BOOT and verify readback byte-for-byte. Do not reboot.
7. Ask separately before any reboot and before the destructive USERDATA root/drop write. Start iOS from TWRP, not by a warm reboot inside iOS.
8. After boot, ask me to report boot state, widgets, charging, brightness, 60 Hz and the top band. Record observations in HERO2LTE_PROGRESS.md as evidence, separate from guesses.
9. Commit source and evidence only. Never commit artifacts, private dumps, IPSWs, Wi-Fi firmware, network credentials or flashable ZIPs.

Do all host-side preparation yourself. Stop and ask at each approval gate. When you finish a stage, tell me exactly what was built, the SHA-256 values, and what approval you need next.
~~~
