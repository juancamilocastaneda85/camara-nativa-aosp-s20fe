# Cámara nativa Samsung (One UI) en AOSP — Galaxy S20 FE

🇬🇧 **[English version](README.en.md)**

> ⚠️ **BETA.** Funciona en el día a día, pero todavía hay modos sin terminar y puede haber errores. Haz copia de seguridad antes de instalar.

Port de la app de cámara de Samsung **One UI (SamsungCamera 13.1)** a ROMs AOSP (**crDroid Android 16** e **Infinity X Android 17**) en el **Galaxy S20 FE Snapdragon (SM-G781B / r8q)**, usando el HAL de cámara original de Samsung que ya trae el vendor.

Incluye **grabación 4K a 60 fps**, que hasta ahora no funcionaba en ROMs AOSP para este equipo, tanto en la app Samsung como en **apps de terceros** (Open Camera, GCam/LMC) desde la v3.2.

Por **Claude & juankyman22**.

---

## Descargas

En **[Releases](../../releases/latest)** (última: **v3.8.13 beta**):

| Archivo | Qué es | ¿Obligatorio? |
|---|---|---|
| `s20fe_camera_v3.8.13_full.zip` | Módulo KernelSU con todo (app, librerías, cameradata, ajustes 4K60) | Sí |
| `aospksu_r8q_camport_exp4.zip` | Kernel AospKSU (base del 6-dic) con los cambios para 4K60 y el reloj del ISP ajustado para gastar menos (se flashea por TWRP) | Solo para 4K60 |
| `aospksu_camport_exp4_patches.zip` | Código fuente de los cambios del kernel (GPL), también en [`kernel-patches/`](kernel-patches). **No se flashea**, es para desarrolladores | No |

## Módulos extra (aparte, en pruebas)

| Módulo | Qué es |
|---|---|
| [Expert RAW](extras/expert-raw/README.md) | Samsung Expert RAW con DNG de 16 bits en las tres cámaras traseras. Necesita este módulo de cámara (v3.8.10+). |
| [Galería + Remasterizar foto](extras/galeria-remaster/README.md) | Galería de Samsung (port de Ayra Hikari) con Remasterizar imagen funcionando. |

## Requisitos

- Galaxy S20 FE **Snapdragon** (SM-G781B, r8q)
- ROMs AOSP probadas: **crDroid Android 16** (unofficial), **Infinity X Android 17** y **PixelOS Android 17**, con vendor de Samsung
- Si la app se cierra nada más abrirla (o sale sin icono y con 0 bytes): en KernelSU → Superuser → perfil de **com.sec.android.app.camera** → desactiva **"Umount modules"**
- **KernelSU** + el metamódulo **[meta-overlayfs](https://modules.kernelsu.org/module/meta-overlayfs)** ([GitHub](https://github.com/KernelSU-Modules-Repo/meta-overlayfs)).
  - Tiene que ser **meta-overlayfs**: con otros metamódulos (`magic_mount_rs`, meta-hybrid, mountify, etc.) la cámara no abre o se cierra, porque no pueden crear la carpeta nueva `/system/cameradata`. En el log sale `Feature file is not valid`.
  - KernelSU solo permite un metamódulo: si tienes otro, desinstálalo primero y reinicia.
  - Instala meta-overlayfs **antes** que el módulo de la cámara; si lo instalas después, reinstala el módulo.
- TWRP (solo si vas a instalar el kernel para 4K60)

## Instalación

1. Instala **meta-overlayfs** en KernelSU (quitando cualquier otro metamódulo) → reinicia.
2. **Copia de seguridad**: en TWRP → Backup → marca **Boot** y **DTBO**.
3. *(Para 4K60)* Flashea `aospksu_r8q_camport_exp4.zip` en TWRP → reinicia.
4. En KernelSU → Módulos → instala `s20fe_camera_v3.8.13_full.zip` → reinicia.
5. Abre la app **Cámara** (`com.sec.android.app.camera`).

Para volver atrás: desinstala el módulo y restaura Boot y DTBO desde TWRP.

## Estado

**Funciona**
- Foto (cámara trasera y frontal), guardado en galería
- Miniatura: abre la última foto o video en la galería que elijas
- Video hasta **4K 60 fps** (con el kernel camport), 4K30, FHD
- **4K60 en apps de terceros**: Open Camera y LMC 8.4 probados
- Pro, Pro Video, Night
- Zoom **0.5× / 1× / 3×** hasta **30×**; en Pro hasta 10×, flash
- **Cambio de lente suave como en stock** (v3.8.6): de 1× a 30× pasa de la principal al tele sin el segundo y medio borroso de antes (cámara lógica de Samsung con el SAT de ArcSoft). Con el **minimapa** y el bloqueo de zoom (la mano) a partir de 20×
- **Superresolución de Samsung** (v3.8.6): de 1× a 30× la app recibe hasta 20 capturas a resolución completa y las fusiona con la superresolución de ArcSoft, como en stock; a 30× el texto se lee limpio
- **Negros y blancos como el stock** (v3.8.7): el tuning del vendor G780G deja los negros grises; al guardar se ajustan para que la foto tenga el mismo contraste que en stock
- **Noche en modo Foto como el stock** (v3.8.7): 4 capturas fusionadas con el LLHDR de ArcSoft en modo ZSL, igual que One UI; en nuestras pruebas, más nítida y con menos ruido que stock
- **Sonido del obturador y miniatura al instante** (v3.8.7)
- **Foto en movimiento** (Motion Photo) con sonido, trasera y frontal, con cualquier zoom: se reproduce en Google Fotos
- Cámara frontal (sin efecto de belleza)
- Códec HEVC ("High efficiency video")
- **Cámara lenta** (Slow motion) a 120 y 240 fps, con vista previa y contador mientras graba
- **Panorama** a 30 fps
- **Procesado multi-frame de Samsung (MFNR)** en fotos: el HAL decide cuántos frames fusiona según la luz, igual que en stock (antes se forzaban 8; así las fotos con poca luz salen bastante más nítidas)
- **Marca de agua** en modo Foto y Pro
- **Modo Pro**: la foto ya no sale corrupta ni cierra la app
- **Aviso de lente sucia** de Samsung
- **Modo Noche con IA de Samsung**: fusiona 14 capturas RAW con las redes neuronales de Samsung (en la GPU) en unos 5–6 s; foto limpia y nítida. Se puede abrir desde la luna del optimizador de escenas
- **Fotos de noche en modo Foto más limpias**: el HAL fusiona 7 cuadros con OIS
- Video 4K con colores correctos (antes salía saturado en la galería y otros reproductores)
- Zoom mientras grabas: ya no vuelve a 1× al pasar de 3×
- **Súper estable** (gran angular con estabilización fuerte) y **Estabilización de video (VDIS)** de Samsung, con el video guardado limpio
- Las fotos guardan la ubicación
- **HDR y procesado de Samsung en la app**: con la cámara principal (1×), a contraluz o con poca luz la app recibe 4 capturas sin comprimir y las fusiona con el HDR de ArcSoft, como en stock; después aplica el tono local de Samsung (LocalTM)
- **Optimizador de escenas**: reconoce la escena (comida, plantas, cielo, personas…) con la red neuronal de Samsung en el DSP y ajusta la foto. Como en stock con esta versión de la app, solo muestra botón para la escena de noche; el resto se aplica sin aviso
- Teleobjetivo (3×) guardado a **12 MP** como en stock (el sensor es de 8 MP; la app lo amplía igual que stock)
- **Calidad JPEG como stock (~96)**: antes el HAL comprimía a 85 y las fotos del tele perdían detalle
- **Sugerencias de toma** (guía de composición): te indica hacia dónde mover el teléfono para encuadrar mejor
- **Minimapa del zoom** (arriba a la derecha) a partir de 20×
- La miniatura muestra la última foto al abrir la cámara y se actualiza al hacer fotos
- **Cambio automático de lente** como en stock: a 3× o más, con poca luz o muy cerca usa la cámara principal en lugar del tele, y vuelve sola al tele cuando mejora la luz (el zoom se mantiene). **Se puede apagar** (v3.8.10): Ajustes de la cámara → al final, **"Cambio automático de lente"**; apagado, a 3× o más se queda en el tele
- **Foto 1:1 y Full**, y el **minimapa en 16:9 y Full** (v3.8.10)
- **0.5× en Video** a cualquier resolución, sin cierres (v3.8.10)
- **Video HDR10+** (v3.8.13): 4K a 30 fps con la cámara trasera (Ajustes de la cámara → Opciones avanzadas de video → **"HDR10+ videos"**). Graba en HDR10 (10 bits, BT.2020, PQ) y al terminar la app mide cada cuadro y añade los metadatos dinámicos HDR10+ (SMPTE ST 2094-40), sin recomprimir. Stock no lo ofrece. Es HDR10+ en lo técnico, sin certificación ni logo oficial
- **Grabación más fluida** (v3.8.13): mientras grabas, el módulo da más prioridad de CPU al servicio de cámara (necesita un kernel con schedtune; si no, no hace nada). En 4K30 HDR los cuadros perdidos bajan de hasta un 21 % a casi 0
- **Selfie gran angular** (v3.8.13): el botón de ángulo ancho de la cámara frontal ya no cierra la app y la foto se guarda; los **Efectos** (filtros, cara, tono) tampoco la cierran
- **PixelOS / Android 17 (CP4A)** (v3.8.12): vista previa de Foto sin parpadeo negro, el menú de resolución de video ya no se congela, la cámara lenta guarda sin cerrarse, cambio de lente suave también con el proveedor de cámara de PixelOS
- **0.5× en Foto sin cierres en teléfonos sin cámara lógica 20** (v3.8.11): en esos teléfonos la cámara se cerraba al volver de 0.5× a 1× o 3×
- **Escáner de documentos** (v3.8.9): detecta el documento, lo recorta y quita sombras
- **Sin tinte morado en los negros a 60 fps o más** con poca luz (v3.8.9)
- **4K 30/60 fps con la cámara frontal**
- Al pulsar 3× el tele ya se ve a 3× (antes parecía 10× hasta mover el zoom)
- **Modo Comida** (también en Android 17) y los **filtros** de la cámara
- **Hyperlapse**: el video sale acelerado y los contadores funcionan
- Por encima de 10× usa siempre el teleobjetivo
- **Fotos más nítidas** con la principal (1×): sin contraluz usan el procesado multi-frame (MFNR) del HAL, también de noche; con contraluz, el HDR de la app
- **Zoom alto (10×–30×) con varios cuadros**: al disparar con el tele se juntan 8 cuadros alineados, con mucho menos ruido (sujeta el teléfono quieto ~1 s)
- **UHD (4K) 120 fps en Pro Video** (botón "UHD 120"), algo que en Samsung solo tienen los S24 Ultra en adelante. Se calienta: para clips cortos
- **FHD 120 fps en Pro Video**
- **Teleobjetivo en Pro foto** (botón T), como en otros Galaxy

**Funciona a medias**
- **0.5× en modo Foto** (v3.8.7): ya hace fotos, pero cambia de cámara como antes (corte breve) en vez de ir suave, porque el CHI de este vendor no permite fotos del gran angular dentro de la cámara lógica. Detalle visual: tras bajar a 0.5× el botón puede marcar "1" aunque estés en 0.5×; se corrige al tocar 1× o pasar al tele
- **Retrato (en pruebas)**: abre y toma la foto con una sola cámara, pero todavía **sin desenfoque**: el motor de desenfoque de Samsung necesita librerías que faltan (`libOpenCv.camera.samsung.so`) y está desactivado. El retrato de dos cámaras de Samsung usa una cámara combinada (ID 23) que AOSP no expone
- Single Take, Portrait Video
- Hyperlapse con el modo noche activado: graba a unos 5 fps y se ve a saltos
- **Súper cámara lenta**: abre pero no termina de grabar (el vendor del G780G no trae la interpolación de Samsung)
- **Belleza de la cara** en la frontal (suavizado, rostro, ojos): el tono sí se aplica, el resto todavía no

**Otros pendientes**
- Miniaturas de filtros vacías
- El optimizador de escenas sale en gris si está activada la foto en movimiento (igual que en stock)
- En stock se ve la foto "suavizarse" al abrirla (primero guarda una foto rápida y luego la procesada); aquí se guarda directamente la procesada, por eso no se ve la transición
- Tinte verdoso leve al **empezar a grabar** video (también en Open Camera); en estudio
- HDR10+ sin probar en FHD 30, Pro Video, 0.5×/3×, clips de varios minutos y en una tele HDR10+ real
- Corrección de forma de la cara en el selfie gran angular: desactivada (con ella la foto salía con una banda verde arriba)
- Teleobjetivo con un velo lechoso en zonas oscuras cuando hay luz fuerte cerca (desde 3×; también en GCam, no es del port)
- FHD 120 y UHD 120 solo en Pro Video: el modo Video normal no admite sesiones de alta velocidad

### Reportar errores
Desde la v3.7.7 el módulo genera un informe completo:
1. Abre la cámara y repite lo que falla (una foto, un video…).
2. En KernelSU (o Magisk 28+) → Módulos → pulsa el botón **Acción** del módulo. Si tu gestor no tiene ese botón:
   ```
   su -c sh /data/adb/modules/s20fe_samsung_camera/action.sh
   ```
3. Envía el archivo `camport_informe_<fecha>.txt` que aparece en **Descargas**, indicando tu ROM, el modo, la cámara (trasera/frontal) y qué pasó.

El informe incluye la ROM, el vendor, qué partes del módulo se aplicaron (`estado.log`), las versiones de las librerías de cámara y los errores. Con eso se puede añadir soporte para más ROMs y vendors.

## Cómo se hizo (resumen técnico)

1. **App**: APK de SamsungCamera parcheado con smali. Se sustituyeron las APIs `Sem*` de One UI que no existen en AOSP, la base de datos `secmedia` de Samsung (se usa MediaStore estándar), funciones nativas que dependían de campos internos de Android 13 (`Image_getLockedBuffer`), el bloque SEF de los JPEG, el posprocesado no disponible, y los eventos propios de MediaRecorder de Samsung.
2. **Salidas de cámara**: la app pide más salidas que las que el HAL acepta en AOSP; un filtro (`persist.camport.drop`) elige automáticamente cuáles descartar según el modo.
3. **4K60** (tres capas):
   - **Kernel**: el CSID se desbordaba (`IPP fifo over flow`) con el sensor 4032×3024@60. Se añadieron parámetros para forzar el reloj turbo de IFE/CSID/IPE. Desde el kernel exp4 hay un modo automático que gasta menos (ver punto 13).
   - **CamX**: `camxoverridesettings.txt` con `forceDualIFEOn=TRUE` para repartir la imagen entre los dos IFE.
   - **CHI (Samsung)**: al reconfigurar la sesión a 60 fps, CamX ya había cambiado el formato del video a UBWC NV12 y `IsMatchingFormat` lo rechazaba, dejando la sesión muerta. Un parche de 1 instrucción en `com.qti.chi.override.so` lo trata como formato genérico.
4. **4K60 en apps de terceros** (v3.2):
   - **CamX**: `maxNonHFRFPS=60` (el HAL anuncia el rango 60–60 sin tratarlo como cámara lenta) e `IFEDualClockThreshold=1`; en `camera.qcom.so` se parcheó `EvaluateDualIFEMode` (3 comparaciones) para que active dual IFE también fuera de la app Samsung.
   - **CHI**: las apps que piden video + JPEG caían en el usecase "Video With Liveshot, ZSL" (RAW ZSL), que se trababa a 60 fps; ahora usan el usecase por defecto, el mismo que la app Samsung.
   - **SBI**: el bloque SBI de Samsung (entre sensor e ISP) solo se configura a 60 fps para la app Samsung; con otras apps descartaba un frame de cada dos (`TASK2_FRAME_DROP`). El módulo pone `service.camera.sbi.en=0` (se puede reactivar con `setprop persist.camport.sbi 1`).
5. **Procesado y funciones de Samsung** (v3.4):
   - La app lee la lista de motores de cámara del `floating_feature.xml` del S20 FE (`SEC_FLOATING_FEATURE_CAMERA_CONFIG_VENDOR_LIB_INFO`), así usa los nodos reales de Arcsoft/Samsung en vez de los vacíos. La lista se puede ampliar con `persist.camport.libinfo`.
   - Librerías JPEG de Samsung añadidas en `/system` (Quram, `libsavscmn`, `libpadm`), porque la app no puede cargar las copias de `/vendor`.
   - Las cámaras ocultas de Samsung (por ejemplo la 23 del retrato doble) se redirigen a la cámara 0.
6. **Post-procesado de Samsung en el HAL** (v3.7):
   - En stock, la app manda al HAL un texto de parámetros (`samsungcamera=true;shootingmode=...`) con una función de Samsung que no existe en AOSP. Sin eso el HAL trataba la app como de terceros y la foto chocaba al reservar el ISP (`CSLAcquireHardware`).
   - La app ahora pasa esos valores como parámetros de sesión, y en CHI se añadieron a la lista de claves de sesión (si no, Android los descarta). Cuando llega `shootingMode`, CHI marca la app como cámara de Samsung.
   - Con eso las fotos van por el usecase de Samsung y su grafo `SingleCameraMFNRGraph` (frames del buffer ZSL; desde la v3.7.5 el número lo decide el HAL, como en stock). En `camera.device-impl.samsung.so` se rellena el tipo de cada stream (vista previa, foto, miniatura) que el usecase necesita.
   - Si hay grabación de video, o no es la cámara trasera principal, la app de Samsung sigue por la ruta normal. Las demás apps no cambian.
7. **Arreglos de la v3.7.5**:
   - **GCam con RAW**: si una sesión pide un stream RAW, CHI la manda siempre por la ruta normal (antes caía en el usecase de Samsung, que no llena el RAW, y GCam se congelaba a 1×).
   - **Colores del video 4K**: Android marca por defecto como BT.2020 el video por encima de 1080p aunque sea SDR de 8 bits, y los reproductores lo saturan. Al terminar de grabar, la app corrige en el `.mp4` la marca de color a BT.709.
   - **Modo Pro**: la app recibía solo la luminancia (plano Y) de la foto sin comprimir; ahora recibe la imagen YUV completa, y el redimensionado de Samsung (Quram) ya no lee fuera del búfer.
   - **Marca de agua**: el empaquetado de datos extra de Samsung (SEF) y la copia "no destructiva" dependen de servicios que AOSP no tiene (`secmedia`, `/data/sec`) y dejaban la foto en 0 bytes; se omiten o se redirigen a la carpeta de la app. En modo Foto, con la marca activa, la app pide la foto sin comprimir para poder dibujarla.
   - **Aviso de lente sucia**: se añaden las librerías `libIDDQD` del vendor stock que faltaban en la ROM.
8. **Estabilización de Samsung (v3.7.6)**:
   - El video de la app de Samsung vuelve a ir por su usecase de VDIS (17). El **Súper estable** usa el gran angular (cámara 2): CHI lo deja pasar por esa ruta solo cuando la app pide ese modo (`swSuper`), así la frontal y el zoom alto no cambian.
   - El VDIS de Samsung escribe la imagen sin comprimir, pero el códec de AOSP (`c2.qti`) pedía búferes comprimidos UBWC y el video salía como ruido de colores. Al arrancar, el módulo parchea el `libqcodec2_v4l2codec.so` **de tu propia ROM** (parcheador `c2patch`) para que no pida UBWC en la entrada del encoder (`ConsumerUsage::REQUEST_UBWC` = 0). Si en alguna ROM no se puede, la estabilización de Samsung se desactiva sola y el video sigue como en la v3.7.5. Se puede desactivar a mano con `setprop persist.camport.noubwc 0`.
9. **HDR, escenas y foto en movimiento (v3.7.7)**:
   - **HDR por la app**: en stock, a contraluz la app pide al HAL 4 capturas sin comprimir y las fusiona ella (ArcSoft LowLightHDR → LocalTM de Samsung → JPEG). En el port se activó ese camino (`PROCESSING_POST`) para la cámara trasera principal. Pedir a la vez el JPEG rápido y las capturas sin comprimir hacía caer el CHI de este vendor, así que se pide solo lo sin comprimir y se ajustaron los contadores de la app que esperaban el JPEG (si no, la miniatura no abría). Las librerías `libLocalTM` del vendor G780G van dentro de la app.
   - Guardado: la base de datos `secmedia`, la carpeta `/data/sec` y el empaquetado SEF de Samsung no existen en AOSP; se redirigen o se omiten para que la foto procesada se guarde completa.
   - **Teleobjetivo a 8 MP**: la lista de tamaños de foto de Samsung para la cámara del zoom venía vacía de tamaños grandes; se completa con los tamaños estándar que anuncia el HAL.
   - **Optimizador de escenas**: usa el clasificador de Samsung (SNPE en el DSP). Desde Android 12 una app solo puede cargar `libcdsprpc.so` del vendor si la declara en su manifiesto, y la cámara de Samsung no lo hace, así que fallaba con el error 908 de SNPE. Ahora la app lleva su propia copia (`libcdsprpc_system`), el instalador copia las librerías SNPE del vendor de cada teléfono a la carpeta de la app y los modelos (`/vendor/etc/saiv`) se montan al arrancar (`setprop persist.camport.saiv 0` lo desactiva). Se quitó `libDLInterface_aidl`, que buscaba un servicio de Samsung (SNAP) que AOSP no tiene.
   - **Foto en movimiento con cualquier zoom**: con la cámara principal la foto se guarda por la ruta nueva de Samsung, que pedía el clip al servicio de Samsung (no existe); ahora siempre usa el compositor propio.
   - **Informe**: el módulo escribe `estado.log` al arrancar y el botón Acción genera un informe para enviar.
10. **Calidad y extras (v3.7.8)**:
   - **Calidad JPEG**: la app de Samsung no fija la calidad del JPEG y el HAL de la ROM usaba 85; ahora la app pide 96 en todas sus peticiones (`setprop persist.camport.jpegq 90` para otro valor).
   - **Tele a 12 MP**: igual que stock, la foto de 8 MP del tele se amplía a 4032×3024 al guardarla, conservando el EXIF (`setprop persist.camport.upscale 0` para dejar 8 MP).
   - **Sugerencias de toma**: usan Polarr + el servicio SNAP de Samsung, que AOSP no tiene. Las librerías de Polarr (del G781B) se cambiaron para usar directamente `libsnap_vndk` (como el optimizador de escenas), corren en CPU (en GPU fallaba OpenCL) y sus modelos van en `/vendor/etc/saiv`. La detección de caras que usan necesita `libbeautyshot` y `libface_landmark` del G781B, incluidas.
   - **Minimapa del zoom**: solo se activa en el teleobjetivo; en la principal chocaba con el HDR.
   - **Miniatura**: la app buscaba la última foto en la base de datos de Samsung (`secmedia`), que no existe en AOSP; ahora usa MediaStore.
11. **Lentes y zoom (v3.7.9)**:
   - **Cambio automático de lente**: en stock lo hace el HAL de Samsung (cámara lógica con Unihal); en AOSP la app abre el tele como cámara aparte, así que lo decide la app con el ISO, el enfoque y la distancia de cada cuadro. Principal → tele solo si ISO < 800 y a más de 40 cm; tele → principal si el ISO del tele llega a 1000 o no logra enfocar de cerca durante 1,5 s; vuelve al tele tras 2 s de buena luz. Al cambiar abre la cámara a 3× y sube el zoom poco a poco (abrir la principal directamente a 6× tumba el HAL de Qualcomm). Ajustes: `persist.camport.autolens 0` (desactivar), `.iso`, `.isot`, `.cm`.
   - **Zoom del tele**: el recorte inicial del tele usaba el zoom total (3× sobre un tele que ya es 3×); ahora se divide entre 3.
   - **4K en la frontal**: el sensor (IMX616) da 3264×1836 a 60 fps y el 4K sale ampliando, como en stock, pero `camera.qcom.so` rechazaba tamaños mayores que los anunciados para la frontal (`CheckValidStreamConfig`); se quitó esa comprobación. En otras ROM AOSP del S20 FE el módulo lo aplica solo al arrancar: `bin/qcpatch` busca esas instrucciones en el `camera.qcom.so` de cada vendor (resultado en `qcpatch.log`; `setprop persist.camport.fr4k 0` lo desactiva).
   - **Foto con el tele y marca de agua**: con marca de agua la app pedía la foto sin comprimir, y el tele no tiene esa salida, así que no se guardaba nada; en el tele se pide JPEG (sin marca de agua).

12. **Android 17 (v3.8.0 / v3.8.1)**:
   - **Modo Comida y filtros**: `libsecimaging_pdk` (de Android 13) necesita `libheifcapture.so`, que no existe en AOSP, y un constructor de `MediaPlayer` que cambió en Android 14. El módulo lleva un `libheifcapture.so` propio que da lo que falta y se adapta solo a cada versión. En Android 17 el objeto `SurfaceTexture` pasó a ser `LegacySurfaceTexture` y `GraphicBuffer` creció: la librería se parchea para llamar a la clase correcta y reservar más memoria (antes se congelaba o se cerraba al tomar la foto).
   - **Tono local (LocalTM)**: al terminar cada foto cerraba dos descriptores que nunca llegó a abrir (en Android 17 no hay `/dev/ion`); Android 17 lo trata como error fatal y cerraba la app. Ahora solo los cierra si son válidos (en Android 12–16 no cambia nada).
   - **Hyperlapse**: el HAL deja pasar unos 2 cuadros por segundo con su hora real; en stock la grabadora de Samsung los re-sella y en AOSP no, así que el video salía a velocidad normal a saltos. Ahora la app reescribe los tiempos del mp4 al terminar (`setprop persist.camport.hyperlapse 0` lo desactiva).

13. **Calidad de foto, zoom y kernel (v3.8.2)**:
   - **MFNR de Samsung en más fotos**: el HDR de la app (`PROCESSING_POST`) recibía **un solo cuadro** cuando la escena no tenía contraluz, y la foto salía blanda (sobre todo de interior y de noche). Ahora, si el HAL no propone HDR, la foto va por el MFNR del HAL (varios cuadros); a contraluz sigue el HDR de la app. `setprop persist.camport.mfnr 0` vuelve al comportamiento anterior.
   - **Zoom alto con varios cuadros**: con el tele el HAL no hace MFNR. Al disparar a 10× o más, la app copia 8 cuadros de la vista previa (`PixelCopy`), y una librería nativa propia (`libcamport_tmf.so`) los alinea, descarta los movidos, los promedia con peso según la mediana (sin fantasmas ni puntos), enfoca un poco, toma el brillo de la foto del HAL y la amplía a 12 MP con su EXIF. Ajustes: `persist.camport.tmf 0` (desactivar), `persist.camport.tmf.zoom` (desde qué zoom; 10000 = 10×).
   - **FHD 120 en Pro Video y tele en Pro foto**: se añaden al `camera-feature.xml` las entradas `BACK_CAMCORDER_RESOLUTION_FEATURE_MAP_1920X1080_120FPS` y `SUPPORT_BACK_TELE_PRO` (la app ya tenía el código, faltaba activarlo).
   - **Cámara lenta a velocidad real** (opcional): `setprop persist.camport.hfr 120` (o `240`) hace que el modo Cámara lenta grabe un video normal a 120/240 fps.
   - **Kernel exp4**: los parámetros `cam_*_force_turbo` tienen un modo `2` (automático) que el módulo activa. CamX pide siempre el reloj mínimo del IFE (350 MHz), incluso cuando no da abasto, así que en modo 2 el IFE va a un piso de 475 MHz (`cam_ife_floor`) y, si el CSID se desborda, sube a turbo (720 MHz) hasta cerrar la cámara. Antes iba siempre a 720 MHz. Instrucciones en [`kernel-patches/README.txt`](kernel-patches/README.txt).

14. **UHD 120 fps (v3.8.3)**: el Snapdragon 865 y el sensor principal (IMX555, modo 4032×2268 a 120 fps, el mismo que usa FHD 120) pueden grabar 4K a 120, pero ninguna capa lo ofrecía:
   - **HAL (`camera.qcom.so`)**: la tabla de configuraciones de alta velocidad no tenía 4K a 120; se cambiaron dos entradas sin uso (1920×824) por 3840×2160 (30–120 y 120–120). Además, un filtro que comprueba los modos del sensor la descartaba; se le añadió una excepción para 3840 de ancho. Se dejó de anunciar 720p a 240 fps para que la lista siga con 8 entradas. Solo para el vendor G780G conocido (`51e295b4`); en otros vendors se queda como antes.
   - **App**: no tenía resolución 4K 120. Se reasignó la interna "21:9 FHD 120" a 3840×2160 con 120 Mbps y se colocó en la ranura de **8K 30** del menú de Pro Video (el S20 FE no graba 8K), con su texto ("UHD 120 fps") y un icono propio hecho con las piezas de los de UHD 60 y FHD 120.
   - **`camera-feature.xml`**: nueva entrada para esa resolución, solo en Pro Video y con vista previa también en 4K (la sesión de alta velocidad exige que todas las salidas tengan el mismo tamaño).
   - Resultado medido: ~118–119 cuadros por segundo reales al codificador HEVC, 120–140 Mbps. Los primeros ~5 s van a 60–70 mientras se estabiliza.

15. **120 fps estable y autoadaptable (v3.8.4)**:
   - **FHD/UHD 120 a 30 fps o congelado**: un ajuste heredado del port fijaba el rango de fps de *toda* sesión de alta velocidad en 240 (pensado para Cámara lenta). Con eso el HAL elegía el modo de 240 y la grabación a 120 se atascaba en unos 4 cuadros por segundo. Solo funcionaba si una prop antigua estaba en 120, y cualquier borrado de datos la perdía. Ahora la app decide según el modo: Pro FHD/UHD 120 → 120; Cámara lenta → 240. Ya no depende de ninguna prop ni de la ROM.
   - **UHD 120 en otros vendors**: `bin/qcpatch` (v2) aplica solo, por firmas, los cambios de `camera.qcom.so`: la tabla de alta velocidad (1920×824 → 3840×2160) y la excepción del filtro de modos del sensor. Cada cambio se aplica solo si su firma aparece exactamente una vez; si no, ese parche no se aplica y el módulo quita el botón UHD 120 para que la app no se congele. Resultado en `qcpatch.log` (`FR4K=` / `UHD120=`).

16. **Modo Noche con IA y noche en modo Foto (v3.8.5)**:
   - **Modo Noche**: la app pide 14 capturas RAW y las procesa con la cadena de Samsung (MFP30 para fusionar + SwIsp para quitar ruido). Faltaban varias piezas: (1) las librerías buscaban el servicio de IA de Samsung (SNAP), que AOSP no tiene → ahora usan el motor directo (`libsnap_vndk`); (2) el motor no encontraba OpenCL (la GPU) desde la app → se carga por el espacio de nombres `sphal`, como hace el tono local de Samsung; (3) faltaban los modelos (`B2BSFNet` y SwIsp, del firmware G781B) y la ruta apuntaba a una carpeta que no existe en AOSP; (4) la captura nunca se daba por terminada porque el HAL no manda la señal del obturador en este modo → la app la da al recibir los 14 cuadros. Resultado: ~5–6 s y foto limpia.
   - **Noche en modo Foto**: el HAL decide de noche un "LLHDR" de 4 capturas, pero el CHI de este vendor no lo completa (cuadros sueltos, ArcSoft no los fusiona, o se cae). Ahora, en ese caso, la foto va por el MFNR del HAL con OIS (7 cuadros), que sale mucho más limpia. A contraluz de día sigue el HDR de la app. `setprop persist.camport.nightsingle 0` vuelve a lo anterior.
   - **120 fps sin congelarse**: el HAL de este vendor se atasca si se le cambia cualquier ajuste en plena grabación de alta velocidad (tocar para enfocar, EV, zoom). Mientras graba a 120/240 la app ya no manda esos cambios (antes de grabar sí funcionan). `setprop persist.camport.hsapply 1` vuelve a lo anterior.

17. **Cambio de lente suave y superresolución (v3.8.6)**:
   - **Cámara lógica**: el CHI tiene cámaras combinadas ocultas (principal + gran angular + tele con el SAT de ArcSoft, como en stock), pero el proveedor de la ROM solo expone las cámaras sueltas. El módulo monta un proveedor parcheado que también expone la **cámara 20**, añade el zoom translator de ArcSoft que faltaba (`libthirdparty_zoomtranslator_imp.so`) y activa `SUPPORT_SEAMLESS_ZOOM` en `camera-feature.xml`. La app usa entonces la cámara 20 en modo Foto, y la Pro, el video a 60 fps y la frontal siguen con sus cámaras de siempre. Si el proveedor de tu ROM no es el conocido, el módulo deja todo como en la v3.8.5.
   - **Ajustes en la app**: un parche antiguo del port convertía la cámara 20 en la 0 (cuando no existía); la sesión va a 15–30 fps, porque con 7–60 el sensor arranca en el modo de 60 fps y el SAT no entrega imagen; con la cámara 20 solo se quita la miniatura, porque su búfer llega más pequeño y cerraba la app.
   - **Minimapa**: el parche del `device-impl` marcaba el stream pequeño (352×288) como miniatura y el CHI no lo llenaba (se congelaba a 20×). Ahora va como "vista previa secundaria" (también en `bin/dipatch` para otras ROMs).
   - **Superresolución**: con la cámara 20 y zoom de 1× o más, la foto va por el procesado de la app (como stock): hasta 20 YUV de 4032×3024 → `ArcSRNode` (ArcSoft SR) → tono local de Samsung → JPEG. `setprop persist.camport.proc20 0` vuelve a la foto directa del HAL (con la fusión multicuadro propia del port a partir de 10×).
   - **Límite**: la foto del gran angular dentro de la cámara lógica falla en el CHI (`something wrong in LPM`; saltando esa comprobación, las pipelines cancelan la petición). `setprop persist.camport.seamless 0` desactiva todo lo de este punto.

18. **Calidad como stock y arreglos (v3.8.7)**:
   - **Negros/blancos**: midiendo fotos de la misma escena, el ISP del vendor G780G deja el negro en ~14 (stock ~4) y los blancos más bajos. Al guardar cada JPEG se mide la luminancia en una muestra pequeña y se estiran negros y blancos con una matriz de color (límite 1,12×), conservando el EXIF. `setprop persist.camport.blk 0` lo apaga.
   - **Noche (LLHDR)**: stock fusiona de noche 4 capturas (EV 0/−2/−3/0) con el LLHDR de ArcSoft en modo ZSL. El nodo de la app decide el modo leyendo una pista del HAL que en este vendor llega vacía, así que elegía el modo OIS y fallaba (`res 23`). Ahora se fuerza el modo ZSL (`res 0`, ~1 s). `setprop persist.camport.llzsl 0` vuelve a lo anterior.
   - **Reinicio a 30×**: la superresolución usa ~1,5 GB de RAM; con poca memoria libre, el sistema se caía (`system_server`, binder `-14`). Ahora, con menos de 1,8 GB libres, esa foto se hace sin superresolución (`persist.camport.srmem`, en MB; 0 = no comprobar).
   - **Modo Noche** ya no se cierra al procesar (llegaba una captura de más).
   - **Sonido y miniatura**: en AOSP no llega el aviso del obturador ni el de "foto guardada" que esperaba la app; ahora suena el obturador estándar de Android al disparar (`persist.camport.shutter 0` lo apaga) y la miniatura se actualiza sola tras guardar.
   - **0.5× en Foto**: al quedarse el zoom por debajo de 1× la app cambia a la cámara física del gran angular (la misma de Pro) y al volver a 1× regresa a la cámara lógica. `setprop persist.camport.uw05 0` lo desactiva.

19. **Apps de terceros y otras ROMs (v3.8.8)**:
   - **Escáneres QR y apps de bancos**: el parche del `device-impl` le pone a cada stream un tipo para el CHI de Samsung (vista previa, callback, miniatura, foto). En apps de terceros eso rompía dos cosas: el YUV de 640×480 que usan los escáneres (CameraX) quedaba como "miniatura" y nunca recibía cuadros (la cámara se congelaba a 1×), y la vista previa comprimida (UBWC) quedaba como "callback", así que el detector de mascotas del HAL la leía como YUV y tumbaba el proveedor de cámara. Ahora la vista previa sin lectura por CPU y el YUV de 640×480 se quedan como en el original; la app Samsung (vista previa con lectura por CPU, 640×360) sigue igual. Lo aplica también `bin/dipatch` en otras ROMs.
   - **PixelOS y otras ROMs**: la app declara 5 librerías nativas obligatorias (`libMyFilterPlugin`, `libexifa`, `libjpega`, `libsecimaging_pdk` y `libagifencoder`). Android solo las acepta si están en una lista `public.libraries-EMPRESA.txt`; algunas ROMs no lo comprueban y otras sí (`INSTALL_FAILED_MISSING_SHARED_LIBRARY`: la app sale sin icono y con 0 bytes). El módulo trae ahora esas listas y borra la caché de paquetes al instalarse.

20. **1:1, Full, minimapa y salto de lente (v3.8.10)**:
   - **1:1 / Full / minimapa**: el `device-impl` decide el tipo de cada stream por su tamaño. La segunda foto del 1:1 (2992×2992) quedaba como vista previa, y el minimapa del Full (800×360, un tamaño que la cámara no tiene; Android lo cambia a 720×480) como una segunda vista previa: el gestor multicámara de Samsung no lo reconocía y retenía los búferes (congelado). Nueva tabla de tipos, y la app pide tamaños que existen (vista previa YUV de 1920×864 y minimapa de 640×360 en Full).
   - **1:1 al disparar**: el tono local de Samsung (LocalTM) pide memoria ION alineada a 64 px cuando el ancho no lo es (3024); en Android 17 no hay ION y la app se cerraba. En 1:1 se omite LocalTM.
   - **Salto de lente**: lo hace el SAT de ArcSoft del HAL (autofallback). Samsung lo apaga con un parámetro de sesión que Android AOSP descarta; el módulo cambia una instrucción del SAT para que use un valor que la app manda en cada petición, y el interruptor de Ajustes lo controla. `setprop persist.camport.satfb 0` deja el SAT original.
21. **0.5× en Foto sin cámara lógica 20 (v3.8.11)**: el cambio de lente suave usa una cámara lógica (la 20) que el módulo solo puede crear con el proveedor de cámara conocido. Con otros proveedores (otro vendor o versión) la 20 no existe y el módulo deja el cambio de lente original, pero al volver de 0.5× la app seguía pidiendo la 20 y se cerraba (`There is no capability for : 20`). Ahora la app solo pasa por la 20 si el cambio de lente suave está activo, y además el módulo apaga ese paso al arrancar (`persist.camport.uw05 0`, solo en memoria) cuando no hay cámara 20.
22. **PixelOS (v3.8.12)**, probado en PixelOS r8q 17.2 (Android 17, CP4A):
   - **Parpadeo negro en Foto**: la app copiaba por CPU cada cuadro de la vista previa a la pantalla, a la vez que el HAL pintaba en la misma superficie. SurfaceFlinger tapa en negro los búferes de la CPU que la GPU no puede leer, y los dos se alternaban. Ahora, si el HAL ya pinta la pantalla, la app no copia (la foto con movimiento sigue recibiendo los cuadros). `setprop persist.camport.cpuprev 1` = comportamiento anterior.
   - **Menú de resolución congelado**: al cambiar de resolución o de modo, la app hace una captura de la vista previa para la animación. En esta ROM esa captura siempre falla y la animación no terminaba nunca, así que todo cambio quedaba bloqueado. Ahora, si falla, sigue con una imagen negra.
   - **Cámara lenta**: al guardar, la app usa `libSEF.quram.so` (metadatos de Samsung), que no existe fuera de One UI. El módulo la incluye (de stock).
   - **Cambio de lente suave**: el proveedor de cámara de PixelOS es otra compilación; el módulo trae su versión parcheada (misma modificación: expone la cámara lógica 20). Además, la lista de apps con acceso a cámaras ocultas (`vendor.camera.aux.packagelist`) no puede pasar de 91 caracteres y PixelOS ya la trae casi llena: el módulo quita las primeras entradas hasta que quepa la cámara de Samsung.
   - **Modo Comida**: ya no pide la cámara 20 si no existe. Sigue sin funcionar en PixelOS (falta una función del sistema que usa la librería de efectos de Samsung); pendiente.

23. **Video HDR10+ (v3.8.13)**:
   - **Grabar en HDR10**: stock no trae la opción, pero el HAL sí tiene el pipeline. El módulo activa `SUPPORT_HDR10_PLUS_RECORDING` en `camera-feature.xml`, añade la clave de sesión `recordingDrMode` a las que acepta el CHI (AOSP descarta las que no están en la lista) y la app la pone a 1, pide el perfil HEVC Main10 HDR10 y corrige las etiquetas del archivo (curva PQ; el códec escribe los primarios del SEI de mastering en orden RGB en lugar de GBR).
   - **Pasar a HDR10+**: al terminar de grabar, la app decodifica el video y mide en la GPU (shader de cómputo, todos los píxeles) cada cuadro: máximo de R, G y B, media y percentiles de maxRGB. Con eso escribe un SEI SMPTE ST 2094-40 por cuadro y los MaxCLL/MaxFALL reales, sin recomprimir: imagen, audio y tiempos no cambian. Va a unos 65 cuadros por segundo (60 s de 4K en unos 30 s). Por CPU no se puede: el decodificador de Qualcomm solo da los 10 bits comprimidos (TP10 UBWC) y la CPU lee ceros.
   - Es una cola segura: si la app se cierra a mitad, al abrir la cámara se termina; si falla dos veces, el video se queda en HDR10. Al pulsar grabar se para la conversión para no quitar velocidad al video nuevo.
   - **Cuadros perdidos**: el estabilizador no llegaba a tiempo por falta de CPU. `impulso.sh` sube la prioridad del proveedor de cámara (`schedtune.boost` 30) solo mientras se graba.
   - `setprop persist.camport.hdr10plus 0` = se queda en HDR10; `persist.camport.hdr10 0` = sin HDR; `persist.camport.boost 0` = sin impulso.
24. **Selfie gran angular y efectos (v3.8.13)**, reportado en PixelOS:
   - La app trae una versión vacía del gestor de filtros de Samsung, pero pide la librería `secimaging` y el módulo instala la de stock, que tiene prioridad. Esa clase se registra en el proveedor de filtros de Samsung, que no existe en AOSP, y en Android 14 o superior eso lanza una excepción: la app se cerraba al tocar el gran angular de la frontal. El módulo trae ahora `secimaging.jar` con ese registro protegido, y `libsccore.so` (de stock), que pide la librería de efectos.
   - Después la foto en gran angular no se guardaba: la app pedía el stream de 3648×2736, que el módulo quita en la frontal porque el HAL no acepta más salidas. Ahora usa el de 2944×2208, igual que al abrir la app ya en gran angular (la foto sí sale más ancha). `setprop persist.camport.dfov 0` = original.
   - **Autoadaptable**: si la ROM ya declara alguna de las librerías Java de Samsung, el módulo usa la suya en vez de duplicarla; si la ROM trae el mismo jar, usa el de la ROM (salvo `secimaging.jar` de stock sin parche, que se sustituye por el corregido).

## Historial

- **v3.8.13 beta**: **video HDR10+** (4K30, trasera) y grabación más fluida; **selfie gran angular** y **Efectos** sin cierres; el módulo se adapta a ROMs que ya traen las librerías de Samsung.
- **v3.8.12 beta**: **PixelOS**: vista previa sin parpadeo, menú de resolución sin congelarse, cámara lenta sin cierres al guardar, cambio de lente suave con el proveedor de PixelOS.
- **v3.8.11 beta**: **0.5× en Foto sin cierres** en teléfonos sin cámara lógica 20 (la app se cerraba al volver de 0.5× a 1× o 3×).
- **v3.8.10 beta**: **foto 1:1 y Full** ya no se congelan (y el 1:1 no se cierra al disparar), **minimapa en 16:9 y Full**, **0.5× en Video** sin cierres, interruptor en Ajustes para el **cambio automático de lente** (el salto del tele a la principal a 3× con poca luz o de cerca).
- **v3.8.9 beta**: **escáner de documentos** (recorte y quitar sombras), **sin tinte morado en los negros a 60 fps** o más con poca luz, icono de notificación sin cierres.
- **v3.8.8 beta**: **escáneres QR, apps de bancos y Aperture ya no se congelan ni cierran la cámara** en 1×. **Funciona en PixelOS** y otras ROMs que antes dejaban la app sin instalar (sin icono, 0 bytes).
- **v3.8.7 beta**: **negros y blancos como stock**, **noche en modo Foto con el LLHDR de stock** (más nítida y limpia), **0.5× en Foto ya hace fotos** (cambiando al gran angular), sonido del obturador, miniatura al instante, Modo Noche sin cierres y sin reinicios a 30× con poca RAM.
- **v3.8.6 beta**: **cambio de lente suave como en stock** (1×–30× sin el borroso al pasar al tele), **minimapa** a 20×, **superresolución de Samsung** (fotos a 30× mucho más nítidas). El 0.5× en modo Foto no hace fotos (usa Pro o Video, o `setprop persist.camport.seamless 0`).
- **v3.8.5 beta**: **Modo Noche con IA de Samsung** (14 capturas RAW, ~5–6 s, foto limpia). **Fotos de noche en modo Foto más limpias** (MFNR de 7 cuadros con OIS). FHD/UHD 120 y Cámara lenta **ya no se congelan al tocar la pantalla**, cambiar EV o hacer zoom mientras graban.
- **v3.8.4 beta**: **arreglado FHD/UHD 120 que se veía a 30 fps o se congelaba** (pasaba en cualquier ROM). UHD 120 ahora **se adapta solo a otros vendors** (se activa si el parcheador reconoce su `camera.qcom`; si no, el botón no aparece).
- **v3.8.3 beta**: **UHD (4K) 120 fps en Pro Video**, con botón propio. ~118 fps reales a 120–140 Mbps. Se deja de anunciar 720p a 240 fps a otras apps.
- **v3.8.2 beta**: **fotos más nítidas** (MFNR del HAL sin contraluz, también de noche). **Zoom 10×–30× con 8 cuadros**, mucho menos ruido. **FHD 120 en Pro Video** y **teleobjetivo en Pro foto**. Kernel **exp4**: base nueva de AospKSU y reloj del ISP en modo automático (gasta menos).
- **v3.8.1 beta**: la app ya no se cierra al terminar las fotos en **Android 17** (tono local de Samsung). Incluye todo lo de la v3.8.0.
- **v3.8.0 beta**: **Modo Comida** y filtros funcionando (también en Android 17). **Hyperlapse** acelerado, con contadores. Por encima de 10× siempre usa el teleobjetivo.
- **v3.7.9 beta**: **Cambio automático de lente** como en stock (principal ↔ tele según la luz y la distancia). **4K 30/60 con la frontal**. El 3× del tele ya no se ve como 10× al entrar. La foto con el tele se guarda aunque tengas la marca de agua activada.
- **v3.7.8 beta**: **Calidad JPEG como stock** (96 en vez de 85). **Teleobjetivo a 12 MP** como stock. **Sugerencias de toma** funcionando. **Minimapa del zoom** sin romper el HDR. La miniatura muestra la última foto al abrir.
- **v3.7.7 beta**: **HDR a contraluz como en stock** (la app fusiona 4 capturas con ArcSoft y aplica el tono local de Samsung). **Optimizador de escenas** funcionando en el DSP. Foto en movimiento con cualquier zoom. Teleobjetivo a 8 MP. Botón **Acción** del módulo que genera un informe para reportar errores.
- **v3.7.6 beta**: **Súper estable** y **Estabilización de video (VDIS)** de Samsung funcionando, con el video guardado limpio (antes salía con ruido de colores).
- **v3.7.5 beta**: GCam (y otras apps que piden RAW) ya no se congela a 1×. Video 4K con colores correctos. El zoom grabando ya no vuelve a 1× al pasar de 3×. Modo Pro: la foto ya no sale corrupta ni cierra la app. Marca de agua funcionando en Foto y Pro. El MFNR deja que el HAL elija cuántos frames fusionar (fotos con poca luz bastante más nítidas). Aviso de lente sucia de Samsung. **En desarrollo:** HDR a contraluz como en stock.
- **v3.7.4 beta**: arreglado que GCam se congelara a 1× después de usar la cámara de Samsung. Arreglado el cierre de la app al guardar con marca de agua (por ahora la foto se guarda sin la marca).
- **v3.7.3 beta**: el MFNR ahora fusiona 8 frames por foto (antes 5), con menos ruido con poca luz. El módulo parchea solo el `camera.device-impl` de cada ROM al arrancar (parcheador `dipatch`), así WhatsApp, las apps de reparto y el MFNR funcionan en más teléfonos sin esperar una versión nueva.
- **v3.7.2 beta**: arreglado que la cámara frontal y el zoom por encima de 2,9× se congelaran. El MFNR de Samsung queda solo en la cámara trasera principal.
- **v3.7.1 beta**: soporte para otra versión de `camera.device-impl` (vendor G781B), así WhatsApp funciona en más teléfonos. Si el `device-impl` no es compatible, el módulo usa el CHI de la v3.6.1 para que la cámara no se congele.
- **v3.7 beta**: post-procesado multi-frame de Samsung (MFNR) en las fotos: cada foto fusiona 8 frames (en stock son 5). El modo Noche ya termina la cuenta atrás y la foto sale con luz. GCam, Open Camera, WhatsApp, cámara lenta y panorámica siguen igual.
- **v3.6.1 beta**: arreglada la foto negra en WhatsApp (y otras apps que cambian el rango de fps al tomar la foto). Con el rango 60 fps anunciado, WhatsApp pasaba de 7–30 a 7–60 en la foto; eso reconfiguraba toda la cámara y la foto se perdía. Ahora `camera.device-impl.samsung.so` no reconfigura por cambios de parámetros de sesión (se puede volver al comportamiento original con `setprop persist.camport.reconf 1`). GCam y Open Camera siguen con 60 fps. En CHI, vista previa + JPEG va por la ruta normal en vez de ZSL.
- **v3.6 beta**: la cámara lenta ya graba (120/240 fps): CamX con `disablePDAF=TRUE`, en CHI se corrigió `ReturnFrameworkResult` (descartaba buffers) y el patrón de salto, y la app pone la vista previa solo en la primera petición de cada lote de 4 (como Android), así la vista previa se mueve al grabar sin trabar el CHI. Arreglado el contador de cámara lenta, que se quedaba en 00. Panorama arreglado: copia de color correcta (NV21 respetando el stride), copia de 1440×1080 en vez de 4000×3000 y en CHI la combinación vista previa + YUV ya no va por la ruta ZSL/MFSR, así que va a 30 fps. Arreglado el cierre de apps que usan la cámara para tomar fotos (por ejemplo apps de reparto): unos íconos en formato SPR de Samsung se cambiaron por PNG. Quitado `forceDualIFEOn` (4K60 funciona sin él).
- **v3.5 beta**: foto en movimiento propia con sonido (formato Motion Photo de Google; el servicio de Samsung no funciona en Android 16). Zoom en Pro hasta 10× (antes se quedaba en 2.9×). El teleobjetivo ya no salta a 9× al pasar a 3×. Zoom máximo de 30×. Los videos ya guardan la orientación correcta (salían de lado).
- **v3.4.2 beta**: la cámara frontal ya no se cierra (los efectos de belleza de Samsung no existen en AOSP y se sustituyeron por versiones vacías: la foto sale sin efecto de belleza). La app ya no se queda congelada al abrir si se cerró en 3×: si la cámara no admite el tamaño de foto guardado, se elige el más parecido.
- **v3.4.1 beta**: el teleobjetivo (3×) ya no cierra ni congela la app: se añadieron sus resoluciones y la app adapta los tamaños de foto que la cámara no admite. En video 4K el 3× hace zoom digital en la cámara principal (el tele no llega a 4K), como en stock.
- **v3.4 beta**: zoom 0.5× funcionando (se desactiva el zoom continuo, que en AOSP no llega por debajo de 1.0, y se cambia a la cámara gran angular). Retrato ya no se congela (las cámaras ocultas de Samsung se redirigen a la cámara 0 y se usa el retrato de una cámara). Librerías JPEG de Samsung (Quram, `libsavscmn`, `libpadm`) y motores de procesado Arcsoft añadidos; la app lee la lista de motores del `floating_feature.xml` del S20 FE.
- **v3.3 beta**: la miniatura abre la última foto/video (antes buscaba la base de datos de Samsung, que no existe en AOSP). Quitado el parche SkipPattern de CHI (no hacía falta para 4K60 y rompía la alta velocidad). Avances en cámara lenta: la sesión de alta velocidad ya abre (se descarta la salida extra y se fija 240 fps desde el inicio), aunque al grabar aún se congela.
- **v3.2 beta**: 4K60 en apps de terceros (Open Camera, GCam/LMC). Parches CHI (usecase por defecto, SkipPattern), `camera.qcom.so` con dual IFE, SBI desactivado.
- **v3.1 beta**: módulo todo en uno; 4K60 en la app Samsung.

## Créditos

- Kernel base: [AospKSU](https://github.com/doubledashdot/kernel_samsung_sm8250) (s-k-y.e / doubledashdot)
- App y librerías: Samsung (One UI)
- Port: **Claude & juankyman22**

Los cambios del kernel se distribuyen bajo GPL-2.0, igual que el kernel original. Este proyecto no está afiliado a Samsung.
