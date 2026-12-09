# Anexo C. Ingesta de telemetria MQTT y simulacion IoT

## 1. Objetivo del subsistema

El subsistema de telemetria convierte mensajes IoT en lecturas persistidas y
visibles en tiempo real en Angular. En Wattimizer hay dos fuentes de datos:

1. **Telemetria real MQTT**, procedente de un enchufe Shelly y recibida mediante
   Spring Integration MQTT.
2. **Telemetria simulada**, generada por un job de Spring para dispositivos con
   `is_simulated=true`.

Ambas terminan en el mismo destino funcional:

- tabla `readings`,
- emision STOMP a `/topic/readings/{mac}`,
- comprobacion de alertas de potencia.

## 2. Flujo general

```mermaid
flowchart LR
    Shelly[Dispositivo Shelly] -->|MQTT topic| Mosquitto
    Mosquitto --> MqttInbound[MqttPahoMessageDrivenChannelAdapter]
    MqttInbound --> Router[IntegrationFlow router]
    Router -->|events/rpc| EventsChannel[eventsRpcChannel]
    Router -->|status/switch:0| StatusChannel[statusChannel]
    EventsChannel --> Handler[DeviceMessageHandler]
    StatusChannel --> Handler
    Handler --> ReadingService
    ReadingService --> Timescale[(readings hypertable)]
    Handler --> Broadcaster[TelemetryBroadcaster]
    Broadcaster -->|STOMP| Angular[/topic/readings/{mac}]
    Handler --> AlertService
```

La decision importante es que MQTT no se expone directamente al navegador. El
backend actua como frontera: valida, transforma, persiste y publica por WebSocket
solo los datos necesarios para la interfaz.

## 3. Configuracion MQTT

Archivo: `backend/src/main/java/.../config/MqttConfig.java`

### 3.1. Propiedades

Las credenciales y URL se leen desde `application.properties`:

```properties
mqtt.url=${MQTT_URL:tcp://localhost:1883}
mqtt.username=${MQTT_USER:gateway-service}
mqtt.password=${MQTT_PASSWORD:s3cr3t}
```

En Docker Compose se sobreescriben:

```yaml
MQTT_URL: tcp://mosquitto:1883
MQTT_USER: ${PROD_MQTT_USER}
MQTT_PASSWORD: ${PROD_MQTT_PASSWORD}
```

### 3.2. Cliente Paho

`mqttClientFactory()` crea un `DefaultMqttPahoClientFactory` con:

- `serverURIs`: URL del broker,
- usuario y password,
- `automaticReconnect=true`,
- `cleanSession=true`.

La reconexion automatica es importante porque el broker puede reiniciarse en
Docker y el backend debe recuperar la suscripcion sin reiniciar toda la app.

### 3.3. Adaptador de entrada

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
```

El adaptador se suscribe al arbol de topics de un Shelly concreto y usa QoS 1.
QoS 1 significa "al menos una vez": el mensaje puede llegar duplicado, pero se
reduce el riesgo de perder lecturas frente a QoS 0.

## 4. Enrutado con Spring Integration

`mqttInboundFlow` usa `IntegrationFlow.from(mqttInbound)` y un router por topic:

| Sufijo de topic | Ruta interna | Transformacion | Canal |
|---|---|---|---|
| `/events/rpc` | `EVENTS` | JSON a `EventsRpc` | `eventsRpcChannel` |
| `/status/switch:0` | `STATUS` | JSON a `Status` | `statusChannel` |
| Otro | `IGNORE` | Sin procesamiento | `nullChannel` |

El flujo descarta por defecto topics no reconocidos. Esto evita que mensajes de
estado del dispositivo que no interesan para la aplicacion contaminen la tabla de
lecturas.

## 5. DTOs MQTT

### 5.1. `EventsRpc`

Archivo: `dtos/EventsRpc.java`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record EventsRpc(
    @JsonProperty("src") String source,
    Params params
) {}
```

`@JsonIgnoreProperties(ignoreUnknown = true)` permite aceptar payloads Shelly con
campos extra sin romper la ingesta.

`Params`:

```java
public record Params(
    @JsonProperty("ts") Double timestamp,
    @JsonProperty("switch:0") Switch switchData
) {}
```

Este formato se usa para eventos RPC donde los datos utiles viajan anidados.

### 5.2. `Status`

Archivo: `dtos/Status.java`

```java
public record Status(
    Boolean output,
    @JsonProperty("apower") Double activePower,
    @JsonProperty("aenergy") ActiveEnergy activeEnergy
) {}
```

`ActiveEnergy` solo transporta `total`, que representa el acumulado energetico.

## 6. Procesamiento de mensajes reales

Archivo: `DeviceMessageHandler.java`

### 6.1. `handleEventsRpc`

```java
@Transactional
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage)
```

Pasos:

1. Extrae el payload `EventsRpc`.
2. Llama a `readingService.saveEntity(payload)`.
3. Convierte la entidad guardada a `ReadingResponse`.
4. Publica por WebSocket con `TelemetryBroadcaster`.
5. Comprueba alertas con `AlertService`.

En `ReadingService.saveEntity(EventsRpc)`, si la lectura no trae dispositivo o no
se puede extraer la MAC, el codigo usa cadena vacia como fallback y puede crear
un dispositivo con nombre `Nuevo Enchufe `. Por eso no debe afirmarse que el
backend provisiona siempre correctamente cualquier Shelly desconocido; depende de
que el mapper haya obtenido la MAC.

### 6.2. `handleStatus`

```java
@Transactional
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage)
```

Pasos:

1. Lee el topic recibido desde `MqttHeaders.RECEIVED_TOPIC`.
2. Extrae la MAC con la convencion `shellyplugsg3-{mac}/...`.
3. Busca el dispositivo por MAC.
4. Mapea `Status` a `Reading`.
5. Guarda lectura, emite WebSocket y comprueba alertas.

La rama `STATUS` es mas directa porque el topic contiene la identidad del
dispositivo. La rama `EVENTS` depende mas del contenido del payload.

## 7. Persistencia de lecturas

Entidad: `Reading.java`

Campos:

| Campo | Tipo | Funcion |
|---|---|---|
| `time` | `Instant` | Parte temporal de la clave compuesta. |
| `device` | `Device` | Parte de dispositivo de la clave compuesta. |
| `powerW` | `BigDecimal` | Potencia activa medida o simulada. |
| `energyTotalKwh` | `BigDecimal` | Odometro acumulado. |
| `isOn` | `Boolean` | Estado del enchufe. |

La clave compuesta `time + device` permite guardar muchas lecturas por
dispositivo y conservar el orden temporal. TimescaleDB particiona por `time`.

## 8. Publicacion WebSocket STOMP

Archivo: `TelemetryBroadcaster.java`

```java
public void broadcast(ReadingResponse readingDto) {
    String destination = "/topic/readings/" + readingDto.macAddress();
    messagingTemplate.convertAndSend(destination, readingDto);
}
```

El frontend se suscribe a ese destino desde `WebsocketService.watchReadings`.
Esto separa dos problemas:

- MQTT queda como protocolo de entrada de hardware.
- STOMP queda como protocolo de salida hacia navegador.

Tambien existe emision de alertas:

```java
public void broadcast(AlertDto alertDto) {
    String destination = "/topic/alerts/" + alertDto.username();
    messagingTemplate.convertAndSend(destination, alertDto);
}
```

El backend ya publica alertas por usuario, aunque el componente actual de alertas
las consulta por REST.

## 9. Simulacion IoT asincrona

La simulacion no pasa por Mosquitto. Se ejecuta dentro del backend para que la
demo funcione aunque no exista hardware real.

### 9.1. Configuracion

Archivo: `SimulationProperties.java` y `application.properties`

```properties
simulation.enabled=${SIMULATION_ENABLED:true}
simulation.interval-ms=${SIMULATION_INTERVAL_MS:5000}
```

En produccion, `docker-compose.yml` deja `SIMULATION_ENABLED` en `true` por
defecto salvo que se defina otro valor en secretos.

### 9.2. Job programado

Archivo: `IotTelemetrySimulationJob.java`

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
public void publishSimulatedTelemetry()
```

Flujo:

1. Si `simulation.enabled=false`, sale sin hacer nada.
2. Toma `tickStart = Instant.now()`.
3. Busca dispositivos con `deviceRepository.findBySimulatedTrue()`.
4. Procesa cada dispositivo con `SimulatedTelemetryProcessor`.
5. Si un dispositivo falla, se registra warning y el job sigue con el resto.

La decision de capturar excepciones por dispositivo evita que un simulador
estropeado impida generar lecturas para los demas.

### 9.3. Procesador por dispositivo

Archivo: `SimulatedTelemetryProcessor.java`

El metodo `processDevice` usa una transaccion nueva por dispositivo:

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void processDevice(Device device, Instant tickStart, long intervalMs)
```

Pasos:

1. Lee `SimulationProfile` del dispositivo.
2. Si el dispositivo esta apagado, usa `powerW = 0`.
3. Calcula un desfase de milisegundos con `device.getId() % 1000L`.
4. Obtiene el ultimo `energyTotalKwh` del dispositivo.
5. Calcula el siguiente odometro si esta encendido.
6. Guarda lectura con `ReadingService.saveSimulatedReading`.
7. Emite lectura por WebSocket.
8. Comprueba alertas de potencia.

El desfase por dispositivo reduce colisiones de clave primaria cuando varios
simuladores se procesan en el mismo tick.

## 10. Perfiles de simulacion

Enum: `SimulationProfile.java`

| Perfil | Intencion funcional |
|---|---|
| `SINE_WAVE` | Onda de prueba para ver variacion continua. |
| `OVEN` | Picos de consumo alto propios de resistencias. |
| `WASHING_MACHINE` | Ciclos variables. |
| `TELEVISION` | Consumo moderado y estable. |
| `FAN` | Carga baja-media. |
| `DESKTOP_PC` | Uso variable de oficina. |
| `FRIDGE` | Ciclos intermitentes. |
| `STANDBY` | Consumo fantasma bajo pero persistente. |
| `CONSTANT_HIGH_LOAD` | Carga alta pensada para probar alertas. |

Cada perfil se calcula mediante clases bajo `backend/src/main/java/.../simulation`.
El registro central es `SimulationProfileRegistry`.

## 11. Relacion con alertas

Tanto MQTT real como simulacion llaman a:

```java
alertService.checkPowerThreshold(reading);
```

El servicio:

1. descarta lecturas incompletas,
2. exige usuario y tarifa,
3. resuelve el periodo aplicable con `CalendarResolverService`,
4. lee la potencia contratada de ese periodo,
5. compara `powerW / 1000` con `contractedPowerKw`,
6. crea alerta `OVERPOWER` si se supera el limite,
7. publica la alerta por `/topic/alerts/{username}`.

Esto permite que un simulador `CONSTANT_HIGH_LOAD` dispare alertas de forma
controlada si el contrato tiene poca potencia. Es util para demostrar el producto.

## 12. Secuencia completa de simulador

```mermaid
sequenceDiagram
    participant User as Usuario
    participant Angular
    participant DeviceController
    participant DeviceService
    participant Job as IotTelemetrySimulationJob
    participant Processor as SimulatedTelemetryProcessor
    participant DB as TimescaleDB
    participant WS as STOMP

    User->>Angular: Crear simulador
    Angular->>DeviceController: POST /api/v1/devices/simulated
    DeviceController->>DeviceService: createSimulatedDevice(request, principal)
    DeviceService-->>Angular: DeviceDto con MAC SIM...
    Job->>DeviceService: buscar dispositivos simulados
    Job->>Processor: processDevice(device)
    Processor->>DB: INSERT readings
    Processor->>WS: /topic/readings/{mac}
    WS-->>Angular: ReadingResponse
```

## 13. Limitaciones actuales

- La suscripcion MQTT esta fijada al patron `shellyplugsg3-9070694d3590/#`; para
  varios Shelly reales habria que ampliar la estrategia de topics.
- MQTT usa puerto 1883 sin TLS en Docker Compose. La guia de despliegue lo marca
  como deuda de seguridad.
- No hay reintento de parseo por mensaje malformado mas alla de lo que permite
  Spring Integration.
- La ingesta `events/rpc` puede crear un dispositivo con MAC vacia si el mapper
  no obtiene una MAC valida.
- Las alertas WebSocket se publican desde backend, pero la pantalla actual de
  alertas se refresca por REST.
