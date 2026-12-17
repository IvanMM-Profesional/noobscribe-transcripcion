# Noobscribe: transcripción de vídeo y audio a texto

> *Aplicación de escritorio que convierte en texto vídeos de TikTok, Instagram y YouTube, o archivos de audio y vídeo del equipo, con Whisper y sin salir de tu PC.*

![Demostración: de archivos a texto en cola](docs/demo.gif)

**Qué problema resuelve**

Sacar las ideas de un vídeo corto o de una grabación obliga a verlo entero y a tomar notas a mano.
Los servicios de transcripción en línea suben el audio a servidores de terceros y suelen cobrar por minuto.
Noobscribe convierte vídeos y audios en texto en el propio PC: enlaces de TikTok, Instagram o YouTube y archivos del equipo.

Código privado; este repositorio es un escaparate.

---

## Vídeo

[▶ Ver la demostración completa (52 s)](https://ivanmm-profesional.github.io/noobscribe-transcripcion/docs/video/noobscribe-transcripcion.mp4) · [MP4 en el repositorio](docs/video/noobscribe-transcripcion.mp4)

## Capturas

| | |
|---|---|
| ![Comprobación del equipo](docs/capturas/01-comprobacion-del-equipo.png) | ![Archivos elegidos](docs/capturas/02-archivos-elegidos.png) |
| *Al abrirse revisa el equipo (modelo de voz, ffmpeg, gráfica, descargador) y ofrece instalar lo que falte desde su fuente oficial.* | *Se eligen enlaces o archivos de vídeo y audio, la carpeta de destino, el modelo, el idioma y el formato.* |
| ![Cola transcribiendo](docs/capturas/03-cola-transcribiendo.png) | ![Texto resultante](docs/capturas/04-texto-resultante.png) |
| *Los trabajos se procesan en cola, uno tras otro, con su progreso y la opción de cancelar.* | *El resultado es un `.md` con título, línea `Fuente:` y el texto. El audio y el vídeo no se guardan.* |
| ![Validación de enlaces](docs/capturas/05-validacion-de-enlaces.png) | |
| *Los enlaces que no son de un vídeo, como perfiles o listas, se rechazan antes de descargar nada.* | |

Demostración con audios de ejemplo generados con voz sintética y transcritos de verdad, en CPU.

## Cómo funciona

- **Entrada:**
  - pegas enlaces, uno por línea, o eliges archivos de vídeo o de audio;
  - cada enlace se valida antes de descargar;
  - los perfiles, las listas, los canales y los directos se rechazan con un aviso claro.
- **Cola de trabajos:** se procesan uno tras otro. De cada elemento descarga solo el audio o lo extrae del archivo, lo transcribe con Whisper y guarda un `.md` o `.txt` con la línea `Fuente:`.
- **Todo en local:**
  - el servidor solo escucha en el propio equipo;
  - los audios temporales se borran al terminar, también si algo falla o se cancela;
  - solo queda el texto y los archivos originales no se tocan.
- **Supervisión humana:**
  - tú eliges qué se transcribe, dónde se guarda y con qué modelo;
  - ves el progreso de cada trabajo y puedes cancelarlo;
  - los errores se explican en lenguaje llano;
  - nunca se sobrescribe un archivo existente.
- **Comprobación del equipo al abrirse:** ofrece descargar lo que falte. Usa la GPU NVIDIA si puede y, si no, el procesador.
- **Instalación por usuario:** sin permisos de administrador ni Python. Si algo falla, la app genera un informe anónimo.

## Tecnologías

- **Aplicación:** Python 3.12 con Flask como servidor local y pywebview sobre Microsoft WebView2 como ventana de escritorio.
- **Voz a texto:** faster-whisper (CTranslate2), en GPU NVIDIA con CUDA o en CPU.
- **Audio:** yt-dlp para descargarlo y ffmpeg para extraerlo de los archivos locales.
- **Interfaz:** HTML, CSS y JavaScript sin marcos de trabajo.
- **Instalador y pruebas:** PyInstaller con un instalador propio para Windows, y pytest.

---

Más proyectos en [github.com/IvanMM-Profesional](https://github.com/IvanMM-Profesional) · [LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b)

© 2026 Iván Miura Márquez. Todos los derechos reservados.
