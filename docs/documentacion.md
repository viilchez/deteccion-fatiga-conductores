# Documentación técnica y de uso

## Propósito y alcance

La aplicación muestra en tiempo real una señal basada en el cierre prolongado de ambos ojos. Es un prototipo académico que depende de una cámara y requiere que el navegador autorice su uso.

## Arquitectura

1. Streamlit presenta la interfaz y activa el componente WebRTC.
2. El navegador envía video, sin audio, al servidor de la aplicación.
3. OpenCV localiza el rostro; el modelo `modelo_ojos.keras` clasifica dos recortes aproximados de ojos.
4. OpenCV dibuja el estado estimado sobre los fotogramas y el componente devuelve el video anotado al navegador.
5. Para conexiones desde redes remotas, la configuración TURN se obtiene con credenciales temporales de Cloudflare.

El punto de entrada es `app.py`. Los modelos se guardan en `modelo_ojos.keras`.

## Instalación y ejecución local

Se usa Python 3.10, según la configuración de despliegue.

```bash
python -m venv .venv
```

Activa el entorno:

- Windows PowerShell: `.venv\Scripts\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

Instala los paquetes e inicia la aplicación:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

En Linux, `packages.txt` enumera las dependencias del sistema.

## Uso

1. Abre [la aplicación publicada](https://deteccion-fatiga-conductores-wlbexywfc3r9fpugnbbkch.streamlit.app/) o la dirección local de Streamlit.
2. Permite el acceso a la cámara cuando el navegador lo solicite.
3. Activa **Iniciar detección en tiempo real** y pulsa **START** en el componente de video.
4. Pulsa **STOP** para terminar la transmisión.

## Configuración del despliegue

Los Secrets de Streamlit Cloud contienen `CLOUDFLARE_TURN_KEY_ID` y `CLOUDFLARE_TURN_KEY_API_TOKEN`. El repositorio no guarda sus valores. Si no están disponibles, la app intenta usar STUN; esa conexión puede no atravesar algunas redes.

## Video y privacidad

La app solicita video y desactiva audio. Los fotogramas se transmiten al servidor para procesarse. El código del repositorio no escribe videos ni capturas en archivos.

## Límites conocidos

El sistema recorta regiones aproximadas de los ojos y usa un umbral fijo de cinco segundos. El repositorio no contiene el conjunto de entrenamiento ni un registro de su procedencia; por eso esta documentación describe la inferencia ejecutada por `app.py` y no atribuye resultados al entrenamiento del modelo.