# Laboratorio-IoT-NODE-RED
- Martin Jimenez Franco
- Juan Esteban Lopez Lopez
- Juan Esteban Sanchez Lazcano
- Sofía Molano Gálvez
- Alejandro Rengifo Franco

# Ingesta y Almacenamiento de Datos IoT: Postman, Node-RED e InfluxDB en Docker

Este repositorio documenta el desarrollo de nuestro módulo encargado de la recepción, procesamiento y almacenamiento de datos en una base de datos no relacional de series temporales (*InfluxDB) desplegada mediante contenedores en **Docker*.

---

## 1. Descripción General del Trabajo Realizado

Nuestro trabajo consistió en construir el flujo completo de ingesta y persistencia de datos simulados:

1. *Simulación de envío mediante Postman:* Se enviaron peticiones HTTP con método *POST* en formato *JSON* directamente hacia los endpoints expuestos en *Node-RED*.
2. *Arquitectura de módulos en Node-RED:* Se diseñó el flujo interno compuesto por nodos de entrada *http in, nodos de procesamiento (function*) y nodos de respuesta/salida (http response e influxdb out).
3. *Transformación de datos:* Dentro de las funciones de Node-RED se recibieron los objetos JSON provenientes de las peticiones POST, se extrajeron y convirtieron sus valores a formato numérico y se estructuraron con el formato requerido por InfluxDB.
4. *Almacenamiento en InfluxDB (Docker):* Los datos procesados se enviaron a través del puerto *8086* hacia nuestra instancia de *InfluxDB* corriendo en contenedores *Docker*, permitiendo almacenar y visualizar las series temporales de cada equipo.

---

## 2. Arquitectura de Módulos

```text
[Postman]
   │  Petición HTTP POST (Body en formato JSON)
   ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Node-RED (:1880)                        │
│                                                                 │
│  [http in (POST)] ──► [function] ──► [influxdb out]             │
│         │              (Convierte JSON     │                    │
│         │               a números y        │                    │
│         ▼               arma payload)      │                    │
│  [http response (200)]                     │                    │
└────────────────────────────────────────────┼────────────────────┘
                                             │  Envío de datos
                                             │  Puerto :8086
                                             ▼
                                  ┌─────────────────────┐
                                  │   Docker Container  │
                                  │     InfluxDB v2     │
                                  │ (Base de Datos NoSQL│
                                  │  Series Temporales) │
                                  └─────────────────────┘
```
## 3. Componentes Implementados en Node-RED

3.1. Entrada HTTP (http in) y Respuesta (http response)
http in: Configurado con el método POST para escuchar directamente las solicitudes enviadas desde Postman (por ejemplo, /clase/equipo1/temperatura, /clase/equipo1/humedad o /clase/equipo2/datos).

http response: Conectado para cerrar cada ciclo HTTP devolviendo el estado 200 OK a Postman tras recibir la petición.

3.2. Nodos de Procesamiento (function)
Las funciones reciben el msg.payload en formato JSON desde el nodo http in, convierten los valores recibidos a tipo numérico (Number(...)) y organizan el arreglo con los campos numéricos (fields) y las etiquetas de identificación (tags) que espera InfluxDB:
```text
const body = (typeof msg.payload === "object" && msg.payload !== null)
    ? msg.payload
    : {};

const temp = Number(body.temperatura);
const hum = Number(body.humedad);

if (Number.isNaN(temp) || Number.isNaN(hum)) {
    node.warn("Datos numéricos no válidos en la petición POST");
    return null;
}

msg.payload = [
    {
        temperatura: temp,
        humedad: hum,
        rssi: body.rssi !== undefined ? Number(body.rssi) : -65
    },
    {
        device_id: "esp32_equipo_2",
        ubicacion: "laboratorio_equipo_2"
    }
];

return msg;
```
3.3. Salida hacia InfluxDB (puerto 8086)
El nodo de salida conecta Node-RED con el contenedor de InfluxDB a través de http://localhost:8086 (o el nombre del servicio en la red de Docker) utilizando el token de acceso y el bucket configurado.

## 4. Prueba de Envío desde Postman
Para validar el funcionamiento del flujo se realizaron peticiones POST desde Postman con la siguiente estructura:

Método: POST

URL: http://localhost:1880/clase/equipo2/datos

Body (raw → JSON):
```text
JSON
{
  "temperatura": 24,
  "humedad": 60
}
```
## 5. Resultados Observados en el Proyecto
Persistencia en tiempo real: Cada petición POST enviada desde Postman atravesó el flujo de Node-RED, transformó sus valores a formato numérico y quedó registrada al instante en InfluxDB a través del puerto 8086.

Consultas y gráficas por equipo: Gracias a la indexación mediante etiquetas (device_id y ubicacion), fue posible visualizar y filtrar las series temporales de cada equipo dentro de la interfaz de InfluxDB.

Validación de tipos de datos: Se comprobó la importancia de convertir y validar los valores JSON a números antes de enviarlos al puerto 8086, evitando errores de escritura en la base de datos no relacional.

## 6. Tecnologías Utilizadas
InfluxDB v2: Base de datos no relacional orientada a series temporales (puerto 8086).

Docker: Contenerización de los servicios del entorno.

Node-RED: Orquestación de módulos HTTP y transformación de datos en JavaScript.

Postman: Cliente HTTP para envío y prueba de peticiones POST en formato JSON.
