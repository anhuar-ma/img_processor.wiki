# Desarrollo de la aplicación y conexión entre interfaz gráfica y proceso paralelo

Esta sección documenta la relación entre la interfaz gráfica implementada en `gui.py` y el procesador paralelo implementado en `main_pararell.c`. La aplicación se divide en dos capas:

- **Capa gráfica**: permite seleccionar imágenes, elegir transformaciones y capturar parámetros de ejecución.
- **Capa de proceso**: recibe los argumentos, valida la entrada, ejecuta las transformaciones con OpenMP y reporta el tiempo total.

## Flujo general de ejecución

1. El usuario arrastra uno o más archivos `.bmp` en el panel izquierdo.
2. La interfaz guarda las rutas de las imágenes en memoria y las muestra en la lista.
3. El usuario selecciona una o varias transformaciones y, cuando aplica, define el tamaño del kernel para desenfoque.
4. Al presionar **Ejecutar**, la GUI construye el comando para `imgprocP` y lo lanza en un hilo secundario para no bloquear la GUI.
5. `main_pararell.c` interpreta los argumentos, valida las imágenes y activa las tareas paralelas con OpenMP.
6. Al finalizar, el ejecutable imprime el tiempo de ejecución en consola y la GUI lo muestra en el campo correspondiente.

## Elementos gráficos y acción que detonan

| Elemento gráfico | Función en la interfaz | Acción o proceso que detona |
|---|---|---|
| Menú **Acerca de** | Muestra información del proyecto y del equipo | Abre una ventana secundaria con datos del curso, institución, periodo y participantes |
| Menú **Salir** | Cierra la aplicación | Ejecuta `quit()` sobre la ventana principal |
| Panel de arrastre | Zona para cargar imágenes BMP | Registra archivos `.bmp` válidos, evita duplicados y limita la carga a 10 imágenes |
| Lista de archivos | Muestra las imágenes cargadas | Refleja las rutas agregadas y permite seleccionar un archivo para eliminarlo |
| Clic derecho sobre la lista | Elimina una imagen cargada | Quita el elemento seleccionado de la lista y de la colección interna `images` |
| Casilla **Vertical escala de grises** (`vg`) | Selecciona inversión vertical en escala de grises | Marca la transformación `vg` para enviarla al ejecutable |
| Casilla **Vertical escala a colores** (`vc`) | Selecciona inversión vertical a color | Marca la transformación `vc` para enviarla al ejecutable |
| Casilla **Horizontal escala de grises** (`hg`) | Selecciona inversión horizontal en escala de grises | Marca la transformación `hg` para enviarla al ejecutable |
| Casilla **Horizontal escala a colores** (`hc`) | Selecciona inversión horizontal a color | Marca la transformación `hc` para enviarla al ejecutable |
| Casilla **Desenfoque escala de grises** (`dg`) | Selecciona desenfoque en escala de grises | Activa la transformación `dg` y habilita el uso del kernel configurado |
| Casilla **Desenfoque escala a colores** (`dc`) | Selecciona desenfoque a color | Activa la transformación `dc` y habilita el uso del kernel configurado |
| Campo **Kernel** de `dg` | Define el tamaño del kernel para desenfoque en gris | El valor se valida como entero positivo y se envía como `--kernel-dg` |
| Campo **Kernel** de `dc` | Define el tamaño del kernel para desenfoque a color | El valor se valida como entero positivo y se envía como `--kernel-dc` |
| Botón **Todas** | Facilita la selección completa de transformaciones | Marca automáticamente todas las casillas de transformación |
| Campo **Tiempo de ejecución** | Presenta el resultado temporal del procesamiento | Se actualiza con el valor leído desde la salida estándar de `imgprocP` |
| Campo **Ruta de archivos** | Informa la carpeta de salida | Muestra la ruta local del directorio `img/` donde quedan los resultados |
| Botón **Ejecutar** | Inicia el procesamiento | Valida entradas, deshabilita temporalmente la interfaz, construye el comando y ejecuta `imgprocP` en segundo plano |

## Relación entre la GUI y `main_pararell.c`

La GUI no procesa las imágenes directamente. Su trabajo consiste en traducir la selección del usuario a parámetros de línea de comandos.

### Mapeo de parámetros

- Las imágenes cargadas desde el panel se envían como argumentos posicionales: `img1.bmp img2.bmp ...`.
- Las transformaciones seleccionadas se agrupan después del flag `--transforms`.
- Si se activa desenfoque en gris, la GUI agrega `--kernel-dg N`.
- Si se activa desenfoque a color, la GUI agrega `--kernel-dc N`.
- El ejecutable recibe además el número de hilos internamente configurado por defecto en `main_pararell.c`.

### Validaciones en la interfaz

Antes de ejecutar el binario, `gui.py` verifica lo siguiente:

- Debe existir al menos una imagen cargada.
- Debe estar seleccionada al menos una transformación.
- Los valores de kernel deben ser enteros positivos; si la conversión falla, se usa el valor por defecto `16`.
- Mientras se ejecuta el proceso, el botón **Ejecutar** se deshabilita para evitar invocaciones concurrentes.

## Comportamiento del procesador paralelo

`main_pararell.c` recibe los parámetros que construye la GUI y realiza el trabajo pesado:

1. **Parseo de argumentos**: identifica imágenes, transformaciones, kernels y cantidad de hilos.
2. **Validación básica**: si no hay imágenes o no se seleccionó ninguna transformación, termina con error.
3. **Carga de metadatos BMP**: lee el encabezado de cada archivo para preparar el procesamiento.
4. **Ejecución paralela con OpenMP**: crea tareas independientes por imagen y por transformación seleccionada.
5. **Liberación de memoria**: al terminar, libera la información cargada de cada BMP.
6. **Salida estándar**: imprime el tiempo total con el formato `TIEMPO:<valor>` para que la GUI lo pueda interpretar.

## Trazabilidad de procesos

### 1. Carga de imágenes

Cuando el usuario arrastra archivos al panel izquierdo, la GUI:

- filtra únicamente archivos `.bmp`,
- evita duplicados,
- limita la carga a 10 imágenes,
- actualiza la lista visible.

Esto garantiza que el ejecutable reciba solamente entradas válidas.

### 2. Selección de transformaciones

Cada casilla representa una operación concreta del procesador:

- `vg` y `vc` corresponden a inversión vertical en gris y color.
- `hg` y `hc` corresponden a inversión horizontal en gris y color.
- `dg` y `dc` corresponden a desenfoque en gris y color.

La selección se convierte directamente en la lista de códigos que se pasa al flag `--transforms`.

### 3. Configuración de kernel

Los campos de kernel solo aplican a `dg` y `dc`.

- Si el usuario escribe un valor inválido, la interfaz corrige el dato automáticamente.
- El valor final se envía al procesador mediante `--kernel-dg` o `--kernel-dc`.

### 4. Ejecución asíncrona

La GUI utiliza un hilo secundario para llamar al ejecutable, con el objetivo de no congelar la ventana mientras se procesan las imágenes.

Una vez terminado el proceso:

- la GUI lee `TIEMPO:...` desde la salida estándar,
- actualiza el campo **Tiempo de ejecución**,
- muestra la carpeta de salida `img/` en **Ruta de archivos**,
- reactiva el botón **Ejecutar**.

## Resultado esperado

La arquitectura completa permite separar responsabilidades de forma clara:

- `gui.py` administra la experiencia de usuario, la carga de imágenes y la construcción de argumentos.
- `main_pararell.c` concentra el procesamiento de imágenes y el paralelismo.
- La comunicación entre ambos se realiza por línea de comandos y por la salida estándar.

Con esta estructura, la aplicación mantiene una interfaz simple para el usuario y un núcleo de procesamiento independiente, escalable y fácil de documentar.

# Video de explicación


<video src="https://drive.google.com/uc?export=download&id=12ezyDlOGmsO8JeCbN7GijDZD0JyDX85u" controls width="640"></video>
