# Metodología de inferencia implementada

Este documento describe el procesamiento que ejecuta `app.py`. No describe el entrenamiento del modelo.

## Entrada

La cámara del navegador envía video sin audio mediante WebRTC. Cada fotograma se redimensiona a 640 × 480 píxeles y se convierte a escala de grises para localizar el rostro.

## Detección y preparación de los ojos

1. OpenCV aplica el clasificador Haar frontal con `scaleFactor=1.3` y `minNeighbors=5`.
2. Se descartan rostros menores de 128 × 128 píxeles.
3. Dentro de cada rostro se recorta la franja vertical entre 20 % y 50 % de su altura y se divide en dos regiones horizontales aproximadas.
4. Cada región se convierte a escala de grises, se redimensiona a 64 × 64 píxeles, se normaliza dividiendo entre 255 y se entrega al modelo con forma `1 × 64 × 64 × 1`.
5. `modelo_ojos.keras` produce una clase por región. El código interpreta la clase 0 como ojo cerrado; otra clase cuenta como no cerrado.

## Regla de alerta

Si ambos recortes se clasifican como cerrados, comienza un temporizador. Al superar cinco segundos, la interfaz muestra `FATIGA DETECTADA`. Si al menos uno se clasifica como no cerrado, el temporizador se reinicia y el estado vuelve a `Normal`.

## Alcance del método

El procesamiento es una heurística de regiones aproximadas, no un seguimiento anatómico de los ojos. El umbral de cinco segundos está fijado en el código. La verificación funcional de la cámara está documentada en [resultados.md](resultados.md); no equivale a medir la precisión del clasificador.

El repositorio contiene el artefacto de inferencia, pero no scripts ni datos de entrenamiento, particiones, etiquetas o métricas. Por ello, este documento se limita al procedimiento observable en el código y no afirma cómo se entrenó el modelo.