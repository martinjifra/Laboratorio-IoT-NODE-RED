# Conexión e inserción de datos mediante Postman

## Integrantes del equipo

1. Juan José Bedoya
2. Esteban Quesada
3. Juan Diego Perea
4. Paula Andrea Henao
5. Isabela Ramirez Sepulveda
6. Yeraldin Vélez Rojas

## Objetivo de la actividad

Establecer y comprobar la conexión con la base de datos del proyecto mediante el uso de Postman, realizando pruebas de inserción de registros correspondientes a las variables de temperatura y humedad.

## Descripción del trabajo realizado

Como equipo, utilizamos Postman para enviar datos de prueba de temperatura y humedad a través de los mecanismos de comunicación disponibles durante la actividad. El propósito fue comprobar la recepción de los datos y evaluar su almacenamiento como parte del sistema de monitoreo.

## Actividades realizadas

- Revisión de la estructura del proyecto y del mecanismo de conexión previsto para la base de datos.
- Configuración de las peticiones en Postman.
- Preparación de datos de prueba correspondientes a temperatura y humedad.
- Envío de datos mediante Postman como parte de las pruebas de inserción.
- Comprobación de las respuestas obtenidas durante las peticiones.
- Pruebas del proceso de registro de información.

## Herramientas utilizadas

- Postman.
- Visual Studio Code.
- Base de datos contemplada en la actividad.
- Git y GitHub para el trabajo colaborativo.

## Implementación verificada en el repositorio

El proyecto usa Mosquitto como intermediario MQTT y expone el puerto `1883` en Docker Compose. El firmware del ESP32 publica cada lectura por separado, como texto con dos cifras decimales. Node-RED convierte los valores recibidos a números y los muestra en el panel de monitoreo.

| Variable | Tópico MQTT | Unidad |
| --- | --- | --- |
| Temperatura | `clase/esp32/temperatura` | Grados Celsius (°C) |
| Humedad relativa | `clase/esp32/humedad` | Porcentaje (%) |

La configuración habilita la persistencia interna de Mosquitto. En los archivos revisados no se identificó un motor de base de datos para las mediciones ni una ruta HTTP de inserción. [Configuración de servicios](../docker-compose.yml) · [Configuración de Mosquitto](../mosquitto/config/mosquitto.conf) · [Firmware del ESP32](../firmware/esp32-mosquitto/esp32-mosquitto.ino) · [Flujo de Node-RED](../nodered/data/flows.json).

## Resultados

La actividad permitió realizar pruebas de conexión y envío de datos de temperatura y humedad con Postman para evaluar el proceso de registro. Los archivos revisados permiten verificar cómo se reciben y visualizan las lecturas. La inserción efectiva de registros en una base de datos queda sin confirmar con la información disponible.
