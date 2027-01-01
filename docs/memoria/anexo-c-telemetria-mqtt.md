# Anexo C: Ingesta de telemetria asincrona con Spring Integration MQTT

Este anexo documenta el flujo real de telemetria de Wattimizer. La entrada de
datos IoT no pasa por un endpoint REST: el backend escucha MQTT, transforma los
payloads Shelly, guarda lecturas y emite eventos al frontend por STOMP.

## 1. Vista general del flujo

```mermaid
sequenceDiagram
    participant Shelly as Shelly Plug / MQTT
    participant Broker as Mosquitto
    participant Flow as MqttConfig IntegrationFlow
    participant Handler as DeviceMessageHandler
    participant DB as TimescaleDB readings
    participant Alert as AlertService
    participant WS as TelemetryBroadcaster
    participant UI as Angular Dashboard

    Shelly->>Broker: topic shellyplugsg3-.../events/rpc o /status/switch:0
    Broker->>Flow: mensaje MQTT QoS 1
    Flow->>Flow: route por topic
    Flow->>Handler: EventsRpc o Status
    Handler->>DB: guardar Reading
    Handler->>Alert: comprobar maximetro
    Handler->>WS: /topic/readings/{mac}
    WS-->>UI: ReadingResponse en tiempo real
```

La arquitectura separa tres responsabilidades:

1. `MqttConfig` se encarga de conectarse al broker y enrutar mensajes.
2. `DeviceMessageHandler` ejecuta la transaccion de negocio.
3. `TelemetryBroadcaster` publica hacia Angular por WebSocket.

## 2. Configuracion MQTT

La configuracion esta en `MqttConfig`.

### 2.1. Conexion al broker

`MqttPahoClientFactory` usa estas propiedades:

```properties
mqtt.url=${MQTT_URL:tcp://localhost:1883}
mqtt.username=${MQTT_USER:gateway-service}
mqtt.password=${MQTT_PASSWORD:s3cr3t}
```

Opciones relevantes:

- `setAutomaticReconnect(true)`: si el broker se reinicia, el cliente intenta
  reconectar.
- `setCleanSession(true)`: no conserva sesion MQTT anterior.
- usuario y password vienen de propiedades para poder cambiar entre local y
  Docker sin tocar codigo.

En Docker, el backend apunta a:

```yaml
MQTT_URL: tcp://mosquitto:1883
```

### 2.2. Adaptador de entrada

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
```

El backend escucha todos los subtopics bajo
`shellyplugsg3-9070694d3590/#` con QoS 1. Esto esta ajustado a un dispositivo
Shelly concreto o a un patron de laboratorio. Si se quisieran multiples Shelly
con prefijos distintos, habria que parametrizar los topics.

## 3. Enrutado con Spring Integration

`mqttInboundFlow()` toma cada mensaje y mira la cabecera
`MqttHeaders.RECEIVED_TOPIC`.

| Sufijo del topic | Ruta logica | Transformacion | Canal de salida |
|---|---|---|---|
| `/events/rpc` | `EVENTS` | JSON a `EventsRpc` | `eventsRpcChannel` |
| `/status/switch:0` | `STATUS` | JSON a `Status` | `statusChannel` |
| Cualquier otro | `IGNORE` | Ninguna | `nullChannel` |

Esta decision evita meter condicionales MQTT dentro de los servicios de negocio.
El servicio recibe objetos Java ya transformados.

## 4. DTOs de entrada Shelly

### 4.1. `EventsRpc`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record EventsRpc(
    @JsonProperty("src") String source,
    Params params
) {}
```

El campo `source` se usa para identificar la fuente que envia el evento. El
payload real de consumo vive dentro de `params`.

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Params(
    @JsonProperty("ts") Double timestamp,
    @JsonProperty("switch:0") Switch switchData
) {}
```

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Switch(
    @JsonProperty("aenergy") ActiveEnergy activeEnergy,
    @JsonProperty("apower") Double activePower
) {}
```

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record ActiveEnergy(Double total) {}
```

`@JsonIgnoreProperties(ignoreUnknown = true)` es importante porque Shelly puede
mandar mas campos de los que Wattimizer necesita. El backend solo extrae
potencia activa y energia acumulada.

### 4.2. `Status`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Status(
    Boolean output,
    @JsonProperty("apower") Double activePower,
    @JsonProperty("aenergy") ActiveEnergy activeEnergy
) {}
```

`Status` representa el estado actual del switch. El topic se usa para extraer la
MAC:

```java
String macAddress = topic.split("/")[0].split("-")[1];
```

La MAC sale del prefijo `shellyplugsg3-<mac>`. Si el topic no tiene ese formato,
el flujo no puede asociar correctamente el mensaje a un dispositivo registrado.

## 5. Persistencia de lecturas

`DeviceMessageHandler` tiene dos `@ServiceActivator`:

```java
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage)
```

```java
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage)
```

Ambos metodos son transaccionales y acaban creando una entidad `Reading`.

### 5.1. Flujo `events/rpc`

1. Se obtiene `EventsRpc`.
2. `ReadingService.saveEntity(payload)` transforma el DTO con `EventsRpcMapper`.
3. Si la lectura no trae MAC valida, el codigo usa cadena vacia como fallback.
4. Busca `Device` por MAC; si no existe, crea un dispositivo nuevo con nombre
   `"Nuevo Enchufe " + macAddress`, `isOn=true` y sin usuario asignado.
5. Guarda la lectura.
6. Publica `ReadingResponse` por STOMP.
7. Comprueba alertas de maximetro.

Es importante no afirmar que este flujo asigna automaticamente el dispositivo a
un usuario real. Puede crear un dispositivo sin propietario para no perder la
telemetria, pero la asociacion empresarial se hace despues mediante claim.

### 5.2. Flujo `status/switch:0`

1. Extrae la MAC desde el topic.
2. Busca el dispositivo con `DeviceService.findByMacAddress(macAddress)`.
3. Mapea el estado Shelly a `Reading`.
4. Fija `time = Instant.now()`.
5. Persiste la lectura, publica por STOMP y comprueba alertas.

Este flujo exige que el dispositivo exista. Si la MAC no esta registrada, el
servicio lanza `EntityNotFoundException`.

## 6. Salida hacia Angular por STOMP

`TelemetryBroadcaster` usa `SimpMessagingTemplate`:

```java
public void broadcast(ReadingResponse readingDto) {
    String destination = "/topic/readings/" + readingDto.macAddress();
    messagingTemplate.convertAndSend(destination, readingDto);
}
```

Para alertas:

```java
public void broadcast(AlertDto alertDto) {
    String destination = "/topic/alerts/" + alertDto.username();
    messagingTemplate.convertAndSend(destination, alertDto);
}
```

El WebSocket se configura en `/ws-iot` con broker simple `/topic`. Angular se
suscribe a `/topic/readings/{macAddress}` mediante `RxStomp`.

## 7. Alertas de maximetro

Despues de guardar cada lectura, `AlertService.checkPowerThreshold(reading)`
realiza:

1. Comprueba que lectura, dispositivo, potencia y tiempo existan.
2. Obtiene usuario y tarifa del dispositivo.
3. Resuelve el periodo aplicable con `CalendarResolverService`.
4. Lee la potencia contratada del periodo desde
   `TariffContractedPowerRepository`.
5. Convierte `powerW` a kW.
6. Si `currentPowerKw > contractedPowerKw`, crea alerta `OVERPOWER`.
7. Publica la alerta por `/topic/alerts/{username}`.

La alerta solo se genera si existe calendario regulatorio y potencia contratada
para el periodo. En caso contrario, el sistema prefiere no alertar antes que
generar falsos positivos.

## 8. Simulacion de telemetria

La simulacion no usa Mosquitto. Es un flujo interno del backend pensado para
demostraciones.

### 8.1. Activacion

Propiedades:

```properties
simulation.enabled=${SIMULATION_ENABLED:true}
simulation.interval-ms=${SIMULATION_INTERVAL_MS:5000}
```

`IotTelemetrySimulationJob` ejecuta:

```java
@Scheduled(fixedRateString = "${simulation.interval-ms:5000}")
public void publishSimulatedTelemetry()
```

Si `simulation.enabled` es `false`, no genera lecturas.

### 8.2. Procesamiento por dispositivo

El job busca `deviceRepository.findBySimulatedTrue()` y llama a
`SimulatedTelemetryProcessor.processDevice(device, tickStart, intervalMs)`.

Dentro de cada dispositivo:

- se abre una transaccion independiente con `REQUIRES_NEW`;
- se aplica un desfase de milisegundos por `device.getId() % 1000L` para evitar
  colisiones en la clave `(time, device_id)`;
- si el dispositivo esta apagado, la potencia es `0`;
- si esta encendido, `SimulationProfileRegistry` calcula la potencia segun el
  perfil;
- se lee el ultimo `energyTotalKwh` y se calcula el nuevo odometro;
- se guarda `Reading`, se emite por STOMP y se comprueban alertas.

### 8.3. Perfiles disponibles

`SimulationProfile` persiste los nombres como texto:

- `SINE_WAVE`
- `OVEN`
- `WASHING_MACHINE`
- `TELEVISION`
- `FAN`
- `DESKTOP_PC`
- `FRIDGE`
- `STANDBY`
- `CONSTANT_HIGH_LOAD`

El pack demo crea un simulador por perfil que el usuario aun no tenga. Las MAC
simuladas se generan con prefijo `SIM` y un numero secuencial de nueve digitos.

## 9. Relacion con TimescaleDB

Cada lectura real o simulada acaba en la entidad:

```java
public class Reading {
    @Id
    private Instant time;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    private Device device;

    private BigDecimal powerW;
    private BigDecimal energyTotalKwh;
    private Boolean isOn;
}
```

La tabla `readings` se convierte en hypertable por el script:

```sql
SELECT create_hypertable('readings', 'time');
```

La clave temporal permite consultar por intervalos y ordenar por tiempo para
grafica, coste y consumo fantasma.

## 10. Limitaciones actuales

- El topic MQTT esta fijado a `shellyplugsg3-9070694d3590/#`.
- No hay comandos STOMP activos hacia dispositivos; `DeviceCommandController`
  esta comentado.
- El WebSocket `/ws-iot` esta permitido en seguridad HTTP; la autorizacion fina
  de suscripciones STOMP no esta implementada en el codigo actual.
- La simulacion genera telemetria directamente en backend; no prueba Mosquitto ni
  el adaptador MQTT.
