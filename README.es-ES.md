

# Descargador y Transcriptor de Twitter Spaces

Esta herramienta descarga Twitter Spaces como video y audio, y opcionalmente los transcribe utilizando la API de Google Gemini AI.

## Requisitos previos

1. Python 3.x
2. Paquetes de Python requeridos:
   ```bash
   pip install yt-dlp pydub google-generativeai python-dotenv
   ```
3. FFmpeg (necesario para el procesamiento de audio)
   - En macOS: `brew install ffmpeg`
   - En Ubuntu/Debian: `sudo apt-get install ffmpeg`
   - En Windows: Descárgalo desde el [sitio web de FFmpeg](https://ffmpeg.org/download.html)

4. Clave API de Google AI
   - Crea un archivo `.env` en el directorio del proyecto
   - Agrega tu clave API de Google AI:
     ```
     GOOGLE_AI_API_KEY=your_api_key_here
     ```

## Uso

El script proporciona varias opciones para descargar y procesar Twitter Spaces:

1. Descargar video y crear transcripción (predeterminado):
```bash
python download_transcribe_space.py
```

2. Descargar solo video (sin transcripción):
```bash
python download_transcribe_space.py --no-transcribe
```

3. Extraer solo audio (MP3) y crear transcripción:
```bash
python download_transcribe_space.py --no-video
```

4. Extraer solo audio (sin transcripción):
```bash
python download_transcribe_space.py --no-video --no-transcribe
```

## Archivos de salida

El script genera archivos con un nombre consistente basado en la marca de tiempo de la descarga:
- Archivo de video (si se conserva): `twitter_space_[timestamp].[ext]`
- Archivo MP3 (si es necesario): `twitter_space_[timestamp].mp3`
- Transcripción (si se solicita): `twitter_space_[timestamp].md`

## Características

- Descarga Twitter Spaces en la máxima calidad disponible
- Opción para conservar o descartar el archivo de video
- Extracción automática de MP3 cuando sea necesario
- Transcripción de alta calidad utilizando Google Gemini AI
- Detección de hablantes y marcas de tiempo en las transcripciones
- Indicadores de progreso para cada paso

## Características de la transcripción

La transcripción incluye:
- Identificación de hablantes (etiquetados como Hablante 1, Hablante 2, etc.)
- Marcas de tiempo a lo largo de la conversación
- Formato adecuado y saltos de párrafo
- Salida en Markdown para facilitar la lectura y el compartir

## Manejo de errores

El script incluye un manejo robusto de errores para:
- Fallos en la descarga
- Problemas de conversión de audio
- Errores de transcripción
- Operaciones del sistema de archivos

## Requisitos

Consulta `requirements.txt` para obtener una lista completa de las dependencias de Python.

## Pruebas 

python transcribe_audio.py gauntlet_demo_day_pt1.mp3 --test-duration 1200
