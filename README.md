# FirstKernel-kevxngg

**Español** · [English](README.en.md)

Kernel Linux **6.18.68** para el **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

Es un fork de [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire), de **[Angelpro09xd](https://github.com/Angelpro09xd)**, creador del kernel y de su paso a la versión 6.18. Este fork añade correcciones, más opciones de root y pruebas en un teléfono real. La documentación original (estructura del código, controladores y versión 5.15) está en [README-FirstKernel.md](README-FirstKernel.md), en inglés.

**Enlaces:** [Descargar el kernel](../../actions/runs/52373199132) · [Gestores de root](#gestores-de-root) · [Cómo instalarlo](#cómo-instalarlo) · [Cómo volver atrás](#cómo-volver-atrás) · [Proyecto original](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Cambios de este fork

**Memoria**
- `watermark_scale_factor` nunca baja de 30. Algunas ROM lo ponen en 1 y casi no dejan memoria libre de reserva: las apps tienen que esperar y el registro se llena de errores de memoria.

**Estabilidad**
- Audio: el archivo que abre el servicio de sonido (`/dev/msm_audio_ion`) se crea al cargar el módulo. Antes aparecía demasiado tarde: a veces Android se quedaba esperando y el teléfono tardaba más de 2 minutos en arrancar.
- Almacenamiento: los discos internos se detectan siempre en el mismo orden. A veces cambiaban de nombre y Android se reiniciaba solo al terminar de arrancar (`Checkpoint commit failed`).
- Se quita `rpm_master_stat`: leer sus estadísticas reinició el teléfono de pruebas 3 veces de 3.
- `wlan` y otros módulos de Qualcomm: corregidas fugas de memoria y de referencias, y comprobaciones de errores mal hechas.
- `qrtr`: admite más consultas a la vez, y los programas que esperan ya no se quedan bloqueados cuando la tabla se llena.
- `qseecom` y `mem_buf`: la memoria segura y la detección de versión funcionan como en 5.15. De ellas dependen la huella y el bloqueo de pantalla.

**Pantalla y táctil**
- Niveles de brillo alto y atenuación del panel de sapphire. El panel avisa a la capa de pantalla de Xiaomi cuando se apaga, se enciende o cambia de frecuencia.
- Vuelve `/sys/android_lcd`, que necesita el servicio de huella FPC.
- Archivos de prueba del táctil más seguros: se corrige un desbordamiento de memoria y ya no puede escribir en ellos cualquier app.

**Root e instalación**
- Variantes con KowSU, KernelSU-Next, SukiSU, KernelSU, BakaSU y sin root.
- Un solo zip con todas las variantes, que se eligen con los botones de volumen.
- SUSFS 2.4.0 en la variante de BakaSU.

Las frecuencias de CPU y GPU y el ajuste del procesador son los originales. Se probaron otros ajustes, pero gastaban igual o más y no daban más fluidez.

Algunas correcciones vienen de otros forks públicos y se revisaron antes de añadirlas. Sus autores se conservan en el historial de commits.

## Gestores de root

El gestor es la app con la que das permisos de root e instalas módulos. La app y el kernel tienen que usar el mismo protocolo de KernelSU; si no, la app pide actualizar y funciona con límites. Estas versiones encajan:

| Variante | Gestor | Descarga | Estado |
|---|---|---|---|
| KowSU | [KowSU](https://github.com/KOWX712/KernelSU) 3.3.2-47 (32814) | [Compilación 32814](https://github.com/KOWX712/KernelSU/actions/runs/52273005831) (archivo `manager`, con cuenta de GitHub) o su [canal de Telegram](https://t.me/kowsu_build) | Probada en el teléfono |
| KernelSU-Next | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | [v3.4.2](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) | Probada en el teléfono |
| SukiSU-Ultra | [SukiSU](https://github.com/SukiSU-Nova/SukiSU-Nova) | [v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0) | Probada en el teléfono |
| KernelSU | [KernelSU](https://github.com/tiann/KernelSU) | [v3.3.2](https://github.com/tiann/KernelSU/releases/tag/v3.3.2) | Probada en el teléfono |
| BakaSU, con SUSFS | [BakaSU](https://github.com/Baka-SU/BakaSU) | [v1.0.0](https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0) | Probada en el teléfono |
| NoKSU (sin root) | Ninguno | | Probada en el teléfono |

## Cómo instalarlo

### 1. Qué necesitas

- Un Redmi Note 13 4G (`sapphire` o `sapphiren`) con el **bootloader desbloqueado**.
- Un **recovery que instale zips**. Está probado con OrangeFox.
- Un ordenador con [adb y fastboot](https://developer.android.com/tools/releases/platform-tools) y un cable USB.
- Batería suficiente: mejor por encima del 50 %.

### 2. Haz una copia de seguridad

Entra en el recovery, conecta el teléfono al ordenador y mira qué ranura usas:

```sh
adb shell getprop ro.boot.slot_suffix
```

Responde `_a` o `_b`. Con `_b`, guarda estas particiones; si es `_a`, cambia todas las `_b` por `_a`:

```sh
adb pull /dev/block/by-name/boot_b boot_b.img
adb pull /dev/block/by-name/vendor_boot_b vendor_boot_b.img
adb pull /dev/block/by-name/vbmeta_b vbmeta_b.img
adb pull /dev/block/by-name/vbmeta_system_b vbmeta_system_b.img
adb pull /dev/block/mapper/vendor_dlkm_b vendor_dlkm_b.img
```

Comprueba que los cinco archivos están en el ordenador y no pesan 0. Guarda también una copia de tus fotos y archivos.

### 3. Descarga el kernel

1. Inicia sesión en GitHub y abre la [compilación del 28 de diciembre de 2026](../../actions/runs/52373199132). Las más nuevas están en [Actions](../../actions/workflows/build-sapphire.yml).
2. En **Artifacts**, elige uno:
   - `FirstKernel-kevxngg-6.18-all-in-one-sapphire`: todos los root en un archivo.
   - `FirstKernel-kevxngg-6.18-<root>-sapphire`: un solo root.
3. GitHub lo mete dentro de otro zip. **Descomprime ese primero**: el que se instala se llama `FirstKernel-kevxngg-6.18.68-…-sapphire-….zip`.

### 4. Instala el kernel

1. Copia el zip al teléfono y entra en el recovery.
2. Elige el zip en el recovery e instálalo.
3. Si es el de todos los root, aparece un menú:
   - **Volumen −**: pasa al siguiente.
   - **Volumen +**: instala el que está marcado.
   - Si no pulsas nada en 90 segundos, termina **sin cambiar nada**.
4. Cuando salga `installed. Reboot to system.`, reinicia. El primer arranque puede tardar un poco más.

El instalador cambia el kernel y sus módulos (`boot`, `vendor_boot` y `vendor_dlkm`) y desactiva la verificación en `vbmeta` y `vbmeta_system`. No borra tus datos.

### 5. Instala el gestor de root

1. Descarga el APK de **tu** variante en la [tabla de gestores](#gestores-de-root). Si hay varios archivos, usa el de `arm64-v8a`.
2. Ábrelo en el teléfono y permite instalar apps de ese origen si Android lo pide.
3. Abre la app. Debe indicar que está **funcionando**, y la versión del kernel debe ser `6.18.68-FirstKernel-kevxngg`.
4. **No pulses "Instalar" dentro del gestor**: el root ya va en el kernel.
5. Da permiso de root solo a las apps en las que confíes, desde la sección de superusuario.

Si cambias de una variante a otra, instala el nuevo kernel y después su gestor. Abre el gestor una vez y **reinicia otra vez**: al cambiar de root, los módulos pueden no cargar hasta el segundo arranque (pasa con KernelSU-Next y SukiSU). Puede que tengas que volver a dar los permisos de root.

### Si algo falla

- **La app pide actualizar el kernel o el gestor:** no coinciden las versiones. Usa las de la tabla.
- **La app dice que no está instalado:** el gestor no es el de la variante que instalaste.
- **No arranca:** entra en el bootloader (apagado, mantén volumen − y encendido) y sigue los pasos para volver atrás.

## Cómo volver atrás

Usa la copia del paso 2, siempre de la misma ranura. Con el teléfono en el bootloader:

```sh
fastboot flash boot_b boot_b.img
fastboot flash vendor_boot_b vendor_boot_b.img
fastboot flash vbmeta_b vbmeta_b.img
fastboot flash vbmeta_system_b vbmeta_system_b.img
fastboot reboot fastboot
```

El teléfono pasa a otra pantalla, llamada fastbootd. Allí:

```sh
fastboot flash vendor_dlkm_b vendor_dlkm_b.img
fastboot reboot
```

Restaura las cinco particiones: el kernel y sus módulos deben ser de la misma versión. Estos pasos aún no se han tenido que usar en el teléfono de pruebas.

## Pruebas

Teléfono: Redmi Note 13 4G (23129RAA4G, 8 GB), Lunaris (Android 16), variante KowSU, 28 de diciembre de 2026. No se ha probado en ninguna otra ROM.

**Comprobado**
- Arranca en 57 s, con SELinux activo, root y módulos (COPG y Zygisk Next) funcionando.
- Wi-Fi, datos móviles, 39 sensores, 7 cámaras detectadas, pantalla a 120 Hz y carga por USB.
- OrangeFox arranca con este kernel y puede instalarlo.
- En la primera compilación de este fork: vista previa de la cámara, altavoz, vibración, desbloqueo con huella y partidas cortas de Fortnite y 8 Ball Pool sin cierres.

**Medido**

| Prueba | Antes | Después |
|---|---|---|
| Esperas de memoria al reservar 600 MB | unas 340 (valor 1, el de la ROM) | 0 (valor 30) |
| Duración de esa misma prueba | 1150 ms | 945 ms |
| Tiempo dormido, sin cable y con la pantalla apagada | sin medir | 88 % (232 de 263 s, primera compilación) |
| Abrir Ajustes, media de 5 | 745 ms (5.15) | 679 ms (primera compilación), 798 ms (actual) |
| Tirones al desplazarse por Ajustes | 1,77 % (5.15) | 1,72 % (primera compilación), 1,88 % (actual) |

Las dos últimas filas varían entre intentos: significan "la misma fluidez que 5.15". La batería y el rendimiento en juegos **no** se han comparado con 5.15, así que no se promete ninguna mejora ahí.

**Sin probar:** llamadas, micrófono, audio por Bluetooth, mando infrarrojo y compartir internet por USB. Tampoco el NFC, porque el teléfono de pruebas no tiene.

## Fallos conocidos

- **NFC en teléfonos que no lo tienen:** el servicio de NFC de la ROM falla una vez en cada arranque. También pasaba con 5.15 y no afecta a nada más.
- **Módulos al cambiar de root:** con KernelSU-Next y SukiSU no cargan hasta el segundo arranque. Abre el gestor y reinicia.

Los fallos ya arreglados están en las notas de cada [versión](../../releases). Si encuentras otro, abre un [issue](../../issues) con tu ROM, la variante de root y los pasos para repetirlo.

## Cómo compilarlo

Haz un fork, ejecuta [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) en Actions y elige la variante. Con `all` también sale el zip con todos los root. Tarda alrededor de una hora.

Los scripts están en [`kernel_platform/ci`](kernel_platform/ci) y las versiones de cada root, en [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Créditos

[Angelpro09xd](https://github.com/Angelpro09xd), creador de FirstKernel para sapphire.

## Licencia

GPL-2.0, como el kernel de Linux.
