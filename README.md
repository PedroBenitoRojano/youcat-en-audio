# YOUCAT en audio — reproductor de audiolibros

Web para escuchar cualquier audiolibro: sube tus archivos de audio (MP3, M4A, OGG, WAV…), se guardan en tu navegador y puedes escucharlos con:

- Velocidad de reproducción de 0,75× a 4×
- Saltos de 15 segundos adelante/atrás
- Progreso guardado por capítulo (retomas donde lo dejaste)
- Avance automático al siguiente capítulo
- Controles en la pantalla bloqueada / notificación (Media Session), para escuchar con la pantalla apagada
- Tarjeta «Sigue escuchando»

## Uso

Abre `index.html` en el navegador (o sírvelo con cualquier servidor estático, por ejemplo GitHub Pages) y pulsa «Subir audiolibro». Puedes subir varios archivos a la vez: cada archivo es un capítulo, ordenados por nombre.

Los audios y el progreso se guardan solo en tu dispositivo (IndexedDB + localStorage); no se suben a ningún servidor.

## Origen

Nació como reproductor del audiolibro del YOUCAT (527 preguntas en formato podcast a dos voces) y se generalizó para cualquier audiolibro.
