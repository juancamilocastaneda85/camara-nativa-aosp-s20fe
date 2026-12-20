# Samsung Gallery + Photo Remaster — Galaxy S20 FE (AOSP)

🇪🇸 **[Versión en español](README.md)**

> ⚠️ **TESTING (v0.2).** Tested on one S20 FE (SM-G781B) with Infinity X Android 17. Back up before installing.

A **separate** module from the camera one: **Samsung Gallery** (port by [Ayra Hikari](https://github.com/AyraHikari/SamsungGalleryPort)) with **Remaster picture** working, through Samsung's `PhotoRemasterService` and `SumeNNService`.

## Requirements
- Galaxy S20 FE **Snapdragon** (SM-G781B / r8q), Android 13 or newer.
- KernelSU (with [meta-overlayfs](https://modules.kernelsu.org/module/meta-overlayfs) on KernelSU 3 or newer) or Magisk.
- No other Samsung Gallery installed, either as an app or in another module. The installer checks this.
- It doesn't need the camera module, but they work fine together.

## Installation
1. Download `galeria_remaster_v0.2.zip` from [Releases](../../releases).
2. Install it from your module manager and reboot.
3. In the Gallery, open a photo → **More options → Remaster picture**.

## What works
- Samsung Gallery with its own media database.
- Remaster tested without crashes: **moiré, noise, reflections, low light, blur and upscaling**. Moiré only partly improves.
- **Saving** the result, and opening the camera from the Gallery.

## Untested
- Shadow removal, GIF, face retouch.
- Other ROMs and other phones.

## Auto-adapter
- **On install**: warns if it isn't an r8q, or if the ROM lacks libraries or `libui` functions that Remaster needs. If they're missing, the Gallery is still installed and Remaster stays off. If another Samsung Gallery is present, the install stops.
- **Bootloop guard**: if the phone fails to finish booting twice in a row, the module disables itself.
- **Enhancements that crash**: if one enhancement (for example reflection removal) crashes the service twice, it turns itself off and the rest keeps working. This is remembered across reboots and retried after a ROM or module update. It only detects crashes, not hangs or bad results.

## Reporting bugs
KernelSU → Modules → the module's **Action** button. It saves `Download/informe_galeria_remaster.txt`: send it along with which enhancement you used and what happened.

## How it works (technical summary)
- The Gallery and its media provider go in `priv-app`, with their libraries next to them. `PhotoRemasterService` and `SumeNNService` go in `/system/app`, and the models in `/system/etc`.
- `libsume_mediabuffer_jni` used `GraphicBufferMapper` functions that changed in Android 17: they were moved to `AHardwareBuffer_lock/unlock`.
- Both apps use the framework's `sume.*` classes, so they don't clash when serialized.
- SNAP through the HAL isn't available on AOSP: SumeNN uses TFLite, and the midas enhancements use `libsnap_vndk` in-process.

## Credits
- Apps and libraries: Samsung. Gallery port: **Ayra Hikari** ([SamsungGalleryPort](https://github.com/AyraHikari/SamsungGalleryPort)).
- Remaster on AOSP: **Claude & juankyman22**.
