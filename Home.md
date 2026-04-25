# Procesador de Imágenes BMP con Paralelismo por Tareas

## Descripción del proyecto

Este proyecto implementa un procesador de imágenes en formato BMP que aplica seis transformaciones distintas: inversión horizontal y vertical tanto en color como en escala de grises, y desenfoque por kernel en ambas modalidades.

El objetivo principal es comparar el rendimiento entre una ejecución secuencial y una paralela a nivel de tareas usando OpenMP. En la versión paralela, cada transformación corre como una sección independiente (`#pragma omp parallel sections`), permitiendo que varias de ellas se ejecuten simultáneamente dependiendo de los recursos del equipo.

Para el análisis de rendimiento se probaron configuraciones de 6, 12 y 18 threads sobre tres imágenes de gran formato (más de 2000×2000 píxeles en `.bmp`), midiendo el tiempo de ejecución real en cada caso. Los resultados se documentan junto con las especificaciones del hardware utilizado, capturas del monitor de sistema y una comparativa con los resultados de otros integrantes del equipo.

---

## Transformaciones implementadas

1. Inversión horizontal a color
2. Inversión horizontal en escala de grises
3. Inversión vertical a color
4. Inversión vertical en escala de grises
5. Desenfoque con kernel definido a color
6. Desenfoque con kernel definido en escala de grises

---

## Equipos utilizados

| Nombre | Procesador | Cores | Threads | Frecuencia | RAM | Sistema Operativo |
|---|---|---|---|---|---|---|
| Manuel Eduardo | Intel i7 11ª Gen | 4 | 8 | 3.3 GHz | 16 GB | Windows 11 |
| Juan Daniel | Apple M2 | 8 | 8 | 2.4 GHz | 8 GB | macOS |
| Alejandro | Apple M4 | 10 | 10 | 3.9 GHz | 16 GB | macOS |
| Javier | Apple M2 Pro | 12 | 12 | 3.3 GHz | 16 GB | macOS |
| Anhuar | Ryzen 5 2600X | 6 | 12 | 3.6 GHz | 16 GB | Arch Linux |

---

## Estructura del proyecto

```
img_processor/
├── img/                  # Carpeta de salida (debe existir antes de ejecutar)
├── sample.bmp            # Imagen de entrada
├── main.c                # Versión secuencial
├── main_pararell.c       # Versión paralela con OpenMP
├── bmp_utils.h           # Lectura y escritura de archivos BMP
├── desenfoque.h          # Filtro de desenfoque
├── gris.h                # Conversión a escala de grises
├── inv_hz.h              # Inversión horizontal
└── inv_vt.h              # Inversión vertical
```

---

## Compilación


### Paralelo (macOS con gcc de Homebrew)

```bash
gcc-14 -O2 -fopenmp main_pararell.c -o imgprocP
```

### Paralelo (Linux)

```bash
gcc -O2 -fopenmp main_pararell.c -o imgprocP
```

---

## Ejecución

```bash
./imgprocP      # versión paralela
```

## Entrada

Este programa recibe 3 imagenes de entrada, las cuales deben llamarse `sample1.bmp`, `sample2.bmp`, `sample3.bmp` y estar en el mismo directorio que el archivo principal  `main_pararell.c`.

### Imagenes de entrada

| sample1.bmp | sample2.bmp | sample3.bmp |
|---|---|---|
| ![sample1.bmp](./img/sample1.bmp) | ![sample2.bmp](./img/sample2.bmp) | ![sample3.bmp](./img/sample3.bmp) |

## Salida 

El programa crea como salida 6 imagenes por imagen recibida. Estas se guardan en el directorio `img/`.

### Imagenes  de salida

La columna de imagen original muestra las imagenes de entrada disponibles en el repositorio.

| Original | Inversion horizontal color | Inversion horizontal gris | Inversion vertical color | Inversion vertical gris | Desenfoque color (k=16)| Desenfoque gris (k=16) |
|---|---|---|---|---|---|---|
| ![sample1.bmp](./img/sample1.bmp) | ![sample1_inverted](./img/sample1_inverted.bmp) | ![sample1_inverted_gris](./img/sample1_inverted_gris.bmp) | ![sample1_inverted_vt](./img/sample1_inverted_vt.bmp) | ![sample1_inverted_gris_vt](./img/sample1_inverted_gris_vt.bmp) | ![sample1_desenfoque](./img/sample1_desenfoque.bmp) | ![sample1_desenfoque_gris](./img/sample1_desenfoque_gris.bmp) |
| ![sample2.bmp](./img/sample2.bmp) | ![sample2_inverted](./img/sample2_inverted.bmp) | ![sample2_inverted_gris](./img/sample2_inverted_gris.bmp) | ![sample2_inverted_vt](./img/sample2_inverted_vt.bmp) | ![sample2_inverted_gris_vt](./img/sample2_inverted_gris_vt.bmp) | ![sample2_desenfoque](./img/sample2_desenfoque.bmp) | ![sample2_desenfoque_gris](./img/sample2_desenfoque_gris.bmp) |
| ![sample3.bmp](./img/sample3.bmp) | ![sample3_inverted](./img/sample3_inverted.bmp) | ![sample3_inverted_gris](./img/sample3_inverted_gris.bmp) | ![sample3_inverted_vt](./img/sample3_inverted_vt.bmp) | ![sample3_inverted_gris_vt](./img/sample3_inverted_gris_vt.bmp) | ![sample3_desenfoque](./img/sample3_desenfoque.bmp) | ![sample3_desenfoque_gris](./img/sample3_desenfoque_gris.bmp) |






## Resultados

| Integrante | 6 Threads (s) | 12 Threads (s) | 18 Threads (s) | Mejor configuración |
|---|:---:|:---:|:---:|---|
| Anhuar | 2.117557 | 2.531264 | 2.670283 | 6 threads |
| Manuel Eduardo | 8.12 | 9.08 | 5.6 | 18 threads |
| Javier | 1.544 | 1.918 | 1.904 | 6 threads |
| Juan Daniel | 1.129 | 1.246 | 1.43 | 6 threads |
| Alejandro | 1.503 | 1.120 | 1.205 | 12 threads |

---

## Capturas del monitor de sistema
### 6 Threads
#### Anhuar — Ryzen 5 2600X (Arch Linux)

![Monitor Anhuar 6 threads](./assets/anhuar/monitor_6.png)

#### Manuel Eduardo — Intel i7 11ª Gen (Windows 11)
Windows muestra que se estan utilizando 7 subprocesos porque esta contando el hilo principal que se ocupa para ejecutar el programa

![Monitor Manuel Eduardo 6 threads](./assets/cova/monitor_6.jpg)

#### Javier — Apple M2 Pro

![Monitor Javier 6 threads](./assets/javier/monitor_6.png)

#### Juan Daniel — Apple M2

![Monitor Juan Daniel 6 threads](./assets/daniel/monitor_6.png)

#### Alejandro — Apple M4

![Monitor Alejandro 6 threads](./assets/alejandro/monitor_6.jpg)


### 12 Threads
#### Anhuar — Ryzen 5 2600X (Arch Linux)

![Monitor Anhuar 12 threads](./assets/anhuar/monitor_12.png)

#### Manuel Eduardo — Intel i7 11ª Gen (Windows 11)


![Monitor Manuel Eduardo 12 threads](./assets/cova/monitor_12.png)

#### Javier — Apple M2 Pro

![Monitor Javier 12 threads](./assets/javier/monitor_12.png)

#### Juan Daniel — Apple M2

![Monitor Juan Daniel 12 threads](./assets/daniel/monitor_12.png)

#### Alejandro — Apple M4

![Monitor Alejandro 12 threads](./assets/alejandro/monitor_12.png)


### 18 Threads
#### Anhuar — Ryzen 5 2600X (Arch Linux)

![Monitor Anhuar 18 threads](./assets/anhuar/monitor_18.png)

#### Manuel Eduardo — Intel i7 11ª Gen (Windows 11)
La razón por la que se observan menos subprocesos es que algunos hilos se liberan o finalizan conforme terminan su tarea, por lo que el sistema no siempre muestra al mismo tiempo la cantidad total solicitada.

![Monitor Manuel Eduardo 18 threads](./assets/cova/monitor_18.png)

#### Javier — Apple M2 Pro

![Monitor Javier 18 threads](./assets/javier/monitor_18.png)

#### Juan Daniel — Apple M2

![Monitor Juan Daniel 18 threads](./assets/daniel/monitor_18.png)

#### Alejandro — Apple M4

![Monitor Alejandro 18 threads](./assets/alejandro/monitor_18.png)

## Capturas de tiempos en la terminal.
#### Anhuar — Ryzen 5 2600X (Arch Linux)

![Terminal Anhuar](./assets/anhuar/terminal.png)

#### Manuel Eduardo — Intel i7 11ª Gen (Windows 11)

![Terminal Manuel Eduardo](./assets/cova/terminal.png)

#### Javier — Apple M2 Pro

![Terminal Javier](./assets/javier/terminal.png)

#### Juan Daniel — Apple M2

![Terminal Juan Daniel](./assets/daniel/terminal.png)

#### Alejandro — Apple M4

![Terminal Alejandro](./assets/alejandro/terminal.png)

