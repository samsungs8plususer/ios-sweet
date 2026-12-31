# ios-sweet-enhanced — Redmi Note 10 Pro (`sweet`)

(this is a attempt to make a improved and possibly better version of ios-sweet from dipa-studio, yes this was forked from him so credits to him are at the bottom of this readme.)

**Feature-port staging tree for iOS 16 on the Redmi Note 10 Pro (`sweet`, SM7150, Adreno 618).**

<p align="center">
  <img src="Untitled36_20261213210750.png" alt="ios-sweet-enhanced logo" width="240">
</p>

> Port status and the hardware-validation boundary are documented in
> [`docs/SWEET-PORT-STATUS.md`](docs/SWEET-PORT-STATUS.md). The GPU, jailbreak,
> networking, and wallpaper changes are staged here but are not yet proven on
> this device.

This project ports Apple's open-source XNU kernel (xnu-8796, the iOS 16 generation) to the Xiaomi
Redmi Note 10 Pro (`sweet`/`sweetin`, Qualcomm SM7150 / Snapdragon 732G), running the
**unmodified iOS 16.7.16 (20H392) userland of the iPhone X**. The UI is intended to use the phone's
own **Adreno 618 GPU**, through our kernel GPU driver and Mesa freedreno behind
CoreAnimation's OpenGL ES renderer. All eight CPU cores run, there is a rootful jailbreak with
tweaks, and internet over the USB cable.

> Experimental bring-up, not a daily-driver OS. iOS installs into the `userdata` partition, so
> **Android's user data is erased**. The kernel is started temporarily with `fastboot boot`: the
> bootloader, recovery, modem, persist and boot partitions are never flashed. No iOS firmware
> (IPSW) or other Apple files are in this repository; you supply your own.

## What it is

- **Kernel:** Apple's open-source XNU (xnu-8796.141.3) with our patches (`xnu/patches/`, up to
  0225), built on GitHub Actions (`.github/workflows/xnu.yml`, macOS runner, darwin-xnu-build).
- **Userland:** the real iPhone X system: iOS 16.7.16 (20H392), launchd, the system daemons,
  backboardd, SpringBoard and the stock apps.
- **Boot:** stock Xiaomi bootloader → `fastboot boot` of our image (shim + XNU + device tree) → XNU.
  The iOS root is an HFS+ volume in `userdata`.
- **Identity:** the phone presents itself to iOS as an iPhone X (`iPhone10,3`), the screen as a
  1125×2436 panel.

This continues [dipa-studio/ios-sweet](https://github.com/dipa-studio/ios-sweet).
The GPU and jailbreak feature work is adapted from
[nonrootus/ios-sweet_k6a](https://github.com/nonrootus/ios-sweet_k6a), with
board-specific `sweet` validation still required.

## What works

| Area | State |
| --- | --- |
| Boot | Temporary `fastboot boot`; iOS reaches the home screen |
| CPU | All 8 cores (6× Cortex-A55 + 2× Cortex-A76), own frequency governor: A55 up to 1804 MHz, A76 up to 2304 MHz |
| GPU | **Staged, not yet proven on `sweet`.** Adreno 618 kernel driver (GMU, HFI, SMMU, CP command ring) with Mesa freedreno (OSMesa) behind CoreAnimation's OpenGL ES renderer |
| Smoothness | Staged async submission/fences (0215), A76 render-thread affinity (0203, 0217), and zero-copy IOSurfaces (0206–0208); device validation pending |
| UI | Lock screen, home screen, Control Center, Notification Center, Settings, stock apps |
| Touch and buttons | Touchscreen, power and volume keys (from upstream) |
| Jailbreak | Staged rootful Procursus bootstrap, Sileo, NewTerm, OpenSSH, and ElleKit injection; device validation pending |
| USB | Staged CDC ACM console plus RNDIS network (`sweetusb=4`, 0211, 0216–0219); endpoint behavior must be retested on `sweet` |
| Internet | USB-ICS integration is staged; phone-side routing/DNS still needs validation |
| Apps | IPA deployment helpers are staged; install/runtime validation remains pending |

## What does not work

- **Wi-Fi, Bluetooth, cellular, audio, camera, flashlight, haptics:** no drivers yet. For Wi-Fi the
  Redmi K20 Pro port has a working chain (WCN3990 through ICNSS + the modem + ath10k); this phone has
  the same hardware, but the port has not been done.
- **Brightness:** an attempt (0220: DCS 0x51 over DSI + `AppleARMBacklight`) broke the picture and
  crashed the phone, so it was removed. The analysis is in `NOTES.md`.
- **Metal:** none. Most current games (Unity, Unreal) render with Metal and will not start; OpenGL ES
  games have a chance.
- **The USB network is unstable.** After a few minutes (sooner under load, and when Windows sharing
  is already on before the phone boots) Windows loses an answer on the RNDIS control channel, resets
  the pipes and the link stays down until the cable is replugged. Patches 0222–0225 did not find the
  cause (they are harmless and kept). Copy big files in pieces
  (`tools/local-pipeline/helpers/copy-in-pieces.ps1`).
- **CPU idle (WFI) is off** (`wfi=0`), so the phone gets warm even when idle. The idle path (0209,
  0210, 0212, 0214) is written but not fully tested: 0212 gave a black screen, 0214 should fix that.
- **Jailbreaks for real iPhones** (Dopamine, Serotonin) do not work: they exploit Apple's kernel, and
  this one is different. Dopamine crashes (an arm64e-only library), Serotonin panics the kernel.
- iOS sometimes SOMETIMES restarts itself (Apple logo without a kernel reboot) when the system watchdog finds a
  hung process.
- Apple's security model is mostly switched off (AMFI, sandbox and so on). Keep nothing important
  on it.

## Repository layout

| Path | Contents |
| --- | --- |
| `xnu/patches/` | XNU patches in order (0001–0225), each with a description at the top; the generators of the recent ones are in `tools/local-pipeline/patch-generators/` |
| `xnu/gpu/`, `xnu/cpufreq/`, `xnu/amfi/` | Sources of the GPU driver, the frequency governor and the AMFI service (mirrors of the files the patches add) |
| `shim/` | Boot shim: starts on the core the bootloader hands over, wakes the right cores and passes control to XNU |
| `tools/` | Kernel and image tooling, device tree generation (`mkadt.py`), iOS root builder (`mkiosroot.sh`), renderer build (`build-sweet-renderer.sh`), log parsers |
| `userland/gpu/` | EAGL/Mesa patches and our libraries for CoreAnimation rendering on the GPU |
| `userland/jb/` | `sweetnet`: publishes the USB network (`ue0`) to configd so apps see the internet |
| `tools/local-pipeline/` | The scripts that built the images and the jailbroken root and installed apps, as used (paths under `D:\ios-sweet\...`; see the README there) |
| `NOTES.md` | The full working log: every build, boot, measurement and mistake |
| `docs/` | Documents on the GPU, panel output and QEMU testing |

## Building and installing

All compilation and image creation happens in GitHub Actions. Do not run the
kernel, Mesa, root-image, or boot-image build scripts on Windows.

### 1. Prepare safely
*Disclaimer (read this, seriously)*

This is an unofficial, experimental, unfinished port provided "AS IS", without warranty of any kind. It's iOS on a Xiaomi. Apple didn't approve this, Xiaomi didn't approve this, I barely approve this.

Flashing it modifies your phone's system. You do this entirely AT YOUR OWN RISK.

I am NOT responsible for bricked devices, data loss, lost warranty, dead SD/UFS storage, damaged EFS/IMEI, boot loops, overheating, or anything else that happens to your phone, your data, your computer, or your sleep schedule. Requirements said brain (super important), 1-2 hours, and patience. If you brought none of those, that's not my bug.

Installing ERASES EVERYTHING on the phone (userdata and internal storage). Yes, everything. Your photos too. Back up first, and keep a copy of your EFS partition somewhere safe. Never share your EFS backup, IMEI or serial number with anyone, not even me.

If you followed every step properly and the build itself was broken, tell me and I'll try to fix it. If you skipped steps and bricked it, congratulations, you are now liable for your own speedrun.

1. Requirements

1.PC/Laptop with Linux/windows/macos and adb & fastboot installed and minimum 30gb of free space (the ios16-root-sing file unzipped is 10/20gb so that's why this much space is
important)

2.Xiaomi/Redmi Note 10 Pro Phone
(obviously)

3.USB C to USB A Data Cable

4.Brain(super important)

5.A drink/snacks (optional but useful while waiting for the workflow for the simg building and then unzipping to finish)

6. 1/2 hours of time and patience

2. Back up the phone in OrangeFox and keep the existing Android backups.
( backup EVERY PARTITION AND DATA AND BACKUP MODEM TOO AS THIS WILL RESULT IN DATA LOSS IF YOU HAVENT BACKED UP YOUR DATA AND POSSIBLY SOFT/HARD BRICKS!)

2.Do not flash `dtbo`, `vbmeta`, `recovery`, `modem`, `persist`, `bootloader`, or any other partition unless its userdata and boot then thats ok.

### 2. Build on GitHub
1. Fork this repository and go on your forked repository.
2. Open **Actions → xnu → Run workflow**.
3. Leave `machine_config` as `SWEET`, use `DEVELOPMENT`, and wait for the
   kernel and renderer jobs to finish successfully.
4. Copy the successful **xnu run ID** in the xnu run link (the numbers after "actions/runs/<numbers here>).
5. Open **Actions → ios-images → Run workflow**, enter that text into the kernel run ID text box, and
   enable the root image only when you are ready for the destructive
   `userdata` replacement.
6. Download the `shim-boot-img`, and, when selected,
   `ios16-root-simg` artifacts from your forked GitHub. Verify the supplied SHA-256 files.

### 3. Test before flashing

Enter fastboot from OrangeFox and use `fastboot boot shim-boot.img` first.
This tests the kernel without writing `boot`. Check touch, display, GPU
messages, PosterBoard, and the persistent log.

### 4. Flash only the authorized partitions

After a successful temporary boot test, flash only:

```text
fastboot -S 512M flash userdata ios16-root.simg
fastboot flash boot shim-boot.img
fastboot reboot
```

`userdata` replacement erases the existing iOS/Android user data. Every other
partition remains untouched. If fastboot loses its USB link, re-enter fastboot
and retry; do not improvise additional partitions or erase commands.

For the complete feature list and source credits, see
[`docs/NEW-FEATURES.md`](docs/NEW-FEATURES.md). Build history and measured
results remain in `NOTES.md`.

## Credits and licenses

- [dipa-studio/ios-sweet](https://github.com/dipa-studio/ios-sweet) and its authors (dipa-studio,
  damjankakak3, legendxdevil and others): the base of this port. MIT license (`LICENSE`).
- Apple: XNU (APSL 2.0). The XNU patches are derivatives of XNU and fall under APSL 2.0.
- [Mesa](https://mesa3d.org/) / freedreno (MIT).
- [MakrSas/ios-topaz](https://github.com/MakrSas/ios-topaz): the EAGL renderer for CoreAnimation;
  its `eagl.c` is downloaded when the renderer is built and is not part of this repository.
- HackiOS (oosexgang; APSL 2.0 / MIT) and
  [HeliumStudio-Dev/hackios-xnu-kernel](https://github.com/HeliumStudio-Dev/hackios-xnu-kernel)
  (the Redmi K20 Pro port): reference for Qualcomm hardware.
- [syncmodz/ios-s9](https://github.com/syncmodz/ios-s9) (MIT): the way the jailbroken root is built
  and `s9net`, which `sweetnet` is adapted from.
- palera1n / Procursus, Sileo, ElleKit, blacktop/darwin-xnu-build.

