# Detector de fatiga en conductores

Aplicación académica para detectar señales de fatiga mediante procesamiento de video y redes neuronales. La interfaz está construida con Streamlit y recibe video desde la cámara del navegador mediante `streamlit-webrtc`.

## Funcionamiento implementado

1. La aplicación localiza rostros con el clasificador Haar de OpenCV.
2. Recorta regiones aproximadas de los ojos y las prepara en escala de grises.
3. `modelo_ojos.keras` clasifica cada región como abierta o cerrada.
4. Si ambos ojos se clasifican como cerrados durante al menos cinco segundos, la interfaz muestra una alerta de fatiga.

`modelo_rostro.keras` se carga al iniciar la aplicación, aunque su predicción está desactivada en el código actual. La detección activa utiliza el modelo de ojos.

## Requisitos

- Python 3.10.12, indicado en `runtime.txt`.
- Paquetes de Python de `requirements.txt`.
- En Linux, paquetes del sistema enumerados en `packages.txt`.
- Cámara y permiso del navegador para acceder a ella.

## Instalación y ejecución

```bash
python -m venv .venv
```

Activa el entorno virtual y luego instala las dependencias:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Abre la dirección local que muestre Streamlit, permite el acceso a la cámara y selecciona **Iniciar detección en tiempo real**.

## Estructura

- `app.py`: interfaz Streamlit y procesamiento de video.
- `modelo_ojos.keras`, `modelo_rostro.keras`: archivos de modelo incluidos en el repositorio.
- `requirements.txt`: dependencias Python.
- `packages.txt`, `runtime.txt`: configuración del entorno de despliegue.
- `.devcontainer/`: configuración de Codespaces/Dev Container.
- `docs/`: documentación, metodología y registro de resultados.

## Estado de la evaluación

Este repositorio no contiene un conjunto de prueba ni métricas de evaluación reproducibles. La alerta es una señal de apoyo y no sustituye la evaluación del conductor ni debe presentarse como una medición clínica o una validación de seguridad vial.