# Resultados de la verificación funcional

## Versión revisada

La comprobación de conectividad se realizó en la aplicación publicada después del cambio TURN del commit `fe05cdbb61a7de379554773d14fb374849e1f69d`.

- Aplicación: [Detector de fatiga en conductores](https://deteccion-fatiga-conductores-wlbexywfc3r9fpugnbbkch.streamlit.app/).
- Alcance: transmisión de cámara y visualización de fotogramas en la interfaz.

## Observaciones

- El navegador permitió el acceso a la cámara.
- El video en vivo apareció en la aplicación.
- La imagen mostraba el indicador `Estado: Normal` para la escena comprobada.
- Al pulsar **STOP**, la transmisión y la vista previa se detuvieron.

## Interpretación

La prueba confirma que la cámara puede conectarse al despliegue y que la interfaz recibe y muestra video. No confirma que el clasificador detecte correctamente el cierre de ojos ni que la regla de fatiga tenga una tasa de acierto determinada.

No se calcularon métricas de precisión, recall, matriz de confusión ni otras métricas cuantitativas; el repositorio no incluye un conjunto etiquetado de evaluación.