# Anexo C - Ingesta de telemetria asincrona con Spring Integration MQTT

## 1. Objetivo del subsistema

La ingesta MQTT convierte mensajes publicados por un dispositivo Shelly en lecturas persistidas dentro de la aplicacion. El flujo no responde a una peticion HTTP del usuario: se ejecuta de forma asincrona cada vez que el broker Mosquitto entrega un mensaje al backend.

El objetivo es que una lectura pase por el mismo ciclo de vida en toda la plataforma:

1. Llegada del mensaje MQTT.
2. Deserializacion a DTO Java.
3. Conversion a entidad `Reading`.
4. Persistencia en TimescaleDB.
5. Emision por WebSocket al frontend.
6. Comprobacion de alertas de potencia.

## 2. Componentes implicados

| Componente | Ruta | Responsabilidad |
|---|---|---|
| `MqttConfig` | `backend/src/main/java/.../config/MqttConfig.java` | Configura conexion, adapter, canales y router |
| `DeviceMessageHandler` | `backend/src/main/java/.../services/DeviceMessageHandler.java` | Consume canales Spring Integration |
| `ReadingService` | `backend/src/main/java/.../services/ReadingService.java` | Persiste lecturas reales y simuladas |
| `EventsRpcMapper` | `backend/src/main/java/.../mappers/EventsRpcMapper.java` | Convierte payload `events/rpc` |
| `StatusMapper` | `backend/src/main/java/.../mappers/StatusMapper.java` | Convierte payload `status/switch:0` |
| `TelemetryBroadcaster` | `backend/src/main/java/.../services/TelemetryBroadcaster.java` | Publica lecturas por STOMP |
| `AlertService` | `backend/src/main/java/.../services/AlertService.java` | Genera alertas de maximetro |

## 3. Configuracion MQTT

La configuracion se activa con `@EnableIntegration`. El backend usa `DefaultMqttPahoClientFactory` con `MqttConnectOptions`.

Propiedades:

| Propiedad Spring | Variable de entorno en Docker | Uso |
|---|---|---|
| `mqtt.url` | `MQTT_URL` | URL del broker, por ejemplo `tcp://mosquitto:1883` |
| `mqtt.username` | `MQTT_USER` | Usuario MQTT |
| `mqtt.password` | `MQTT_PASSWORD` | Password MQTT |

Opciones del cliente:

```java
options.setAutomaticReconnect(true);
options.setCleanSession(true);
```

La suscripcion activa esta codificada asi:

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
adapter.setQos(1);
```

Esto significa que actualmente el backend escucha un Shelly concreto (`9070694d3590`) y todos sus subtopics. Es una decision valida para una primera version con un dispositivo fisico conocido, pero limita la escalabilidad si se quieren conectar muchos Shelly sin cambiar codigo.

## 4. Canales y enrutado

`MqttConfig` define dos canales:

- `eventsRpcChannel`
- `statusChannel`

El `IntegrationFlow` mira la cabecera `MqttHeaders.RECEIVED_TOPIC` y decide el destino:

| Sufijo de topic | DTO | Canal |
|---|---|---|
| `/events/rpc` | `EventsRpc` | `eventsRpcChannel` |
| `/status/switch:0` | `Status` | `statusChannel` |
| Otros | - | `nullChannel` |

Flujo:

```mermaid
flowchart LR
  Broker[Mosquitto] --> Adapter[MqttPahoMessageDrivenChannelAdapter]
  Adapter --> Router{Topic recibido}
  Router -->|endsWith /events/rpc| Events[JSON -> EventsRpc]
  Router -->|endsWith /status/switch:0| Status[JSON -> Status]
  Router -->|otro| Null[nullChannel]
  Events --> EventsChannel[eventsRpcChannel]
  Status --> StatusChannel[statusChannel]
```

## 5. DTOs MQTT

### 5.1. `EventsRpc`

```java
public record EventsRpc(
    @JsonProperty("src") String source,
    Params params
) {}
```

`source` contiene el identificador de origen del Shelly. El mapper lo usa para obtener la MAC. El campo `params` agrupa timestamp y datos del switch.

### 5.2. `Status`

```java
public record Status(
    Boolean output,
    @JsonProperty("apower") Double activePower,
    @JsonProperty("aenergy") ActiveEnergy activeEnergy
) {}
```

`output` representa encendido/apagado, `apower` la potencia instantanea y `aenergy.total` la energia acumulada.

## 6. Procesamiento de `events/rpc`

Metodo: `DeviceMessageHandler.handleEventsRpc`.

Pasos reales:

1. Spring Integration entrega `Message<EventsRpc>` al metodo marcado con `@ServiceActivator(inputChannel = "eventsRpcChannel")`.
2. `ReadingService.saveEntity(EventsRpc)` convierte el DTO a entidad `Reading`.
3. Se extrae la MAC desde el origen del mensaje.
4. Si el dispositivo no existe, se crea uno nuevo con nombre `Nuevo Enchufe {mac}` y sin usuario propietario.
5. Se guarda la lectura.
6. `TelemetryBroadcaster.broadcast(...)` publica la lectura en STOMP.
7. `AlertService.checkPowerThreshold(reading)` comprueba si hay alerta.

Secuencia:

```mermaid
sequenceDiagram
  participant SI as Spring Integration
  participant H as DeviceMessageHandler
  participant R as ReadingService
  participant DB as TimescaleDB
  participant WS as TelemetryBroadcaster
  participant A as AlertService

  SI->>H: Message<EventsRpc>
  H->>R: saveEntity(payload)
  R->>DB: INSERT readings
  R-->>H: Reading
  H->>WS: broadcast(ReadingResponse)
  H->>A: checkPowerThreshold(reading)
```

La autoprovision de dispositivo no equivale a asignarlo a un usuario final. Si llega una lectura antes de reclamar el dispositivo, puede quedar como dispositivo sin propietario hasta que se vincule desde la pantalla de dispositivos.

## 7. Procesamiento de `status/switch:0`

Metodo: `DeviceMessageHandler.handleStatus`.

Pasos reales:

1. Se lee el topic recibido.
2. La MAC se extrae de la parte inicial del topic (`shellyplugsg3-{mac}`).
3. Se busca el dispositivo por MAC con `DeviceService.findByMacAddress`.
4. `ReadingService.saveEntity(DeviceDto, Status)` crea la lectura con `time = Instant.now()`.
5. Se emite por WebSocket.
6. Se comprueba el umbral de potencia contratada.

En este flujo el dispositivo debe existir. Si la MAC no esta registrada, `DeviceService.findByMacAddress` lanza `EntityNotFoundException`.

## 8. Persistencia de lecturas

Entidad: `Reading`.

Campos:

| Campo | Tipo | Significado |
|---|---|---|
| `time` | `Instant` | Marca temporal UTC |
| `device` | `Device` | Parte de la clave compuesta |
| `powerW` | `BigDecimal` | Potencia activa |
| `energyTotalKwh` | `BigDecimal` | Energia acumulada |
| `isOn` | `Boolean` | Estado del enchufe |

La clave compuesta se define con `@IdClass(ReadingId.class)` y combina `time` + `device_id`. Esto permite guardar series temporales por dispositivo, pero obliga a tener cuidado con timestamps duplicados.

## 9. QoS, duplicados y errores

| Tema | Estado actual |
|---|---|
| QoS MQTT | `adapter.setQos(1)`, entrega al menos una vez |
| Reconexion | `automaticReconnect=true` en Paho |
| Sesion MQTT | `cleanSession=true` |
| Deduplicacion backend | No hay una capa explicita de idempotencia MQTT |
| Duplicados por timestamp | La PK `(time, device_id)` puede rechazar duplicados exactos |
| Errores de JSON | No hay `errorChannel` configurado; se usa comportamiento por defecto de Spring Integration |
| Topics desconocidos | Se descartan en `nullChannel` |

QoS 1 es razonable para no perder mensajes, pero puede entregar duplicados. El codigo actual no guarda un ID de mensaje MQTT ni una ventana de deduplicacion, asi que la defensa real esta en la clave primaria de base de datos si coincide exactamente el timestamp.

## 10. Simulacion: flujo parecido, origen distinto

La simulacion no entra por MQTT. Se ejecuta en backend mediante:

- `IotTelemetrySimulationJob`
- `SimulatedTelemetryProcessor`
- `SimulationProfileRegistry`

El job se lanza con:

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
```

Solo procesa dispositivos con `is_simulated=true`. Para cada dispositivo:

1. Calcula potencia segun `SimulationProfile`.
2. Lee el ultimo `energyTotalKwh`.
3. Calcula el siguiente odometro en kWh.
4. Guarda la lectura con `ReadingService.saveSimulatedReading`.
5. Publica por WebSocket.
6. Comprueba alertas.

Diagrama comparativo:

```mermaid
flowchart TB
  subgraph Real[Mundo real]
    Shelly[Shelly] --> MQTT[MQTT/Mosquitto]
    MQTT --> MqttConfig[MqttConfig]
  end

  subgraph Sim[Simulacion backend]
    Job[IotTelemetrySimulationJob] --> Processor[SimulatedTelemetryProcessor]
  end

  MqttConfig --> ReadingService[ReadingService]
  Processor --> ReadingService
  ReadingService --> DB[(readings)]
  ReadingService --> WS[STOMP /topic/readings]
  ReadingService --> Alerts[AlertService]
```

La decision de unir ambos caminos despues de calcular la lectura es buena para el proyecto: dashboard, alertas y analiticas no necesitan saber si la lectura viene de hardware real o de simulador.

## 11. Perfiles de simulacion

Los perfiles documentados en codigo son:

- `SINE_WAVE`
- `OVEN`
- `WASHING_MACHINE`
- `TELEVISION`
- `FAN`
- `DESKTOP_PC`
- `FRIDGE`
- `STANDBY`
- `CONSTANT_HIGH_LOAD`

El pack demo crea como maximo un dispositivo por perfil y por usuario. Si el usuario ya tiene uno, no lo duplica.

## 12. Publicacion hacia frontend

`TelemetryBroadcaster` publica cada lectura convertida a `ReadingResponse`. El frontend escucha:

```text
/topic/readings/{macAddress}
```

El dashboard no consulta continuamente al servidor. Carga una ventana inicial por REST y luego queda suscrito al topic STOMP del dispositivo seleccionado. Este diseno reduce trafico HTTP y da una sensacion de tiempo real mas clara.

## 13. Limitaciones actuales y mejora natural

- La suscripcion MQTT esta limitada al Shelly `9070694d3590`.
- No hay TLS MQTT; el despliegue expone 1883 en texto plano para el dispositivo fisico.
- No existe `errorChannel` propio para registrar fallos de transformacion.
- No se ha implementado publicacion MQTT saliente para encender/apagar el hardware; el controlador de comandos esta desactivado.
- La deduplicacion podria mejorarse con IDs de mensaje, hash de payload o control por ventana temporal.
