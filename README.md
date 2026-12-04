# YoLo – Panel de control del robot

## 1. ¿Qué es el proyecto?

YoLo es un proyecto escolar que consiste en desarrollar una aplicación web para controlar un robot mediante una conexión Wi-Fi. Desde la página se podrán enviar comandos para manejar sus movimientos y visualizar la cámara del robot.

### Integrantes y roles
- **Federico Quiroga:** Repositorio.
- **Arisa Tomé:** Coordinación.

## 2. Esquema de red

El sistema está formado por cuatro componentes principales:

- **App web:** desarrollada con HTML, CSS y JavaScript.
- **Servidor:** utiliza Node.js y Express, en el puerto 3000.
- **Broker MQTT:** utiliza Mosquitto, en el puerto 1883.
- **Robot YoLo:** utiliza una placa ESP32-CAM, motores y cámara.

![Esquema de red del proyecto YoLo](esquema-red-yolo.png)

### Comunicación entre componentes

- La aplicación web se comunica con el servidor mediante HTTP.
- El servidor envía los comandos al broker mediante MQTT.
- El broker transmite los comandos al robot mediante MQTT.
- El robot envía el video directamente a la aplicación mediante HTTP (MJPEG).

## 3. Requisitos e instalación

### Requisitos
- Visual Studio Code.
- Git.
- Node.js.
- Mosquitto MQTT.
- Navegador web.

### Instalación
1. Clonar o descargar el repositorio.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Instalar las dependencias del servidor con `npm install`.

**Extensiones de VS Code:**
- Live Server, para visualizar la aplicación web.

**Pendiente:** completar la instalación y configuración del servidor y del broker MQTT cuando se reciban los archivos correspondientes.

## 4. Cómo ejecutarlo y manual de uso

### Aplicación web
1. Abrir el proyecto en Visual Studio Code.
2. Abrir `index.html` con Live Server.
3. Utilizar los botones de la página para probar los controles del robot.

### Controles
- Adelante: el robot avanza.
- Atrás: el robot retrocede.
- Izquierda: gira hacia la izquierda.
- Derecha: gira hacia la derecha.
- Stop: detiene el robot.

**Importante:** actualmente los controles funcionan mediante una simulación. La conexión con el robot real está pendiente.

## 5. Captura de la aplicación funcionando

![Aplicación YoLo funcionando](captura-yolo.png)

## Archivos del proyecto

- `index.html`: estructura de la página.
- `styles.css`: diseño y estilos.
- `app.js`: funciones y controles de la aplicación.
- `README.md`: documentación del proyecto.

## Objetivo

Lograr controlar el robot YoLo desde una aplicación web y comprobar la comunicación entre todos sus componentes.