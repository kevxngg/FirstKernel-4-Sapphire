# FirstKernel-kevxngg

**Español** · [English](README.en.md)

Kernel Linux **6.18.68** para el **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

Es un fork de [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire), de **[Angelpro09xd](https://github.com/Angelpro09xd)**, que llevó a este teléfono el kernel 6.18 de Android y adaptó sus controladores (carga, batería, táctil y cámara, entre otros). Este fork añade correcciones y más opciones de root. La documentación original (estructura del código y controladores) está en [README-FirstKernel.md](README-FirstKernel.md), en inglés.

**Enlaces:** [Mejoras](#mejoras) · [Errores encontrados](#errores-encontrados) · [Descargar](../../releases) · [Cómo instalarlo](#cómo-instalarlo) · [Cómo volver atrás](#cómo-volver-atrás) · [Gestores de root](#gestores-de-root) · [Fallos conocidos](#fallos-conocidos) · [Proyecto original](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Mejoras

**Pantalla**
- Niveles de brillo alto y atenuación del panel de sapphire.
- El panel avisa a la capa de pantalla de Xiaomi cuando se apaga, se enciende o cambia de frecuencia.

**Root e instalación**
- Variantes con KowSU, KernelSU-Next, SukiSU, KernelSU, BakaSU y sin root.
- Un solo zip con todas las variantes, que se eligen con los botones de volumen.
- SUSFS 2.4.0 en la variante de BakaSU.

Las frecuencias de CPU y GPU y el ajuste del procesador son los originales.

## Errores encontrados

### Arreglados

**El teléfono tardaba más de 2 minutos en arrancar**
- **Qué pasaba:** en algunos arranques, Android se quedaba esperando al sonido hasta que el sistema se reiniciaba por dentro.
- **Causa:** el servicio de sonido abre el archivo `/dev/msm_audio_ion` una sola vez, y a veces lo hacía unas milésimas antes de que existiera.
- **Arreglo:** el archivo se crea al cargar el módulo de audio, antes de que nadie lo necesite ([b9579b5](../../commit/b9579b56b)).

**El teléfono se reiniciaba solo al terminar de arrancar**
- **Qué pasaba:** Android llegaba a la pantalla de inicio y poco después se reiniciaba, con el error `Checkpoint commit failed`.
- **Causa:** los discos internos se detectaban todos a la vez y a veces cambiaban de nombre (`sda`, `sdb`…). Android aplicaba los permisos al disco equivocado y no podía confirmar el arranque.
- **Arreglo:** los discos se detectan uno a uno, siempre en el mismo orden ([746ada1](../../commit/746ada118)).

**Leer unas estadísticas reiniciaba el teléfono**
- **Qué pasaba:** el teléfono se reiniciaba cuando algo leía las estadísticas de `rpm_master_stat`.
- **Causa:** no se conoce el motivo exacto. El módulo solo ofrece contadores para diagnóstico y no hace falta para usar el teléfono.
- **Arreglo:** se quita el módulo ([d2db399](../../commit/d2db3991e)).

**Las apps se quedaban esperando memoria**
- **Qué pasaba:** pequeñas esperas y el registro lleno de errores de memoria.
- **Causa:** algunas ROM ponen `watermark_scale_factor` en 1, y casi no queda memoria libre de reserva.
- **Arreglo:** el kernel no deja que baje de 30 ([47d81c7](../../commit/47d81c760)).

**El mando a distancia por infrarrojo no enviaba las señales**
- **Qué pasaba:** el teléfono no enviaba nada con la mayoría de los mandos.
- **Causa:** el controlador `spidev` rechazaba las señales de más de 4096 bytes, y un código normal ocupa bastante más.
- **Arreglo:** el emisor admite señales de hasta 256 KB, a la velocidad que espera el teléfono ([f2865a1](../../commit/f2865a134)).

**No se podía compartir internet por USB**
- **Qué pasaba:** al activarlo, el ordenador no recibía conexión.
- **Causa:** la ROM pide la función USB `gsi.rndis`, y el kernel no la tenía.
- **Arreglo:** se activa RNDIS y se ofrece también con ese nombre ([1b07d3d](../../commit/1b07d3d12)).

**Otros errores corregidos en el código**
- `wlan` y otros módulos de Qualcomm: memoria que no se liberaba y comprobaciones de errores mal hechas.
- `qrtr`, que comunica el procesador con el módem y otros componentes: los programas podían quedarse bloqueados cuando se llenaba su tabla de consultas. Ahora admite más y avisa si no caben.
- `qseecom` y `mem_buf`: fallaban la memoria segura y la detección de versión, de las que dependen la huella y el bloqueo de pantalla.
- Táctil: un desbordamiento de memoria en los archivos de prueba, en los que además podía escribir cualquier app.
- Huella FPC: faltaba `/sys/android_lcd`, que necesita su servicio.
- Temperatura: faltaban los archivos de `thermal_message` que usan los servicios de temperatura de la ROM.
- I2C: se recuperan los tiempos de Xiaomi para la conexión con algunos chips.

Algunas correcciones vienen de otros forks públicos y se revisaron antes de añadirlas. Sus autores se conservan en el historial de commits.

### Fallos conocidos

- **Auriculares USB-C:** falta confirmar que se oyen. El kernel ya incluye el módulo que los conecta con el procesador de audio (`snd_usb_audio_qmi`, [14448a7](../../commit/14448a765)). Si tienes unos, cuéntalo en un issue.
- **Versión sin NFC:** algunas ROM intentan iniciar el NFC aunque el teléfono no lo tenga, y ese servicio falla una vez al arrancar. No afecta a nada más.
- **Módulos al cambiar de root:** con KernelSU-Next y SukiSU no cargan hasta el segundo arranque. Abre el gestor y reinicia.

Si encuentras otro, abre un [issue](../../issues) con tu ROM, la variante de root y los pasos para repetirlo.

## Gestores de root

El gestor es la app con la que das permisos de root e instalas módulos. La app y el kernel tienen que usar el mismo protocolo de KernelSU; si no, la app pide actualizar y funciona con límites. Estas versiones encajan:

| Variante | Gestor | Versión |
|---|---|---|
| KowSU | [KowSU](https://github.com/KOWX712/KernelSU) 3.3.2-47 (32814) | [Compilación 32814](https://github.com/KOWX712/KernelSU/actions/runs/52273005831) (archivo `manager`, con cuenta de GitHub) o su [canal de Telegram](https://t.me/kowsu_build) |
| KernelSU-Next | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) | [v3.4.2](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) |
| SukiSU-Ultra | [SukiSU](https://github.com/SukiSU-Nova/SukiSU-Nova) | [v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/tag/v3.0.0) |
| KernelSU | [KernelSU](https://github.com/tiann/KernelSU) | [v3.3.2](https://github.com/tiann/KernelSU/releases/tag/v3.3.2) |
| BakaSU, con SUSFS | [BakaSU](https://github.com/Baka-SU/BakaSU) | [v1.0.0](https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0) |
| NoKSU (sin root) | Ninguno | |

## Cómo instalarlo

### 1. Qué necesitas

- Un Redmi Note 13 4G (`sapphire` o `sapphiren`) con el **bootloader desbloqueado**.
- Un **recovery que instale zips**. Por ejemplo, OrangeFox.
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

Abre la [última versión](../../releases) y descarga un zip:
- El que lleva el nombre de tu gestor de root (`NoKSU` es sin root).
- O el que pone `ALL`, con todos los root en un archivo.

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

Restaura las cinco particiones: el kernel y sus módulos deben ser de la misma versión.

## Cómo compilarlo

Haz un fork, ejecuta [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) en Actions y elige la variante. Con `all` también sale el zip con todos los root. Tarda alrededor de una hora.

Los scripts están en [`kernel_platform/ci`](kernel_platform/ci) y las versiones de cada root, en [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Créditos

Este kernel existe gracias al trabajo de:

- **Linux y Google:** el kernel base, [Android Common Kernel](https://android.googlesource.com/kernel/common) (`android17-6.18-lts`).
- **Qualcomm y Xiaomi:** el código original de los controladores.
- **[zaneeeene](https://github.com/zaneeeene/android_kernel_618_for_sm6225):** el proyecto 6.18 para el procesador SM6225 del que parte CronoXRemix.
- **[SanketRohilla](https://github.com/SanketRohilla/android_kernel_xiaomi_sm6225_6.18):** CronoXRemix, el kernel 6.18 para el Redmi Note 12 4G, que tiene el mismo procesador. De ahí vienen la base de Qualcomm y el sistema de compilación.
- **[Angelpro09xd](https://github.com/Angelpro09xd):** FirstKernel. Llevó todo eso al Redmi Note 13 4G y adaptó los controladores propios de este teléfono.

## Licencia

[GPL-2.0](LICENSE), como el kernel de Linux.
