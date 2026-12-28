# FirstKernel-kevxngg

**Español** · [English](README.en.md)

Kernel Linux **6.18.68** para el **Redmi Note 13 4G** (`sapphire` / `sapphiren`, Snapdragon 685).

Es un fork de [FirstKernel-4-Sapphire](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire), de **[Angelpro09xd](https://github.com/Angelpro09xd)**, creador de FirstKernel, que lo adaptó al 6.18 para este teléfono. Este fork añade correcciones y más opciones de root. La documentación original (estructura del código, controladores y versión 5.15) está en [README-FirstKernel.md](README-FirstKernel.md), en inglés.

**Enlaces:** [Gestores de root](#gestores-de-root) · [Fallos conocidos](#fallos-conocidos) · [Proyecto original](https://github.com/Angelpro09xd/FirstKernel-4-Sapphire)

## Cambios de este fork

**Memoria**
- `watermark_scale_factor` nunca baja de 30. Algunas ROM lo ponen en 1 y casi no dejan memoria libre de reserva: las apps tienen que esperar y el registro se llena de errores de memoria.

**Estabilidad**
- Audio: el archivo que abre el servicio de sonido (`/dev/msm_audio_ion`) se crea al cargar el módulo. Antes aparecía demasiado tarde: a veces Android se quedaba esperando y el teléfono tardaba más de 2 minutos en arrancar.
- Almacenamiento: los discos internos se detectan siempre en el mismo orden. A veces cambiaban de nombre y Android se reiniciaba solo al terminar de arrancar (`Checkpoint commit failed`).
- Se quita `rpm_master_stat`: leer sus estadísticas reiniciaba el teléfono.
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

Las frecuencias de CPU y GPU y el ajuste del procesador son los originales.

Algunas correcciones vienen de otros forks públicos y se revisaron antes de añadirlas. Sus autores se conservan en el historial de commits.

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

## Fallos conocidos

- **NFC en teléfonos que no lo tienen:** el servicio de NFC de la ROM falla una vez en cada arranque. También pasaba con 5.15 y no afecta a nada más.
- **Módulos al cambiar de root:** con KernelSU-Next y SukiSU no cargan hasta el segundo arranque. Abre el gestor y reinicia.

Si encuentras otro, abre un [issue](../../issues) con tu ROM, la variante de root y los pasos para repetirlo.

## Cómo compilarlo

Haz un fork, ejecuta [Build FirstKernel-kevxngg 6.18 (sapphire)](../../actions/workflows/build-sapphire.yml) en Actions y elige la variante. Con `all` también sale el zip con todos los root. Tarda alrededor de una hora.

Los scripts están en [`kernel_platform/ci`](kernel_platform/ci) y las versiones de cada root, en [`build_sapphire_ci.sh`](kernel_platform/ci/scripts/build_sapphire_ci.sh).

## Créditos

[Angelpro09xd](https://github.com/Angelpro09xd), creador de FirstKernel para sapphire.

## Licencia

GPL-2.0, como el kernel de Linux.
