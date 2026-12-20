# Galería Samsung + Remasterizar foto — Galaxy S20 FE (AOSP)

🇬🇧 **[English version](README.en.md)**

> ⚠️ **EN PRUEBAS (v0.2).** Probado en un S20 FE (SM-G781B) con Infinity X Android 17. Haz copia de seguridad antes de instalar.

Módulo **aparte** del de la cámara: la **Galería de Samsung** (port de [Ayra Hikari](https://github.com/AyraHikari/SamsungGalleryPort)) con **Remasterizar imagen** funcionando, gracias a `PhotoRemasterService` y `SumeNNService` de Samsung.

## Requisitos
- Galaxy S20 FE **Snapdragon** (SM-G781B / r8q), Android 13 o superior.
- KernelSU (con [meta-overlayfs](https://modules.kernelsu.org/module/meta-overlayfs) en KernelSU 3 o superior) o Magisk.
- No tener otra Galería de Samsung instalada, ni como app ni en otro módulo. El instalador lo comprueba.
- No necesita el módulo de la cámara, pero funcionan bien juntos.

## Instalación
1. Descarga `galeria_remaster_v0.2.zip` de [Releases](../../releases).
2. Instálalo desde el gestor de módulos y reinicia.
3. En la Galería, abre una foto → **Más opciones → Remasterizar imagen**.

## Qué funciona
- La Galería de Samsung con su base de datos propia.
- Remasterizar probado sin cierres: **muaré, ruido, reflejos, poca luz, desenfoque y ampliar resolución**. El muaré solo mejora a medias.
- **Guardar** el resultado, y abrir la cámara desde la Galería.

## Sin probar
- Quitar sombras, GIF, retoque de caras.
- Otras ROMs y otros teléfonos.

## Autoadaptador
- **Al instalar**: avisa si no es un r8q o si a la ROM le faltan librerías o funciones de `libui` que necesita Remasterizar. Si faltan, instala igual la Galería y deja Remasterizar apagado. Si ya hay otra Galería de Samsung, para la instalación.
- **Protección contra bootloop**: si el teléfono no termina de arrancar dos veces seguidas, el módulo se desactiva solo.
- **Mejoras que se cierran**: si una mejora (por ejemplo, quitar reflejos) cierra el servicio dos veces, se apaga sola y el resto sigue funcionando. Se recuerda entre reinicios y se vuelve a probar al cambiar de ROM o de versión del módulo. Solo detecta cierres, no cuelgues ni malos resultados.

## Reportar errores
KernelSU → Módulos → botón **Acción** del módulo. Se guarda `Download/informe_galeria_remaster.txt`: envíalo diciendo qué mejora usabas y qué pasó.

## Cómo funciona (resumen técnico)
- La Galería y su proveedor de medios van en `priv-app`, con las librerías al lado. `PhotoRemasterService` y `SumeNNService` van en `/system/app`, y los modelos en `/system/etc`.
- `libsume_mediabuffer_jni` usaba funciones de `GraphicBufferMapper` que cambiaron en Android 17: se pasaron a `AHardwareBuffer_lock/unlock`.
- Las clases `sume.*` se toman del framework en las dos apps, para que no choquen al serializarlas.
- El acceso a SNAP por HAL no está disponible en AOSP: SumeNN usa TFLite, y las mejoras de midas usan `libsnap_vndk` dentro del proceso.

## Créditos
- Apps y librerías: Samsung. Port de la Galería: **Ayra Hikari** ([SamsungGalleryPort](https://github.com/AyraHikari/SamsungGalleryPort)).
- Remasterizar en AOSP: **Claude & juankyman22**.
