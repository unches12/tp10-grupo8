# YoLo – Panel de control del robot

## Descripción
YoLo es un proyecto escolar que consiste en desarrollar un panel web para controlar un robot mediante una conexión Wi-Fi.

Desde la página web se podrán enviar comandos para controlar sus movimientos y visualizar la cámara del robot.

## Componentes del proyecto
- **App web:** desarrollada con HTML, CSS y JavaScript.
- **Servidor:** utiliza Node.js y Express para recibir los comandos.
- **Broker MQTT:** utiliza Mosquitto para transmitir los comandos al robot.
- **Robot YoLo:** utiliza una placa ESP32-CAM, motores y cámara.

## Comunicación
El sistema utiliza:
- HTTP para comunicar la aplicación web con el servidor.
- MQTT para enviar los comandos desde el servidor hasta el robot.
- HTTP (MJPEG) para transmitir el video directamente desde el robot hasta la aplicación web.

## Archivos del proyecto
- `index.html`: estructura de la página web.
- `styles.css`: diseño y estilos.
- `app.js`: funciones y controles de la aplicación.
- `README.md`: información general del proyecto.

## Cómo abrir la aplicación
1. Descargar o clonar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir `index.html` con Live Server.

**Nota:** la versión inicial de la aplicación permite probar los controles mediante una simulación. La comunicación real con el robot se incorporará durante el desarrollo del proyecto.

## Objetivo
Desarrollar un sistema que permita controlar el robot YoLo desde una aplicación web y comprobar la comunicación entre sus diferentes componentes.