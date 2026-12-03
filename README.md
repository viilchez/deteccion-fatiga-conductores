# Detector de fatiga en conductores

Prototipo académico que procesa video de una cámara en tiempo real para identificar cierre prolongado de los ojos. Usa Streamlit, OpenCV, TensorFlow y WebRTC.

**Aplicación publicada:** [Abrir el detector](https://deteccion-fatiga-conductores-wlbexywfc3r9fpugnbbkch.streamlit.app/)

## Cómo funciona

1. El navegador envía video, sin audio, a la aplicación mediante WebRTC.
2. OpenCV localiza el rostro con un clasificador Haar y recorta regiones aproximadas de los ojos.
3. `modelo_ojos.keras` clasifica cada región como abierta o cerrada.
4. Si ambos ojos se clasifican como cerrados por al menos cinco segundos, la imagen muestra una alerta de fatiga.

## Ejecutar en local

Se requiere Python 3.10 y una cámara cuyo acceso esté permitido en el navegador.

```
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

## Documentación del proyecto

- `docs/documentacion.md`: arquitectura, uso y manejo del video.
- `docs/metodologia.md`: procedimiento de inferencia implementado.
- `docs/resultados.md`: comprobación funcional de la cámara publicada.

## Alcance y limitaciones

La comprobación manual del despliegue confirmó que el video de la cámara llega a la app y que **STOP** detiene la transmisión. Esta prueba verifica la conexión y la visualización, no la precisión del modelo.

El sistema es una demostración académica, no una herramienta clínica ni un sistema validado para decidir si una persona puede conducir. El repositorio no incluye datos etiquetados ni métricas cuantitativas de desempeño.