# Native Samsung Camera (One UI) on AOSP — Galaxy S20 FE

🇪🇸 **[Versión en español](README.md)**

> ⚠️ **BETA.** Usable day to day, but some modes are unfinished and bugs are expected. Back up before installing.

Port of Samsung's **One UI camera app (SamsungCamera 13.1)** to AOSP ROMs (**crDroid Android 16** and **Infinity X Android 17**) on the **Galaxy S20 FE Snapdragon (SM-G781B / r8q)**, running on the original Samsung camera HAL shipped in the vendor partition.

It includes **4K 60 fps recording**, which did not work on AOSP ROMs for this device until now, both in the Samsung app and in **third-party apps** (Open Camera, GCam/LMC) since v3.2.

By **Claude & juankyman22**.

---

## Downloads

From **[Releases](../../releases/latest)** (latest: **v3.8.13 beta**):

| File | What it is | Required? |
|---|---|---|
| `s20fe_camera_v3.8.13_full.zip` | All-in-one KernelSU module (app, libraries, cameradata, 4K60 settings) | Yes |
| `aospksu_r8q_camport_exp4.zip` | AospKSU kernel (Dec 6 base) with the 4K60 changes and a power-saving ISP clock (flash in TWRP) | Only for 4K60 |
| `aospksu_camport_exp4_patches.zip` | Source of the kernel changes (GPL), also in [`kernel-patches/`](kernel-patches). **Not flashable**, for developers | No |

## Extra modules (separate, testing)

| Module | What it is |
|---|---|
| [Expert RAW](extras/expert-raw/README.en.md) | Samsung Expert RAW with 16-bit DNG on all three rear cameras. Needs this camera module (v3.8.10+). |
| [Gallery + Photo Remaster](extras/galeria-remaster/README.en.md) | Samsung Gallery (port by Ayra Hikari) with Remaster picture working. |

## Requirements

- Galaxy S20 FE **Snapdragon** (SM-G781B, r8q)
- Tested AOSP ROMs: **crDroid Android 16** (unofficial), **Infinity X Android 17** and **PixelOS Android 17**, with Samsung vendor
- If the app closes right after opening (or shows no icon and 0 bytes): in KernelSU → Superuser → **com.sec.android.app.camera** profile → turn off **"Umount modules"**
- **KernelSU** + the **[meta-overlayfs](https://modules.kernelsu.org/module/meta-overlayfs)** metamodule ([GitHub](https://github.com/KernelSU-Modules-Repo/meta-overlayfs)).
  - It has to be **meta-overlayfs**: with other metamodules (`magic_mount_rs`, meta-hybrid, mountify, etc.) the camera won't open or keeps closing, because they can't create the new `/system/cameradata` folder. The log shows `Feature file is not valid`.
  - KernelSU only allows one metamodule: if you have another one, uninstall it first and reboot.
  - Install meta-overlayfs **before** the camera module; if you install it afterwards, reinstall the module.
- TWRP (only to flash the 4K60 kernel)

## Installation

1. Install **meta-overlayfs** in KernelSU (removing any other metamodule) → reboot.
2. **Backup**: in TWRP → Backup → select **Boot** and **DTBO**.
3. *(For 4K60)* Flash `aospksu_r8q_camport_exp4.zip` in TWRP → reboot.
4. KernelSU → Modules → install `s20fe_camera_v3.8.13_full.zip` → reboot.
5. Open the **Camera** app (`com.sec.android.app.camera`).

To revert: uninstall the module and restore Boot and DTBO from TWRP.

## Status

**Working**
- Photo (rear and front), saved to the gallery
- Thumbnail opens the latest photo/video in the gallery app of your choice
- Video up to **4K 60 fps** (with the camport kernel), 4K30, FHD
- **4K60 in third-party apps**: tested with Open Camera and LMC 8.4
- Pro, Pro Video, Night
- Zoom **0.5× / 1× / 3×** up to **30×**; up to 10× in Pro, flash
- **Smooth lens switching like stock** (v3.8.6): from 1× to 30× it goes from the main camera to the telephoto without the second and a half of blur it used to have (Samsung's logical camera with ArcSoft SAT). With the **zoom minimap** and zoom lock (the hand icon) from 20×
- **Samsung super resolution** (v3.8.6): from 1× to 30× the app gets up to 20 full-resolution captures and merges them with ArcSoft super resolution, like stock; at 30× text is clean and readable
- **Blacks and whites like stock** (v3.8.7): the G780G vendor tuning leaves blacks grey; on save they are adjusted so the photo has the same contrast as stock
- **Night in Photo mode like stock** (v3.8.7): 4 captures merged with ArcSoft LLHDR in ZSL mode, same as One UI; in our tests sharper and less noisy than stock
- **Shutter sound and instant thumbnail** (v3.8.7)
- **Motion Photo** with sound, rear and front, at any zoom: plays in Google Photos
- Front camera (without the beauty effect)
- HEVC codec ("High efficiency video")
- **Slow motion** at 120 and 240 fps, with live preview and timer while recording
- **Panorama** at 30 fps
- **Samsung multi-frame processing (MFNR)** for photos: the HAL picks how many frames to merge based on the light, just like stock (it used to be forced to 8; low-light photos are now much sharper)
- **Watermark** in Photo and Pro modes
- **Pro mode**: the photo no longer comes out corrupted or crashes the app
- Samsung **dirty-lens warning**
- **Night mode with Samsung AI**: merges 14 RAW captures with Samsung's neural networks (on the GPU) in about 5–6 s; clean, sharp photo. It can be opened from the scene optimizer's moon icon
- **Cleaner night shots in Photo mode**: the HAL merges 7 frames with OIS
- 4K video with correct colors (it used to look oversaturated in the gallery and other players)
- Zoom while recording: no longer jumps back to 1× when going past 3×
- Samsung **Super Steady** (ultrawide with strong stabilization) and **Video stabilization (VDIS)**, with clean saved video
- Photos are geotagged
- **Samsung HDR and processing in the app**: with the main camera (1×), in backlit or low-light scenes the app receives 4 uncompressed captures and merges them with ArcSoft HDR, like stock; then it applies Samsung's local tone mapping (LocalTM)
- **Scene optimizer**: recognizes the scene (food, plants, sky, people…) with Samsung's neural network on the DSP and adjusts the photo. As on stock with this app version, it only shows a button for the night scene; the rest is applied silently
- Telephoto (3×) saved at **12 MP** like stock (the sensor is 8 MP; the app upscales it the same way stock does)
- **Stock-like JPEG quality (~96)**: the HAL used to compress at 85 and telephoto shots lost detail
- **Shot suggestions** (composition guide): tells you where to move the phone for a better framing
- **Zoom minimap** (top right) from 20×
- The thumbnail shows the latest photo when opening the camera and updates after each shot
- **Automatic lens switching** like stock: at 3× or more, in low light or very close it uses the main camera instead of the telephoto, and switches back to the telephoto when the light improves (zoom level is kept). **Can be turned off** (v3.8.10): camera Settings → at the bottom, **"Cambio automático de lente"** (automatic lens switching); when off, at 3× or more it stays on the telephoto
- **1:1 and Full photo**, and the **minimap in 16:9 and Full** (v3.8.10)
- **0.5× in Video** at any resolution, no crashes (v3.8.10)
- **HDR10+ video** (v3.8.13): 4K at 30 fps with the rear camera (Camera settings → Advanced video options → **"HDR10+ videos"**). It records HDR10 (10-bit, BT.2020, PQ) and when you stop, the app measures every frame and adds HDR10+ dynamic metadata (SMPTE ST 2094-40) without re-encoding. Stock doesn't offer it. It is HDR10+ technically, without official certification or logo
- **Smoother recording** (v3.8.13): while recording, the module gives the camera service more CPU priority (needs a kernel with schedtune; otherwise it does nothing). In 4K30 HDR dropped frames go from up to 21 % to almost 0
- **Wide-angle selfie** (v3.8.13): the front camera's wide button no longer crashes the app and the photo is saved; **Effects** (filters, face, tone) don't crash it either
- **PixelOS / Android 17 (CP4A)** (v3.8.12): Photo preview without black flicker, the video resolution menu no longer freezes, slow motion saves without crashing, smooth lens switching also with the PixelOS camera provider
- **0.5× in Photo without crashes on phones without logical camera 20** (v3.8.11): on those phones the camera closed when going back from 0.5× to 1× or 3×
- **Document scanner** (v3.8.9): detects the document, crops it and removes shadows
- **No purple tint in blacks at 60 fps or more** in low light (v3.8.9)
- **4K 30/60 fps on the front camera**
- Tapping 3× now really shows 3× on the telephoto (it used to look like 10× until you moved the zoom)
- **Food mode** (also on Android 17) and camera **filters**
- **Hyperlapse**: the video is sped up and the counters work
- Above 10× it always uses the telephoto
- **Sharper photos** on the main camera (1×): without backlight they use the HAL's multi-frame processing (MFNR), at night too; with backlight, the app's HDR
- **High zoom (10×–30×) with multiple frames**: when shooting with the telephoto, 8 aligned frames are merged, with much less noise (hold the phone still for ~1 s)
- **UHD (4K) 120 fps in Pro Video** ("UHD 120" button), something Samsung only offers from the S24 Ultra up. It gets hot: meant for short clips
- **FHD 120 fps in Pro Video**
- **Telephoto in Pro photo** (T button), like other Galaxy phones

**Partially working**
- **0.5× in Photo mode** (v3.8.7): it now takes photos, but switches camera like before (a short cut) instead of a smooth transition, because this vendor's CHI can't take ultrawide photos inside the logical camera. Visual quirk: after going down to 0.5× the button may show "1" while you are at 0.5×; it fixes itself when you tap 1× or go to the tele
- **Portrait (testing)**: opens and takes the photo with a single camera, but **without blur yet**: Samsung's blur engine needs missing libraries (`libOpenCv.camera.samsung.so`) and is disabled. Samsung's dual-camera portrait uses a combined camera (ID 23) that AOSP does not expose
- Single Take, Portrait Video
- Hyperlapse with night mode on: records at about 5 fps and looks choppy
- **Super Slow-mo**: opens but never finishes recording (the G780G vendor lacks Samsung's frame interpolation)
- **Face beauty** on the front camera (smoothing, face, eyes): tone works, the rest doesn't yet

**Other known issues**
- Empty filter thumbnails
- The scene optimizer is greyed out while Motion Photo is on (same as stock)
- On stock you can see the photo "smooth out" when you open it (it first saves a quick photo, then the processed one); here the processed photo is saved directly, so there is no visible transition
- Slight green tint when **starting** a video recording (also in Open Camera); under investigation
- HDR10+ untested in FHD 30, Pro Video, 0.5×/3×, multi-minute clips and on a real HDR10+ TV
- Face shape correction in the wide-angle selfie: disabled (with it the photo had a green band at the top)
- Telephoto shows a milky haze in dark areas when there is strong light nearby (from 3×; also in GCam, not caused by the port)
- FHD 120 and UHD 120 only in Pro Video: the normal Video mode doesn't support high-speed sessions

### Reporting bugs
Since v3.7.7 the module generates a full report:
1. Open the camera and repeat what fails (a photo, a video…).
2. In KernelSU (or Magisk 28+) → Modules → tap the module's **Action** button. If your manager has no such button:
   ```
   su -c sh /data/adb/modules/s20fe_samsung_camera/action.sh
   ```
3. Send the `camport_informe_<date>.txt` file that appears in **Download**, with your ROM, the mode, the camera (rear/front) and what happened.

The report includes the ROM, the vendor, which parts of the module were applied (`estado.log`), the camera library versions and the errors. That makes it possible to add support for more ROMs and vendors.

## How it was done (technical summary)

1. **App**: SamsungCamera APK patched in smali. One UI `Sem*` APIs missing from AOSP were replaced, as were Samsung's `secmedia` database (standard MediaStore is used), native functions relying on Android 13 internals (`Image_getLockedBuffer`), the JPEG SEF block, unavailable post-processing and Samsung-specific MediaRecorder events.
2. **Camera outputs**: the app requests more outputs than the HAL accepts on AOSP; a filter (`persist.camport.drop`) picks which ones to drop per mode.
3. **4K60** (three layers):
   - **Kernel**: the CSID overflowed (`IPP fifo over flow`) with the 4032×3024@60 sensor mode. Module parameters were added to force the IFE/CSID/IPE turbo clock. Since kernel exp4 there is an automatic mode that uses less power (see item 13).
   - **CamX**: `camxoverridesettings.txt` with `forceDualIFEOn=TRUE` to split the image between both IFEs.
   - **CHI (Samsung)**: when the session was reconfigured to 60 fps, CamX had already switched the video format to UBWC NV12 and `IsMatchingFormat` rejected it, killing the session. A 1-instruction patch in `com.qti.chi.override.so` treats it as a generic format.
4. **4K60 in third-party apps** (v3.2):
   - **CamX**: `maxNonHFRFPS=60` (the HAL advertises a 60–60 range without treating it as slow motion) and `IFEDualClockThreshold=1`; `EvaluateDualIFEMode` in `camera.qcom.so` was patched (3 compares) to enable dual IFE outside the Samsung app too.
   - **CHI**: apps requesting video + JPEG fell into the "Video With Liveshot, ZSL" use case (RAW ZSL), which stalled at 60 fps; they now use the default use case, the same as the Samsung app.
   - **SBI**: Samsung's SBI block (between sensor and ISP) is only configured for 60 fps for the Samsung app; with other apps it dropped every other frame (`TASK2_FRAME_DROP`). The module sets `service.camera.sbi.en=0` (re-enable with `setprop persist.camport.sbi 1`).
5. **Samsung processing and features** (v3.4):
   - The app now reads the camera engine list from the S20 FE's `floating_feature.xml` (`SEC_FLOATING_FEATURE_CAMERA_CONFIG_VENDOR_LIB_INFO`), so the real Arcsoft/Samsung nodes are used instead of dummy ones. The list can be extended with `persist.camport.libinfo`.
   - Samsung JPEG libraries added to `/system` (Quram, `libsavscmn`, `libpadm`), because the app cannot load the copies in `/vendor`.
   - Hidden Samsung camera IDs (e.g. 23 for dual portrait) are redirected to camera 0.
6. **Samsung post-processing in the HAL** (v3.7):
   - On stock, the app sends the HAL a parameter string (`samsungcamera=true;shootingmode=...`) through a Samsung-only call that doesn't exist on AOSP. Without it the HAL treated the app as third-party and the shot crashed while reserving the ISP (`CSLAcquireHardware`).
   - The app now sends those values as session parameters, and CHI adds them to the session key list (otherwise Android drops them). When `shootingMode` arrives, CHI flags the app as the Samsung camera.
   - Photos then go through Samsung's use case and its `SingleCameraMFNRGraph` (frames from the ZSL buffer; since v3.7.5 the HAL picks how many, as on stock). `camera.device-impl.samsung.so` fills in each stream's type (preview, photo, thumbnail), which that use case needs.
   - When video is being recorded, or it isn't the main rear camera, the Samsung app keeps using the regular path. Other apps are unchanged.
7. **v3.7.5 fixes**:
   - **GCam with RAW**: if a session requests a RAW stream, CHI always sends it through the regular path (before, it fell into the Samsung use case, which never fills the RAW stream, and GCam froze at 1×).
   - **4K video colors**: Android tags video above 1080p as BT.2020 by default even though it's 8-bit SDR, so players oversaturate it. When recording ends, the app rewrites the color tag in the `.mp4` to BT.709.
   - **Pro mode**: the app only received the luma (Y plane) of the uncompressed photo; it now gets the full YUV image, so Samsung's resizer (Quram) no longer reads past the buffer.
   - **Watermark**: Samsung's extra-data packing (SEF) and the "non-destructive" copy rely on services AOSP doesn't have (`secmedia`, `/data/sec`) and left the photo at 0 bytes; they're now skipped or redirected to the app's folder. In Photo mode, with the watermark on, the app requests the uncompressed photo so it can draw it.
   - **Dirty-lens warning**: adds the `libIDDQD` libraries from the stock vendor that the ROM was missing.
8. **Samsung stabilization (v3.7.6)**:
   - Samsung camera video goes through its VDIS use case (17) again. **Super Steady** uses the ultrawide (camera 2): CHI only lets it take that path when the app requests that mode (`swSuper`), so the front camera and high zoom are unchanged.
   - Samsung's VDIS writes the image uncompressed, but AOSP's codec (`c2.qti`) requested UBWC-compressed buffers, so the video came out as colored noise. At boot, the module patches **your own ROM's** `libqcodec2_v4l2codec.so` (`c2patch` patcher) so it doesn't request UBWC on the encoder input (`ConsumerUsage::REQUEST_UBWC` = 0). If that isn't possible on some ROM, Samsung stabilization is turned off automatically and video works as in v3.7.5. Can be turned off manually with `setprop persist.camport.noubwc 0`.
9. **HDR, scenes and Motion Photo (v3.7.7)**:
   - **HDR in the app**: on stock, in backlit scenes the app asks the HAL for 4 uncompressed captures and merges them itself (ArcSoft LowLightHDR → Samsung LocalTM → JPEG). The port now enables that path (`PROCESSING_POST`) for the main rear camera. Requesting the quick JPEG together with the uncompressed captures crashed this vendor's CHI, so only the uncompressed ones are requested and the app counters that waited for the JPEG were adjusted (otherwise the thumbnail wouldn't open). The `libLocalTM` libraries from the G780G vendor ship inside the app.
   - Saving: Samsung's `secmedia` database, the `/data/sec` folder and SEF packing don't exist on AOSP; they're redirected or skipped so the processed photo is saved in full.
   - **8 MP telephoto**: Samsung's photo size list for the zoom camera had no large sizes; it's now filled in with the standard sizes the HAL advertises.
   - **Scene optimizer**: uses Samsung's classifier (SNPE on the DSP). Since Android 12 an app can only load the vendor's `libcdsprpc.so` if it declares it in its manifest, and the Samsung camera doesn't, so it failed with SNPE error 908. The app now ships its own copy (`libcdsprpc_system`), the installer copies the SNPE libraries from each phone's vendor into the app folder, and the models (`/vendor/etc/saiv`) are mounted at boot (`setprop persist.camport.saiv 0` disables it). `libDLInterface_aidl` was removed: it looked for a Samsung service (SNAP) that AOSP doesn't have.
   - **Motion Photo at any zoom**: with the main camera the photo is saved through Samsung's newer path, which asked Samsung's (missing) service for the clip; it now always uses our own composer.
   - **Report**: the module writes `estado.log` at boot and the Action button generates a report to send.
10. **Quality and extras (v3.7.8)**:
   - **JPEG quality**: Samsung's app doesn't set the JPEG quality and the ROM's HAL used 85; the app now requests 96 in all its requests (`setprop persist.camport.jpegq 90` for another value).
   - **12 MP telephoto**: like stock, the 8 MP telephoto photo is upscaled to 4032×3024 when saved, keeping the EXIF (`setprop persist.camport.upscale 0` to keep 8 MP).
   - **Shot suggestions**: they use Polarr + Samsung's SNAP service, which AOSP doesn't have. The Polarr libraries (from the G781B) were patched to use `libsnap_vndk` directly (like the scene optimizer), run on CPU (OpenCL failed on GPU) and their models live in `/vendor/etc/saiv`. The face detection they rely on needs `libbeautyshot` and `libface_landmark` from the G781B, included.
   - **Zoom minimap**: only enabled on the telephoto; on the main camera it clashed with HDR.
   - **Thumbnail**: the app looked for the latest photo in Samsung's database (`secmedia`), which AOSP doesn't have; it now uses MediaStore.
11. **Lenses and zoom (v3.7.9)**:
   - **Automatic lens switching**: on stock Samsung's HAL does it (logical camera via Unihal); on AOSP the app opens the telephoto as a separate camera, so the app decides using each frame's ISO, focus state and distance. Main → tele only if ISO < 800 and farther than 40 cm; tele → main if the tele ISO reaches 1000 or it can't focus up close for 1.5 s; back to tele after 2 s of good light. On each switch the camera opens at 3× and the zoom ramps up gradually (opening the main camera straight at 6× crashes Qualcomm's HAL). Settings: `persist.camport.autolens 0` (off), `.iso`, `.isot`, `.cm`.
   - **Telephoto zoom**: the initial crop used the total zoom (3× on a lens that is already 3×); it is now divided by 3.
   - **Front 4K**: the IMX616 sensor gives 3264×1836 at 60 fps and 4K is upscaled, like stock, but `camera.qcom.so` rejected sizes larger than those advertised for the front camera (`CheckValidStreamConfig`); that check was removed. On other S20 FE AOSP ROMs the module applies it at boot: `bin/qcpatch` finds those instructions in each vendor's `camera.qcom.so` (result in `qcpatch.log`; `setprop persist.camport.fr4k 0` disables it).
   - **Telephoto photo with watermark**: with the watermark on, the app requested an uncompressed photo, which the telephoto doesn't output, so nothing was saved; the telephoto now requests JPEG (no watermark).

12. **Android 17 (v3.8.0 / v3.8.1)**:
   - **Food mode and filters**: `libsecimaging_pdk` (built for Android 13) needs `libheifcapture.so`, which AOSP doesn't have, and a `MediaPlayer` constructor that changed in Android 14. The module ships its own `libheifcapture.so` that provides the missing pieces and adapts to each Android version. On Android 17 the `SurfaceTexture` object became `LegacySurfaceTexture` and `GraphicBuffer` got bigger: the library is patched to call the right class and allocate more memory (it used to freeze or crash when taking the photo).
   - **Local tone mapping (LocalTM)**: after each photo it closed two file descriptors it never opened (Android 17 has no `/dev/ion`); Android 17 treats that as fatal and killed the app. Now it only closes them if they are valid (no change on Android 12–16).
   - **Hyperlapse**: the HAL passes about 2 frames per second with their real timestamps; on stock Samsung's recorder re-stamps them, AOSP doesn't, so the video played at normal speed and choppy. The app now rewrites the mp4 timestamps when recording ends (`setprop persist.camport.hyperlapse 0` disables it).

13. **Photo quality, zoom and kernel (v3.8.2)**:
   - **Samsung MFNR on more photos**: the app's HDR path (`PROCESSING_POST`) received **a single frame** when the scene had no backlight, so photos came out soft (especially indoors and at night). Now, when the HAL doesn't propose HDR, the photo goes through the HAL's MFNR (multiple frames); with backlight the app's HDR is still used. `setprop persist.camport.mfnr 0` restores the old behaviour.
   - **High zoom with multiple frames**: on the telephoto the HAL doesn't run MFNR. When shooting at 10× or more, the app copies 8 preview frames (`PixelCopy`) and a custom native library (`libcamport_tmf.so`) aligns them, drops the ones that moved, averages them weighted by the median (no ghosts or dots), sharpens a little, takes the brightness of the HAL photo and upscales to 12 MP keeping its EXIF. Settings: `persist.camport.tmf 0` (disable), `persist.camport.tmf.zoom` (from which zoom; 10000 = 10×).
   - **FHD 120 in Pro Video and telephoto in Pro photo**: the entries `BACK_CAMCORDER_RESOLUTION_FEATURE_MAP_1920X1080_120FPS` and `SUPPORT_BACK_TELE_PRO` are added to `camera-feature.xml` (the app already had the code, it just wasn't enabled).
   - **Real-speed slow motion** (optional): `setprop persist.camport.hfr 120` (or `240`) makes the Slow motion mode record a normal-speed 120/240 fps video.
   - **Kernel exp4**: the `cam_*_force_turbo` parameters get a mode `2` (automatic), which the module enables. CamX always asks for the minimum IFE clock (350 MHz), even when it can't keep up, so in mode 2 the IFE runs at a 475 MHz floor (`cam_ife_floor`) and, if the CSID overflows, goes to turbo (720 MHz) until the camera is closed. Before, it always ran at 720 MHz. Instructions in [`kernel-patches/README.txt`](kernel-patches/README.txt).

14. **UHD 120 fps (v3.8.3)**: the Snapdragon 865 and the main sensor (IMX555, 4032×2268 at 120 fps mode, the same one FHD 120 uses) can record 4K at 120, but no layer offered it:
   - **HAL (`camera.qcom.so`)**: the high-speed configuration table had no 4K 120 entry; two unused entries (1920×824) were changed to 3840×2160 (30–120 and 120–120). A filter that checks the sensor modes was also dropping it; it got an exception for 3840-wide entries. 720p at 240 fps is no longer advertised so the list stays at 8 entries. Only for the known G780G vendor (`51e295b4`); other vendors stay as before.
   - **App**: it had no 4K 120 resolution. The internal "21:9 FHD 120" one was reassigned to 3840×2160 at 120 Mbps and placed in the **8K 30** slot of the Pro Video menu (the S20 FE can't record 8K), with its own label ("UHD 120 fps") and an icon built from the pieces of the UHD 60 and FHD 120 ones.
   - **`camera-feature.xml`**: new entry for that resolution, Pro Video only, with a 4K preview too (a high-speed session requires every output to have the same size).
   - Measured: ~118–119 real frames per second into the HEVC encoder, 120–140 Mbps. The first ~5 s run at 60–70 while it settles.

15. **Stable, self-adapting 120 fps (v3.8.4)**:
   - **FHD/UHD 120 at 30 fps or frozen**: a leftover setting from the port fixed the fps range of *every* high-speed session at 240 (meant for Slow motion). The HAL then picked the 240 mode and 120 fps recording stalled at about 4 frames per second. It only worked if an old prop was set to 120, and any data wipe lost it. Now the app decides by mode: Pro FHD/UHD 120 → 120; Slow motion → 240. No prop and no ROM dependency anymore.
   - **UHD 120 on other vendors**: `bin/qcpatch` (v2) applies the `camera.qcom.so` changes by itself, by signature: the high-speed table (1920×824 → 3840×2160) and the sensor-mode filter exception. Each change is applied only if its signature appears exactly once; otherwise that patch is skipped and the module removes the UHD 120 button so the app doesn't freeze. Result in `qcpatch.log` (`FR4K=` / `UHD120=`).

16. **Night mode with AI and night in Photo mode (v3.8.5)**:
   - **Night mode**: the app requests 14 RAW captures and processes them with Samsung's chain (MFP30 to merge + SwIsp to denoise). Several pieces were missing: (1) the libraries looked for Samsung's AI service (SNAP), which AOSP doesn't have → they now use the engine directly (`libsnap_vndk`); (2) the engine couldn't find OpenCL (the GPU) from the app → it is loaded through the `sphal` namespace, like Samsung's local tone mapping does; (3) the models were missing (`B2BSFNet` and SwIsp, from the G781B firmware) and the path pointed to a folder that doesn't exist on AOSP; (4) the capture never finished because the HAL doesn't send the shutter signal in this mode → the app sends it once the 14 frames arrive. Result: ~5–6 s and a clean photo.
   - **Night in Photo mode**: at night the HAL picks a 4-capture "LLHDR", but this vendor's CHI doesn't complete it (single frames, ArcSoft can't merge them, or it crashes). Now, in that case, the photo goes through the HAL's MFNR with OIS (7 frames), which is much cleaner. Daytime backlight still uses the app's HDR. `setprop persist.camport.nightsingle 0` restores the old behaviour.
   - **120 fps no longer freezes**: this vendor's HAL gets stuck if any setting changes during high-speed recording (tap to focus, EV, zoom). While recording at 120/240 the app no longer sends those changes (they still work before recording). `setprop persist.camport.hsapply 1` restores the old behaviour.

17. **Smooth lens switching and super resolution (v3.8.6)**:
   - **Logical camera**: the CHI has hidden combined cameras (main + ultrawide + tele with ArcSoft SAT, like stock), but the ROM's provider only exposes the individual cameras. The module mounts a patched provider that also exposes **camera 20**, adds the missing ArcSoft zoom translator (`libthirdparty_zoomtranslator_imp.so`) and enables `SUPPORT_SEAMLESS_ZOOM` in `camera-feature.xml`. The app then uses camera 20 in Photo mode, while Pro, 60 fps video and the front camera keep their usual cameras. If your ROM's provider isn't the known one, the module leaves everything as in v3.8.5.
   - **App changes**: an old port patch turned camera 20 into camera 0 (back when it didn't exist); the session runs at 15–30 fps, because at 7–60 the sensor starts in its 60 fps mode and SAT delivers no image; with camera 20 only the thumbnail output is dropped, because its buffer arrives smaller and crashed the app.
   - **Minimap**: the `device-impl` patch tagged the small stream (352×288) as a thumbnail and the CHI never filled it (it froze at 20×). It's now tagged as "secondary preview" (also in `bin/dipatch` for other ROMs).
   - **Super resolution**: with camera 20 at 1× or more, the photo goes through the app's processing (like stock): up to 20 YUV 4032×3024 frames → `ArcSRNode` (ArcSoft SR) → Samsung local tone mapping → JPEG. `setprop persist.camport.proc20 0` switches back to the HAL's direct photo (with the port's own multi-frame fusion from 10×).
   - **Limit**: ultrawide photos inside the logical camera fail in the CHI (`something wrong in LPM`; skipping that check makes the pipelines cancel the request). `setprop persist.camport.seamless 0` disables everything in this section.

18. **Stock-like quality and fixes (v3.8.7)**:
   - **Blacks/whites**: measuring photos of the same scene, the G780G vendor ISP leaves black at ~14 (stock ~4) and whites lower. On saving each JPEG, luminance is measured on a small sample and blacks/whites are stretched with a color matrix (max 1.12×), keeping the EXIF. `setprop persist.camport.blk 0` turns it off.
   - **Night (LLHDR)**: at night stock merges 4 captures (EV 0/−2/−3/0) with ArcSoft LLHDR in ZSL mode. The app node picks the mode from a HAL hint that is empty on this vendor, so it chose the OIS mode and failed (`res 23`). ZSL mode is now forced (`res 0`, ~1 s). `setprop persist.camport.llzsl 0` restores the old behaviour.
   - **Reboot at 30×**: super resolution uses ~1.5 GB of RAM; with little free memory the system crashed (`system_server`, binder `-14`). Now, with less than 1.8 GB free, that photo is taken without super resolution (`persist.camport.srmem`, in MB; 0 = don't check).
   - **Night mode** no longer closes while processing (an extra capture arrived).
   - **Sound and thumbnail**: on AOSP the app never gets the shutter or "photo saved" callbacks it waits for; now the standard Android shutter sound plays when you shoot (`persist.camport.shutter 0` turns it off) and the thumbnail updates by itself after saving.
   - **0.5× in Photo**: when zoom stays below 1× the app switches to the physical ultrawide camera (the same one Pro uses) and goes back to the logical camera at 1×. `setprop persist.camport.uw05 0` disables it.

19. **Third-party apps and other ROMs (v3.8.8)**:
   - **QR scanners and banking apps**: the `device-impl` patch tags each stream with a type for Samsung's CHI (preview, callback, thumbnail, snapshot). In third-party apps this broke two things: the 640×480 YUV used by scanners (CameraX) was tagged as "thumbnail" and never got frames (camera frozen at 1×), and the compressed (UBWC) preview was tagged as "callback", so the HAL's pet detector read it as YUV and crashed the camera provider. Now a preview without CPU read and the 640×480 YUV stay as in the original; the Samsung app (preview with CPU read, 640×360) is unchanged. `bin/dipatch` applies it on other ROMs too.
   - **PixelOS and other ROMs**: the app declares 5 required native libraries (`libMyFilterPlugin`, `libexifa`, `libjpega`, `libsecimaging_pdk` and `libagifencoder`). Android only accepts them if they are in a `public.libraries-COMPANY.txt` list; some ROMs don't check and others do (`INSTALL_FAILED_MISSING_SHARED_LIBRARY`: the app shows no icon and 0 bytes). The module now ships those lists and clears the package cache on install.

20. **1:1, Full, minimap and lens jump (v3.8.10)**:
   - **1:1 / Full / minimap**: the `device-impl` patch picks each stream's type by its size. The second 1:1 photo stream (2992×2992) was tagged as preview, and the Full minimap (800×360, a size the camera doesn't offer; Android turns it into 720×480) as a second preview: Samsung's multi-camera manager didn't recognize it and held its buffers (freeze). New type table, and the app now asks for sizes that exist (1920×864 YUV preview and 640×360 minimap in Full).
   - **1:1 crash on capture**: Samsung's local tone mapping (LocalTM) allocates 64-px-aligned ION memory when the width isn't aligned (3024); Android 17 has no ION, so the app crashed. LocalTM is skipped in 1:1.
   - **Lens jump**: it's done by ArcSoft's SAT in the HAL (autofallback). Samsung disables it with a session parameter that AOSP Android drops; the module changes one SAT instruction so it uses a value the app sends with every request, controlled by the Settings switch. `setprop persist.camport.satfb 0` keeps the original SAT.
21. **0.5× in Photo without logical camera 20 (v3.8.11)**: smooth lens switching uses a logical camera (ID 20) that the module can only create with the known camera provider. With other providers (another vendor or version) camera 20 does not exist and the module keeps the original lens switching, but when going back from 0.5× the app still asked for camera 20 and crashed (`There is no capability for : 20`). Now the app only goes through camera 20 when smooth lens switching is on, and the module also turns that step off at boot (`persist.camport.uw05 0`, in memory only) when there is no camera 20.
22. **PixelOS (v3.8.12)**, tested on PixelOS r8q 17.2 (Android 17, CP4A):
   - **Black flicker in Photo**: the app copied every preview frame to the screen with the CPU while the HAL drew to the same surface. SurfaceFlinger blacks out CPU buffers the GPU can't read, and the two alternated. Now, if the HAL already draws the screen, the app doesn't copy (motion photo still gets the frames). `setprop persist.camport.cpuprev 1` = old behaviour.
   - **Frozen resolution menu**: when changing resolution or mode, the app grabs the preview for the transition animation. On this ROM that grab always fails and the animation never ended, so every change was blocked. Now, if it fails, it carries on with a black image.
   - **Slow motion**: when saving, the app uses `libSEF.quram.so` (Samsung metadata), which doesn't exist outside One UI. The module ships it (from stock).
   - **Smooth lens switching**: the PixelOS camera provider is a different build; the module ships its patched version (same change: it exposes logical camera 20). Also, the list of apps allowed to use hidden cameras (`vendor.camera.aux.packagelist`) can't exceed 91 characters and PixelOS already fills most of it: the module drops the first entries until the Samsung camera fits.
   - **Food mode**: no longer asks for camera 20 when it doesn't exist. Still not working on PixelOS (a system function used by Samsung's effects library is missing); pending.

23. **HDR10+ video (v3.8.13)**:
   - **Recording HDR10**: stock has no option for it, but the HAL has the pipeline. The module enables `SUPPORT_HDR10_PLUS_RECORDING` in `camera-feature.xml`, adds the `recordingDrMode` session key to the ones the CHI accepts (AOSP drops keys that aren't listed), and the app sets it to 1, asks for the HEVC Main10 HDR10 profile and fixes the file tags (PQ curve; the codec writes the mastering SEI primaries in RGB order instead of GBR).
   - **Turning it into HDR10+**: after recording, the app decodes the video and measures every frame on the GPU (compute shader, all pixels): max of R, G and B, maxRGB average and percentiles. With that it writes one SMPTE ST 2094-40 SEI per frame and the real MaxCLL/MaxFALL, without re-encoding: picture, audio and timing don't change. It runs at about 65 frames per second (60 s of 4K in about 30 s). It can't be done on the CPU: the Qualcomm decoder only outputs the 10 bits compressed (TP10 UBWC) and the CPU reads zeros.
   - It is a safe queue: if the app dies halfway, it finishes when the camera is opened again; if it fails twice, the video stays HDR10. Pressing record stops the conversion so it doesn't slow down the new video.
   - **Dropped frames**: the stabiliser couldn't keep up for lack of CPU. `impulso.sh` raises the camera provider's priority (`schedtune.boost` 30) only while recording.
   - `setprop persist.camport.hdr10plus 0` = stays HDR10; `persist.camport.hdr10 0` = no HDR; `persist.camport.boost 0` = no boost.
24. **Wide-angle selfie and effects (v3.8.13)**, reported on PixelOS:
   - The app ships an empty version of Samsung's filter manager, but it asks for the `secimaging` library and the module installs the stock one, which takes priority. That class registers with Samsung's filter provider, which doesn't exist on AOSP, and on Android 14 or newer that throws: the app closed when tapping the front wide-angle button. The module now ships `secimaging.jar` with that registration guarded, plus `libsccore.so` (from stock), which the effects library needs.
   - After that the wide-angle photo wasn't saved: the app asked for the 3648×2736 stream, which the module removes on the front camera because the HAL doesn't accept more outputs. It now uses the 2944×2208 one, the same as when the app opens already in wide angle (the photo is still wider). `setprop persist.camport.dfov 0` = original.
   - **Self-adapting**: if the ROM already declares any of Samsung's Java libraries, the module uses the ROM's instead of declaring it twice; if the ROM ships the same jar, it uses the ROM's (except stock `secimaging.jar` without the fix, which is replaced by the fixed one).

## Changelog

- **v3.8.13 beta**: **HDR10+ video** (4K30, rear) and smoother recording; **wide-angle selfie** and **Effects** without crashes; the module adapts to ROMs that already ship Samsung's libraries.
- **v3.8.12 beta**: **PixelOS**: preview without flicker, resolution menu no longer freezes, slow motion no longer crashes when saving, smooth lens switching with the PixelOS provider.
- **v3.8.11 beta**: **0.5× in Photo without crashes** on phones without logical camera 20 (the app closed when going back from 0.5× to 1× or 3×).
- **v3.8.10 beta**: **1:1 and Full photo** no longer freeze (and 1:1 no longer crashes on capture), **minimap in 16:9 and Full**, **0.5× in Video** without crashes, Settings switch for **automatic lens switching** (the telephoto → main jump at 3× in low light or up close).
- **v3.8.9 beta**: **document scanner** (crop and shadow removal), **no purple tint in blacks at 60 fps** or more in low light, notification icon without crashes.
- **v3.8.8 beta**: **QR scanners, banking apps and Aperture no longer freeze or crash the camera** at 1×. **Works on PixelOS** and other ROMs that previously left the app uninstalled (no icon, 0 bytes).
- **v3.8.7 beta**: **blacks and whites like stock**, **night in Photo mode with stock LLHDR** (sharper and cleaner), **0.5× in Photo now takes photos** (switching to the ultrawide), shutter sound, instant thumbnail, Night mode without crashes and no reboots at 30× with low RAM.
- **v3.8.6 beta**: **smooth lens switching like stock** (1×–30× without the blur when switching to the tele), **zoom minimap** at 20×, **Samsung super resolution** (much sharper photos at 30×). 0.5× in Photo mode doesn't take photos (use Pro or Video, or `setprop persist.camport.seamless 0`).
- **v3.8.5 beta**: **Night mode with Samsung AI** (14 RAW captures, ~5–6 s, clean photo). **Cleaner night shots in Photo mode** (7-frame MFNR with OIS). FHD/UHD 120 and Slow motion **no longer freeze when tapping the screen**, changing EV or zooming while recording.
- **v3.8.4 beta**: **fixed FHD/UHD 120 looking like 30 fps or freezing** (happened on any ROM). UHD 120 now **adapts itself to other vendors** (enabled when the patcher recognizes their `camera.qcom`; otherwise the button doesn't show up).
- **v3.8.3 beta**: **UHD (4K) 120 fps in Pro Video**, with its own button. ~118 real fps at 120–140 Mbps. 720p at 240 fps is no longer advertised to other apps.
- **v3.8.2 beta**: **sharper photos** (HAL MFNR when there is no backlight, at night too). **10×–30× zoom with 8 frames**, much less noise. **FHD 120 in Pro Video** and **telephoto in Pro photo**. Kernel **exp4**: new AospKSU base and automatic ISP clock (uses less power).
- **v3.8.1 beta**: the app no longer crashes after taking photos on **Android 17** (Samsung local tone mapping). Includes everything from v3.8.0.
- **v3.8.0 beta**: **Food mode** and filters working (also on Android 17). **Hyperlapse** sped up, with counters. Above 10× it always uses the telephoto.
- **v3.7.9 beta**: **Automatic lens switching** like stock (main ↔ telephoto depending on light and distance). **Front camera 4K 30/60**. 3× on the telephoto no longer looks like 10× when switching. Telephoto photos are saved even with the watermark enabled.
- **v3.7.8 beta**: **Stock-like JPEG quality** (96 instead of 85). **12 MP telephoto** like stock. **Shot suggestions** working. **Zoom minimap** without breaking HDR. The thumbnail shows the latest photo on launch.
- **v3.7.7 beta**: **Backlit HDR like stock** (the app merges 4 captures with ArcSoft and applies Samsung's local tone mapping). **Scene optimizer** working on the DSP. Motion Photo at any zoom. 8 MP telephoto. Module **Action** button that generates a bug report.
- **v3.7.6 beta**: Samsung **Super Steady** and **Video stabilization (VDIS)** working, with clean saved video (it used to come out as colored noise).
- **v3.7.5 beta**: GCam (and other apps that request RAW) no longer freezes at 1×. 4K video with correct colors. Zooming while recording no longer jumps back to 1× past 3×. Pro mode: the photo no longer comes out corrupted or crashes the app. Watermark working in Photo and Pro. MFNR lets the HAL choose how many frames to merge (much sharper low-light photos). Samsung dirty-lens warning. **In progress:** backlit HDR like stock.
- **v3.7.4 beta**: fixed GCam freezing at 1× after using the Samsung camera. Fixed the app crashing when saving with the watermark on (for now the photo saves without the watermark).
- **v3.7.3 beta**: MFNR now merges 8 frames per shot (was 5), for less noise in low light. The module now patches each ROM's `camera.device-impl` by itself at boot (`dipatch` patcher), so WhatsApp, delivery apps and MFNR work on more phones without waiting for a new release.
- **v3.7.2 beta**: fixed the front camera and zoom above 2.9× freezing. Samsung's MFNR now only runs on the main rear camera.
- **v3.7.1 beta**: support for another `camera.device-impl` build (G781B vendor), so WhatsApp works on more phones. If the `device-impl` isn't compatible, the module falls back to the v3.6.1 CHI so the camera doesn't freeze.
- **v3.7 beta**: Samsung multi-frame processing (MFNR) for photos: each shot merges 8 frames (stock uses 5). Night mode now finishes the countdown and the photo comes out bright. GCam, Open Camera, WhatsApp, slow motion and panorama work as before.
- **v3.6.1 beta**: fixed black photos in WhatsApp (and other apps that change the fps range when taking a photo). With the 60 fps range advertised, WhatsApp switched from 7–30 to 7–60 for the shot; that reconfigured the whole camera and the photo was lost. Now `camera.device-impl.samsung.so` doesn't reconfigure on session parameter changes (the original behavior can be restored with `setprop persist.camport.reconf 1`). GCam and Open Camera keep 60 fps. In CHI, preview + JPEG now goes through the default path instead of ZSL.
- **v3.6 beta**: slow motion now records (120/240 fps): CamX with `disablePDAF=TRUE`, CHI's `ReturnFrameworkResult` fixed (it was dropping buffers) along with the skip pattern, and the app puts the preview only in the first request of each batch of 4 (like stock Android), so the preview keeps moving while recording without stalling CHI. Fixed the slow-motion timer, which stayed at 00. Panorama fixed: proper color copy (NV21 honoring the stride), 1440×1080 copy instead of 4000×3000, and in CHI the preview + YUV combination no longer goes through the ZSL/MFSR path, so it runs at 30 fps. Fixed the crash in apps that use the camera to take photos (e.g. delivery apps): some icons in Samsung's SPR format were replaced with PNGs. Removed `forceDualIFEOn` (4K60 works without it).
- **v3.5 beta**: our own Motion Photo with sound (Google Motion Photo format; Samsung's service does not work on Android 16). Zoom in Pro up to 10× (it used to stop at 2.9×). The telephoto no longer jumps to 9× when switching at 3×. Max zoom 30×. Videos now keep the right orientation (they were sideways).
- **v3.4.2 beta**: the front camera no longer crashes (Samsung beauty filters do not exist on AOSP and were replaced with empty versions: photos come out without the beauty effect). The app no longer freezes on launch after being closed at 3×: if the camera does not support the saved photo size, the closest one is picked.
- **v3.4.1 beta**: the telephoto (3×) no longer crashes or freezes the app: its resolutions were added and the app adapts photo sizes the camera does not support. In 4K video, 3× uses digital zoom on the main camera (the tele cannot do 4K), like stock.
- **v3.4 beta**: 0.5× zoom works (continuous zoom is disabled, since on AOSP it cannot go below 1.0, and the app switches to the ultrawide camera). Portrait no longer freezes (hidden Samsung cameras are redirected to camera 0 and single-camera portrait is used). Samsung JPEG libraries (Quram, `libsavscmn`, `libpadm`) and Arcsoft processing engines added; the app reads the engine list from the S20 FE `floating_feature.xml`.
- **v3.3 beta**: the thumbnail opens the latest photo/video (it used to look for Samsung's database, which does not exist on AOSP). Removed the CHI SkipPattern patch (not needed for 4K60 and it broke high-speed sessions). Slow-motion progress: the high-speed session now opens (the extra output is dropped and 240 fps is set from the start), but it still freezes when recording.
- **v3.2 beta**: 4K60 in third-party apps (Open Camera, GCam/LMC). CHI patches (default use case), `camera.qcom.so` with dual IFE, SBI disabled.
- **v3.1 beta**: all-in-one module; 4K60 in the Samsung app.

## Credits

- Base kernel: [AospKSU](https://github.com/doubledashdot/kernel_samsung_sm8250) (s-k-y.e / doubledashdot)
- App and libraries: Samsung (One UI)
- Port: **Claude & juankyman22**

Kernel changes are distributed under GPL-2.0, like the original kernel. This project is not affiliated with Samsung.
