# SARU · Sistema Automatizado de Reconocimiento de Unidades

SARU registra entradas y salidas de autobuses en un patio de transporte público de la Ciudad de México. Una cámara capta el vehículo y tres modelos YOLO se reparten la tarea de identificarlo en una NVIDIA Jetson.

[Mi contribución](#mi-contribución) se centra en preparar los datos y evaluar si un modelo nuevo lee mejor el número de la unidad.

> Caso de estudio publicado con autorización de Grupo CISA. No incluye código, modelos ni datos del cliente.

## Cómo funciona

```mermaid
flowchart LR
    C["Cámara"] --> V["M1 · Detectar y seguir el autobús"]
    V --> Z["M2 · Ubicar el número"]
    Z --> L["M3 · Leer cada dígito"]
    L --> R["Contrastar con el padrón"]
    R --> T["Registro y tablero"]
    R --> A["Avisos"]
```

El número económico identifica a cada unidad dentro de la flota. El sistema combina las lecturas de una misma pasada para registrar un solo movimiento cuando el autobús cruza la línea virtual.

## Mi contribución

**Reentrenamiento y evaluación.** Desarrollé en Python un flujo que selecciona casos difíciles, prepara preanotaciones y compara modelos con un conjunto de prueba fijo. El equipo integró el flujo en la rama principal. Mi aportación incluyó **99 pruebas con pytest** y la configuración de GitHub Actions.

Una decisión clave fue dividir los datos por pasada, no por imagen. Si dos fotogramas consecutivos se reparten entre entrenamiento y prueba, el modelo puede reconocer una escena que ya vio. Agruparlos antes de dividir los datos evita ese problema.

```mermaid
flowchart LR
    F["Imágenes por pasada"] --> S["Selección de casos difíciles"]
    S --> E["Preanotación y revisión humana"]
    E --> D["División por pasada"]
    D --> N["Entrenamiento"]
    N --> X["Comparación con el modelo de referencia"]
```

**Revisión de dígitos.** Cuando el número se ve en perspectiva, un recuadro horizontal puede abarcar parte del dígito vecino. Para corregirlo, trabajé en un visor local que permite girar cada recuadro sobre su centro sin mover los demás. El visor conserva los ceros iniciales y exporta las correcciones en JSON.

Al 19 de diciembre de 2026, el visor y el capítulo de documentación siguen en revisión. Pasaron las 11 pruebas de geometría e interfaz del visor. Falta validar la conversión de los recuadros girados antes de usarlos en entrenamiento.

**Avisos.** También contribuí a simplificar el envío de avisos de entrada y salida. El equipo ya integró esa modificación.

## Cómo evaluamos la lectura

En un ejemplo ficticio, si el número es `0047` y el sistema devuelve `047`, la identificación falla aunque solo se haya omitido un carácter. Por eso medimos tanto el acierto del número completo como el error por carácter.

| Pregunta | Métrica |
|---|---|
| ¿Se detectan los objetos correctos? | Precisión, recall y mAP por clase |
| ¿Se identifica la unidad correcta? | Exactitud del número completo y tasa de error por carácter (CER) |
| ¿Se cuenta una sola vez cada cruce? | Omisiones y duplicados frente a un video de referencia |
| ¿Cuánto tarda el registro? | Latencia desde el cruce y cuadros por segundo por modelo |

Las pruebas de software comprueban el comportamiento de las herramientas. Para demostrar una mejora en la lectura hay que comparar los modelos con las mismas imágenes de prueba.

## Tecnologías del equipo

| Área | Herramientas |
|---|---|
| Visión y seguimiento | Ultralytics YOLO, ByteTrack, OpenCV y TensorRT sobre NVIDIA Jetson Orin NX |
| Datos y aplicación | PostgreSQL, Flask y Docker Compose |
| Etiquetado y evaluación | Label Studio, Roboflow, Python, NumPy y Google Colab |
| Pruebas | pytest, GitHub Actions y pruebas del visor en navegador |

## In English

SARU identifies buses at a depot in Mexico City using three YOLO models on an NVIDIA Jetson. I built the Python retraining and evaluation workflow, grouped images by vehicle passage to prevent data leakage and contributed 99 pytest tests with GitHub Actions CI. The team merged that workflow. A separate local annotation tool for rotating individual digit boxes is under review.
