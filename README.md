# Detector de fatiga en conductores

Prototipo académico que procesa video de una cámara en tiempo real para identificar cierre prolongado de los ojos. Usa Streamlit, OpenCV, TensorFlow y WebRTC.

**Aplicación publicada:** [Abrir el detector](https://deteccion-fatiga-conductores-wlbexywfc3r9fpugnbbkch.streamlit.app/)

## Cómo funciona

1. El navegador envía video, sin audio, a la aplicación mediante WebRTC.
2. OpenCV localiza el rostro con un clasificador Haar y recorta regiones aproximadas de los ojos.
3. `modelo_ojos.keras` clasifica cada ojo como abierto o cerrado.
4. Si ambos ojos se detectan cerrados por al menos cinco segundos, la imagen muestra una alerta de fatiga.

`modelo_rostro.keras` también está incluido y se carga al iniciar, pero su predicción no está activada en la implementación actual.

## Ejecutar en local

Se requiere Python 3.10.12 y una cámara cuyo acceso esté permitido en el navegador.

```bash
python -m venv .venv
```

Activa el entorno virtual según tu sistema:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

Instala las dependencias e inicia Streamlit:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Abre la dirección local indicada por Streamlit y selecciona **Iniciar detección en tiempo real**.

## Despliegue y credenciales TURN

La app publicada usa credenciales TURN para conectar la cámara desde redes remotas. En los Secrets de Streamlit Cloud deben configurarse:

```toml
CLOUDFLARE_TURN_KEY_ID = "..."
CLOUDFLARE_TURN_KEY_API_TOKEN = "..."
```

No publiques los valores de estas credenciales ni los agregues al repositorio. Si faltan, la aplicación intenta conectarse solo con STUN y algunas redes pueden bloquear la cámara.

## Archivos principales

- `app.py`: interfaz y procesamiento del video.
- `modelo_ojos.keras`, `modelo_rostro.keras`: artefactos de modelos.
- `requirements.txt`, `packages.txt`, `runtime.txt`: dependencias y entorno de despliegue.
- `docs/`: documentación, metodología y registro de resultados.
- `tests/`: espacio reservado para pruebas; aún no hay pruebas automatizadas.

## Alcance y limitaciones

Es una demostración académica, no una herramienta clínica ni un sistema validado para decidir si una persona puede conducir. El repositorio todavía no incluye un protocolo reproducible ni métricas de evaluación; consulta [docs/resultados.md](docs/resultados.md) y [docs/metodologia.md](docs/metodologia.md).
