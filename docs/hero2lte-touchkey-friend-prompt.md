# Friend prompt: diagnostic BOOT setup with the experimental touchkey kernel

Paste everything inside the fence below into a **new OpenCode chat** whose working
directory is a fresh clone of the repository. It is written from the friend's
point of view (“my phone”) and is self-contained.

Do not give the other chat USERDATA, Wi-Fi credentials, EFS, or the publisher's
private `boot-stock.img`. If you cannot provide your own private iOS root image,
the setup must stop; the publisher's USERDATA/root image cannot be copied.

~~~text
Set up the validated iOS 16 / XNU 8796 port on my Galaxy S7 Edge from the publisher's public repository, then test the experimental capacitive Back/Recents diagnostic kernel.

Repository:
  git clone --branch hero2lte-current --single-branch https://github.com/jonte1809/ios-a5xelte.git

The old `hero2lte-ios18` branch is preserved, but the active validated setup here is iOS 16 / XNU 8796. iOS 18 work is stopped. Do not switch branches or create a flashable ZIP.

First read AGENTS.md, HERO2LTE_PROGRESS.md, docs/hero2lte-howto.md, docs/hero2lte-bringup.md, docs/hero2lte-friend-setup-prompt.md, and docs/hero2lte-touchkey-friend-prompt.md. Run `git diff --check`. You may also run `python3 tools/validate-repo.py`, but on this branch it is known to report pre-existing iOS 18 patch-number gaps at 0106/0112/0115/0129; report them, do not renumber patches. Do not push to GitHub unless I explicitly ask.

CRITICAL STATUS OF THE TOUCHKEY CHANGE:
- Patch 0348 adds an ABOV capacitive-key driver, but it is KNOWN NOT TO WORK yet. The flashed diagnostic image reported `HEROLTE TK: no ACK at 0x20` continuously. Do not claim Back or Recents work.
- Its purpose is only to gather evidence for further debugging. If I ask you to set it up, flash it as a diagnostic only, or skip it and use the validated plain 419 MHz image if I prefer that.
- Patch 0059-sweet-iphone-identity.patch is a source-only, unbuilt/unflashed identity fix. Do not claim the iPad misdetection is fixed.

Device check — stop if anything does not match:
- Exact model SM-G935F, Exynos 8890, unlocked bootloader, TWRP available.
- Not G9350, not G935FD, not the flat SM-G930F/S7.
- Confirm the model, BOOT/USERDATA/VENDOR by-name links and sizes with the read-only `tools/hero2lte-collect.sh`. Do not assume the publisher's partition numbers.

Hard safety rules:
- Never write EFS, modem, persist, RECOVERY or the bootloader. Keep my own TWRP/EFS backup and my own stock BOOT backup on my PC, outside git.
- No assistant adb/flash/reboot/device writes without my explicit approval.
- BOOT writes require explicit approval. Reboots require separate approval. USERDATA writes require separate approval and erase Android.
- At every write gate, show me the exact image path, SHA-256, target partition and readback plan, then wait. Never combine a write and reboot in one step.
- Keep private dumps, IPSWs, Wi-Fi firmware, Wi-Fi credentials and Apple-derived artifacts out of git. `drop/wifi/network.txt` must not be committed. Use Wi-Fi firmware and network credentials from my own phone/network, never the publisher's.
- Do not copy, export, publish or flash the publisher's USERDATA, root image, Wi-Fi credentials, EFS, modem, persist or private boot-stock.img. If I cannot supply my own private root image and Wi-Fi firmware, stop and tell me what is missing.
- Do not reuse the publisher's stock BOOT, ADT, artifacts or hashes except as public evidence. If using a public prebuilt diagnostic image, verify its SHA-256 before any write.
- Do not make another flashable ZIP.

Validated target:
- iOS 16.7.16 iPhone10,3 / D22AP root, XNU 8796, `MACHINE_CONFIG=HEROLTE`.
- Keep the Edge identity in the ADT (`samsung,hero2lte`, `hero2lte-entry`); do not rename `/herolte-ufs`, `samsung,a5xelte-display` or `a5xelte-fbcon`.
- Keep console enabled, 60 Hz (`a5fb_hz=60`), brightness and charging working. Reject 30 Hz.
- Keep `herovgr=0`, `herosb=1`, `glsb3=1`, `herowidgetcap=10`.
- Preferred GPU rate is 419 MHz. Valid rates are only 338/390/419/546/600/650. 100 and 450 MHz are invalid. 650 MHz is an explicitly approved risky diagnostic, not a default. Plain 546 MHz is the stable fallback.
- Do not add `sweetfb_tick=1`, `sweetfb_gpu=0`, `herofb2=0`, `sweetfb_nosync=1`, or a `scaledCopy` factor change without new diagnosis and fresh approval.
- The motion-only top status-bar band is unresolved. A clean iOS screenshot plus a dirty physical panel is the key evidence. Before another display-kernel change, ask for a simultaneous screenshot + physical-camera capture or scanout/panel evidence.

Cmdline — keep it at or below 607 characters because `tools/mkpayload.py` truncates at 607. Use this validated 601-character line for the 419 MHz BOOT:

heroaudio=3 heroquantum=500 debug=0xc keepsyms=1 -noprogress rd=ufsroot0 ufsroot=USERDATA ufsrw=1 rootrw=1 cs_enforcement_disable=1 unentitled_ios_sim_launch=1 ignition_level=1 launchd_unsecure_cache=1 wdt=-1 -wdt_no_pmu wdt_test=no_user_checkin a5fb_keep_on=1 a5fb_perf=1 a5fb_hz=60 sweetfb_native=1 sweetfb_scale=1 sweetfb_lw=750 sweetfb_lh=1334 sweetfb_gpu=1 cpus=8 herogl=1 sweettop=1 vm_compression_limit=98304 vm_compressor=2 heronoexec=vmd,searchd,ReportCrash,aggregated,analyticsd,cloudd,homed,driverkitd glsb3=1 herocpu_mhz=1976 herosb=1 herowidgetcap=10 notefe_bl=1 herovgr=0 herogpu_mhz=419

Public prebuilt-image release:
- Tag: `hero2lte-touchkeys-diagnostic-1`
- Release URL: `https://github.com/jonte1809/ios-a5xelte/releases/tag/hero2lte-touchkeys-diagnostic-1`
- Diagnostic touchkey BOOT asset URL: `https://github.com/jonte1809/ios-a5xelte/releases/download/hero2lte-touchkeys-diagnostic-1/xnu-boot-touchkeys-419.img`
- Expected SHA-256: `a4c5d8ea99e1097e136a54acf49d1523debb13005a12d61ddd86509223c22c5e`
- Patch asset URL: `https://github.com/jonte1809/ios-a5xelte/releases/download/hero2lte-touchkeys-diagnostic-1/0348-herolte-capacitive-nav-keys.patch`
- Patch SHA-256: `baba3ff172cdda632a3c19af5b2cd4e6c584b53392ed064ee2b20c909cf2fd25`
- This image is experimental and KNOWN NOT TO MAKE BACK/RECENTS WORK. It is built for the publisher's SM-G935F configuration; use it only on my exact SM-G935F, and only if I can restore my own stock BOOT.

Workflow:
1. Read the docs, validate the repo, and summarize what will be done before touching the phone.
2. With my phone in TWRP, run the read-only inventory and verify model and partition links. Have me make/offload EFS + BOOT backups.
3. Ask me for my own private iOS root image, Wi-Fi firmware from my VENDOR partition, and my own Wi-Fi network file. If any are missing, stop. Never obtain them from the publisher.
4. Download only the diagnostic BOOT asset from the release URL above and verify SHA-256 `a4c5d8ea99e1097e136a54acf49d1523debb13005a12d61ddd86509223c22c5e`. Do not try to build locally or use GitHub Actions unless I explicitly approve that change. If the asset is unavailable, stop and tell me.
5. Ask separately before the destructive USERDATA root/drop write. Use only my own supplied root image and Wi-Fi files. Never commit or publish them.
6. Ask separately before the BOOT write. Show the exact image path, size, SHA-256, target partition and readback plan. Write only BOOT and verify byte-for-byte. Do not reboot in the same step.
7. Ask separately before any reboot. Start iOS from TWRP, not by a warm reboot inside iOS.
8. After boot, ask me to report boot state, widgets, charging, brightness, 60 Hz, the top band, and whether either capacitive key does anything. With the current diagnostic image, expect Back/Recents to do nothing.
9. If the keys do nothing, offer a read-only console-log pull after returning to TWRP, and look for `HEROLTE TK: no ACK at 0x20`. Do not change kernel code or flash anything without new diagnosis and fresh approvals.
10. Commit source and evidence only. Never commit artifacts, private dumps, IPSWs, Wi-Fi firmware, network credentials, USERDATA images or flashable ZIPs.

Do all host-side preparation yourself. Stop and ask at each approval gate. When you finish a stage, tell me exactly what image was used, the SHA-256 values, and what approval you need next.
~~~
