# Sistema Distribuido de Procesamiento de Imágenes BMP

## Descripción general

Este documento describe la implementación final del sistema distribuido de procesamiento de imágenes desarrollado como entregable final de la materia TC3003. El sistema toma como base el procesador de imágenes construido en la evaluación intermedia —que usaba OpenMP para paralelismo en memoria compartida dentro de una sola máquina— y lo escala a una red de cinco computadoras que trabajan en conjunto para procesar hasta 600 imágenes en formato BMP de gran formato, aplicando las seis transformaciones disponibles de forma distribuida.

El cambio central respecto a la entrega anterior es la sustitución de OpenMP por **MPI (MPICH)** como mecanismo de paralelismo. Mientras que OpenMP reparte trabajo entre los núcleos de un mismo procesador, MPI permite distribuir tareas entre procesos que corren en máquinas físicamente distintas, cada una con su propia memoria y sistema operativo.

---

## Nodos del clúster

El clúster está formado por cinco nodos. Uno de ellos actúa como maestro (ub0) y los cuatro restantes como trabajadores. Todos los nodos trabajadores corren Ubuntu sobre máquinas virtuales alojadas en los equipos físicos de cada integrante.

| Nodo | Integrante | IP Tailscale | Sistema operativo (VM) | Procesador | RAM (VM) | Cores (VM) | Slots MPI |
|------|------------|:------------:|------------------------|------------|:--------:|:----------:|:---------:|
| ub0 | Anhuar | 100.67.54.127 | Arch Linux | AMD Ryzen 5 2600X (12c @ 3.60 GHz) | 16 GB | 12 | 6 |
| ub2 | Juan Daniel | 100.115.241.42 | Ubuntu 26.04 LTS | Apple M2 (8c) — VM sobre macOS Sonoma | 6 GB | 8 | 8 |
| ub3 | Manuel Eduardo | 100.118.232.35 | Ubuntu | Intel Core i7-11370H @ 3.30 GHz | 8 GB | 4 | 4 |
| ub4 | Javier | 100.84.75.91 | Ubuntu | Apple M2 Pro (12c @ 3.5 GHz) — VM sobre macOS Tahoe | 12 GB | 8 | 8 |
| ub5 | Alejandro | 100.115.37.99 | Ubuntu 26.04 LTS | Apple M4 (10c) — VM sobre macOS Sequoia | 8 GB | 4 | 4 |

**Total de slots disponibles: 30**

El nodo maestro (ub0) es la única máquina que corre directamente sobre el hardware sin capa de virtualización. Los nodos ub2, ub4 y ub5 son máquinas virtuales corriendo sobre Macs con procesadores ARM, lo que introdujo el requerimiento de compilar el procesador para dos arquitecturas distintas.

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

Los slots de cada nodo se definieron en función de los cores asignados a cada VM, dejando un margen para no saturar el sistema operativo huésped.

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

### Capacidad ampliada

El número máximo de imágenes por ejecución pasó de 10 a **600**. Si no se pasan imágenes por línea de comandos, el programa escanea automáticamente el directorio `img_to_process/` y carga todos los archivos `.bmp` que encuentre, ordenados alfabéticamente para garantizar un procesamiento reproducible.

---

## Transformaciones implementadas

Cada imagen procesada genera seis archivos de salida identificados por su sufijo:

| Sufijo | Transformación |
|--------|---------------|
| `_gris` | Escala de grises |
| `_hc` | Espejo horizontal a color |
| `_vc` | Espejo vertical a color |
| `_hg` | Espejo horizontal en escala de grises |
| `_vg` | Espejo vertical en escala de grises |
| `_dc` | Desenfoque a color (kernel 55–155) |

Ejemplo: `foto.bmp` → `foto_gris.bmp`, `foto_hc.bmp`, `foto_vc.bmp`, `foto_hg.bmp`, `foto_vg.bmp`, `foto_dc.bmp`

---

## Interfaz gráfica — versión final

La interfaz gráfica se desarrolló en Python con `tkinter` y `tkinterdnd2`, manteniendo el estilo visual de la entrega intermedia pero con funcionalidades considerablemente ampliadas.

### Capacidades de la versión final

**Carga de imágenes por carpeta.** Además del drag and drop de archivos individuales, la interfaz incorpora un botón para seleccionar una carpeta completa. Al hacerlo, carga automáticamente todos los archivos `.bmp` que contenga, hasta el límite de 600.

**Panel del clúster.** Al iniciarse, la GUI lee el `machinefile` y muestra la lista de nodos disponibles con sus slots, permitiendo verificar qué máquinas están conectadas antes de ejecutar.

**Métricas de rendimiento en tiempo real.** Durante y después del procesamiento la interfaz muestra rendimiento en bytes por segundo en notación científica, ETA estimado, barra de progreso y porcentaje de avance.

**Comparativa de costos.** La interfaz calcula y muestra el costo anual estimado de operar el sistema local vs AWS, basado en consumo eléctrico (250 W, tarifa $0.20 USD/kWh) y 2,080 horas de operación al año.

**Carpetas de entrada y salida visibles.** Dos campos muestran permanentemente la ruta de las imágenes de entrada y la carpeta de resultados (`/mirror/img_processor/img`).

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
├── main_pararell.c           # Procesador distribuido con MPI
├── execute.sh                # Wrapper multi-arquitectura
├── machinefile               # Lista de nodos y slots del clúster
├── create_slave.sh           # Script de configuración de nodos trabajadores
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
mpirun --hostfile machinefile mpi_hello.c
```

### Desde la interfaz gráfica

```bash
python gui.py
```

### Desde terminal (sin GUI)

```bash
mpirun --hostfile machinefile ./execute.sh --transforms vg vc hg hc dg dc --kernel-dc 55
```

Si las imágenes están en `img_to_process/`, no es necesario pasarlas como argumentos: el programa las detecta automáticamente.

---

## Resultados

> ⚠️ *Pendiente de completar con los tiempos de ejecución y métricas de throughput obtenidos durante las pruebas del sistema distribuido.*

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

El paso de OpenMP a MPI representa un cambio conceptual importante: de paralelismo implícito dentro de una máquina a comunicación explícita entre procesos independientes en red. La elección del modelo maestro/trabajador con distribución dinámica resolvió el problema de desbalance de carga entre transformaciones de diferente peso computacional. La combinación de Tailscale para la red, NFS para la carpeta compartida y un script wrapper para la compatibilidad multi-arquitectura permitió montar el clúster sin infraestructura de red especializada. La interfaz gráfica evolucionó de una herramienta de prueba local a un panel de control que muestra el estado del clúster, métricas de rendimiento en tiempo real y una comparativa económica que contextualiza la viabilidad del sistema distribuido frente a alternativas en la nube.