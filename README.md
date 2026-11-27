# SARU — Sistema Automatizado de Reconocimiento de Unidades

Registra solo cada autobús que entra o sale de un patio de transporte público en la CDMX: lo ve con una cámara, lee su número económico y guarda el movimiento. Todo corre en una NVIDIA Jetson junto a la puerta.

`computer-vision` `yolo` `nvidia-jetson` `tensorrt` `object-tracking` `mlops` `edge-ai`

> Caso de estudio sin código, modelos ni datos del cliente. Publicado con autorización de Grupo CISA.

---

## Cómo funciona

```mermaid
flowchart LR
    C["1 · Cámara en la puerta<br/><i>Cámara IP · RTSP</i>"] --> V["2 · ¿Qué vehículo es?<br/><i>M1 · YOLO + ByteTrack</i>"]
    V --> Z["3 · ¿Dónde está el número?<br/><i>M2 · YOLO</i>"]
    Z --> L["4 · Lee el número<br/><i>M3 · YOLO</i>"]
    L --> R["5 · Revisa el número<br/><i>Padrón · PostgreSQL</i>"]
    R -->|siempre| T["6 · Tablero<br/><i>Flask · video en vivo</i>"]
    R -->|siempre| A["7 · Avisos<br/><i>Telegram · WhatsApp</i>"]
    R -->|si hay duda| D["8 · Revisión<br/><i>Gemini o una persona</i>"]

    classDef prod fill:#eef1f4,stroke:#9aa3ad,color:#14171c
    classDef mejora fill:#e7f5ef,stroke:#0e6b5c,color:#0b3d35
    classDef prueba fill:#fdf1e3,stroke:#b5530f,color:#5c2f05
    class C,L,T prod
    class V,Z,R,D mejora
    class A prueba
```

<sub>Gris: en producción · Verde: mejora en curso · Naranja: en prueba</sub>

| Paso | Qué hace | Mejora en curso |
|---|---|---|
| 1. Cámara en la puerta | Graba a cada vehículo que entra o sale del patio | — |
| 2. ¿Qué vehículo es? | Detecta y sigue cada autobús; una línea virtual decide si entra o sale | Distinguir camión, microbús y auto |
| 3. ¿Dónde está el número? | Ubica el número pintado o la calcomanía: frente, lado o atrás | No confundir letreros con el número |
| 4. Lee el número | Lee cada dígito; confirma cuando dos lecturas coinciden | — |
| 5. Revisa el número | Lo compara con la lista de unidades del patio | No inventar números; un segundo lector confirma |
| 6. Tablero | Entradas, salidas y tiempo dentro del patio | — |
| 7. Avisos | Foto y número al equipo en el momento | WhatsApp en modo experimental |
| 8. Revisión | Si la lectura es dudosa, alguien la confirma | Opcional: IA local, sin internet |

Cada camión se registra **una sola vez**, al terminar de cruzar la línea virtual.

## Cómo aprende el sistema · *mi aporte, en revisión*

```mermaid
flowchart LR
    F["Fotos guardadas"] --> S["Casos difíciles<br/>agrupar por pasada,<br/>quitar duplicados"]
    S --> E["Etiquetado<br/>Roboflow"]
    E --> N["Entrenamiento<br/>Google Colab,<br/>división sin fugas"]
    N --> X{"Examen<br/>¿mejor que el actual?"}
    X -->|sí| I["Instalación<br/>TensorRT, con respaldo"]
    X -->|no| R["Se rechaza"]
```

## Equipo

| Equipo | Detalle |
|---|---|
| Cámara IP en la puerta | Full HD (1920×1080), video RTSP en H.265; segunda cámara opcional para ver en vivo |
| NVIDIA Jetson Orin NX Super 16 GB | reComputer con JetPack 7.2, CUDA y TensorRT; disco NVMe para fotos y grabaciones |
| Red local del patio | Conecta la cámara con la Jetson; acceso remoto para mantenimiento |
| Grabación continua | Un archivo por hora; se guardan las últimas 72 horas |

## Librerías y herramientas

| Área | |
|---|---|
| Visión | Ultralytics YOLO (tres modelos YOLO26s), ByteTrack, TensorRT |
| Video | OpenCV con GStreamer (decodificación por hardware), FFmpeg de respaldo |
| Datos y web | PostgreSQL, Flask |
| Despliegue | Docker Compose: visión, grabación y avisos en contenedores separados |
| Reentrenamiento | Roboflow, Google Colab, pytest, NumPy, PyYAML |

## Métricas

| Qué se mide | Cómo |
|---|---|
| Detección | Precisión, recall, mAP@50 y mAP@50:95 por clase |
| Lectura del número | Exactitud del número completo y tasa de error por carácter (CER) |
| Conteo | Cruces omitidos o contados dos veces, contra un video de referencia |
| Rendimiento | Cuadros por segundo de cada modelo (mínimo 15 en M1) y latencia del cruce al registro |
| Regla de aceptación | Un modelo nuevo se rechaza si el recall baja más de 1 punto o cualquier clase pierde más de 3 |
| Consumo medido | Jetson en modo 25 W: ~11 W sin autobús, 14–19 W con autobús; grabación ~0.9 GB por hora |

| 3 | 1,537 | +14 mil | 85 |
|---|---|---|---|
| modelos YOLO en cascada | imágenes etiquetadas (dígitos) | recortes candidatos para el siguiente entrenamiento | pruebas automatizadas del pipeline |

## Mi contribución

Diseñé el ciclo de reentrenamiento: elegir qué fotos vale la pena etiquetar, dividir el dataset sin que una misma pasada caiga en entrenamiento y en prueba, y evaluar cada modelo nuevo contra el actual antes de instalarlo. Está en revisión del equipo antes de integrarse a la rama principal.

- 7 commits en la rama de reentrenamiento
- ~5,800 líneas nuevas entre código, pruebas y documentación
- 85 pruebas automatizadas (pytest, sin GPU)
- 7 diagramas del flujo y un capítulo de la documentación técnica

---

## In English

**SARU — Automated Unit Recognition System.** Logs every bus that enters or leaves a public-transport depot in Mexico City. A camera at the gate feeds an NVIDIA Jetson Orin NX (11–19 W measured), where three YOLO models run in cascade: **M1** detects and tracks the vehicle, **M2** finds where the fleet number is, and **M3** reads its digits. The number is checked against the fleet list, stored in PostgreSQL and shown on a live dashboard; doubtful reads go to a reviewer.

**My part:** the retraining pipeline — picking the hard cases worth labeling, building leak-free dataset splits, and an automatic accept/reject test so a new model only ships if it beats the current one.

Stack: Ultralytics YOLO · ByteTrack · TensorRT · OpenCV/GStreamer · Flask · PostgreSQL · Docker · Roboflow · Google Colab · pytest
