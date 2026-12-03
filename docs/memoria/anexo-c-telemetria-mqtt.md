# Anexo C. Ingestá asíncrona de telemetría con Spring Integration MQTT

## 1. Objetivo del subsistema

La ingesta de telemetría permite que Wattimizer reciba datos de consumo eléctrico sin que el frontend tenga que consultar continuamente al backend. El hardware IoT publica mensajes MQTT en Mosquitto y Spring Boot los procesa de forma asíncrona con Spring Integration.

El flujo real tiene tres pasos:

1. **MQTT inbound:** Mosquitto entrega mensajes del Shelly al backend.
2. **Persistencia y negocio:** el backend transforma el JSON, guarda una `Reading` y comprueba alertas.
3. **Tiempo real en frontend:** el backend emite la lectura por WebSocket STOMP para que Angular actualice la gráfica.

```mermaid
flowchart LR
    A[Shelly Plug S] -->|MQTT topic Shelly| B[Mosquitto]
    B -->|Spring Integration MQTT| C[MqttConfig]
    C -->|eventsRpcChannel/statusChannel| D[DeviceMessageHandler]
    D --> E[(readings hypertable)]
    D --> F[AlertService]
    D --> G[TelemetryBroadcaster]
    G -->|/topic/readings/{mac}| H[Angular Dashboard]
    F -->|/topic/alerts/{username}| H
```

## 2. Configuración MQTT

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/MqttConfig.java`

| Elemento | Valor en el código |
|---|---|
| Anotacion | `@EnableIntegration` |
| Cliente | `DefaultMqttPahoClientFactory` |
| Broker | Propiedad `mqtt.url` |
| Usuario | Propiedad `mqtt.username` |
| Password | Propiedad `mqtt.password` |
| Reconexión | `options.setAutomaticReconnect(true)` |
| Sesión | `options.setCleanSession(true)` |
| Client ID | `backend-spring-iot` |
| Topic suscrito | `shellyplugsg3-9070694d3590/#` |
| QoS | `1` |

Las propiedades vienen de `application.properties` y en Docker se sobreescriben desde `docker-compose.yml`:

```properties
mqtt.url=${MQTT_URL:tcp://localhost:1883}
mqtt.username=${MQTT_USER:gateway-service}
mqtt.password=${MQTT_PASSWORD:...}
```

En producción, `MQTT_URL` apunta al servicio interno `mosquitto:1883`. El puerto `1883` se expone para que el Shelly físico pueda publicar, aunque el propio `docker-compose.yml` deja marcado que es una deuda de seguridad porque MQTT va en texto plano si no se usa TLS o VPN.

## 3. Rutas de integracion

El bean `mqttInboundFlow` empieza desde `MqttPahoMessageDrivenChannelAdapter` y enruta según el topic recibido:

| Sufijo de topic | Ruta interna | Transformacion | Canal final |
|---|---|---|---|
| `/events/rpc` | `EVENTS` | JSON a `EventsRpc` | `eventsRpcChannel` |
| `/status/switch:0` | `STATUS` | JSON a `Status` | `statusChannel` |
| Cualquier otro | `IGNORE` | Sin procesamiento | `nullChannel` |

La decisión se toma leyendo `MqttHeaders.RECEIVED_TOPIC`. Esto permite usar una unica suscripcion wildcard para varios subtopics del dispositivo.

```java
.route(Message.class, message -> {
    String topic = message.getHeaders().get(MqttHeaders.RECEIVED_TOPIC, String.class);
    if (topic != null && topic.endsWith("/events/rpc")) return "EVENTS";
    if (topic != null && topic.endsWith("/status/switch:0")) return "STATUS";
    return "IGNORE";
})
```

## 4. DTOs MQTT

### 4.1. `EventsRpc`

Archivos: `dtos/EventsRpc.java`, `Params.java`, `Switch.java`, `ActiveEnergy.java`

| DTO | Campos relevantes |
|---|---|
| `EventsRpc` | `source`, `params` |
| `Params` | `timestamp`, `switchData` |
| `Switch` | `activeEnergy`, `activePower` |
| `ActiveEnergy` | `total` |

Este formato corresponde a eventos RPC del Shelly. El mapper `EventsRpcMapper` extrae la MAC desde el campo `src` con el patron `shellyplugsg3-{mac}`.

### 4.2. `Status`

Archivo: `dtos/Status.java`

| Campo | Significado |
|---|---|
| `output` | Estado encendido/apagado del rele. |
| `activePower` | Potencia activa instantanea (`apower`). |
| `activeEnergy` | Energia acumulada (`aenergy`). |

En los mensajes de estado, la MAC no se toma del body sino del topic. `DeviceMessageHandler.handleStatus` ejecuta:

```java
String macAddress = (topic != null) ? topic.split("/")[0].split("-")[1] : null;
```

Esto exige que el topic mantenga la forma `shellyplugsg3-{mac}/...`.

## 5. Handler de negocio

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/DeviceMessageHandler.java`

| Metodo | Canal | Persistencia | Post-proceso |
|---|---|---|---|
| `handleEventsRpc` | `eventsRpcChannel` | `ReadingService.saveEntity(EventsRpc)` | Broadcast de lectura y comprobacion de alerta. |
| `handleStatus` | `statusChannel` | `ReadingService.saveEntity(DeviceDto, Status)` | Broadcast de lectura y comprobacion de alerta. |

Ambos metodos son `@Transactional` y están anotados con `@ServiceActivator`. Eso convierte cada mensaje MQTT aceptado en una unidad de trabajo de Spring Integration.

### 5.1. Flujo `events/rpc`

```mermaid
sequenceDiagram
    participant M as Mosquitto
    participant I as IntegrationFlow
    participant H as DeviceMessageHandler
    participant R as ReadingService
    participant DB as DB
    participant W as STOMP

    M->>I: JSON /events/rpc
    I->>I: fromJson(EventsRpc)
    I->>H: eventsRpcChannel
    H->>R: saveEntity(EventsRpc)
    R->>DB: upsert dispositivo si no existe + insert reading
    H->>W: /topic/readings/{mac}
```

`ReadingService.saveEntity(EventsRpc)` crea un dispositivo si no encuentra la MAC. Ese dispositivo puede quedar sin usuario asignado, por lo que después debe reclamarse desde `/api/v1/devices/claim` para asociarlo a una cuenta.

### 5.2. Flujo `status/switch:0`

```mermaid
sequenceDiagram
    participant M as Mosquitto
    participant I as IntegrationFlow
    participant H as DeviceMessageHandler
    participant D as DeviceService
    participant R as ReadingService

    M->>I: JSON /status/switch:0
    I->>I: fromJson(Status)
    I->>H: statusChannel
    H->>D: findByMacAddress(mac del topic)
    D-->>H: DeviceDto
    H->>R: saveEntity(DeviceDto, Status)
```

A diferencia de `events/rpc`, este flujo exige que el dispositivo ya exista. Si no está registrado, `DeviceService.findByMacAddress` lanza `EntityNotFoundException`.

## 6. Persistencia de lecturas

Archivo: `services/ReadingService.java`

La entidad final es `Reading`, que se guarda en la tabla `readings`. Sus campos relevantes son:

| Campo | Tipo | Uso |
|---|---|---|
| `time` | `Instant` | Parte de la PK compuestá y columna temporal de TimescaleDB. |
| `device` | `Device` | Parte de la PK compuestá; FK a `devices`. |
| `powerW` | `BigDecimal` | Potencia activa en W. |
| `energyTotalKwh` | `BigDecimal` | Energia acumulada del odometro. |
| `isOn` | `Boolean` | Estado logico del enchufe. |

La eleccion de guardar el odometro `energy_total_kwh` permite calcular costes por diferencia entre lecturas consecutivas, en vez de estimar energía solo desde potencia instantanea.

## 7. Broadcast WebSocket/STOMP

Archivo: `services/TelemetryBroadcaster.java`
Configuración: `config/StompWebSocketConfig.java`

| Metodo | Destino |
|---|---|
| `broadcast(ReadingResponse)` | `/topic/readings/{macAddress}` |
| `broadcast(AlertDto)` | `/topic/alerts/{username}` |

El endpoint de conexión es `/ws-iot`. El broker simple usa prefijo `/topic`, y el prefijo de aplicación es `/app`. Actualmente no hay controladores `@MessageMapping` activos, porque `DeviceCommandController` está comentado.

El frontend consume lecturas con `WebsocketService.watchReadings(macAddress)`, que se suscribe a `/topic/readings/{macAddress}` y transforma el cuerpo JSON a `ReadingResponse`.

## 8. Alertas tras cada lectura

Después de guardar una lectura, `DeviceMessageHandler` llama a:

```java
alertService.checkPowerThreshold(reading);
```

`AlertService` aplica varias condiciones defensivas:

1. La lectura debe tener dispositivo, potencia y tiempo.
2. El dispositivo debe tener usuario.
3. El usuario debe tener tarifa.
4. El calendario debe resolver un periodo `P1` a `P6`.
5. Debe existir potencia contratada para ese periodo.

Si la potencia actual en kW supera la potencia contratada, crea una alerta `OVERPOWER` y la emite por STOMP. Está logica evita crear alertas incompletas cuando falta configuración tarifaria.

## 9. Telemetría simulada

La simulacion es un flujo paralelo al MQTT. No publica ni consume mensajes Mosquitto.

Archivos principales:

| Archivo | Funcion |
|---|---|
| `config/SimulationProperties.java` | Lee `simulation.enabled` e `simulation.interval-ms`. |
| `services/IotTelemetrySimulationJob.java` | `@Scheduled` cada intervalo configurado. |
| `services/SimulatedTelemetryProcessor.java` | Genera una lectura por dispositivo en transaccion independiente. |
| `simulation/SimulationProfileRegistry.java` | Selecciona calculadora según `SimulationProfile`. |

```mermaid
flowchart LR
    A[IotTelemetrySimulationJob] --> B[DeviceRepository.findBySimulatedTrue]
    B --> C[SimulatedTelemetryProcessor por dispositivo]
    C --> D[SimulationProfileRegistry]
    D --> E[ReadingService.saveSimulatedReading]
    E --> F[TelemetryBroadcaster]
    E --> G[AlertService]
```

El cambio reciente más importante es que `SimulatedTelemetryProcessor` usa una transaccion `REQUIRES_NEW` por dispositivo. Asi, si un simulador falla, no revierte el tick completo de los demás.

También se desplaza el timestamp con `device.getId() % 1000L` para evitar colisiones de clave primaria `(time, device_id)` cuando varios dispositivos se procesan en el mismo tick.

## 10. Limitaciones actuales

| Limitacion | Impacto |
|---|---|
| Topic MQTT fijo `shellyplugsg3-9070694d3590/#` | Para varios Shelly reales habria que parametrizar la suscripcion. |
| Solo se procesan dos sufijos | Otros mensajes del dispositivo se descartan a `nullChannel`. |
| Sin publicación MQTT outbound | La aplicación no envia comandos al enchufe desde backend. |
| `Status` depende de dispositivo existente | Si la MAC no está registrada, no crea dispositivo automaticamente. |
| WebSocket permitido en seguridad HTTP | No hay autenticación por suscripcion STOMP; conviene reforzarlo en futuras versiones. |
| MQTT en puerto 1883 | En producción real deberia protegerse con TLS, VPN o red privada. |

Estas limitaciones no impiden el MVP, pero son relevantes para justificar líneas futuras y decisiónes de despliegue.
