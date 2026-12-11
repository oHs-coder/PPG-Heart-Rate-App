# PPG Heart Rate App

![Platform](https://img.shields.io/badge/Platform-Android-green) ![License](https://img.shields.io/badge/License-MIT-green)

> *Android app that estimates heart rate from a 7-second front-camera video using remote photoplethysmography (rPPG): per-frame RGB means, zero-phase Butterworth band-pass filtering and peak detection.*

Proyecto de **Bioinstrumentación 2** (Ingeniería Electrónica, Universidad Distrital Francisco José de Caldas). La app mide la frecuencia cardíaca (FC) con la cámara frontal del celular: la sangre pulsátil bajo la piel cambia ligeramente el color de cada fotograma, y esa variación se procesa como una señal PPG.

📄 [Documentación técnica v1.0 (PDF)](docs/Documentacion_tecnica_AppPPG.pdf)

## Pipeline de procesamiento

1. **Grabación:** 7 s de video, cámara frontal, objetivo de 60 fps (`VideoFrameExtractor`).
2. **Extracción:** promedio de los canales R, G y B de cada fotograma.
3. **Recorte inicial:** se descartan los primeros 2 s (≈ 2·fs fotogramas) para ignorar el transitorio de autoexposición de la cámara.
4. **Filtrado:** pasa-banda por canal, con pasa-altos y pasa-bajos Butterworth de 2.º orden aplicados hacia delante y hacia atrás (*zero-phase*, 4.º orden efectivo y sin desfase neto).
5. **Normalización** a [−1, 1], detección de picos y cálculo de BPM (`PPGProcessor`), con gráficas en `ResultsActivity` / `ChartHelper`.

| Filtro | Tipo | Orden | fc | Implementación |
|---|---|---|---|---|
| Pasa-altos | Butterworth | 2 (4 zero-phase) | 0,4 Hz | IIR forma directa II |
| Pasa-bajos | Butterworth | 2 (4 zero-phase) | 5,0 Hz | IIR forma directa II |

Banda pasante resultante: **0,4–5,0 Hz ⇔ 24–300 lpm**.

Coeficientes del pasa-altos (con `k = tan(π·fc/fs)`): `b0 = b2 = 1/a_denom`, `b1 = −2·b0`, `a_denom = k² + √2·k + 1`. La documentación incluye también el pasa-bajos.

## Estado del repositorio

Este repositorio contiene la **documentación técnica**. **El código fuente de la app Android todavía no está publicado aquí.**

## Autores

Joel Eduardo Reyes Barrios · Hosman Javier Nieto Cruz · Estefanía Polo Molano. Universidad Distrital Francisco José de Caldas, Bogotá.

## Licencia y atribución

[MIT](LICENSE). **Si usas o te basas en este trabajo, menciona a sus autores** ([`CITATION.cff`](CITATION.cff)).
