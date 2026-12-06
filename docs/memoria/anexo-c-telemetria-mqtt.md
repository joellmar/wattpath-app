# Anexo C - Ingesta asincrona de telemetria MQTT

## 1. Alcance del anexo

Este anexo explica como Wattimizer recibe telemetria IoT de enchufes Shelly usando Spring Integration MQTT, como transforma los mensajes en lecturas persistentes y como los publica al frontend por WebSocket STOMP.

Archivos principales:

- `backend/src/main/java/.../config/MqttConfig.java`
- `backend/src/main/java/.../services/DeviceMessageHandler.java`
- `backend/src/main/java/.../services/ReadingService.java`
- `backend/src/main/java/.../services/IotTelemetrySimulationJob.java`
- `backend/src/main/java/.../services/SimulatedTelemetryProcessor.java`
- `backend/src/main/java/.../services/TelemetryBroadcaster.java`
- `backend/src/main/java/.../config/StompWebSocketConfig.java`

---

## 2. Arquitectura de telemetria

```mermaid
flowchart TD
    Shelly[Shelly Plug S Gen 3] -->|MQTT topic shellyplugsg3-9070694d3590/#| Mosquitto[Eclipse Mosquitto]
    Mosquitto --> Adapter[MqttPahoMessageDrivenChannelAdapter]
    Adapter --> Router{Topic recibido}
    Router -->|/events/rpc| Events[eventsRpcChannel]
    Router -->|/status/switch:0| Status[statusChannel]
    Router -->|otro topic| Null[nullChannel]
    Events --> Handler[DeviceMessageHandler]
    Status --> Handler
    Handler --> ReadingService[ReadingService]
    ReadingService --> DB[(TimescaleDB readings)]
    Handler --> AlertService[AlertService]
    Handler --> Broadcaster[TelemetryBroadcaster]
    Broadcaster --> STOMP[/topic/readings/{mac}]
    STOMP --> Angular[Dashboard Angular]
```

La decision principal es desacoplar la recepcion MQTT de la logica de negocio. `MqttConfig` solo conecta, enruta y transforma JSON; `DeviceMessageHandler` decide que hacer con cada mensaje ya tipado.

---

## 3. Configuracion MQTT

### 3.1. Conexion al broker

`MqttConfig` crea un `MqttPahoClientFactory` con propiedades externas:

| Propiedad Spring | Variable Docker | Uso |
|---|---|---|
| `mqtt.url` | `MQTT_URL` | URL TCP del broker, por ejemplo `tcp://mosquitto:1883`. |
| `mqtt.username` | `MQTT_USER` | Usuario MQTT del backend. |
| `mqtt.password` | `MQTT_PASSWORD` | Password MQTT del backend. |

Opciones relevantes:

```java
options.setAutomaticReconnect(true);
options.setCleanSession(true);
```

`automaticReconnect` permite recuperarse si Mosquitto se reinicia. `cleanSession` evita mantener suscripciones persistentes antiguas para este cliente backend.

### 3.2. Adaptador de entrada

El adaptador se instancia asi:

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
```

Puntos importantes:

- El `clientId` es `backend-spring-iot`.
- La suscripcion actual esta fijada al Shelly `9070694d3590`.
- El wildcard `#` permite recibir todos los subtopics de ese dispositivo.
- La calidad de servicio es `QoS 1`.

La suscripcion no es generica para cualquier Shelly. Si se quieren aceptar muchos dispositivos fisicos automaticamente, habria que ampliar esta parte del diseno.

---

## 4. Enrutado con Spring Integration

### 4.1. Canales internos

`MqttConfig` declara dos `DirectChannel`:

```java
@Bean
public MessageChannel eventsRpcChannel() { return new DirectChannel(); }

@Bean
MessageChannel statusChannel() { return new DirectChannel(); }
```

Un `DirectChannel` ejecuta el consumidor en el hilo del flujo de mensajeria. Es suficiente para este MVP porque la carga esperada es baja y se prioriza simplicidad.

### 4.2. Ramas del flujo

La ruta se decide con el topic MQTT recibido en la cabecera `MqttHeaders.RECEIVED_TOPIC`:

| Sufijo de topic | Rama | Transformacion JSON | Canal |
|---|---|---|---|
| `/events/rpc` | `EVENTS` | `EventsRpc.class` | `eventsRpcChannel` |
| `/status/switch:0` | `STATUS` | `Status.class` | `statusChannel` |
| Cualquier otro | `IGNORE` | Ninguna | `nullChannel` |

El flujo evita procesar mensajes que no aportan lecturas utiles para el dashboard.

---

## 5. DTOs MQTT

### 5.1. `EventsRpc`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record EventsRpc(
    @JsonProperty("src") String source,
    Params params
) {}
```

`source` contiene un identificador del estilo `shellyplugsg3-9070694d3590`. Desde ahi se extrae la MAC.

### 5.2. `Params`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Params(
    @JsonProperty("ts") Double timestamp,
    @JsonProperty("switch:0") Switch switchData
) {}
```

### 5.3. `Switch`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Switch(
    @JsonProperty("aenergy") ActiveEnergy activeEnergy,
    @JsonProperty("apower") Double activePower
) {}
```

### 5.4. `Status`

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public record Status(
    Boolean output,
    @JsonProperty("apower") Double activePower,
    @JsonProperty("aenergy") ActiveEnergy activeEnergy
) {}
```

`Status` representa una lectura de estado del switch. A diferencia de `EventsRpc`, la MAC se extrae del topic MQTT, no del payload.

---

## 6. Procesamiento de mensajes

### 6.1. `DeviceMessageHandler`

El handler tiene dos metodos anotados con `@ServiceActivator`:

```java
@ServiceActivator(inputChannel = "eventsRpcChannel")
public void handleEventsRpc(Message<EventsRpc> mqttMessage)
```

```java
@ServiceActivator(inputChannel = "statusChannel")
public void handleStatus(Message<Status> mqttMessage)
```

Ambos son transaccionales y siguen la misma idea:

1. Transformar el payload en entidad `Reading`.
2. Guardar la lectura.
3. Emitir la lectura por WebSocket.
4. Comprobar si se debe generar alerta de maximetro.

### 6.2. Rama `events/rpc`

La rama `events/rpc` llama a:

```java
Reading reading = readingService.saveEntity(payload);
```

`EventsRpcMapper` mapea:

| Campo MQTT | Campo entidad |
|---|---|
| `params.ts` | `Reading.time` |
| `src` | `Reading.device` |
| `params.switch:0.apower` | `Reading.powerW` |
| `params.switch:0.aenergy.total` | `Reading.energyTotalKwh` convertido de Wh a kWh |

Si no encuentra el dispositivo por MAC, `ReadingService.saveEntity(EventsRpc)` crea uno nuevo con:

- `macAddress`
- `name = "Nuevo Enchufe " + macAddress`
- `isOn = true`

Si el mapper no pudo extraer MAC, el fallback actual puede acabar usando cadena vacia. Por eso la documentacion no debe prometer autoaprovisionamiento perfecto de cualquier dispositivo desconocido.

### 6.3. Rama `status/switch:0`

La rama de estado extrae la MAC desde el topic:

```java
String macAddress = (topic != null)
    ? topic.split("/")[0].split("-")[1]
    : null;
```

Despues busca el dispositivo con `DeviceService.findByMacAddress(macAddress)` y guarda la lectura desde `Status`.

`StatusMapper` mapea:

| Campo status | Campo entidad |
|---|---|
| `output` | `Reading.isOn` |
| `apower` | `Reading.powerW` |
| `aenergy.total` | `Reading.energyTotalKwh` convertido de Wh a kWh |

El instante se establece con `Instant.now()`, porque el payload de estado no trae el mismo timestamp de evento usado en `events/rpc`.

---

## 7. Persistencia de lecturas

### 7.1. Entidad `Reading`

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

La clave compuesta `(time, device_id)` permite guardar muchas lecturas por dispositivo sin depender de un identificador artificial. Encaja con TimescaleDB porque la dimension temporal queda visible en la PK.

### 7.2. Repositorio

`ReadingRepository` ofrece las consultas necesarias:

| Metodo | Uso |
|---|---|
| `findFirstByDeviceMacAddressOrderByTimeDesc` | Ultima lectura de un dispositivo. |
| `findByTimeAndDeviceMacAddress` | Busqueda por clave logica. |
| `findReadingsInInterval` | Analitica e historico reciente. |
| `deleteByTimeAndDeviceMacAddress` | Borrado puntual. |
| `deleteAllByDeviceMacAddress` | Borrado seguro al eliminar dispositivo. |

La consulta de intervalo ordena por `time ASC`, necesario para calcular deltas de energia consecutivos.

---

## 8. Publicacion hacia Angular

### 8.1. Configuracion STOMP

`StompWebSocketConfig` expone:

- Endpoint WebSocket: `/ws-iot`
- Broker simple: `/topic`
- Prefijo de aplicacion: `/app`

```java
registry.addEndpoint("/ws-iot").setAllowedOriginPatterns(origins);
registry.enableSimpleBroker("/topic");
registry.setApplicationDestinationPrefixes("/app");
```

El CORS del handshake WebSocket usa la misma propiedad `app.cors.allowed-origins` que la seguridad HTTP. Esto evita que REST y WebSocket tengan reglas de origen distintas.

### 8.2. `TelemetryBroadcaster`

La publicacion de lecturas se hace en:

```java
String destination = "/topic/readings/" + readingDto.macAddress();
messagingTemplate.convertAndSend(destination, readingDto);
```

Las alertas se publican en:

```java
String destination = "/topic/alerts/" + alertDto.username();
messagingTemplate.convertAndSend(destination, alertDto);
```

El frontend actual consume en tiempo real las lecturas por MAC. La ruta de alertas queda preparada para notificaciones en vivo aunque la pantalla de alertas carga por REST.

---

## 9. Simulacion de telemetria

### 9.1. Motivo de la simulacion

El proyecto no depende siempre de tener un Shelly fisico conectado. Para demostraciones y pruebas, el backend genera lecturas sinteticas de dispositivos con `is_simulated=true`.

Propiedades:

| Propiedad | Valor por defecto | Uso |
|---|---|---|
| `simulation.enabled` | `true` | Activa o desactiva el job. |
| `simulation.interval-ms` | `5000` | Frecuencia de generacion. |

### 9.2. `IotTelemetrySimulationJob`

Cada `simulation.interval-ms`:

1. Comprueba `simulationProperties.enabled()`.
2. Busca dispositivos con `deviceRepository.findBySimulatedTrue()`.
3. Llama a `SimulatedTelemetryProcessor.processDevice(...)` por cada dispositivo.
4. Si falla uno, registra warning y continua con el resto.

Esta decision evita que un problema puntual de una lectura simulada pare todo el tick.

### 9.3. `SimulatedTelemetryProcessor`

El procesador usa una transaccion independiente por dispositivo:

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void processDevice(Device device, Instant tickStart, long intervalMs)
```

Flujo:

1. Lee el `simulationProfile`.
2. Si el dispositivo esta apagado, la potencia es `0`.
3. Si esta encendido, calcula potencia con `SimulationProfileRegistry`.
4. Recupera el ultimo `energyTotalKwh`.
5. Calcula el nuevo odometro en funcion de potencia e intervalo.
6. Guarda lectura simulada con `ReadingService.saveSimulatedReading`.
7. Emite por WebSocket.
8. Comprueba alertas.

Para evitar colisiones de PK cuando hay varios simuladores en el mismo tick, ajusta el instante:

```java
Instant readingTime = tickStart.plusMillis(device.getId() % 1000L);
```

### 9.4. Perfiles de simulacion

El frontend y backend comparten estos perfiles:

| Perfil | Uso de demostracion |
|---|---|
| `SINE_WAVE` | Onda de prueba. |
| `OVEN` | Consumo alto con ciclos de horno. |
| `WASHING_MACHINE` | Ciclos variables. |
| `TELEVISION` | Consumo estable medio/bajo. |
| `FAN` | Ventilador. |
| `DESKTOP_PC` | Equipo informatico. |
| `FRIDGE` | Compresor intermitente. |
| `STANDBY` | Consumo fantasma. |
| `CONSTANT_HIGH_LOAD` | Carga alta pensada para disparar alertas. |

El pack demo crea uno por perfil si el usuario no lo tiene ya.

---

## 10. Alertas dentro del pipeline de telemetria

Tras cada lectura, real o simulada, se ejecuta:

```java
alertService.checkPowerThreshold(reading);
```

La alerta no se calcula con un umbral fijo global. Depende de:

1. La tarifa activa del usuario.
2. El periodo aplicable en ese instante.
3. La potencia contratada de ese periodo.

Esto permite que la misma potencia pueda ser aceptable en un periodo con mas potencia contratada y generar alerta en otro con menos margen.

---

## 11. Diferencias entre telemetria real y simulada

| Aspecto | Telemetria real MQTT | Telemetria simulada |
|---|---|---|
| Origen | Shelly -> Mosquitto -> Spring Integration | Job programado dentro del backend |
| Entrada | JSON MQTT `EventsRpc` o `Status` | Calculo Java por perfil |
| MAC | Del `src` o topic MQTT | Generada con prefijo `SIM` |
| Persistencia | `ReadingService.saveEntity(...)` | `ReadingService.saveSimulatedReading(...)` |
| WebSocket | Si | Si |
| Alertas | Si | Si |
| Dependencia hardware | Si | No |

La decision de hacer que ambos caminos acaben en `Reading`, WebSocket y alertas reduce duplicidad: el dashboard y las analiticas no necesitan saber si la lectura viene de hardware o simulador.

---

## 12. Limitaciones actuales

- La suscripcion MQTT esta codificada para `shellyplugsg3-9070694d3590/#`.
- MQTT expone puerto 1883 sin TLS en `docker-compose.yml`; la propia configuracion marca esta deuda de seguridad.
- No hay cola externa duradera entre MQTT y base de datos. Si el backend esta caido, depende del comportamiento del broker y del dispositivo.
- La pantalla de alertas no consume todavia `/topic/alerts/{username}`; carga y borra por REST.
- El fallback de dispositivo desconocido en `events/rpc` no debe interpretarse como aprovisionamiento automatico completo.

---

## 13. Verificacion tecnica recomendada

### 13.1. Verificar broker y backend

```bash
docker compose ps mosquitto backend
docker compose logs backend --tail=80
```

### 13.2. Verificar lecturas en base de datos

```sql
SELECT r.time, d.mac_address, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
ORDER BY r.time DESC
LIMIT 10;
```

### 13.3. Verificar simuladores

```sql
SELECT name, mac_address, simulation_profile, is_on
FROM devices
WHERE is_simulated = true
ORDER BY name;
```

### 13.4. Verificar destinos STOMP

En frontend, `WebsocketService.watchReadings(macAddress)` escucha:

```text
/topic/readings/{macAddress}
```

Si la grafica no se mueve pero hay filas nuevas en `readings`, el problema probablemente esta en WebSocket/proxy. Si no hay filas nuevas, el problema esta antes: MQTT, simulacion o persistencia.
