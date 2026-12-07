# Anexo C. Telemetria MQTT y simulacion IoT

## 1. Objetivo del subsistema

El subsistema de telemetria se encarga de transformar datos electricos en lecturas persistidas y eventos en tiempo real para Angular. En Wattimizer hay dos fuentes de datos:

1. **Dispositivo fisico Shelly** que publica por MQTT en Mosquitto.
2. **Simuladores internos** que generan lecturas con perfiles de consumo sin usar MQTT.

Ambas rutas terminan en la misma tabla `readings`, publican por STOMP al frontend y pasan por la comprobacion de alertas.

## 2. Configuracion MQTT con Spring Integration

La clase `MqttConfig` activa Spring Integration con `@EnableIntegration` y define:

- `MqttPahoClientFactory`
- Canal `eventsRpcChannel`
- Canal `statusChannel`
- Adaptador inbound `MqttPahoMessageDrivenChannelAdapter`
- `IntegrationFlow` de enrutado por topic

Propiedades usadas:

```properties
mqtt.url=${MQTT_URL:tcp://localhost:1883}
mqtt.username=${MQTT_USER:gateway-service}
mqtt.password=${MQTT_PASSWORD:s3cr3t}
```

En Docker, el backend usa `MQTT_URL=tcp://mosquitto:1883`, porque `localhost` dentro del contenedor seria el propio contenedor de Spring Boot y no el broker.

## 3. Suscripcion al broker

El adaptador se suscribe a:

```text
shellyplugsg3-9070694d3590/#
```

Configuracion relevante:

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
adapter.setQos(1);
```

El QoS 1 busca entrega al menos una vez. Por eso el frontend tambien deduplica lecturas por timestamp cuando escucha STOMP, ya que el sistema puede recibir mensajes muy proximos por distintos canales del dispositivo.

## 4. Enrutado de topics

`mqttInboundFlow` inspecciona la cabecera `MqttHeaders.RECEIVED_TOPIC` y decide la ruta:

| Sufijo de topic | Ruta interna | DTO JSON | Canal |
| --- | --- | --- | --- |
| `/events/rpc` | `EVENTS` | `EventsRpc` | `eventsRpcChannel` |
| `/status/switch:0` | `STATUS` | `Status` | `statusChannel` |
| Otro | `IGNORE` | - | `nullChannel` |

Flujo:

```mermaid
flowchart TD
    A[Mosquitto] --> B[MqttPahoMessageDrivenChannelAdapter]
    B --> C{Topic recibido}
    C -->|endsWith /events/rpc| D[Transform JSON a EventsRpc]
    C -->|endsWith /status/switch:0| E[Transform JSON a Status]
    C -->|otro| F[nullChannel]
    D --> G[eventsRpcChannel]
    E --> H[statusChannel]
    G --> I[DeviceMessageHandler.handleEventsRpc]
    H --> J[DeviceMessageHandler.handleStatus]
```

## 5. DTOs MQTT

### 5.1. `EventsRpc`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record EventsRpc(
        @JsonProperty("src")
        String source,
        Params params
) {}
```

El campo `src` contiene el identificador de origen, por ejemplo `shellyplugsg3-9070694d3590`. El mapper extrae la MAC usando el texto despues del ultimo guion.

### 5.2. `Status`

`Status` representa el payload del estado del switch. Se mapea mediante `StatusMapper` a una entidad `Reading`, tomando:

- potencia activa (`activePower`) hacia `powerW`;
- energia acumulada en Wh hacia `energyTotalKwh` dividiendo entre 1000;
- estado de salida hacia `isOn`.

## 6. Procesamiento de mensajes MQTT

La clase `DeviceMessageHandler` contiene dos `@ServiceActivator`.

### 6.1. Eventos RPC

```java
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage) {
    EventsRpc payload = mqttMessage.getPayload();
    Reading reading = readingService.saveEntity(payload);
    broadcaster.broadcast(readingResponseMapper.toDto(reading));
    alertService.checkPowerThreshold(reading);
}
```

Pasos:

1. Recibe `EventsRpc`.
2. `ReadingService.saveEntity(payload)` transforma y persiste lectura.
3. `TelemetryBroadcaster` publica la lectura por STOMP.
4. `AlertService` comprueba si supera potencia contratada.

### 6.2. Estado `status/switch:0`

```java
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage) {
    String topic = mqttMessage.getHeaders().get(MqttHeaders.RECEIVED_TOPIC, String.class);
    String macAddress = (topic != null) ? topic.split("/")[0].split("-")[1] : null;
    DeviceDto deviceDto = deviceService.findByMacAddress(macAddress);
    Reading reading = readingService.saveEntity(deviceDto, mqttMessage.getPayload());
    broadcaster.broadcast(readingResponseMapper.toDto(reading));
    alertService.checkPowerThreshold(reading);
}
```

Aqui la MAC se obtiene desde el topic. Si el dispositivo no esta registrado, `DeviceService.findByMacAddress` lanza `EntityNotFoundException`.

## 7. Mapeo a `Reading`

### 7.1. `EventsRpcMapper`

`EventsRpcMapper` convierte el timestamp numerico a `Instant`, la energia de Wh a kWh y asocia el dispositivo por MAC.

```java
@Mapping(source = "params.timestamp", target = "time", qualifiedByName = "doubleToInstant")
@Mapping(source = "source", target = "device", qualifiedByName = "mapSourceToDevice")
@Mapping(source = "params.switchData.activePower", target = "powerW")
@Mapping(source = "params.switchData.activeEnergy.total", target = "energyTotalKwh", qualifiedByName = "toKwh")
@Mapping(target = "isOn", ignore = true)
public abstract Reading toEntity(EventsRpc dto);
```

Si `source` no trae MAC valida, el mapper puede devolver dispositivo nulo. Despues `ReadingService.saveEntity(EventsRpc)` aplica una ruta de respaldo: si no encuentra MAC, usa cadena vacia y puede crear un dispositivo con esa MAC. Por eso no se debe documentar como "provisionamiento automatico fiable"; es un fallback tecnico, no un flujo de alta recomendado.

### 7.2. `StatusMapper`

El estado se guarda con hora actual:

```java
reading.setTime(Instant.now());
reading.setDevice(deviceDtoMapper.toEntity(deviceDto));
```

La decision tiene sentido porque el payload `status/switch:0` representa el estado actual recibido en ese instante.

## 8. Persistencia y emision WebSocket

Despues de guardar una lectura, el backend publica:

```java
String destination = "/topic/readings/" + readingDto.macAddress();
messagingTemplate.convertAndSend(destination, readingDto);
```

Para alertas:

```java
String destination = "/topic/alerts/" + alertDto.username();
messagingTemplate.convertAndSend(destination, alertDto);
```

El frontend actual escucha lecturas desde `WebsocketService.watchReadings(macAddress)`. Las alertas se publican por STOMP, aunque la pantalla `AlertsComponent` las carga por REST.

## 9. Deteccion de alertas de potencia

`AlertService.checkPowerThreshold(reading)` se ejecuta tras cada lectura real o simulada.

Condiciones para generar alerta:

1. La lectura tiene dispositivo, potencia y tiempo.
2. El dispositivo tiene usuario.
3. El usuario tiene tarifa.
4. `CalendarResolverService` resuelve el periodo aplicable.
5. Existe potencia contratada para ese periodo.
6. La potencia actual en kW supera la potencia contratada.

Si se supera el limite:

- se crea `Alert` con tipo `OVERPOWER`;
- se guarda en `alerts`;
- se emite por `/topic/alerts/{username}`.

Mensaje generado:

```text
¡ALERTA CRITICA DE MAXIMETRO! El dispositivo {nombre} ha registrado
un pico de {kW} kW en {periodo}, sobrepasando la potencia contratada...
```

## 10. Simulacion IoT

La simulacion existe para que el proyecto se pueda probar sin Shelly fisico. Se controla con:

```properties
simulation.enabled=${SIMULATION_ENABLED:true}
simulation.interval-ms=${SIMULATION_INTERVAL_MS:5000}
```

### 10.1. Job programado

`SchedulingConfig` activa `@EnableScheduling`. `IotTelemetrySimulationJob` ejecuta:

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
public void publishSimulatedTelemetry()
```

Pasos:

1. Si `simulation.enabled` es falso, termina.
2. Lee dispositivos con `deviceRepository.findBySimulatedTrue()`.
3. Procesa cada dispositivo con `SimulatedTelemetryProcessor`.
4. Si un dispositivo falla, se registra warning y el resto del tick continua.

### 10.2. Procesamiento por dispositivo

`SimulatedTelemetryProcessor.processDevice` usa una transaccion nueva por equipo:

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
```

La razon es aislar fallos: una lectura corrupta o un problema puntual en un simulador no debe revertir las lecturas del resto.

Flujo:

```mermaid
sequenceDiagram
    participant J as IotTelemetrySimulationJob
    participant P as SimulatedTelemetryProcessor
    participant R as ReadingRepository
    participant S as ReadingService
    participant W as TelemetryBroadcaster
    participant A as AlertService

    J->>P: processDevice(device, tickStart, intervalMs)
    P->>P: calcula powerW segun perfil
    P->>R: busca ultima lectura por MAC
    R-->>P: energyTotalKwh anterior
    P->>P: calcula nuevo odometro kWh
    P->>S: saveSimulatedReading(...)
    S-->>P: Reading persistida
    P->>W: broadcast(ReadingResponse)
    P->>A: checkPowerThreshold(reading)
```

### 10.3. Perfiles de simulacion

Perfiles disponibles:

| Perfil | Intencion funcional |
| --- | --- |
| `SINE_WAVE` | Onda de prueba para ver variacion suave. |
| `OVEN` | Consumo con picos altos. |
| `WASHING_MACHINE` | Ciclos variables. |
| `TELEVISION` | Consumo estable moderado. |
| `FAN` | Carga baja-media continua. |
| `DESKTOP_PC` | Consumo de ordenador de sobremesa. |
| `FRIDGE` | Ciclos de compresor. |
| `STANDBY` | Consumo fantasma bajo pero persistente. |
| `CONSTANT_HIGH_LOAD` | Carga alta constante para probar alertas. |

Los nombres se guardan en la base de datos como texto; por eso el enum advierte que deben mantenerse estables.

### 10.4. Odometro de energia

La energia acumulada se calcula a partir de potencia e intervalo:

```text
kWh nuevo = kWh anterior + (powerW * segundos / 1000 / 3600)
```

En codigo se usa `BigDecimal` y escala de 4 decimales para evitar errores acumulados grandes en una serie temporal larga.

## 11. Alta de simuladores

Hay dos formas:

| Endpoint | Funcion |
| --- | --- |
| `POST /api/v1/devices/simulated` | Crea un simulador con nombre y perfil. |
| `POST /api/v1/devices/simulated/demo-pack` | Crea un simulador por cada perfil que falte al usuario. |

Las MAC simuladas se generan con prefijo `SIM`:

```text
SIM000000001
SIM000000002
...
```

`DeviceService.createDemoSimulatorPack` evita duplicar perfiles ya existentes para el mismo usuario.

## 12. Diferencia entre telemetria real y simulada

| Aspecto | MQTT real | Simulacion |
| --- | --- | --- |
| Origen | Shelly via Mosquitto | Job Spring programado |
| Entrada JSON | `EventsRpc` o `Status` | No hay payload externo |
| Mapper | MapStruct (`EventsRpcMapper`, `StatusMapper`) | Construccion directa en `ReadingService.saveSimulatedReading` |
| Tiempo | Timestamp del payload o `Instant.now()` | `tickStart` con pequeno desfase por dispositivo |
| Publicacion STOMP | Si | Si |
| Alertas | Si | Si |
| Persistencia | `readings` | `readings` |

La simulacion no pasa por Mosquitto. Esto es importante: los simuladores son una ayuda interna de demo y pruebas, no una emulacion completa del broker MQTT.

## 13. Riesgos y limitaciones actuales

- La suscripcion MQTT esta fijada al prefijo de un Shelly concreto (`shellyplugsg3-9070694d3590/#`).
- El puerto Mosquitto 1883 esta expuesto en texto plano; el propio `docker-compose.yml` marca la deuda de seguridad y recomienda TLS/8883 o VPN.
- El fallback de dispositivo desconocido en `events/rpc` no debe usarse como alta funcional.
- Las alertas STOMP se emiten, pero el componente de alertas actual usa REST para cargar la tabla.
- No hay reintento funcional por mensaje fallido mas alla de lo que aporte MQTT QoS 1 y la reconexion del cliente.
