# Expert RAW on AOSP — Galaxy S20 FE

🇪🇸 **[Versión en español](README.md)**

> ⚠️ **TESTING (v0.2).** Tested on one S20 FE (SM-G781B) with Infinity X Android 17 and KernelSU. Back up before installing.

A **separate** module from the camera one that makes **Samsung Expert RAW 6.0.02.8** (16-bit DNG with Samsung's multi-frame merge and AI) work on AOSP ROMs for the **S20 FE Snapdragon (r8q)**.

## Requirements
- Galaxy S20 FE **Snapdragon** (SM-G781B / r8q), Android 13 or newer.
- **Samsung camera module v3.8.10 or newer** ([main README](../../README.en.md)) installed and **enabled** (reboot after installing it). It provides the Samsung libraries, the AI model and the HALs this module adapts.
- KernelSU (with meta-overlayfs), APatch or Magisk. Only tested with KernelSU.
- Expert RAW must not be installed as a regular app (uninstall it first).

## Installation
1. Download `expert_raw_v0.2-prueba.zip` from [Releases](../../releases).
2. Install it from your module manager. The installer checks the phone and tells you if something is missing or if your ROM's HALs can't be adapted.
3. Reboot. The app shows up as **Expert RAW**.

## What works
- All three rear cameras: **0.5×, 1× and 3×**, with JPEG + **16-bit linear DNG**.
- Most manual settings.
- **Two files per photo** (JPEG and DNG), same as on a Samsung phone; the gallery tags the DNG as RAW.
- The DNG is processed **when you leave the app** (7–9 s), like stock. If Android kills the app halfway, the JPEG is recovered the next time you open it.
- Samsung Camera and Open Camera keep working with the module installed.

## Untested or known issues
- Astro, ND, multi-exposure, front camera.
- GCam: the module changes how the HAL sets up RAW for every app. If GCam RAW breaks, please report it.
- Other ROMs and other S20 FE units; Magisk and APatch.
- Open Camera RAW doesn't work, but it didn't work before this module either.

## Auto-adapter
- **On install**: checks arm64/Android 13+, that the phone is r8q (warning only), that the camera module is enabled, and that the libraries and AI model are there. It also tries the HAL patch on your ROM right away and warns if it isn't compatible.
- **On every boot**: adapts the HALs mounted by the camera module (`com.qti.chi.override.so` and `camera.device-impl.samsung.so`), cached per version. If it doesn't recognize them, it changes nothing.
- **KernelSU/APatch**: the APK (300 MB) is mounted separately so it doesn't fill the module image. **Magisk**: the APK goes inside the module.
- Bootloop guard: if the phone fails to finish booting twice in a row, the module disables itself.
- To turn off the HAL patch: `setprop persist.camport.er 0` and reboot.

## Reporting bugs
Send `/data/adb/modules/s20fe_expert_raw/informe.txt` (ROM, root manager, camera module status, what was mounted and what's missing) and say which mode and camera you were using.

## How it works (technical summary)
- **App**: One UI dependencies are removed (`Sem*` APIs, SecMediaProvider → MediaStore), the B2BSFNet AI runs on the GPU through `libsnap_vndk` in-process, the model path points to `/vendor/etc/saiv/mpi_model`, and an adapter (`libsimba_camport.so`) maps the new interface of Samsung's JPEG encoder to the version shipped by the camera module.
- **Processing service**: registered as `dataSync` only. With the `camera` type, Android 14+ refuses it once the app is off screen, so the app could be killed and the photo left at 0 bytes. The recovery file is saved next to the RAW frames.
- **CHI**: Expert RAW sessions with RAW (mode 38) take Samsung's route, also on the ultrawide and telephoto. **device-impl**: RAW16 streams use option 2.

## Credits
- App: Samsung. r8q port base: **rsta** ([t.me/s20feoneui95](https://t.me/s20feoneui95)).
- AOSP port: **Claude & juankyman22**.
