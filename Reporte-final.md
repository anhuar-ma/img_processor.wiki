# Sistema Distribuido de Procesamiento de Imágenes BMP

## Descripción general

Este documento describe la implementación final del sistema distribuido de procesamiento de imágenes desarrollado como entregable final de la materia TC3003. El sistema toma como base el procesador de imágenes construido en la evaluación intermedia —que usaba OpenMP para paralelismo en memoria compartida dentro de una sola máquina— y lo escala a una red de cinco computadoras que trabajan en conjunto para procesar hasta 250 imágenes en formato BMP de gran formato, aplicando las seis transformaciones disponibles de forma distribuida.

El cambio central respecto a la entrega anterior es la sustitución de OpenMP por **MPI (MPICH)** como mecanismo de paralelismo. Mientras que OpenMP reparte trabajo entre los núcleos de un mismo procesador, MPI permite distribuir tareas entre procesos que corren en máquinas físicamente distintas, cada una con su propia memoria y sistema operativo.

---

## Nodos del clúster

El clúster está formado por cinco nodos. Uno de ellos actúa como maestro (ub0) y los cuatro restantes como trabajadores. Los nodos ub2, ub4 y ub5 corren en maquinas virtuales con Ubuntu, mientras que ub0 (el nodo maestro) corren directamene en hardware sin ninguna capa de virtualización. 

| Nodo | Integrante | IP Tailscale | Sistema operativo (VM) | Procesador | RAM (VM) | Cores (VM) | Slots MPI |
|------|------------|:------------:|------------------------|------------|:--------:|:----------:|:---------:|
| ub0 | Anhuar | 100.67.54.127 | Arch Linux | AMD Ryzen 5 2600X (12c @ 3.60 GHz) | 16 GB | 12 | 6 |
| ub2 | Juan Daniel | 100.115.241.42 | Ubuntu 26.04 LTS | Apple M2 (8c) — VM sobre macOS Sonoma | 6 GB | 8 | 8 |
| ub3 | Manuel Eduardo | 100.118.232.35 | Ubuntu | Intel Core i7-11370H @ 3.30 GHz | 8 GB | 4 | 4 |
| ub4 | Javier | 100.84.75.91 | Ubuntu | Apple M2 Pro (12c @ 3.5 GHz) — VM sobre macOS Tahoe | 12 GB | 8 | 8 |
| ub5 | Alejandro | 100.115.37.99 | Ubuntu 26.04 LTS | Apple M4 (10c) — VM sobre macOS Sequoia | 8 GB | 4 | 4 |

**Total de slots disponibles: 30**


---

## Arquitectura del sistema

El sistema sigue el modelo **maestro/trabajador** (*master/worker*). El proceso MPI con rank 0 actúa como maestro: no procesa imágenes directamente, sino que administra una cola de tareas y las reparte bajo demanda entre los demás procesos (trabajadores). Cada trabajador solicita una tarea, la ejecuta y vuelve a pedir otra hasta que el maestro le indica que no hay más trabajo.

```
┌─────────────────────────────────────────────────────────┐
│                    gui.py (Python)                      │
│  construye el comando mpirun y lo lanza con subprocess  │
└────────────────────────┬────────────────────────────────┘
                         │  mpirun --hostfile machinefile
                         ▼
         ┌───────────────────────────────┐
         │       execute.sh (wrapper)    │
         │  detecta arquitectura y       │
         │  ejecuta el binario correcto  │
         └───────────────────────────────┘
                         │
         ┌───────────────┼───────────────────────┐
         ▼               ▼                       ▼
   [ Rank 0 ]      [ Rank 1 ]             [ Rank N ]
   Maestro          Trabajador             Trabajador
   reparte tareas   procesa imágenes       procesa imágenes
         │               │                       │
         └───────────────┴───────────────────────┘
                         │
                         ▼
              /mirror/img_processor/img/
              (carpeta compartida de salida — NFS)
```

### Protocolo de comunicación

El maestro y los trabajadores se comunican exclusivamente con mensajes enteros de tres elementos (`int[3]`) que codifican una tarea: índice de imagen, tipo de transformación y tamaño de kernel. Se usan tres etiquetas de mensaje:

- `TAG_REQUEST` — el trabajador avisa que está libre
- `TAG_WORK` — el maestro envía una tarea al trabajador
- `TAG_STOP` — el maestro indica que no hay más trabajo

Enviar únicamente índices enteros en lugar de datos de imagen tiene dos ventajas: los mensajes son pequeños y el protocolo funciona correctamente entre máquinas de diferente arquitectura (ARM y x86), donde la representación en memoria de tipos compuestos podría diferir. Cada nodo lee los archivos de imagen directamente desde la carpeta compartida `/mirror/`, sin que el maestro transfiera píxeles por la red.

---

## Infraestructura y conectividad

### Tailscale

La red entre máquinas se construyó con **Tailscale**, una VPN de malla que asigna a cada nodo una IP estable dentro de una red privada virtual. Esto evitó la necesidad de configurar reenvío de puertos o redes locales complejas y permitió que las máquinas virtuales en diferentes equipos físicos se comunicaran como si estuvieran en la misma red local.

MPI se configuró explícitamente para usar la interfaz de Tailscale (`tailscale0`) y evitar que seleccionara interfaces de red incorrectas:

```
mpirun --prtemca oob_tcp_if_include tailscale0
       --mca btl_tcp_if_include tailscale0
       --mca btl_tcp_disable_family 6
       --hostfile machinefile
       ./execute.sh ...
```

Cada nodo tiene configuradas en su `/etc/hosts` las entradas correspondientes a todos los demás nodos del clúster, usando sus IPs de Tailscale:

```
100.67.54.127   ub0    # Maestro (Arch Linux — Anhuar)
100.115.241.42  ub2    # Trabajador (Ubuntu VM — Juan Daniel)
100.118.232.35  ub3    # Trabajador (Ubuntu VM — Manuel)
100.84.75.91    ub4    # Trabajador (Ubuntu VM — Javier)
100.115.37.99   ub5    # Trabajador (Ubuntu VM — Alejandro)
```

### Carpeta compartida `/mirror/` — NFS

Todos los nodos acceden a una carpeta compartida montada en `/mirror/` mediante **NFS** (Network File System). El nodo maestro (ub0) exporta esta carpeta y los nodos trabajadores la montan al iniciar. La carpeta contiene los binarios del procesador, las imágenes de entrada en `img_to_process/` y el directorio de salida `img/`.

El proceso de configuración en cada nodo trabajador nuevo se automatizó con el script `create_slave.sh`, que realiza los siguientes pasos:

1. Instala las dependencias: `openmpi-bin`, `openmpi-common`, `libopenmpi-dev` y `nfs-common`
2. Instala y registra Tailscale en el nodo
3. Crea el usuario `mpiu` con UID fijo `1500` (igual que en el maestro, para que NFS respete permisos)
4. Crea el directorio `/mirror` y monta el NFS del maestro:
```bash
mount -t nfs ub0:/mirror /mirror
```
5. Hace el montaje permanente agregando la siguiente línea a `/etc/fstab`:
```
ub0:/mirror  /mirror  nfs  defaults  0  0
```

Que todos los nodos lean y escriban en el mismo lugar garantiza que las imágenes procesadas queden centralizadas independientemente de qué nodo ejecutó cada tarea.

### Archivo `machinefile`

El archivo `machinefile` lista los nodos activos y el número de procesos MPI que cada uno puede ejecutar simultáneamente (slots). La GUI lo lee al iniciarse para mostrar el estado del clúster y determinar cuántos procesos lanzar con `mpirun`.

```
ub0 slots=6
ub2 slots=8
ub3 slots=4
ub4 slots=8
ub5 slots=4
```

Los slots de cada nodo se definieron en función de los cores asignados a cada VM.

#### Generación dinámica con `create_machinefile.sh`

Para evitar que MPI intente conectarse a nodos apagados (lo cual causaría errores o bloqueos temporales en la ejecución), el archivo `machinefile` se genera de forma dinámica justo antes de comenzar el procesamiento. Esto se logra mediante el script `create_machinefile.sh` (a veces referido como `machinefile.sh`), el cual es invocado automáticamente por la interfaz gráfica (`gui.py`).

El flujo de creación es el siguiente:
1. El sistema utiliza un archivo base llamado `machinefile_all`, que contiene el inventario maestro de todos los nodos posibles y sus slots correspondientes.
2. El script en bash procesa este archivo y evalúa la disponibilidad de cada nodo en la red (a través de Tailscale).
3. Solo los nodos que están encendidos y responden exitosamente se filtran y se escriben en el archivo final `machinefile`.
4. El script emite como salida (en formato JSON) la lista resultante. Esto permite a la interfaz gráfica actualizar el panel de "Computadoras del clúster", informando al usuario exactamente con qué equipos contará en esa corrida antes de invocar a `mpirun`.

### Soporte multi-arquitectura con `execute.sh`

El clúster mezcla dos arquitecturas: los nodos ub2, ub4 y ub5 corren sobre procesadores ARM (Apple M2, M2 Pro y M4), mientras que ub0 y ub3 usan x86_64. Para que `mpirun` pueda usar el mismo punto de entrada en todos los nodos, se desarrolló el wrapper `execute.sh`, que detecta en tiempo de ejecución la arquitectura del nodo y lanza el binario correspondiente:

```bash
if [ "$ARCH" = "aarch64" ]; then
    exec /mirror/img_processor/imgprocP_linux_arm "$@"
elif [ "$ARCH" = "x86_64" ]; then
    exec /mirror/img_processor/imgprocP_linux_x86 "$@"
fi
```

Esto implica que el código C debe compilarse dos veces, una por arquitectura, y ambos binarios deben estar disponibles en la ruta compartida `/mirror/img_processor/`.

---

## Evolución del código respecto a la entrega intermedia

### De `omp task` a MPI maestro/trabajador

En la entrega intermedia el paralelismo se lograba con `#pragma omp parallel` y `#pragma omp task` dentro de un solo proceso. En la versión final, cada proceso MPI es independiente y tiene su propia memoria, por lo que la distribución de trabajo requiere comunicación explícita.

La razón de elegir distribución dinámica en lugar de repartir imágenes de forma estática por rango es el desbalance de carga: el desenfoque es considerablemente más lento que las inversiones. Si el trabajo se dividiera en bloques fijos, los nodos asignados con tareas de desenfoque terminarían mucho más tarde. Con el modelo de solicitud bajo demanda, los nodos rápidos simplemente procesan más tareas.

### Mejora al algoritmo de desenfoque

La función de desenfoque se reescribió para usar **tablas de suma prefija** (*summed-area tables* o *integral images*). En la versión anterior el desenfoque calculaba la media de cada vecindad con un doble bucle de `O(k²)` operaciones por píxel, haciendo que kernels grandes fueran muy lentos.

La nueva versión construye una tabla donde cada celda almacena la suma acumulada de todos los píxeles desde el origen hasta esa posición. Con esa tabla, el promedio de cualquier rectángulo se obtiene con exactamente cuatro accesos y tres operaciones aritméticas, independientemente del tamaño del kernel. El costo total pasa de `O(W × H × k²)` a `O(W × H)`, lo que representa una mejora significativa para imágenes grandes y kernels amplios como los requeridos en este proyecto (kernel 55–155).

Para la variante a color se construyen tres tablas (una por canal B, G, R). Para la variante en escala de grises se construye una sola tabla sobre el valor de gris calculado con la fórmula ponderada `(21R + 72G + 7B) / 100`.

---

## Transformaciones implementadas

Cada imagen procesada genera seis archivos de salida identificados por su sufijo:

| Sufijo | Transformación |
|--------|---------------|
| `_hc` | Espejo horizontal a color |
| `_vc` | Espejo vertical a color |
| `_hg` | Espejo horizontal en escala de grises |
| `_vg` | Espejo vertical en escala de grises |
| `_dc` | Desenfoque a color |
| `_dg` | Desenfoque gris |

Ejemplo: `foto.bmp` → `foto_dc.bmp`, `foto_hc.bmp`, `foto_vc.bmp`, `foto_hg.bmp`, `foto_vg.bmp`, `foto_dc.bmp`

---

## Interfaz gráfica — versión final

La interfaz gráfica se desarrolló en Python con `tkinter` y `tkinterdnd2`, manteniendo el estilo visual de la entrega intermedia pero con funcionalidades considerablemente ampliadas.

### Capacidades de la versión final

**Carga de imágenes por carpeta.** Además del drag and drop de archivos individuales, la interfaz incorpora un botón para seleccionar una carpeta completa. Al hacerlo, carga automáticamente todos los archivos `.bmp` que contenga, hasta el límite de 250.

**Panel del clúster.** Al iniciarse, la GUI lee el `machinefile` y muestra la lista de nodos disponibles con sus slots, permitiendo verificar qué máquinas están conectadas antes de ejecutar.

**Estimación de tiempo dinámica (ETA) basada en historial.** A diferencia de una barra de progreso tradicional que espera confirmaciones constantes de C, la interfaz utiliza un algoritmo de estimación predictivo. Divide el tamaño total en bytes del lote actual entre la velocidad de procesamiento (Throughput en B/s) registrada en la ejecución anterior. Esto actualiza la barra de progreso de forma fluida sin generar sobrecarga de mensajes IPC entre el clúster y la interfaz.

**Métricas de rendimiento.** Durante y después del procesamiento la interfaz muestra rendimiento en bytes por segundo en notación científica y porcentaje de avance.

**Comparativa de costos.** La interfaz calcula y muestra el costo anual estimado de operar el sistema local vs AWS, basado en consumo eléctrico, tomando en cuenta 2,080 horas de operación al año.

**Carpetas de entrada y salida visibles.** Dos campos muestran la ruta de las imágenes de entrada y la carpeta de salida (`/mirror/img_processor/img`).

### Construcción del comando MPI

```python
cmd = [
    "mpirun",
    "--prtemca", "oob_tcp_if_include", "tailscale0",
    "--mca", "btl_tcp_if_include", "tailscale0",
    "--mca", "btl_tcp_disable_family", "6",
    "--hostfile", machinefile,
    "./execute.sh"
] + self.images + ["--transforms"] + selected + kernels
```

El proceso se lanza en un hilo secundario con `threading.Thread` para que la interfaz permanezca responsiva durante el procesamiento.

---

## Compilación

Como el clúster mezcla arquitecturas, se requieren dos compilaciones:

```bash
# En máquina ARM (aarch64) — nodos ub2, ub4, ub5
mpicc -O2 main_pararell.c -o imgprocP_linux_arm

# En máquina x86_64 — nodos ub0, ub3
mpicc -O2 main_pararell.c -o imgprocP_linux_x86
```

Ambos binarios deben copiarse a `/mirror/img_processor/`. El wrapper también debe tener permisos de ejecución:

```bash
chmod +x execute.sh
```

---

## Estructura del proyecto

```
/mirror/img_processor/
├── functions/
│   ├── bmp_utils.h           # Lectura, escritura y utilidades BMP
│   ├── desenfoque.h          # Desenfoque con summed-area tables
│   ├── gris.h                # Conversión a escala de grises
│   ├── inv_hz.h              # Inversión horizontal
│   └── inv_vt.h              # Inversión vertical
├── img_to_process/           # Imágenes de entrada (50 por nodo)
├── img/                      # Imágenes procesadas de salida
├── logs/                     # Directorio en donde se guardan los logs
├── main_pararell.c           # Procesador distribuido con MPI
├── execute.sh                # Wrapper multi-arquitectura
├── machinefile               # Lista de nodos y slots del clúster
├── machinefile_all           # Lista de nodos y slots que el cluster podria llegar a tener 
├── create_slave.sh           # Script de configuración de nodos trabajadores
├── create_machinefile.sh     # Script de creacion del machinefile
├── mpi_hello.c               # Programa de prueba de conectividad MPI
├── imgprocP_linux_arm        # Binario compilado para ARM (aarch64)
├── imgprocP_linux_x86        # Binario compilado para x86_64
└── gui/
    └── gui.py                # Interfaz gráfica
```

---

## Ejecución

### Verificar conectividad del clúster

```bash
mpirun --hostfile machinefile hostname
```

### Compilar main_pararell.c dependiendo de tu arquitectura

```bash
# En máquina ARM 
mpicc -O2 main_pararell.c -o imgprocP_linux_arm

# En máquina x86_64 
mpicc -O2 main_pararell.c -o imgprocP_linux_x86
```

### Desde la interfaz gráfica

```bash
python gui.py
```

### Desde terminal (sin GUI)

```bash
mpirun --hostfile machinefile ./execute.sh --transforms vg vc hg hc dg dc --kernel-dc 55 --kernel-dg 55
```

Si las imágenes están en `img_to_process/`, no es necesario pasarlas como argumentos: el programa las detecta automáticamente.

### Registro de ejecución (Logs)

Al finalizar cada ejecución, el nodo maestro (a través del código en C `main_pararell.c`) genera de forma automática un archivo de bitácora detallado dentro del directorio `logs/`, nombrado según la fecha y hora de finalización (ej. `run_YYYYMMDD_HHMMSS.log`). Estos archivos son fundamentales para la auditoría, análisis de rendimiento y verificación del balanceo de carga.

El contenido de cada log se estructura en las siguientes secciones:

1. **Metadatos y tiempos:** Fecha y hora exacta de inicio y fin de la ejecución, así como el tiempo total transcurrido medido por el nodo maestro utilizando el reloj de alta resolución `MPI_Wtime()`. Este cálculo refleja el tiempo "wall-clock" (tiempo real de extremo a extremo, incluyendo I/O y red).
2. **Configuración del clúster:** Detalla la ruta del archivo `machinefile` utilizado y presenta un resumen de los hosts activos, mostrando cuántos "slots" aportó cada uno y el número total de tareas que ese host físico completó exitosamente.
3. **Parámetros del trabajo:** Documenta qué transformaciones se solicitaron y qué tamaños de kernel (`dg` y `dc`) se configuraron para los desenfoques.
4. **Distribución de carga (Task distribution):** Un desglose exacto de la cantidad de tareas procesadas por cada proceso individual de MPI (Rank 0, Rank 1, etc.). Esta sección es la evidencia directa del balanceo de carga dinámico bajo demanda, ilustrando cómo los procesos (ranks) alojados en nodos más rápidos asumen más trabajo que los alojados en máquinas más lentas.
5. **Resumen de tareas individuales (Task summary):** Un registro línea por línea de cada operación completada por los trabajadores. Incluye el ID de la tarea, el rank y hostname que la procesó, la ruta de la imagen original, el tipo de transformación aplicada, el archivo de destino y el tiempo exacto en segundos que demoró esa tarea aislada.
6. **Capturas de consola (Stderr):** Almacena cualquier mensaje impreso en la salida de advertencias y errores que pudieran haber ocurrido durante la corrida, facilitando el debugeo.

Ejemplo:

```
MPI image processing log
Started: 2026-06-09 01:50:43
Finished: 2026-06-09 01:51:33
Elapsed (from the execution to all the images being completed): 43.6809 s
Source machinefile: /mirror/img_processor/machinefile
Active machinefile: /mirror/img_processor/machinefile
Active hosts: 2
  - ub0 slots=6 (tasks=5)
  - ub2 slots=8 (tasks=6)
Transforms: vg
Kernel dg: 16
Kernel dc: 16
Return code: 0

-- Task distribution --
Tasks per rank:
  - Rank 0: 0 tasks (host: ub0)
  - Rank 1: 1 tasks (host: ub0)
  - Rank 2: 1 tasks (host: ub0)
  - Rank 3: 1 tasks (host: ub0)
  - Rank 4: 1 tasks (host: ub0)
  - Rank 5: 1 tasks (host: ub0)
  - Rank 6: 1 tasks (host: ub2)
  - Rank 7: 1 tasks (host: ub2)
  - Rank 8: 1 tasks (host: ub2)
  - Rank 9: 0 tasks (host: ub2)
  - Rank 10: 1 tasks (host: ub2)
  - Rank 11: 0 tasks (host: ub2)
  - Rank 12: 1 tasks (host: ub2)
  - Rank 13: 1 tasks (host: ub2)

-- Task summary --
TASK:id=7 rank=1 host=omarchyDesktop image=/mirror/img_processor/img_small/sample95.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample95_vg.bmp elapsed=0.1138
TASK:id=6 rank=2 host=omarchyDesktop image=/mirror/img_processor/img_small/sample94.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample94_vg.bmp elapsed=0.1432
TASK:id=9 rank=4 host=omarchyDesktop image=/mirror/img_processor/img_small/sample97.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample97_vg.bmp elapsed=0.1596
TASK:id=8 rank=3 host=omarchyDesktop image=/mirror/img_processor/img_small/sample96.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample96_vg.bmp elapsed=0.1721
TASK:id=10 rank=5 host=omarchyDesktop image=/mirror/img_processor/img_small/sample98.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample98_vg.bmp elapsed=0.1856
TASK:id=1 rank=13 host=cruzazul image=/mirror/img_processor/img_small/sample9.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample9_vg.bmp elapsed=39.4225
TASK:id=5 rank=12 host=cruzazul image=/mirror/img_processor/img_small/sample93.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample93_vg.bmp elapsed=41.3369
TASK:id=3 rank=8 host=cruzazul image=/mirror/img_processor/img_small/sample91.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample91_vg.bmp elapsed=43.5910
TASK:id=4 rank=10 host=cruzazul image=/mirror/img_processor/img_small/sample92.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample92_vg.bmp elapsed=45.1719
TASK:id=11 rank=7 host=cruzazul image=/mirror/img_processor/img_small/sample99.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample99_vg.bmp elapsed=45.7201
TASK:id=2 rank=6 host=cruzazul image=/mirror/img_processor/img_small/sample90.bmp transform=vg kernel=0 output=/mirror/img_processor/img/sample90_vg.bmp elapsed=45.7371
SUMMARY:tasks=11 ranks=14 images=11


-- Stderr --

```

A nivel de la interfaz gráfica (`gui.py`), al terminar el procesamiento de forma exitosa, la ruta absoluta del log más reciente se guarda en memoria y en consola, lo que permite al usuario o administrador del clúster acudir rápidamente al archivo para revisión.

---

## Resultados

Estos fueron nuestros resultados procesando 250 imagines con 6 transformaciones usando un valor de 55 como kernel de desenfoque tanto en gris como a color.

![](./assets/resultados/results)

Logs:

```
MPI image processing log
Started: 2026-06-07 20:44:58
Finished: 2026-06-07 20:48:33
Elapsed: 178.1415 s
Source machinefile: /mirror/img_processor/machinefile
Active machinefile: /mirror/img_processor/machinefile
Active hosts: 5
  - ub0 slots=6 (tasks=1436)
  - ub2 slots=8 (tasks=13)
  - ub3 slots=4 (tasks=12)
  - ub4 slots=8 (tasks=35)
  - ub5 slots=4 (tasks=4)
Transforms: vg, vc, hg, hc, dg, dc
Kernel dg: 55
Kernel dc: 55
Return code: 0

-- Task distribution --
Tasks per rank:
  - Rank 0: 0 tasks (host: localhost)
  - Rank 1: 266 tasks (host: ub0)
  - Rank 2: 270 tasks (host: ub0)
  - Rank 3: 322 tasks (host: ub0)
  - Rank 4: 303 tasks (host: ub0)
  - Rank 5: 275 tasks (host: ub0)
  - Rank 6: 2 tasks (host: ub2)
  - Rank 7: 1 tasks (host: ub2)
  - Rank 8: 2 tasks (host: ub2)
  - Rank 9: 1 tasks (host: ub2)
  - Rank 10: 2 tasks (host: ub2)
  - Rank 11: 1 tasks (host: ub2)
  - Rank 12: 2 tasks (host: ub2)
  - Rank 13: 2 tasks (host: ub2)
  - Rank 14: 3 tasks (host: ub3)
  - Rank 15: 3 tasks (host: ub3)
  - Rank 16: 3 tasks (host: ub3)
  - Rank 17: 3 tasks (host: ub3)
  - Rank 18: 4 tasks (host: ub4)
  - Rank 19: 4 tasks (host: ub4)
  - Rank 20: 4 tasks (host: ub4)
  - Rank 21: 4 tasks (host: ub4)
  - Rank 22: 4 tasks (host: ub4)
  - Rank 23: 6 tasks (host: ub4)
  - Rank 24: 4 tasks (host: ub4)
  - Rank 25: 5 tasks (host: ub4)
  - Rank 26: 1 tasks (host: ub5)
  - Rank 27: 1 tasks (host: ub5)
  - Rank 28: 1 tasks (host: ub5)
  - Rank 29: 1 tasks (host: ub5)
```


## Resultados durante la presentacion

Estos fueron nuestros resultados procesando 200 imagines con 6 transformaciones usando un valor de 16 como kernel de desenfoque tanto en gris como a color.

![](./assets/resultados/results_presentation.jpeg)

Log

```
MPI image processing log
tmux
Started: 2026-06-09 11:04:41
Finished: 2026-06-09 11:15:52
Elapsed: 668.3998 s
Source machinefile: /mirror/img_processor/machinefile
Active machinefile: /mirror/img_processor/machinefile
Active hosts: 5
  - ub0 slots=6 (tasks=1144)
  - ub2 slots=8 (tasks=8)
  - ub3 slots=4 (tasks=9)
  - ub4 slots=8 (tasks=8)
  - ub5 slots=4 (tasks=31)
Transforms: vg, vc, hg, hc, dg, dc
Kernel dg: 16
Kernel dc: 16
Return code: 0

-- Task distribution --
Tasks per rank:
  - Rank 0: 0 tasks (host: ub0)
  - Rank 1: 241 tasks (host: ub0)
  - Rank 2: 254 tasks (host: ub0)
  - Rank 3: 206 tasks (host: ub0)
  - Rank 4: 222 tasks (host: ub0)
  - Rank 5: 221 tasks (host: ub0)
  - Rank 6: 1 tasks (host: ub2)
  - Rank 7: 1 tasks (host: ub2)
  - Rank 8: 1 tasks (host: ub2)
  - Rank 9: 1 tasks (host: ub2)
  - Rank 10: 1 tasks (host: ub2)
  - Rank 11: 1 tasks (host: ub2)
  - Rank 12: 1 tasks (host: ub2)
  - Rank 13: 1 tasks (host: ub2)
  - Rank 14: 2 tasks (host: ub3)
  - Rank 15: 2 tasks (host: ub3)
  - Rank 16: 2 tasks (host: ub3)
  - Rank 17: 3 tasks (host: ub3)
  - Rank 18: 1 tasks (host: ub4)
  - Rank 19: 1 tasks (host: ub4)
  - Rank 20: 1 tasks (host: ub4)
  - Rank 21: 1 tasks (host: ub4)
  - Rank 22: 1 tasks (host: ub4)
  - Rank 23: 1 tasks (host: ub4)
  - Rank 24: 1 tasks (host: ub4)
  - Rank 25: 1 tasks (host: ub4)
  - Rank 26: 7 tasks (host: ub5)
  - Rank 27: 7 tasks (host: ub5)
  - Rank 28: 9 tasks (host: ub5)
  - Rank 29: 8 tasks (host: ub5)


```


---

## Comparativa de costos: Sistema distribuido vs AWS

### Metodología

La comparación se realizó considerando el escenario definido en el reto: operación durante 8 horas diarias, 5 días por semana, 52 semanas al año, lo que equivale a **2,080 horas por año**.

Para AWS se utilizó AWS Pricing Calculator. Para los sistemas locales se consideró el costo de adquisición del hardware y el costo anual estimado de energía eléctrica.

---

### Configuración utilizada en AWS

Para modelar una arquitectura equivalente al clúster desarrollado se utilizaron los siguientes recursos:

- 1 instancia EC2 para el nodo maestro + 4 instancias para trabajadores
- Tipo de instancia: `c7i.2xlarge`
- Sistema de archivos compartido: Amazon EFS con 100 GB
- Región: US East (N. Virginia)
- Tiempo de uso: 173 horas por mes por instancia

| Concepto | Costo |
|---|---:|
| Costo mensual | $338.80 USD |
| Costo anual | $4,065.60 USD |
| Costo anual (MXN, TC $19) | $77,246 MXN |

---

### Sistemas locales evaluados

Para la comparación se consideró construir clústeres homogéneos de tres equipos del mismo modelo, según los equipos de referencia indicados en el reto.

#### Lenovo ThinkStation P3 Tiny

| Especificación | Detalle |
|---|---|
| Procesador | Intel Core i7-14700 |
| RAM | 16 GB |
| Almacenamiento | 512 GB SSD |
| GPU | NVIDIA T400 |
| Precio por equipo | $32,169 MXN |
| **Costo del clúster (×3)** | **$96,507 MXN** |

Consumo estimado: 250 W — Costo eléctrico anual del clúster: **$5,928 MXN**

---

#### Lanix Titan Mini

| Especificación | Detalle |
|---|---|
| Procesador | Intel Core i3-1215U |
| RAM | 16 GB |
| Almacenamiento | 512 GB SSD |
| Precio por equipo | $9,709 MXN |
| **Costo del clúster (×3)** | **$29,127 MXN** |

Consumo estimado: 50 W — Costo eléctrico anual del clúster: **$1,186 MXN**

---

#### Xtreme PC Gaming Dragonfly

| Especificación | Detalle |
|---|---|
| Procesador | AMD Ryzen 5 8500G |
| RAM | 32 GB |
| Almacenamiento | 1 TB SSD |
| Precio por equipo | $11,719 MXN |
| **Costo del clúster (×3)** | **$35,157 MXN** |

Consumo estimado: 100 W — Costo eléctrico anual del clúster: **$2,371 MXN**

---

### Comparación de costos de operación

| Plataforma | Inversión inicial (MXN) | Costo eléctrico anual (MXN) |
|---|---:|---:|
| AWS | $0 | $77,246 |
| Lenovo ThinkStation P3 Tiny (×3) | $96,507 | $5,928 |
| Lanix Titan Mini (×3) | $29,127 | $1,186 |
| Xtreme PC Gaming Dragonfly (×3) | $35,157 | $2,371 |

### Costo total en el primer año (hardware + electricidad)

| Plataforma | Costo primer año (MXN) |
|---|---:|
| AWS | $77,246 |
| Lenovo ThinkStation P3 Tiny (×3) | $102,435 |
| Lanix Titan Mini (×3) | $30,313 |
| Xtreme PC Gaming Dragonfly (×3) | $37,528 |

### Análisis

AWS elimina la necesidad de adquirir hardware y proporciona infraestructura escalable, pero para una carga de trabajo constante como la de este proyecto, el costo anual de operación en la nube resulta significativamente mayor que el costo energético de operar un sistema local.

La alternativa con menor costo total durante el primer año es el clúster Lanix Titan Mini, seguido por la configuración Xtreme. La Lenovo ThinkStation ofrece mayor capacidad de procesamiento pero implica la inversión inicial más alta. AWS sigue siendo la opción más conveniente cuando la carga de trabajo es variable, temporal o requiere escalabilidad inmediata.

---

## Conclusiones

El proyecto culminó con éxito la transición de un sistema de procesamiento de imágenes paralelo en memoria compartida (OpenMP) a una arquitectura distribuida robusta y funcional sobre MPI. Este cambio representó un salto conceptual significativo, pasando de un paralelismo implícito a una comunicación explícita entre procesos independientes en red. La implementación del modelo maestro/trabajador con distribución dinámica de tareas fue clave para resolver el desbalance de carga inherente a las diferentes complejidades computacionales de las transformaciones, asegurando que los nodos más rápidos del clúster heterogéneo aportaran más trabajo.

La infraestructura, montada sin necesidad de hardware de red especializado, demostró la viabilidad de combinar herramientas modernas como Tailscale para la conectividad VPN, NFS para el almacenamiento compartido y un script wrapper para dar soporte a un entorno multi-arquitectura (x86_64 y ARM). La interfaz gráfica evolucionó de una simple herramienta de prueba a un panel de control integral, capaz de gestionar la ejecución, monitorear el estado del clúster y presentar métricas de rendimiento y costos en tiempo real.

El análisis económico revela una disyuntiva clara: mientras que el clúster local, especialmente en sus configuraciones más económicas, presenta un costo total de propiedad significativamente menor a largo plazo, su rendimiento está intrínsecamente limitado por la latencia de la red. El uso de Tailscale, aunque facilita enormemente la conectividad, introduce una capa de VPN que no puede competir con la red de muy baja latencia y alto ancho de banda de un proveedor como AWS. Por lo tanto, AWS se posiciona como una opción superior cuando el tiempo de ejecución es el factor crítico y el costo recurrente es secundario. En contraste, para cargas de trabajo constantes y predecibles donde el costo operativo es prioritario, un clúster local bien configurado sigue siendo una alternativa económicamente más sostenible.