# Expert RAW en AOSP — Galaxy S20 FE

🇬🇧 **[English version](README.en.md)**

> ⚠️ **EN PRUEBAS (v0.2).** Probado en un S20 FE (SM-G781B) con Infinity X Android 17 y KernelSU. Haz copia de seguridad antes de instalar.

Módulo **aparte** del de la cámara que hace funcionar **Samsung Expert RAW 6.0.02.8** (fotos DNG de 16 bits con fusión multicuadro e IA de Samsung) en ROMs AOSP del **S20 FE Snapdragon (r8q)**.

## Requisitos
- Galaxy S20 FE **Snapdragon** (SM-G781B / r8q), Android 13 o superior.
- **Módulo de la cámara Samsung v3.8.10 o superior** ([README principal](../../README.md)) instalado y **activo** (reinicia tras instalarlo). Aporta las librerías de Samsung, el modelo de IA y los HAL que este módulo adapta.
- KernelSU (con meta-overlayfs), APatch o Magisk. Probado solo con KernelSU.
- No tener instalada la app Expert RAW como app normal (desinstálala antes).

## Instalación
1. Descarga `expert_raw_v0.2-prueba.zip` de [Releases](../../releases).
2. Instálalo desde el gestor de módulos. El instalador revisa el teléfono y dice si algo falta o si los HAL de tu ROM no se pueden adaptar.
3. Reinicia. La app aparece como **Expert RAW**.

## Qué funciona
- Las tres cámaras traseras: **0.5×, 1× y 3×**, con JPEG + **DNG lineal de 16 bits**.
- La mayoría de los ajustes manuales.
- Se guardan **dos archivos por foto** (JPEG y DNG), igual que en un Samsung; la galería marca el DNG como RAW.
- El DNG se procesa **al salir de la app** (7–9 s), como en stock. Si Android cierra la app a mitad, al volver a abrirla se recupera el JPEG.
- Samsung Camera y Open Camera siguen funcionando con el módulo instalado.

## Sin probar o con fallos conocidos
- Astro, ND, multiexposición, cámara frontal.
- GCam: el módulo cambia cómo se configura el RAW en el HAL para todas las apps. Si GCam falla en RAW, avisa.
- Otras ROMs y otros S20 FE; Magisk y APatch.
- El RAW de Open Camera no funciona, pero tampoco funcionaba antes de este módulo.

## Autoadaptador
- **Al instalar**: comprueba arm64/Android 13+, que el móvil sea r8q (solo avisa), que el módulo de cámara esté activo y que existan las librerías y el modelo de IA. Prueba ya el parche de los HAL de tu ROM y avisa si no son compatibles.
- **En cada arranque**: adapta los HAL que deja montados el módulo de cámara (`com.qti.chi.override.so` y `camera.device-impl.samsung.so`), con caché por versión. Si no los reconoce, no toca nada.
- **KernelSU/APatch**: el APK (300 MB) se monta aparte para no llenar la imagen de módulos. **Magisk**: el APK va dentro del módulo.
- Protección contra bootloop: si el teléfono no termina de arrancar dos veces seguidas, el módulo se desactiva solo.
- Desactivar el parche de HAL: `setprop persist.camport.er 0` y reiniciar.

## Reportar errores
Envía el archivo `/data/adb/modules/s20fe_expert_raw/informe.txt` (ROM, gestor de root, estado del módulo de cámara, qué se montó y qué falta) y di qué modo y qué cámara usabas.

## Cómo funciona (resumen técnico)
- **App**: se quitan dependencias de One UI (APIs `Sem*`, SecMediaProvider → MediaStore), la IA B2BSFNet corre en la GPU con `libsnap_vndk` dentro del proceso, la ruta del modelo apunta a `/vendor/etc/saiv/mpi_model`, y un adaptador (`libsimba_camport.so`) traduce la interfaz nueva del codificador JPEG de Samsung a la versión que trae el módulo de cámara.
- **Servicio de procesado**: se registra solo como `dataSync`. Con el tipo `camera`, Android 14+ lo rechaza si la app ya no está en pantalla, y entonces podía matar la app y dejar la foto en 0 bytes. El archivo de recuperación se guarda junto a los RAW.
- **CHI**: las sesiones con RAW de Expert RAW (modo 38) van por la ruta de Samsung, también en el gran angular y el tele. **device-impl**: los streams RAW16 usan la opción 2.

## Créditos
- App: Samsung. Base del port para r8q: **rsta** ([t.me/s20feoneui95](https://t.me/s20feoneui95)).
- Port a AOSP: **Claude & juankyman22**.
