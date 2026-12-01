# Anexo C - Ingesta asincrona de telemetria MQTT

## 1. Objetivo del modulo

El modulo de telemetria convierte mensajes IoT en datos utiles para la aplicacion. Su funcion no es solo recibir JSON: debe identificar el tipo de mensaje, transformarlo a DTO, persistir una lectura, emitirla en tiempo real al frontend y comprobar si genera una alerta de maximetro.

El flujo real usa:

- Eclipse Mosquitto como broker MQTT.
- Spring Integration MQTT como consumidor dentro del backend.
- DTOs `EventsRpc` y `Status` para representar payloads Shelly.
- `ReadingService` para persistencia.
- `TelemetryBroadcaster` para WebSocket STOMP.
- `AlertService` para detectar sobrepotencia.

## 2. Arquitectura general

```mermaid
flowchart TD
    Shelly[Enchufe Shelly] -->|topic shellyplugsg3-.../#| Mosquitto[Eclipse Mosquitto]
    Mosquitto --> Adapter[MqttPahoMessageDrivenChannelAdapter]
    Adapter --> Router[IntegrationFlow por topic]
    Router -->|/events/rpc| Events[Transformers.fromJson EventsRpc]
    Router -->|/status/switch:0| Status[Transformers.fromJson Status]
    Events --> EventsChannel[eventsRpcChannel]
    Status --> StatusChannel[statusChannel]
    EventsChannel --> Handler[DeviceMessageHandler]
    StatusChannel --> Handler
    Handler --> ReadingService[ReadingService]
    ReadingService --> DB[(readings hypertable)]
    Handler --> WS[TelemetryBroadcaster]
    Handler --> Alert[AlertService]
    WS --> Angular[Angular STOMP]
```

La decision clave es usar canales separados (`eventsRpcChannel` y `statusChannel`). Asi cada formato de mensaje puede transformarse y procesarse de forma clara sin mezclar estructuras JSON distintas.

## 3. Configuracion MQTT

La clase `MqttConfig` esta anotada con:

```java
@Configuration
@EnableIntegration
public class MqttConfig { ... }
```

### 3.1. Conexion al broker

`mqttClientFactory()` crea un `DefaultMqttPahoClientFactory` con:

- `mqtt.url`
- `mqtt.username`
- `mqtt.password`
- reconexion automatica activada
- sesion limpia

```java
options.setServerURIs(new String[] { mqttUrl });
options.setUserName(mqttUsername);
options.setPassword(mqttPassword.toCharArray());
options.setAutomaticReconnect(true);
options.setCleanSession(true);
```

En local, esos valores salen de `application.properties`. En Docker, `docker-compose.yml` los sobreescribe mediante variables de entorno y apunta a `tcp://mosquitto:1883`, usando el nombre del servicio dentro de la red `iot_net`.

### 3.2. Adaptador de entrada

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
```

El cliente se suscribe al arbol de topics del dispositivo Shelly configurado. El QoS es `1`, por lo que el broker intenta entregar el mensaje al menos una vez. El frontend reduce duplicados consecutivos comparando timestamps en el store, aunque eso no equivale a una idempotencia completa de toda la cadena MQTT.

### 3.3. Canales internos

```java
@Bean
public MessageChannel eventsRpcChannel() {
    return new DirectChannel();
}

@Bean
MessageChannel statusChannel() {
    return new DirectChannel();
}
```

`DirectChannel` ejecuta el handler en el hilo del flujo de integracion. Para este proyecto es suficiente porque el procesamiento es corto: mapear, guardar, emitir y comprobar alerta.

## 4. Enrutado por topic

`mqttInboundFlow` enruta segun el topic recibido:

```java
if (topic != null && topic.endsWith("/events/rpc")) return "EVENTS";
if (topic != null && topic.endsWith("/status/switch:0")) return "STATUS";
return "IGNORE";
```

Despues aplica transformaciones:

| Rama | Topic esperado | Transformacion | Canal |
| --- | --- | --- | --- |
| `EVENTS` | termina en `/events/rpc` | JSON a `EventsRpc` | `eventsRpcChannel` |
| `STATUS` | termina en `/status/switch:0` | JSON a `Status` | `statusChannel` |
| `IGNORE` | cualquier otro topic | se descarta | `nullChannel` |

Esta estrategia evita procesar mensajes de diagnostico o configuracion del Shelly que no aportan lecturas electricas.

## 5. DTOs MQTT

### 5.1. EventsRpc

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record EventsRpc(
    @JsonProperty("src") String source,
    Params params
) {}
```

`Params` contiene:

```java
public record Params(
    @JsonProperty("ts") Double timestamp,
    @JsonProperty("switch:0") Switch switchData
) {}
```

`Switch` contiene potencia activa y energia:

```java
public record Switch(
    @JsonProperty("aenergy") ActiveEnergy activeEnergy,
    @JsonProperty("apower") Double activePower
) {}
```

El Shelly envia energia en Wh. El backend guarda `energyTotalKwh`, por eso `EventsRpcMapper.toKwh` divide entre 1000.

### 5.2. Status

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Status(
    Boolean output,
    @JsonProperty("apower") Double activePower,
    @JsonProperty("aenergy") ActiveEnergy activeEnergy
) {}
```

`Status` no trae el MAC como campo propio. `DeviceMessageHandler.handleStatus` lo extrae del topic:

```java
String macAddress = (topic != null) ? topic.split("/")[0].split("-")[1] : null;
```

Por eso el topic debe mantener el formato `shellyplugsg3-{mac}/...`.

## 6. Procesamiento en DeviceMessageHandler

`DeviceMessageHandler` tiene dos metodos anotados con `@ServiceActivator`.

### 6.1. eventsRpcChannel

```java
@Transactional
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage) {
    EventsRpc payload = mqttMessage.getPayload();
    Reading reading = readingService.saveEntity(payload);
    broadcaster.broadcast(readingResponseMapper.toDto(reading));
    alertService.checkPowerThreshold(reading);
}
```

Flujo:

1. Recibe `EventsRpc`.
2. `ReadingService.saveEntity(EventsRpc)` mapea a entidad.
3. Persiste la lectura en `readings`.
4. Emite `ReadingResponse` a `/topic/readings/{mac}`.
5. Comprueba alerta de potencia.

### 6.2. statusChannel

```java
@Transactional
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage) {
    String topic = mqttMessage.getHeaders().get(MqttHeaders.RECEIVED_TOPIC, String.class);
    String macAddress = (topic != null) ? topic.split("/")[0].split("-")[1] : null;
    DeviceDto deviceDto = deviceService.findByMacAddress(macAddress);

    Status payload = mqttMessage.getPayload();
    Reading reading = readingService.saveEntity(deviceDto, payload);
    broadcaster.broadcast(readingResponseMapper.toDto(reading));
    alertService.checkPowerThreshold(reading);
}
```

Aqui se busca primero el dispositivo por MAC. Si no existe, el servicio lanza `EntityNotFoundException`. A diferencia de `EventsRpc`, esta rama no crea dispositivos automaticamente.

## 7. Mapeo a entidad Reading

### 7.1. EventsRpcMapper

`EventsRpcMapper` usa MapStruct:

| Origen MQTT | Destino `Reading` |
| --- | --- |
| `params.timestamp` | `time` como `Instant` |
| `source` | `device` extraido por MAC |
| `params.switchData.activePower` | `powerW` |
| `params.switchData.activeEnergy.total` | `energyTotalKwh` convertido de Wh a kWh |
| - | `isOn` ignorado |

Si `source` es `shellyplugsg3-9070694d3590`, el mapper toma la parte posterior al ultimo guion como MAC.

### 7.2. StatusMapper

`StatusMapper` mapea:

| Origen MQTT | Destino `Reading` |
| --- | --- |
| `activePower` | `powerW` |
| `activeEnergy.total` | `energyTotalKwh` convertido de Wh a kWh |
| `output` | `isOn` |

El tiempo se asigna en `ReadingService.saveEntity(DeviceDto, Status)` con `Instant.now()`, porque el DTO `Status` no trae timestamp en el record usado por la aplicacion.

## 8. Persistencia y comportamiento ante dispositivo desconocido

`ReadingService.saveEntity(EventsRpc)` crea una entidad `Reading` y busca el dispositivo por MAC. Si no lo encuentra, crea un `Device` nuevo:

```java
Device managedDevice = deviceRepository.findByMacAddress(macAddress)
    .orElseGet(() -> {
        Device newDevice = new Device();
        newDevice.setMacAddress(macAddress);
        newDevice.setName("Nuevo Enchufe " + macAddress);
        newDevice.setIsOn(true);
        return deviceRepository.save(newDevice);
    });
```

Hay que matizar que si el mapper no consigue extraer MAC, el servicio puede usar cadena vacia como fallback. Por eso no conviene afirmar que todos los mensajes desconocidos quedan correctamente provisionados: el alta automatica depende de que `source` tenga el formato esperado.

En `Status`, en cambio, se exige que el dispositivo ya exista porque se llama a `deviceService.findByMacAddress(macAddress)`.

## 9. Emision en tiempo real con WebSocket STOMP

`TelemetryBroadcaster` publica dos tipos de mensajes:

```java
public void broadcast(ReadingResponse readingDto) {
    String destination = "/topic/readings/" + readingDto.macAddress();
    messagingTemplate.convertAndSend(destination, readingDto);
}

public void broadcast(AlertDto alertDto) {
    String destination = "/topic/alerts/" + alertDto.username();
    messagingTemplate.convertAndSend(destination, alertDto);
}
```

La configuracion STOMP esta en `StompWebSocketConfig`:

- Endpoint de handshake: `/ws-iot`.
- Broker simple: `/topic`.
- Prefijo de mensajes hacia backend: `/app`.
- Origenes permitidos sincronizados con la configuracion CORS.

El frontend se conecta con `RxStomp` a `/ws-iot` y escucha `/topic/readings/{macAddress}`.

## 10. Alertas de maximetro

Despues de guardar cada lectura, `AlertService.checkPowerThreshold` aplica:

1. Si no hay lectura, dispositivo, potencia o tiempo, sale sin hacer nada.
2. Si el dispositivo no tiene usuario o tarifa, sale sin alerta.
3. Resuelve periodo aplicable con `CalendarResolverService`.
4. Busca potencia contratada para ese periodo.
5. Convierte W a kW.
6. Si la potencia actual supera la contratada, guarda alerta `OVERPOWER`.
7. Emite la alerta a `/topic/alerts/{username}`.

El mensaje incluye nombre del dispositivo, potencia medida, periodo y porcentaje del limite. Esto esta pensado para que el usuario entienda por que se ha generado la incidencia.

## 11. Telemetria simulada

La telemetria simulada no pasa por MQTT ni por Mosquitto. La genera el backend con `IotTelemetrySimulationJob`:

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
public void publishSimulatedTelemetry() { ... }
```

El job:

1. Comprueba `simulation.enabled`.
2. Calcula `tickStart = Instant.now()`.
3. Lee `simulation.interval-ms`.
4. Busca `deviceRepository.findBySimulatedTrue()`.
5. Procesa cada dispositivo con `SimulatedTelemetryProcessor`.

`SimulatedTelemetryProcessor` usa una transaccion nueva por dispositivo:

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void processDevice(Device device, Instant tickStart, long intervalMs) { ... }
```

La razon es practica: si falla un simulador, no se revierte todo el tick ni se impide procesar el resto.

### 11.1. Calculo de lectura simulada

El procesador:

- Lee el perfil `SimulationProfile`.
- Comprueba si el dispositivo esta encendido.
- Anade un desfase de milisegundos basado en `device.getId()` para evitar colisiones de PK `(time, device_id)`.
- Calcula potencia con `SimulationProfileRegistry`.
- Recupera el ultimo `energyTotalKwh`.
- Calcula el siguiente odometro:

```text
nextKwh = previousKwh + (powerW * intervalSeconds / 1000 / 3600)
```

- Persiste con `ReadingService.saveSimulatedReading`.
- Emite por WebSocket y comprueba alertas.

El resultado final para Angular es el mismo que si viniera de MQTT: un `ReadingResponse` publicado en `/topic/readings/{mac}`.

## 12. Diferencia entre telemetria real y simulada

| Aspecto | Telemetria real | Telemetria simulada |
| --- | --- | --- |
| Entrada | Mosquitto + MQTT | Job `@Scheduled` |
| Fuente | Dispositivo Shelly | Backend |
| DTO inicial | `EventsRpc` o `Status` | No usa DTO MQTT |
| Persistencia | `ReadingService.saveEntity(...)` | `ReadingService.saveSimulatedReading(...)` |
| WebSocket | Si | Si |
| Alertas | Si | Si |
| Dependencia externa | Broker y hardware | Solo base de datos y backend |

La simulacion existe para demostraciones y pruebas funcionales. No sustituye a la integracion MQTT real, pero comparte salida y reglas de negocio.

## 13. Configuracion en despliegue

En `docker-compose.yml`:

- `mosquitto` usa la imagen `eclipse-mosquitto:2.1.2-alpine`.
- Expone `1883:1883` para el Shelly fisico.
- Monta configuracion y fichero de passwords desde `mosquitto/config`.
- `backend` recibe `MQTT_URL=tcp://mosquitto:1883` y credenciales por variables de entorno.
- `SIMULATION_ENABLED` controla si los dispositivos simulados generan datos en produccion.

El comentario del compose indica una deuda de seguridad: MQTT por `1883` va en texto plano. La mejora prevista es TLS en `8883` o una VPN si el hardware lo permite.

## 14. Secuencia completa de una lectura real

```mermaid
sequenceDiagram
    participant Shelly
    participant Broker as Mosquitto
    participant Adapter as MQTT Adapter
    participant Flow as IntegrationFlow
    participant Handler as DeviceMessageHandler
    participant Reading as ReadingService
    participant DB as TimescaleDB
    participant WS as TelemetryBroadcaster
    participant Alerts as AlertService
    participant Angular

    Shelly->>Broker: Publica JSON MQTT
    Broker->>Adapter: Entrega topic y payload
    Adapter->>Flow: Message con cabeceras MQTT
    Flow->>Flow: Decide EVENTS o STATUS
    Flow->>Handler: DTO transformado
    Handler->>Reading: saveEntity(...)
    Reading->>DB: INSERT readings
    DB-->>Reading: Reading persistida
    Handler->>WS: broadcast(ReadingResponse)
    WS-->>Angular: /topic/readings/{mac}
    Handler->>Alerts: checkPowerThreshold(reading)
    Alerts->>DB: INSERT alerts si supera limite
```

## 15. Valoracion tecnica

El uso de Spring Integration MQTT encaja bien porque desacopla transporte y negocio. `MqttConfig` decide como entran y se clasifican los mensajes; `DeviceMessageHandler` decide que hacer con una lectura ya convertida en DTO. Esa separacion facilita mantener el codigo: si cambia el topic o aparece otro formato de Shelly, se modifica la rama de integracion sin reescribir la logica de alertas, persistencia o WebSocket.
