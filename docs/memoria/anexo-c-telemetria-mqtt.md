# Anexo C - Ingesta de telemetria asincrona con Spring Integration MQTT

## 1. Objetivo de la ingesta

La ingesta MQTT permite que Wattimizer reciba datos de un enchufe inteligente Shelly Plug S Gen 3 sin que Angular tenga que hablar directamente con el dispositivo. El flujo real es:

1. el Shelly publica mensajes MQTT en Mosquitto;
2. Spring Boot se suscribe con Spring Integration MQTT;
3. el backend transforma el JSON a DTOs Java;
4. se guarda una lectura en `readings`;
5. se emite la lectura por WebSocket STOMP hacia Angular;
6. se comprueba si hay alerta de maximetro.

```mermaid
flowchart LR
  Shelly[Shelly Plug S Gen 3] -->|MQTT QoS 1| Mosquitto[Mosquitto]
  Mosquitto --> Adapter[MqttPahoMessageDrivenChannelAdapter]
  Adapter --> Router[IntegrationFlow.route]
  Router -->|events/rpc| Events[EventsRpc]
  Router -->|status/switch:0| Status[Status]
  Events --> Handler[DeviceMessageHandler]
  Status --> Handler
  Handler --> DB[(readings)]
  Handler --> WS[STOMP /topic/readings/mac]
  Handler --> Alerts[AlertService]
```

## 2. Infraestructura MQTT

### 2.1. Mosquitto en Docker

Servicio en `docker-compose.yml`:

```yaml
mosquitto:
  image: eclipse-mosquitto:2.1.2-alpine
  ports:
    - "1883:1883"
```

Configuracion en:

```text
mosquitto/config/mosquitto.conf
```

El broker usa autenticacion con `password_file`. El puerto 1883 esta expuesto porque el Shelly fisico necesita llegar al broker. El propio compose documenta una deuda de seguridad: MQTT en 1883 va sin TLS, por lo que en produccion real deberia protegerse con TLS/8883 o VPN si el hardware lo soporta.

### 2.2. Propiedades del backend

Archivo:

```text
backend/src/main/resources/application.properties
```

Propiedades:

```properties
mqtt.url=${MQTT_URL:tcp://localhost:1883}
mqtt.username=${MQTT_USER:gateway-service}
mqtt.password=${MQTT_PASSWORD:s3cr3t}
```

En Docker se sobreescriben con:

```yaml
MQTT_URL: tcp://mosquitto:1883
MQTT_USER: ${PROD_MQTT_USER}
MQTT_PASSWORD: ${PROD_MQTT_PASSWORD}
```

## 3. Configuracion de Spring Integration

Archivo principal:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/MqttConfig.java
```

### 3.1. Cliente MQTT

`mqttClientFactory()` crea un `DefaultMqttPahoClientFactory` con:

| Opcion | Valor |
|---|---|
| URL | `mqtt.url` |
| Usuario | `mqtt.username` |
| Password | `mqtt.password` |
| Reconexion automatica | `true` |
| Clean session | `true` |

### 3.2. Adapter de entrada

```java
new MqttPahoMessageDrivenChannelAdapter(
    "backend-spring-iot",
    mqttClientFactory(),
    "shellyplugsg3-9070694d3590/#"
);
```

El topic esta fijado a un unico dispositivo Shelly:

```text
shellyplugsg3-9070694d3590/#
```

Esto funciona para el hardware actual, pero no es multi-dispositivo real a nivel MQTT. Para soportar varios Shelly sin tocar codigo habria que parametrizar la lista de topics o suscribirse a un patron mas general.

La calidad de servicio se fija en:

```java
adapter.setQos(1);
```

QoS 1 significa "al menos una vez". Por eso en Angular se deduplica por timestamp en el store: puede haber entregas repetidas o mensajes muy cercanos.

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

Aunque el origen MQTT es asincrono respecto a la aplicacion web, los canales internos son `DirectChannel`. Eso significa que el handler se ejecuta en el flujo de entrega del mensaje, sin `ExecutorChannel`, `@Async` ni cola propia dentro de Spring Integration.

## 4. Enrutado por topic

`mqttInboundFlow()` lee la cabecera `MqttHeaders.RECEIVED_TOPIC` y decide la rama:

| Topic acabado en | Rama | Transformacion |
|---|---|---|
| `/events/rpc` | `EVENTS` | JSON a `EventsRpc` |
| `/status/switch:0` | `STATUS` | JSON a `Status` |
| Cualquier otro | `IGNORE` | `nullChannel` |

```mermaid
flowchart TD
  Msg[Mensaje MQTT] --> Topic{Topic recibido}
  Topic -->|endsWith /events/rpc| Events[Transformers.fromJson EventsRpc]
  Topic -->|endsWith /status/switch:0| Status[Transformers.fromJson Status]
  Topic -->|otro| Null[nullChannel]
  Events --> EChannel[eventsRpcChannel]
  Status --> SChannel[statusChannel]
```

## 5. DTOs MQTT

Los DTOs estan en:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/dtos/
```

| DTO | Papel |
|---|---|
| `EventsRpc` | Representa eventos RPC del Shelly. |
| `Params` | Contiene timestamp y datos anidados del switch. |
| `Switch` | Estado, potencia y energia activa. |
| `ActiveEnergy` | Energia acumulada reportada por el dispositivo. |
| `Status` | Estado del switch recibido por topic `status/switch:0`. |

Los mappers relevantes son:

| Mapper | Funcion |
|---|---|
| `EventsRpcMapper` | Convierte `EventsRpc` en `Reading` y extrae MAC desde `src`. |
| `StatusMapper` | Convierte `Status` en `Reading`. |
| `ReadingResponseMapper` | Convierte `Reading` en DTO para REST/WebSocket. |

## 6. Handler de mensajes

Archivo:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/DeviceMessageHandler.java
```

### 6.1. Rama `eventsRpcChannel`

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

Acciones:

1. transforma el payload en entidad `Reading`;
2. si no existe el dispositivo por MAC, `ReadingService.saveEntity(EventsRpc)` lo crea con nombre `"Nuevo Enchufe " + mac`;
3. guarda la lectura;
4. publica por STOMP;
5. comprueba maximetro.

Matiz importante: si el mapper no obtiene MAC, `ReadingService` puede caer en cadena vacia `""`. Por eso no se debe documentar como autoaprovisionamiento perfecto para cualquier mensaje; depende de que el payload traiga identificador valido.

### 6.2. Rama `statusChannel`

```java
@Transactional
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

Esta rama exige que el dispositivo ya exista. Si no se encuentra por MAC, `DeviceService.findByMacAddress` lanza `EntityNotFoundException`.

## 7. Persistencia de la lectura

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Reading.java
```

Columnas principales:

| Campo Java | Columna | Tipo conceptual |
|---|---|---|
| `time` | `time` | Instante UTC de lectura. |
| `device` | `device_id` | Dispositivo propietario. |
| `powerW` | `power_w` | Potencia activa en W. |
| `energyTotalKwh` | `energy_total_kwh` | Odometro acumulado en kWh. |
| `isOn` | `is_on` | Estado del enchufe. |

Clave primaria compuesta:

```text
(time, device_id)
```

Esta clave es coherente con series temporales: un mismo dispositivo no deberia tener dos lecturas exactas con el mismo instante.

## 8. Publicacion hacia Angular

Servicio:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/TelemetryBroadcaster.java
```

Canal WebSocket:

```text
/topic/readings/{macAddress}
```

Config STOMP:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/StompWebSocketConfig.java
```

El frontend escucha con:

```typescript
this.rxStomp.watch(`/topic/readings/${macAddress}`)
```

Esto separa dos responsabilidades:

- MQTT queda en el backend, junto a seguridad, persistencia y alertas.
- Angular solo consume datos ya normalizados.

## 9. Generacion de alertas

Despues de guardar cada lectura, el handler llama a:

```java
alertService.checkPowerThreshold(reading);
```

`AlertService`:

1. verifica que la lectura tenga dispositivo, potencia y tiempo;
2. obtiene el usuario y su tarifa;
3. resuelve el periodo aplicable con `CalendarResolverService`;
4. busca potencia contratada para ese periodo;
5. compara `power_w / 1000` con `contracted_power_kw`;
6. guarda una alerta `OVERPOWER` si se supera el limite;
7. publica la alerta por WebSocket.

No se calcula una demanda maxima agregada por ventana de facturacion; es una comprobacion instantanea contra la lectura recibida.

## 10. Simuladores: flujo diferente a MQTT

Los simuladores son una parte reciente del proyecto y no usan Mosquitto. El flujo es interno:

```mermaid
flowchart LR
  Job[IotTelemetrySimulationJob] --> Devices[findBySimulatedTrue]
  Devices --> Processor[SimulatedTelemetryProcessor]
  Processor --> Calc[SimulationProfileRegistry]
  Calc --> Reading[saveSimulatedReading]
  Reading --> DB[(readings)]
  Reading --> WS[TelemetryBroadcaster]
  Reading --> Alerts[AlertService]
```

Piezas principales:

| Archivo | Funcion |
|---|---|
| `SimulationProperties.java` | Lee `simulation.enabled` e `interval-ms`. |
| `SchedulingConfig.java` | Activa scheduling. |
| `IotTelemetrySimulationJob.java` | Ejecuta el tick cada `simulation.interval-ms`. |
| `SimulatedTelemetryProcessor.java` | Procesa cada dispositivo en transaccion independiente. |
| `SimulationProfileRegistry.java` | Selecciona calculadora segun perfil. |
| `DeviceService.createSimulatedDevice` | Crea dispositivos con MAC `SIM...`. |

Perfiles disponibles en seeds y codigo:

- `SINE_WAVE`
- `OVEN`
- `WASHING_MACHINE`
- `TELEVISION`
- `FAN`
- `DESKTOP_PC`
- `FRIDGE`
- `STANDBY`
- `CONSTANT_HIGH_LOAD`

Decision tecnica: la simulacion escribe lecturas por el mismo servicio que el hardware y despues emite WebSocket/alertas igual que MQTT. Asi el dashboard no distingue si el dato viene de un enchufe fisico o de un simulador.

## 11. Limitaciones actuales

| Limitacion | Estado real |
|---|---|
| Unico topic Shelly en codigo | El adapter esta fijado a `shellyplugsg3-9070694d3590/#`. |
| MQTT sin TLS | El compose expone 1883; se documenta como deuda de seguridad. |
| Canales directos | No hay cola interna ni pool dedicado para procesar mensajes. |
| Autoaprovisionamiento parcial | `events/rpc` puede crear dispositivo; `status/switch:0` exige dispositivo previo. |
| Simuladores sin MQTT | El job escribe en base de datos directamente. |
| Dependencias no usadas | El `pom.xml` incluye Paho v5 y HiveMQ, pero la config actual usa Spring Integration MQTT con Paho v3. |

## 12. Pruebas relacionadas

| Test | Cobertura |
|---|---|
| `IotTelemetrySimulationJobTest` | Calculo de energia acumulada del simulador. |
| `SimulationProfileRegistryTest` | Seleccion y calculo de perfiles de consumo. |
| `DeviceServiceTest` | Creacion de simuladores, pack demo y borrado seguro. |

No hay un test de integracion que levante Mosquitto y valide la entrega MQTT completa; esa prueba se hace actualmente en entorno local/despliegue con el Shelly o con simuladores para el dashboard.
