# Anexo C - Ingesta de telemetria asíncrona con Spring Integration MQTT

## 1. Objetivo de la ingesta

La ingesta de telemetria permite que Wattimizer reciba datos de consumo electrico sin depender de peticiones HTTP del navegador. Los dispositivos IoT publican mensajes en MQTT, Mosquitto actua como broker y el backend Spring Boot se suscribe a los topics necesarios mediante Spring Integration.

El objetivo no es solo guardar datos. Cada lectura sigue este flujo:

1. recibir mensaje MQTT;
2. convertir JSON a DTO Java;
3. persistir la lectura en `readings`;
4. comprobar si genera alerta;
5. enviar la lectura al frontend por WebSocket STOMP.

Archivos principales:

- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/MqttConfig.java`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/DeviceMessageHandler.java`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/ReadingService.java`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/TelemetryBroadcaster.java`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/IotTelemetrySimulationJob.java`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/SimulatedTelemetryProcessor.java`

## 2. Configuracion MQTT

Archivo: `MqttConfig.java`

La clase esta anotada con:

```java
@Configuration
@EnableIntegration
public class MqttConfig { ... }
```

`@EnableIntegration` activa la infraestructura de Spring Integration. La configuracion usa propiedades externas:

| Propiedad | Uso |
|---|---|
| `mqtt.url` | URI del broker MQTT, por ejemplo `tcp://mosquitto:1883` en Docker. |
| `mqtt.username` | Usuario MQTT. |
| `mqtt.password` | Contrasena MQTT. |

El `MqttConnectOptions` activa:

- reconexion automatica;
- sesion limpia;
- usuario y contrasena del broker.

No se documentan valores secretos. En local existen fallbacks de desarrollo, pero en produccion se inyectan por variables de entorno desde Docker Compose.

## 3. Adaptador de entrada

El adaptador se declara asi:

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
```

Datos relevantes:

- **Client ID:** `backend-spring-iot`.
- **Topic suscrito:** `shellyplugsg3-9070694d3590/#`.
- **QoS:** `1`.

El topic esta orientado a un dispositivo Shelly concreto. El sufijo `#` permite recibir subtopics como:

- `shellyplugsg3-9070694d3590/events/rpc`
- `shellyplugsg3-9070694d3590/status/switch:0`

## 4. Enrutamiento interno por IntegrationFlow

`mqttInboundFlow` recibe todos los mensajes del adaptador y los enruta segun el topic MQTT almacenado en la cabecera `MqttHeaders.RECEIVED_TOPIC`.

Reglas implementadas:

| Condicion de topic | Ruta logica | Transformacion | Canal Spring |
|---|---|---|---|
| Termina en `/events/rpc` | `EVENTS` | JSON -> `EventsRpc` | `eventsRpcChannel` |
| Termina en `/status/switch:0` | `STATUS` | JSON -> `Status` | `statusChannel` |
| Cualquier otro topic | `IGNORE` | Sin procesamiento | `nullChannel` |

```mermaid
flowchart TD
    A[MQTT inbound adapter] --> B{Topic recibido}
    B -->|/events/rpc| C[Transformar a EventsRpc]
    B -->|/status/switch:0| D[Transformar a Status]
    B -->|otro| E[nullChannel]
    C --> F[eventsRpcChannel]
    D --> G[statusChannel]
    F --> H[DeviceMessageHandler.handleEventsRpc]
    G --> I[DeviceMessageHandler.handleStatus]
```

Esta separacion evita meter logica de negocio dentro de la configuracion MQTT. La configuracion solo enruta; el procesamiento real queda en servicios.

## 5. Procesamiento de mensajes MQTT

Archivo: `DeviceMessageHandler.java`

La clase recibe mensajes mediante `@ServiceActivator`.

### 5.1. Canal `eventsRpcChannel`

```java
@Transactional
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage) { ... }
```

Flujo:

1. obtiene `EventsRpc` del payload;
2. llama a `readingService.saveEntity(payload)`;
3. convierte la entidad a `ReadingResponse`;
4. publica por WebSocket con `TelemetryBroadcaster`;
5. llama a `alertService.checkPowerThreshold(reading)`.

`ReadingService.saveEntity(EventsRpc)` usa `EventsRpcMapper` para crear la entidad `Reading`. Despues intenta localizar el dispositivo por MAC. Si no existe, crea un dispositivo nuevo con nombre `"Nuevo Enchufe " + macAddress` y `isOn=true`.

Hay que matizar este comportamiento: si el payload no trae MAC valida, el codigo puede usar cadena vacia como fallback. Por tanto, no conviene documentarlo como aprovisionamiento perfecto de dispositivos; es una tolerancia tecnica ante datos incompletos.

### 5.2. Canal `statusChannel`

```java
@Transactional
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage) { ... }
```

Flujo:

1. lee el topic recibido desde cabeceras MQTT;
2. extrae la MAC a partir del formato `shellyplugsg3-<mac>/...`;
3. busca el dispositivo por MAC;
4. mapea el DTO `Status` a entidad `Reading`;
5. guarda la lectura con `time = Instant.now()`;
6. emite por WebSocket;
7. revisa alertas.

Este camino depende mas del topic que del payload, porque la MAC se obtiene de la ruta MQTT.

## 6. Persistencia de lecturas

Archivo: `ReadingService.java`

Las lecturas se guardan en la entidad `Reading`:

| Campo | Tipo | Significado |
|---|---|---|
| `time` | `Instant` | Momento de la lectura en UTC. |
| `device` | `Device` | Dispositivo que genero la lectura. |
| `powerW` | `BigDecimal` | Potencia activa instantanea en vatios. |
| `energyTotalKwh` | `BigDecimal` | Energia acumulada del contador. |
| `isOn` | `Boolean` | Estado encendido/apagado. |

La clave primaria de `Reading` es compuesta: `time` + `device`. Esta decision encaja con una serie temporal, porque una misma lectura se identifica por el equipo y el instante.

## 7. Difusion en tiempo real hacia Angular

Archivo: `TelemetryBroadcaster.java`

Cuando el backend guarda una lectura, la emite por STOMP:

```java
String destination = "/topic/readings/" + readingDto.macAddress();
messagingTemplate.convertAndSend(destination, readingDto);
```

Para alertas usa:

```java
String destination = "/topic/alerts/" + alertDto.username();
```

El frontend actual consume las lecturas en vivo desde `WebsocketService.watchReadings(macAddress)`. La ruta de alertas WebSocket existe en backend, aunque la pantalla de alertas carga actualmente por REST.

## 8. Configuracion WebSocket/STOMP

Archivo: `StompWebSocketConfig.java`

| Elemento | Valor |
|---|---|
| Endpoint STOMP | `/ws-iot` |
| Broker simple | `/topic` |
| Prefijo de aplicacion | `/app` |
| Origenes permitidos | `app.cors.allowed-origins` |

El endpoint no usa SockJS. Angular se conecta con URL `ws://host/ws-iot` o `wss://host/ws-iot` segun el protocolo de la pagina.

```mermaid
sequenceDiagram
    participant M as Mosquitto
    participant B as Spring Boot
    participant DB as TimescaleDB
    participant A as Angular

    M->>B: Mensaje MQTT
    B->>B: Transformacion JSON -> DTO
    B->>DB: INSERT reading
    B->>B: checkPowerThreshold
    B-->>A: STOMP /topic/readings/{mac}
```

## 9. Simulacion IoT

La simulacion no pasa por Mosquitto. Es un flujo interno del backend que genera lecturas como si vinieran de dispositivos reales.

### 9.1. Job programado

Archivo: `IotTelemetrySimulationJob.java`

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
public void publishSimulatedTelemetry() { ... }
```

El job:

1. comprueba `simulation.enabled`;
2. obtiene `Instant.now()` como inicio de tick;
3. lee todos los dispositivos con `simulated=true`;
4. procesa cada equipo individualmente;
5. captura excepciones por dispositivo para que uno fallido no pare el resto.

La frecuencia por defecto es 5000 ms.

### 9.2. Procesador de telemetria simulada

Archivo: `SimulatedTelemetryProcessor.java`

`processDevice` usa una transaccion nueva por dispositivo:

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void processDevice(Device device, Instant tickStart, long intervalMs) { ... }
```

La intencion es que un error en un simulador no revierta el tick completo.

Pasos:

1. lee `SimulationProfile`;
2. comprueba si el equipo esta encendido;
3. calcula un `readingTime` con pequeno desfase por ID para evitar colisiones de PK;
4. calcula potencia con `SimulationProfileRegistry`;
5. lee el ultimo `energyTotalKwh`;
6. calcula el siguiente acumulado;
7. guarda con `readingService.saveSimulatedReading`;
8. publica por STOMP;
9. comprueba alertas.

### 9.3. Calculo del odometro energetico

La formula usada es:

```text
kWh_nuevo = kWh_anterior + (powerW * segundos_intervalo) / 1000 / 3600
```

El resultado se redondea a 4 decimales. Si el dispositivo esta apagado o la potencia es cero, el acumulado no aumenta.

## 10. Perfiles de simulacion

Los perfiles estan representados por `SimulationProfile` y calculadores en `backend/src/main/java/.../simulation`.

Perfiles documentados en el codigo:

- `SINE_WAVE`
- `OVEN`
- `WASHING_MACHINE`
- `TELEVISION`
- `FAN`
- `DESKTOP_PC`
- `FRIDGE`
- `STANDBY`
- `CONSTANT_HIGH_LOAD`

El pack demo crea un simulador por perfil si el usuario todavia no lo tiene.

## 11. Alertas de potencia

Tanto el flujo MQTT como el simulado llaman a:

```java
alertService.checkPowerThreshold(reading);
```

Esto significa que la deteccion de alertas no depende del origen de la lectura. Da igual si la lectura viene de hardware real o del simulador: una vez persistida, pasa por la misma regla de negocio.

## 12. Consideraciones de despliegue

En `docker-compose.yml`, Mosquitto expone el puerto `1883` para el dispositivo fisico. El propio fichero indica una deuda de seguridad: MQTT en 1883 va en texto plano. La mejora prevista es usar TLS/8883 o una VPN cuando el hardware lo permita.

El backend se conecta a Mosquitto por nombre de servicio interno:

```text
MQTT_URL=tcp://mosquitto:1883
```

Esto evita usar `localhost`, que dentro de un contenedor apuntaria al propio backend y no al broker.

## 13. Resumen del flujo completo

```mermaid
flowchart LR
    S[Shelly fisico] -->|MQTT| M[Mosquitto]
    M --> C[MqttConfig]
    C -->|events/rpc| E[eventsRpcChannel]
    C -->|status/switch:0| T[statusChannel]
    E --> H[DeviceMessageHandler]
    T --> H
    H --> R[ReadingService]
    R --> DB[(readings hypertable)]
    H --> A[AlertService]
    H --> W[TelemetryBroadcaster]
    W --> F[Angular Dashboard]

    J[IotTelemetrySimulationJob] --> P[SimulatedTelemetryProcessor]
    P --> R
```

La arquitectura consigue que los datos energeticos entren de forma asíncrona, se almacenen como historico y lleguen al usuario casi en tiempo real.
