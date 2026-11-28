# Cámara nativa Samsung (One UI) en AOSP — Galaxy S20 FE

> ⚠️ **BETA.** Funciona en el día a día, pero todavía hay modos sin terminar y puede haber errores. Haz copia de seguridad antes de instalar.

Port de la app de cámara de Samsung **One UI (SamsungCamera 13.1)** a una ROM AOSP (**crDroid, Android 16**) en el **Galaxy S20 FE Snapdragon (SM-G781B / r8q)**, usando el HAL de cámara original de Samsung que ya trae el vendor.

Incluye **grabación 4K a 60 fps**, que hasta ahora no funcionaba en ROMs AOSP para este equipo, tanto en la app Samsung como en **apps de terceros** (Open Camera, GCam/LMC) desde la v3.2.

Por **Claude & juankyman22**.

---

## Descargas

En **[Releases](../../releases/latest)** (última: **v3.3 beta**):

| Archivo | Qué es | ¿Obligatorio? |
|---|---|---|
| `s20fe_camera_v3.3_full.zip` | Módulo KernelSU con todo (app, librerías, cameradata, ajustes 4K60) | Sí |
| `aospksu_r8q_camport_exp2.zip` | Kernel AospKSU con los cambios para 4K60 (se flashea por TWRP) | Solo para 4K60 |
| `aospksu_camport_patches.zip` | Código fuente de los cambios del kernel (GPL). **No se flashea**, es para desarrolladores | No |

## Requisitos

- Galaxy S20 FE **Snapdragon** (SM-G781B, r8q)
- ROM AOSP probada: **crDroid Android 16** (unofficial) con vendor de Samsung
- **KernelSU** + **meta-overlayfs**
- TWRP (solo si vas a instalar el kernel para 4K60)

## Instalación

1. **Copia de seguridad**: en TWRP → Backup → marca **Boot** y **DTBO**.
2. *(Para 4K60)* Flashea `aospksu_r8q_camport_exp2.zip` en TWRP → reinicia.
3. En KernelSU → Módulos → instala `s20fe_camera_v3.3_full.zip` → reinicia.
4. Abre la app **Cámara** (`com.sec.android.app.camera`).

Para volver atrás: desinstala el módulo y restaura Boot y DTBO desde TWRP.

## Estado

**Funciona**
- Foto (cámara trasera y frontal), guardado en galería
- Miniatura: abre la última foto o video en la galería que elijas (v3.3)
- Video hasta **4K 60 fps** (con el kernel camport), 4K30, FHD
- **4K60 en apps de terceros**: Open Camera y LMC 8.4 probados (v3.2)
- Pro, Pro Video, Night
- Zoom 0.5× / 1× / 3× hasta 10×, flash
- Códec HEVC ("High efficiency video")

**Funciona a medias**
- Single Take, Super Slow-mo, Hyperlapse, Portrait Video

**No funciona todavía**
- **Cámara lenta (Slow motion)**: la vista previa abre, pero al grabar la imagen se congela y el video queda fijo
- **Retrato (Portrait)**: se queda congelado
- Panorama (se ve mal), Food

**Otros pendientes**
- Las fotos y videos no guardan ubicación
- Miniaturas de filtros vacías; Scene optimizer desactivado
- Dos botones 1× en el selector de zoom
- HDR10+: no soportado en el S20 FE (tampoco en stock)
- A 60 fps con poca luz se ve más oscuro: es normal (pasa igual en stock). *Auto FPS* baja a 30 fps en la oscuridad
- Los relojes turbo del ISP solo se activan con la cámara abierta, pero ahora van al máximo en cualquier modo; se ajustará para que solo suban a 60 fps

### Reportar errores
Indica modo, cámara (trasera/frontal) y qué pasó, y adjunta:
```
logcat -d -b crash | grep -A10 "FATAL" | tail -12
```

## Cómo se hizo (resumen técnico)

1. **App**: APK de SamsungCamera parcheado con smali. Se sustituyeron las APIs `Sem*` de One UI que no existen en AOSP, la base de datos `secmedia` de Samsung (se usa MediaStore estándar), funciones nativas que dependían de campos internos de Android 13 (`Image_getLockedBuffer`), el bloque SEF de los JPEG, el posprocesado no disponible, y los eventos propios de MediaRecorder de Samsung.
2. **Salidas de cámara**: la app pide más salidas que las que el HAL acepta en AOSP; un filtro (`persist.camport.drop`) elige automáticamente cuáles descartar según el modo.
3. **4K60** (tres capas):
   - **Kernel**: el CSID se desbordaba (`IPP fifo over flow`) con el sensor 4032×3024@60. Se añadieron parámetros para forzar el reloj turbo de IFE/CSID/IPE.
   - **CamX**: `camxoverridesettings.txt` con `forceDualIFEOn=TRUE` para repartir la imagen entre los dos IFE.
   - **CHI (Samsung)**: al reconfigurar la sesión a 60 fps, CamX ya había cambiado el formato del video a UBWC NV12 y `IsMatchingFormat` lo rechazaba, dejando la sesión muerta. Un parche de 1 instrucción en `com.qti.chi.override.so` lo trata como formato genérico.
4. **4K60 en apps de terceros** (v3.2):
   - **CamX**: `maxNonHFRFPS=60` (el HAL anuncia el rango 60–60 sin tratarlo como cámara lenta) e `IFEDualClockThreshold=1`; en `camera.qcom.so` se parcheó `EvaluateDualIFEMode` (3 comparaciones) para que active dual IFE también fuera de la app Samsung.
   - **CHI**: las apps que piden video + JPEG caían en el usecase "Video With Liveshot, ZSL" (RAW ZSL), que se trababa a 60 fps; ahora usan el usecase por defecto, el mismo que la app Samsung. También se fija SkipPattern=1.
   - **SBI**: el bloque SBI de Samsung (entre sensor e ISP) solo se configura a 60 fps para la app Samsung; con otras apps descartaba un frame de cada dos (`TASK2_FRAME_DROP`). El módulo pone `service.camera.sbi.en=0` (se puede reactivar con `setprop persist.camport.sbi 1`).

## Historial

- **v3.3 beta**: la miniatura abre la última foto/video (antes buscaba la base de datos de Samsung, que no existe en AOSP). Quitado el parche SkipPattern de CHI (no hacía falta para 4K60 y rompía la alta velocidad). Avances en cámara lenta: la sesión de alta velocidad ya abre (se descarta la salida extra y se fija 240 fps desde el inicio), aunque al grabar aún se congela.
- **v3.2 beta**: 4K60 en apps de terceros (Open Camera, GCam/LMC). Parches CHI (usecase por defecto, SkipPattern), `camera.qcom.so` con dual IFE, SBI desactivado.
- **v3.1 beta**: módulo todo en uno; 4K60 en la app Samsung.

## Créditos

- Kernel base: [AospKSU](https://github.com/doubledashdot/kernel_samsung_sm8250) (s-k-y.e / doubledashdot)
- App y librerías: Samsung (One UI)
- Port: **Claude & juankyman22**

Los cambios del kernel se distribuyen bajo GPL-2.0, igual que el kernel original. Este proyecto no está afiliado a Samsung.
