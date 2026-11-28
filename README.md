# Cámara nativa Samsung (One UI) en AOSP — Galaxy S20 FE

> ⚠️ **BETA.** Funciona en el día a día, pero todavía hay modos sin terminar y puede haber errores. Haz copia de seguridad antes de instalar.

Port de la app de cámara de Samsung **One UI (SamsungCamera 13.1)** a una ROM AOSP (**crDroid, Android 16**) en el **Galaxy S20 FE Snapdragon (SM-G781B / r8q)**, usando el HAL de cámara original de Samsung que ya trae el vendor.

Incluye **grabación 4K a 60 fps**, que hasta ahora no funcionaba en ROMs AOSP para este equipo.

Por **Claude & juankyman22**.

---

## Descargas

En la carpeta **[descargas](descargas/)**:

| Archivo | Qué es | ¿Obligatorio? |
|---|---|---|
| `s20fe_camera_v3.1_full.zip` | Módulo KernelSU con todo (app, librerías, cameradata, ajustes 4K60) | Sí |
| `aospksu_r8q_camport_exp2.zip` | Kernel AospKSU con los cambios para 4K60 (se flashea por TWRP) | Solo para 4K60 |
| `aospksu_camport_patches.zip` | Código fuente de los cambios del kernel (GPL) | No |

## Requisitos

- Galaxy S20 FE **Snapdragon** (SM-G781B, r8q)
- ROM AOSP probada: **crDroid Android 16** (unofficial) con vendor de Samsung
- **KernelSU** + **meta-overlayfs**
- TWRP (solo si vas a instalar el kernel para 4K60)

## Instalación

1. **Copia de seguridad**: en TWRP → Backup → marca **Boot** y **DTBO**.
2. *(Para 4K60)* Flashea `aospksu_r8q_camport_exp2.zip` en TWRP → reinicia.
3. En KernelSU → Módulos → instala `s20fe_camera_v3.1_full.zip` → reinicia.
4. Abre la app **Cámara** (`com.sec.android.app.camera`).

Para volver atrás: desinstala el módulo y restaura Boot y DTBO desde TWRP.

## Estado

**Funciona**
- Foto (cámara trasera y frontal), guardado en galería
- Video hasta **4K 60 fps** (con el kernel camport), 4K30, FHD
- Modo Pro y Pro Video
- Zoom 0.5× / 1× / 3× hasta 10×, flash
- Night, Food, Hyperlapse
- Códec HEVC ("High efficiency video")

**Pendiente / conocido**
- Panorama (se ve mal), cámaras lentas, Single Take, Portrait Video
- Las fotos y videos no guardan ubicación
- Miniaturas de filtros vacías; Scene optimizer desactivado
- HDR10+: no soportado en el S20 FE (tampoco en stock)
- A 60 fps con poca luz se ve más oscuro: es normal (pasa igual en stock). *Auto FPS* baja a 30 fps en la oscuridad
- Al 60 fps con relojes al máximo, el consumo y la temperatura son algo mayores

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

## Créditos

- Kernel base: [AospKSU](https://github.com/doubledashdot/kernel_samsung_sm8250) (s-k-y.e / doubledashdot)
- App y librerías: Samsung (One UI)
- Port: **Claude & juankyman22**

Los cambios del kernel se distribuyen bajo GPL-2.0, igual que el kernel original. Este proyecto no está afiliado a Samsung.
