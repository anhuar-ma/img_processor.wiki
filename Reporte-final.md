# Sistema Distribuido de Procesamiento de Imágenes BMP

## Descripción general

Este documento describe la implementación final del sistema distribuido de procesamiento de imágenes desarrollado como entregable final de la materia TC3003. El sistema toma como base el procesador de imágenes construido en la evaluación intermedia —que usaba OpenMP para paralelismo en memoria compartida dentro de una sola máquina— y lo escala a una red de computadoras que trabajan en conjunto para procesar hasta 600 imágenes en formato BMP de gran formato, aplicando las seis transformaciones disponibles de forma distribuida.

El cambio central respecto a la entrega anterior es la sustitución de OpenMP por **MPI (MPICH)** como mecanismo de paralelismo. Mientras que OpenMP reparte trabajo entre los núcleos de un mismo procesador, MPI permite distribuir tareas entre procesos que corren en máquinas físicamente distintas, cada una con su propia memoria y sistema operativo.

---

## Arquitectura del sistema

El sistema sigue el modelo **maestro/trabajador** (*master/worker*). Uno de los procesos MPI (rank 0) actúa como maestro: no procesa imágenes directamente, sino que administra una cola de tareas y las reparte bajo demanda entre los demás procesos (trabajadores). Cada trabajador solicita una tarea, la ejecuta y vuelve a pedir otra hasta que el maestro le indica que no hay más trabajo.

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
              (carpeta compartida de salida)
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

MPI se configuró explícitamente para usar la interfaz de Tailscale (`tailscale0`) y evitar que seleccionara interfaces de red incorrectas. Esto se refleja en el comando que construye la GUI:

```
mpirun --prtemca oob_tcp_if_include tailscale0
       --mca btl_tcp_if_include tailscale0
       --mca btl_tcp_disable_family 6
       --hostfile machinefile
       ./execute.sh ...
```

### Carpeta compartida `/mirror/`

Todos los nodos del clúster acceden a una carpeta compartida montada en `/mirror/`. Esta carpeta contiene los binarios del procesador, las imágenes de entrada en `img_to_process/` y el directorio de salida `img/`. Que todos los nodos lean y escriban en el mismo lugar garantiza que las imágenes procesadas queden centralizadas independientemente de qué nodo ejecutó cada tarea.

### Archivo `machinefile`

El archivo `machinefile` lista los nodos disponibles en el clúster y el número de slots (procesos) que cada uno puede ejecutar. La GUI lo lee al iniciarse para mostrar el estado del clúster y determinar cuántos procesos lanzar con `mpirun`.

### Soporte multi-arquitectura con `execute.sh`

El clúster mezcla máquinas con arquitecturas distintas. Para que `mpirun` pueda usar el mismo punto de entrada en todos los nodos, se desarrolló el wrapper `execute.sh`, que detecta en tiempo de ejecución si el nodo es `aarch64` (ARM) o `x86_64` y lanza el binario correspondiente:

```bash
if [ "$ARCH" = "aarch64" ]; then
    exec /mirror/img_processor/imgprocP_linux_arm "$@"
elif [ "$ARCH" = "x86_64" ]; then
    exec /mirror/img_processor/imgprocP_linux_x86 "$@"
fi
```

Esto implica que el código C debe compilarse dos veces, una por arquitectura, y ambos binarios deben estar disponibles en la ruta compartida.

---

## Evolución del código respecto a la entrega intermedia

### De `omp task` a MPI maestro/trabajador

En la entrega intermedia el paralelismo se lograba con `#pragma omp parallel` y `#pragma omp task` dentro de un solo proceso. En la versión final, cada proceso MPI es independiente y tiene su propia memoria, por lo que la distribución de trabajo requiere comunicación explícita.

La razón de elegir distribución dinámica en lugar de repartir imágenes de forma estática por rango es el desbalance de carga: el desenfoque es considerablemente más lento que las inversiones. Si el trabajo se dividiera en bloques fijos, los nodos asignados con tareas de desenfoque terminarían mucho más tarde. Con el modelo de solicitud bajo demanda, los nodos rápidos simplemente procesan más tareas.

### Mejora al algoritmo de desenfoque

La función de desenfoque se reescribió para usar **tablas de suma prefija** (*summed-area tables* o *integral images*). En la versión anterior el desenfoque calculaba la media de cada vecindad con un doble bucle de `O(k²)` operaciones por píxel, haciendo que kernels grandes fueran muy lentos.

La nueva versión construye una tabla donde cada celda almacena la suma acumulada de todos los píxeles desde el origen hasta esa posición. Con esa tabla, el promedio de cualquier rectángulo se obtiene con exactamente cuatro accesos y tres operaciones aritméticas, independientemente del tamaño del kernel. El costo total pasa de `O(W × H × k²)` a `O(W × H)`, lo que representa una mejora significativa para imágenes grandes y kernels amplios.

Para la variante a color se construyen tres tablas (una por canal B, G, R). Para la variante en escala de grises se construye una sola tabla sobre el valor de gris calculado con la fórmula ponderada `(21R + 72G + 7B) / 100`.

### Capacidad ampliada

El número máximo de imágenes por ejecución pasó de 10 a **600**. Si no se pasan imágenes por línea de comandos, el programa escanea automáticamente el directorio `img_to_process/` y carga todos los archivos `.bmp` que encuentre, ordenados alfabéticamente para garantizar un procesamiento reproducible.

---

## Interfaz gráfica — versión final

La interfaz gráfica se desarrolló en Python con `tkinter` y `tkinterdnd2`, manteniendo el estilo visual de la entrega intermedia pero con funcionalidades considerablemente ampliadas.

### Nuevas capacidades respecto a la versión intermedia

**Carga de imágenes por carpeta.** Además del drag and drop de archivos individuales, la interfaz incorpora un botón para seleccionar una carpeta completa. Al hacerlo, carga automáticamente todos los archivos `.bmp` que contenga, hasta el límite de 600.

**Panel del clúster.** Al iniciarse, la GUI lee el `machinefile` y muestra la lista de nodos disponibles con sus slots. Esto permite al usuario verificar qué máquinas están configuradas antes de ejecutar.

**Métricas de rendimiento en tiempo real.** Durante y después del procesamiento la interfaz muestra:
- Rendimiento en bytes por segundo (notación científica)
- ETA estimado basado en el throughput medido
- Barra de progreso que avanza mientras transcurre el tiempo estimado
- Porcentaje de progreso total

**Comparativa de costos.** La interfaz calcula y muestra tres valores económicos: el costo anual estimado de operar el sistema local (basado en consumo eléctrico de 250 W, tarifa de $0.20 USD/kWh y 2080 horas de operación al año), el costo equivalente en AWS (a $0.35 USD/hora), y la diferencia entre ambos. Esto da contexto económico al sistema distribuido propuesto.

**Carpetas de entrada y salida visibles.** Dos campos muestran permanentemente la ruta de donde provienen las imágenes y dónde se guardarán los resultados (`/mirror/img_processor/img`).

### Construcción del comando MPI

Cuando el usuario presiona Ejecutar, la GUI construye el comando completo:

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

El número de procesos lo determina la suma de slots del `machinefile`, aunque puede sobreescribirse con la variable de entorno `MPI_NP`. El proceso se lanza en un hilo secundario con `threading.Thread` para que la interfaz permanezca responsiva durante el procesamiento.

---

## Compilación

Como el clúster mezcla arquitecturas, se requieren dos compilaciones:

```bash
# En máquina ARM (aarch64)
mpicc -O2 main_pararell.c -o imgprocP_linux_arm

# En máquina x86_64
mpicc -O2 main_pararell.c -o imgprocP_linux_x86
```

Ambos binarios deben copiarse a `/mirror/img_processor/` para que `execute.sh` los encuentre. El script wrapper también debe tener permisos de ejecución:

```bash
chmod +x execute.sh
```

---

## Estructura del proyecto

```
img_processor/
├── functions/
│   ├── bmp_utils.h         # Lectura, escritura y utilidades BMP
│   ├── desenfoque.h        # Desenfoque con summed-area tables
│   ├── gris.h              # Conversión a escala de grises
│   ├── inv_hz.h            # Inversión horizontal
│   └── inv_vt.h            # Inversión vertical
├── assets/
│   └── logos/
│       └── tec_logo.png    # Logo del Tec para la GUI
├── img_to_process/         # Imágenes de entrada (leídas por el C)
├── img/                    # Imágenes procesadas de salida
├── main_pararell.c         # Procesador distribuido con MPI
├── execute.sh              # Wrapper multi-arquitectura
├── machinefile             # Lista de nodos y slots del clúster
├── gui.py                  # Interfaz gráfica
└── mpi_hello.c             # Programa de prueba de conectividad MPI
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
mpirun --hostfile machinefile ./execute.sh --transforms vg vc hg hc dg dc --kernel-dg 16 --kernel-dc 16
```

Si las imágenes están en `img_to_process/`, no es necesario pasarlas como argumentos: el programa las detecta automáticamente.

---

## Resultados

> Falta obtener los resultados

---

## Comparativa de costos: Sistema distribuido vs AWS

### Metodología

Como parte de la evaluación final, se realizó una comparación entre el costo de operar el sistema distribuido desarrollado por el equipo y el costo equivalente de ejecutar la misma carga de trabajo en infraestructura de AWS.

La comparación se realizó considerando el escenario solicitado en el reto:

- Operación durante 8 horas diarias.
- 5 días por semana.
- 52 semanas por año.

Esto equivale a:

```
8 × 5 × 52 = 2080 horas por año
```

o aproximadamente 173 horas por mes.

Para AWS se utilizó AWS Pricing Calculator, mientras que para los sistemas locales se consideró el costo de adquisición del hardware y el costo anual estimado de energía eléctrica.

---

### Configuración utilizada en AWS

El sistema distribuido desarrollado utiliza un nodo maestro y cuatro nodos trabajadores ejecutando MPI. Para modelar esta arquitectura en AWS se utilizaron los siguientes recursos:

- 1 instancia EC2 para el nodo maestro.
- 4 instancias EC2 para los nodos trabajadores.
- Instancias tipo `c7i.2xlarge`.
- Sistema de archivos compartido Amazon EFS con 100 GB de almacenamiento.
- Región: US East (N. Virginia).
- Tiempo de uso: 173 horas por mes por instancia.

Los costos obtenidos mediante AWS Pricing Calculator fueron:

| Concepto | Costo |
|-----------|-----------:|
| Costo mensual | $338.80 USD |
| Costo anual | $4,065.60 USD |

Tomando un tipo de cambio aproximado de 19 MXN/USD:

```
4,065.60 × 19 = 77,246.40 MXN/año
```

Por lo tanto, el costo anual estimado de ejecutar el sistema distribuido en AWS es de aproximadamente **$77,246 MXN**.

---

### Sistemas locales evaluados

Para realizar una comparación justa se consideró la construcción de clústeres homogéneos formados por tres equipos del mismo modelo.

#### Lenovo ThinkStation P3 Tiny

**Características**

- Intel Core i7-14700
- 16 GB RAM
- 512 GB SSD
- NVIDIA T400

**Costo por equipo**

```
$32,169 MXN
```

**Costo del clúster**

```
3 × 32,169 = 96,507 MXN
```

---

#### Lanix Titan Mini

**Características**

- Intel Core i3-1215U
- 16 GB RAM
- 512 GB SSD

**Costo por equipo**

```
$9,709 MXN
```

**Costo del clúster**

```
3 × 9,709 = 29,127 MXN
```

---

#### Xtreme PC Gaming Dragonfly

**Características**

- AMD Ryzen 5 8500G
- 32 GB RAM
- 1 TB SSD

**Costo por equipo**

```
$11,719 MXN
```

**Costo del clúster**

```
3 × 11,719 = 35,157 MXN
```

---

### Estimación de consumo eléctrico

A diferencia de una estimación uniforme de 250 W para todos los equipos, se utilizó una aproximación basada en las características de cada plataforma.

Se consideró:

- Operación anual: 2080 horas.
- Tarifa eléctrica: $0.20 USD/kWh.
- Tipo de cambio: 19 MXN/USD.

#### Lenovo ThinkStation P3 Tiny

Potencia estimada:

```
250 W
```

Consumo anual:

```
0.25 × 2080 = 520 kWh
```

Costo anual por equipo:

```
520 × 0.20 = 104 USD
```

Costo anual del clúster:

```
104 × 3 = 312 USD
```

Conversión:

```
312 × 19 = 5,928 MXN/año
```

---

#### Lanix Titan Mini

Potencia estimada:

```
50 W
```

Consumo anual:

```
0.05 × 2080 = 104 kWh
```

Costo anual por equipo:

```
104 × 0.20 = 20.8 USD
```

Costo anual del clúster:

```
20.8 × 3 = 62.4 USD
```

Conversión:

```
62.4 × 19 = 1,186 MXN/año
```

---

#### Xtreme PC Gaming Dragonfly

Potencia estimada:

```
100 W
```

Consumo anual:

```
0.10 × 2080 = 208 kWh
```

Costo anual por equipo:

```
208 × 0.20 = 41.6 USD
```

Costo anual del clúster:

```
41.6 × 3 = 124.8 USD
```

Conversión:

```
124.8 × 19 = 2,371 MXN/año
```

---

### Comparación de costos de operación

| Plataforma | Inversión inicial (MXN) | Costo eléctrico anual (MXN) |
|------------|-----------------------:|----------------------------:|
| AWS | 0 | 77,246 |
| Lenovo ThinkStation P3 Tiny (3 equipos) | 96,507 | 5,928 |
| Lanix Titan Mini (3 equipos) | 29,127 | 1,186 |
| Xtreme PC Gaming Dragonfly (3 equipos) | 35,157 | 2,371 |

---

### Comparación considerando el primer año

La siguiente tabla considera tanto la inversión inicial del hardware como el costo energético anual.

| Plataforma | Costo primer año (MXN) |
|------------|----------------------:|
| AWS | 77,246 |
| Lenovo ThinkStation P3 Tiny | 102,435 |
| Lanix Titan Mini | 30,313 |
| Xtreme PC Gaming Dragonfly | 37,528 |

---

### Análisis

Los resultados muestran que AWS elimina la necesidad de adquirir hardware y proporciona una infraestructura altamente escalable. Sin embargo, para una carga de trabajo relativamente constante como la utilizada en este proyecto, el costo anual de operación en la nube resulta significativamente mayor que el costo energético de operar un sistema distribuido local.

La alternativa con menor costo total durante el primer año es el clúster basado en equipos Lanix Titan Mini, seguido por la configuración Xtreme PC Gaming Dragonfly. Por otro lado, la configuración Lenovo ThinkStation P3 Tiny representa la opción con mayor capacidad de procesamiento, aunque también implica la inversión inicial más elevada.

Desde una perspectiva académica y para cargas de trabajo predecibles, los resultados sugieren que un sistema distribuido construido con hardware comercial puede ser una alternativa económicamente viable frente a soluciones en la nube. Sin embargo, AWS continúa ofreciendo ventajas importantes en disponibilidad, mantenimiento, administración remota y escalabilidad bajo demanda, características que pueden justificar su costo en entornos empresariales.

## Conclusiones

El paso de OpenMP a MPI representa un cambio importante, de paralelismo implícito dentro de una máquina a comunicación explícita entre procesos independientes. La elección del modelo maestro/trabajador con distribución dinámica resolvió el problema de desbalance de carga entre transformaciones de diferente peso computacional. La combinación de Tailscale para la red, una carpeta compartida para los datos y un script wrapper para la compatibilidad multi-arquitectura permitió montar el clúster sin infraestructura de red especializada. La interfaz gráfica evolucionó de una herramienta de prueba local a un panel de control que muestra el estado del clúster, métricas de rendimiento y una comparativa económica que contextualiza la viabilidad del sistema distribuido frente a alternativas en la nube.