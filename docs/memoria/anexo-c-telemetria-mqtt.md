# Anexo C. Ingesta de telemetria asincrona con Spring Integration MQTT

## C.1. Papel de la telemetria en Wattimizer

La telemetria es la parte que convierte la aplicacion en un sistema IoT real. Los dispositivos publican mensajes MQTT con informacion de estado, potencia activa y energia acumulada. El backend escucha esos mensajes, los transforma a DTOs Java, los persiste como lecturas y los difunde al frontend por WebSocket STOMP.

La aplicacion tiene dos fuentes de lecturas:

1. **Lecturas reales MQTT**, procedentes de un dispositivo Shelly.
2. **Lecturas simuladas**, generadas por un job interno para pruebas y demostraciones.

Ambas terminan en la misma tabla `readings`, se emiten por el mismo `TelemetryBroadcaster` y pasan por la misma comprobacion de alertas.

## C.2. Configuracion MQTT

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/MqttConfig.java`

La clase esta marcada con `@Configuration` y `@EnableIntegration`. Define:

- `MqttPahoClientFactory`: crea la conexion hacia el broker.
- `MqttPahoMessageDrivenChannelAdapter`: suscripcion entrante.
- `eventsRpcChannel`: canal para mensajes `events/rpc`.
- `statusChannel`: canal para mensajes `status/switch:0`.
- `IntegrationFlow`: enruta y transforma mensajes segun el topic.

Propiedades usadas:

```properties
mqtt.url=${MQTT_URL:tcp://localhost:1883}
mqtt.username=${MQTT_USER:gateway-service}
mqtt.password=${MQTT_PASSWORD:s3cr3t}
```

El cliente MQTT usa reconexion automatica y sesion limpia:

```java
options.setAutomaticReconnect(true);
options.setCleanSession(true);
```

La suscripcion actual esta limitada al arbol:

```java
"shellyplugsg3-9070694d3590/#"
```

Esto significa que, tal y como esta el codigo, la entrada real MQTT esta pensada para ese dispositivo/arbol Shelly concreto. Para generalizar a varios dispositivos fisicos habria que ampliar el patron de topics y endurecer el parseo de MAC.

## C.3. Enrutado de topics

El `IntegrationFlow` toma cada mensaje entrante y lee la cabecera `MqttHeaders.RECEIVED_TOPIC`.

Reglas reales:

```java
if (topic != null && topic.endsWith("/events/rpc")) return "EVENTS";
if (topic != null && topic.endsWith("/status/switch:0")) return "STATUS";
return "IGNORE";
```

Despues:

- Rama `EVENTS`: transforma JSON a `EventsRpc` y envia a `eventsRpcChannel`.
- Rama `STATUS`: transforma JSON a `Status` y envia a `statusChannel`.
- Cualquier otro topic termina en `nullChannel`.

```mermaid
flowchart TD
    A[Mensaje MQTT Shelly] --> B[MqttPahoMessageDrivenChannelAdapter]
    B --> C{Topic recibido}
    C -->|termina en /events/rpc| D[JSON -> EventsRpc]
    C -->|termina en /status/switch:0| E[JSON -> Status]
    C -->|otro topic| F[nullChannel]
    D --> G[eventsRpcChannel]
    E --> H[statusChannel]
    G --> I[DeviceMessageHandler.handleEventsRpc]
    H --> J[DeviceMessageHandler.handleStatus]
```

## C.4. DTOs de entrada MQTT

### EventsRpc

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/dtos/EventsRpc.java`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record EventsRpc(
    @JsonProperty("src")
    String source,
    Params params
) {}
```

El record ignora propiedades desconocidas para tolerar payloads Shelly con mas informacion de la que usa la aplicacion.

### Status

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/dtos/Status.java`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Status(
    Boolean output,
    @JsonProperty("apower")
    Double activePower,
    @JsonProperty("aenergy")
    ActiveEnergy activeEnergy
) {}
```

Campos relevantes:

- `output`: estado on/off del interruptor.
- `apower`: potencia activa en W.
- `aenergy`: energia activa acumulada.

## C.5. Procesamiento con ServiceActivator

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/DeviceMessageHandler.java`

`DeviceMessageHandler` contiene dos metodos transaccionales:

```java
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage)
```

```java
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage)
```

### Flujo `events/rpc`

1. Obtiene el payload `EventsRpc`.
2. `ReadingService.saveEntity(payload)` mapea el evento a `Reading`.
3. Si la MAC no existe, `ReadingService` crea un `Device` nuevo sin usuario con nombre `Nuevo Enchufe {mac}`.
4. Guarda la lectura.
5. Emite la lectura por WebSocket.
6. Evalua alertas de potencia.

Punto importante: si el mapper no obtiene MAC, `ReadingService` usa cadena vacia como fallback. Por eso no se debe documentar como autoaprovisionamiento perfecto de dispositivos; es una tolerancia basica, no un alta empresarial completa.

### Flujo `status/switch:0`

1. Lee el topic desde cabeceras.
2. Extrae la MAC con:

```java
topic.split("/")[0].split("-")[1]
```

3. Busca el dispositivo por MAC.
4. Mapea `Status` a `Reading`.
5. Asigna `Instant.now()` como tiempo de lectura.
6. Guarda, emite WebSocket y comprueba alertas.

Esta ruta exige que el topic tenga formato compatible con `shellyplugsg3-{mac}/...`. Si el formato cambia, el parseo puede fallar o extraer una MAC incorrecta.

## C.6. Persistencia de lecturas

La entidad `Reading` representa cada muestra:

```java
@Entity
@Table(name = "readings")
@IdClass(ReadingId.class)
public class Reading {
    @Id
    private Instant time;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "device_id", nullable = false)
    private Device device;

    private BigDecimal powerW;
    private BigDecimal energyTotalKwh;
    private Boolean isOn;
}
```

La clave compuesta `(time, device_id)` evita que dos dispositivos choquen por compartir timestamp. En simulacion se anade un desfase por `device.getId() % 1000L` para reducir colisiones dentro del mismo tick.

## C.7. Difusion hacia Angular con STOMP

Archivo: `TelemetryBroadcaster`

```java
public void broadcast(ReadingResponse readingDto) {
    String destination = "/topic/readings/" + readingDto.macAddress();
    messagingTemplate.convertAndSend(destination, readingDto);
}
```

Las alertas usan otro destino:

```java
String destination = "/topic/alerts/" + alertDto.username();
```

La configuracion STOMP vive en `StompWebSocketConfig`:

- Endpoint: `/ws-iot`.
- Broker simple: `/topic`.
- Prefijo de mensajes de cliente: `/app`.
- Origenes permitidos: `app.cors.allowed-origins`.

El frontend se conecta con `RxStomp` y observa `/topic/readings/{macAddress}`. No se usa SSE; el canal en tiempo real es WebSocket STOMP.

## C.8. Simulacion interna de telemetria

La simulacion se implemento para poder probar dashboard, graficas, costes y alertas sin depender del enchufe fisico. Esta parte no usa MQTT ni Mosquitto: genera lecturas directamente en el backend.

Archivos principales:

- `IotTelemetrySimulationJob`
- `SimulatedTelemetryProcessor`
- `SimulationProfileRegistry`
- Calculadoras de `simulation/*PowerCalculator.java`

Configuracion:

```properties
simulation.enabled=${SIMULATION_ENABLED:true}
simulation.interval-ms=${SIMULATION_INTERVAL_MS:5000}
```

`SchedulingConfig` activa `@EnableScheduling` y el job se ejecuta con:

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
```

Flujo real:

```mermaid
sequenceDiagram
    participant Job as IotTelemetrySimulationJob
    participant Repo as DeviceRepository
    participant Proc as SimulatedTelemetryProcessor
    participant Read as ReadingService
    participant WS as TelemetryBroadcaster
    participant Alert as AlertService

    Job->>Repo: findBySimulatedTrue()
    Repo-->>Job: dispositivos simulados
    loop por dispositivo
        Job->>Proc: processDevice(device, tickStart, intervalMs)
        Proc->>Proc: calcular potencia por perfil
        Proc->>Read: saveSimulatedReading(...)
        Read-->>Proc: Reading
        Proc->>WS: broadcast(reading)
        Proc->>Alert: checkPowerThreshold(reading)
    end
```

La decision clave es que `SimulatedTelemetryProcessor.processDevice` usa `Propagation.REQUIRES_NEW`. Asi, si un dispositivo falla por una colision puntual o dato invalido, no revierte las lecturas del resto del tick.

## C.9. Perfiles de simulacion

Enum:

```java
public enum SimulationProfile {
    SINE_WAVE,
    OVEN,
    WASHING_MACHINE,
    TELEVISION,
    FAN,
    DESKTOP_PC,
    FRIDGE,
    STANDBY,
    CONSTANT_HIGH_LOAD
}
```

`SimulationProfileRegistry` asocia cada enum a una calculadora. Si el perfil llega nulo o no tiene calculadora, usa `SINE_WAVE` como fallback.

Perfiles destacados:

| Perfil | Intencion |
| --- | --- |
| `SINE_WAVE` | Onda de prueba para ver variacion continua. |
| `OVEN` | Ciclos de alta potencia. |
| `WASHING_MACHINE` | Ciclo con fases. |
| `FRIDGE` | Picos periodicos de compresor. |
| `STANDBY` | Consumo bajo/fantasma. |
| `CONSTANT_HIGH_LOAD` | Carga de 3500 W para provocar alertas de maximetro. |

## C.10. Relacion con alertas y analitica

Cada lectura, real o simulada, sigue el mismo camino final:

1. Se guarda en `readings`.
2. Se emite a `/topic/readings/{macAddress}`.
3. Se evalua `AlertService.checkPowerThreshold`.
4. Queda disponible para `/api/v1/analytics/cost`.
5. Queda disponible para `/api/v1/analytics/ghost-consumption`.

Esto evita duplicar logica entre hardware real y demo. La simulacion no es una maqueta aislada: alimenta las mismas tablas, endpoints y componentes que el flujo productivo.
