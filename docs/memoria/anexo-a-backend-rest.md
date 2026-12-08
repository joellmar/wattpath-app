# Anexo A. Backend REST con Spring Boot

## A.1. Vision general

El backend de Wattimizer esta construido con Spring Boot 4.0.5 y Java 26. Expone una API REST bajo `/api/v1` para autenticacion, dispositivos, lecturas, analitica, alertas y tarifas. La entrada de telemetria IoT no se realiza por REST, sino por MQTT; aun asi, las lecturas quedan disponibles por endpoints de consulta.

La seguridad esta centralizada en `SecurityConfig`:

- La sesion es **stateless** (`SessionCreationPolicy.STATELESS`).
- `JwtValidatorFilter` valida el JWT antes de la autenticacion basica.
- Son publicos `/api/v1/auth/login`, `/api/v1/auth/register`, `/api/v1/auth/register/admin`, `/api/v1/auth/oauth/exchange`, rutas OAuth2 y `/ws-iot/**`.
- `GET /api/v1/tariffs/**` requiere autenticacion.
- Las mutaciones sobre `/api/v1/tariffs/**` requieren `ROLE_ADMIN`.

## A.2. Controlador de autenticacion

Clase: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/controllers/AuthController.java`

| Metodo | Endpoint | Entrada | Salida | Intencion |
| --- | --- | --- | --- | --- |
| `POST` | `/api/v1/auth/login` | `LoginUser` | `LoginUserJwt` | Autentica email/contrasena y devuelve JWT. |
| `POST` | `/api/v1/auth/register` | `RegisterRequest` | `201 Created` sin cuerpo | Crea usuario con rol `ROLE_USER`. |
| `POST` | `/api/v1/auth/register/admin` | `RegisterRequest` + cabecera `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Crea administrador si la cabecera coincide con `app.admin.secret`. |
| `POST` | `/api/v1/auth/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Canjea un ticket OAuth2 de un solo uso por el JWT propio de la aplicacion. |

DTOs implicados:

```java
public record LoginUser(String username, String password) {}

public record RegisterRequest(
    String username,
    String password,
    String confirmPassword,
    Long tariffId
) {}

public record LoginUserJwt(String status, String jwt) {}
```

La validacion de registro vive en `AuthRegistrationService`. Se comprueba que el email tenga formato valido, que la contrasena exista y tenga al menos 6 caracteres, y que coincida con `confirmPassword`. Esta decision es correcta porque el backend no debe fiarse de que el formulario Angular haya validado antes.

El flujo OAuth2 usa `OAuth2LoginTicketService`: genera un ticket aleatorio de 32 bytes, lo guarda en memoria con TTL de 60 segundos y lo elimina en el primer uso. Es suficiente para un MVP de una sola instancia; si se escalase horizontalmente, el propio comentario del servicio indica que deberia migrarse a Redis.

## A.3. Controlador de dispositivos

Clase: `DeviceController`

| Metodo | Endpoint | Parametros | Entrada | Salida | Comportamiento |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/api/v1/devices` | `Principal` | - | `List<DeviceDto>` | Lista los dispositivos del usuario autenticado. |
| `GET` | `/api/v1/devices/{id}` | `id`, `Principal` | - | `DeviceDto` | Devuelve un dispositivo si pertenece al usuario; si no, `403`. |
| `POST` | `/api/v1/devices` | - | `DeviceDto` | `DeviceDto`, `201` | Guarda el DTO tal cual. Es una ruta directa y no toma propietario desde `Principal`; para uso normal de usuario se debe usar `/claim`. |
| `POST` | `/api/v1/devices/claim` | `Principal` | `DeviceDto` con `macAddress` y `name` | `DeviceDto` | Reclama o registra un dispositivo fisico para el usuario actual. |
| `POST` | `/api/v1/devices/simulated/demo-pack` | `Principal` | - | `List<DeviceDto>`, `201` | Crea un simulador por perfil si el usuario no lo tiene ya. |
| `POST` | `/api/v1/devices/simulated` | `Principal` | `CreateSimulatedDeviceRequest` | `DeviceDto`, `201` | Crea un dispositivo simulado con MAC sintetica `SIM...`. |
| `PUT` | `/api/v1/devices/{id}` | `id`, `Principal` | `DeviceDto` | `DeviceDto` | Actualiza nombre, estado `isOn` y, si es simulado, perfil. |
| `DELETE` | `/api/v1/devices/{id}` | `id`, `Principal` | - | `204 No Content` | Borra dispositivo propio, eliminando antes lecturas y alertas asociadas. |

DTO principal:

```java
public record DeviceDto(
    Long id,
    String username,
    String name,
    String macAddress,
    Boolean isOn,
    Boolean simulated,
    SimulationProfile simulationProfile
) {}
```

Para simuladores:

```java
public record CreateSimulatedDeviceRequest(
    String name,
    SimulationProfile simulationProfile
) {}
```

La logica de negocio se concentra en `DeviceService`:

- `claimOrRegisterDevice` asocia el dispositivo al usuario del `Principal`.
- Si una MAC ya pertenece a otro usuario distinto de `SYSTEM` y distinto del actual, se lanza una regla de negocio para evitar apropiacion indebida.
- `createSimulatedDevice` exige nombre minimo de 3 caracteres y perfil no nulo.
- `generateUniqueSimulatedMacAddress` usa prefijo `SIM` y secuencia numerica de 9 digitos.
- `deleteById` elimina primero lecturas (`readingRepository.deleteAllByDeviceMacAddress`) y alertas (`alertRepository.deleteByDeviceId`) antes de borrar el dispositivo.

## A.4. Controlador de lecturas

Clase: `ReadingController`

| Metodo | Endpoint | Parametros | Salida | Uso |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/readings` | `Principal` | `List<ReadingResponse>` | Historico completo filtrado por usuario. |
| `GET` | `/api/v1/readings/latest/{macAddress}` | `macAddress`, `Principal` | `ReadingResponse` | Ultima lectura de un dispositivo propio. |
| `GET` | `/api/v1/readings/device/{macAddress}/recent` | `macAddress`, `seconds` opcional (`120`) | `List<ReadingResponse>` | Ventana reciente para arrancar graficas sin esperar al WebSocket. |
| `GET` | `/api/v1/readings/search` | `time`, `macAddress` | `ReadingResponse` | Busca una lectura por clave compuesta logica. |
| `DELETE` | `/api/v1/readings/search` | `time`, `macAddress` | `204 No Content` | Borra una lectura propia por tiempo y MAC. |

DTO de salida:

```java
public record ReadingResponse(
    Instant time,
    String macAddress,
    BigDecimal powerW,
    BigDecimal energyTotalKwh,
    Boolean isOn
) {}
```

Antes de consultar o borrar por MAC, el controlador comprueba que el dispositivo pertenece al usuario autenticado. El repositorio usa consultas por `device.macAddress` y rangos temporales:

```java
@Query("""
SELECT r FROM Reading r
WHERE r.device.macAddress = :macAddress
  AND r.time >= :start
  AND r.time <= :end
ORDER BY r.time ASC
""")
List<Reading> findReadingsInInterval(...);
```

## A.5. Controlador de analitica energetica

Clase: `ConsumptionController`

| Metodo | Endpoint | Parametros | Salida | Calculo |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/analytics/cost` | `macAddress`, `start`, `end` | `macAddress`, `totalCostEur`, `start`, `end` | Coste total del intervalo. |
| `GET` | `/api/v1/analytics/ghost-consumption` | `macAddress`, `start`, `end` | `macAddress`, `ghostCostEur`, `start`, `end` | Coste en ventana 00:00-05:59 local. |

`ConsumptionService` no suma potencia instantanea directamente. Recorre lecturas ordenadas y calcula delta positivo entre odometros `energy_total_kwh`. Esto evita contar valores duplicados o reinicios del contador:

```java
BigDecimal delta = current.getEnergyTotalKwh()
    .subtract(previous.getEnergyTotalKwh());
```

Luego resuelve el periodo aplicable con `CalendarResolverService`, obtiene el precio `€/kWh` del periodo y suma `deltaKwh * priceKwh`. Si el dispositivo no tiene usuario, tarifa o calendario, devuelve `0` de forma degradada.

## A.6. Controlador de alertas

Clase: `AlertController`

| Metodo | Endpoint | Entrada | Salida | Comportamiento |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/alerts` | `Principal` | `List<AlertDto>` | Lista alertas del usuario. |
| `DELETE` | `/api/v1/alerts/{id}` | `id`, `Principal` | `204 No Content` | Elimina alerta solo si pertenece al usuario. |

DTO:

```java
public record AlertDto(
    Long id,
    String macAddress,
    String username,
    String type,
    String message,
    LocalDateTime createdAt
) {}
```

Las alertas no nacen en el controlador. Se generan en `AlertService.checkPowerThreshold` cada vez que se persiste una lectura real o simulada. El servicio:

1. Comprueba que lectura, dispositivo, potencia y tiempo existan.
2. Obtiene la tarifa del usuario propietario.
3. Resuelve el periodo aplicable (`P1`-`P6`).
4. Busca la potencia contratada de ese periodo.
5. Convierte W a kW y compara con el limite.
6. Persiste una alerta `OVERPOWER` y la emite por WebSocket a `/topic/alerts/{username}`.

## A.7. Controladores de tarifas

### A.7.1. Catalogo maestro

Clase: `TariffController`

| Metodo | Endpoint | Rol | Entrada | Salida |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/tariffs` | Usuario autenticado | - | `List<TariffDto>` |
| `GET` | `/api/v1/tariffs/{id}` | Usuario autenticado | - | `TariffDto` |
| `POST` | `/api/v1/tariffs` | `ROLE_ADMIN` | `TariffDto` | `TariffDto`, `201` |
| `POST` | `/api/v1/tariffs/{id}` | `ROLE_ADMIN` | `TariffDto` | `TariffDto` |
| `DELETE` | `/api/v1/tariffs/{id}` | `ROLE_ADMIN` | - | `204 No Content` |

`TariffDto`:

```java
public record TariffDto(
    Long id,
    String name,
    String market,
    String accessTariffCode,
    String geographicZone,
    String energyCompany,
    List<PeriodDto> periods,
    List<TariffContractedPowerDto> contractedPowers
) {}
```

La actualizacion usa un patron `clear + flush + rebuild`: se vacian periodos y potencias, se fuerza `entityManager.flush()` y despues se reconstruyen las colecciones. El motivo es evitar colisiones con la restriccion unica `(tariff_id, period_code)` cuando Hibernate intenta insertar antes de borrar huerfanos.

### A.7.2. Tarifa privada del usuario

Clase: `UserTariffController`

| Metodo | Endpoint | Entrada | Salida | Uso |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/users/me/tariff` | `Principal` | `200 TariffDto` o `204` | Recupera la tarifa propia. |
| `POST` | `/api/v1/users/me/tariff` | `UserTariffRequest` | `TariffDto` | Asigna, clona o actualiza tarifa privada. |
| `DELETE` | `/api/v1/users/me/tariff` | `Principal` | `204 No Content` | Desvincula y elimina la tarifa privada. |

`UserTariffRequest` permite tres modos:

```java
public record UserTariffRequest(
    Long templateTariffId,
    TariffDto contract
) {}
```

- Solo `templateTariffId`: clona una plantilla del catalogo.
- `templateTariffId + contract`: clona y aplica sobrescrituras.
- Solo `contract`: crea o actualiza contrato privado directo.

La decision importante es que nunca se acepta `userId` desde el cliente. El propietario sale del `Principal`, lo que reduce riesgo de IDOR.

## A.8. Gestion de errores

`GlobalExceptionHandler` traduce excepciones a respuestas JSON estables con `ErrorResponse`:

- `EntityNotFoundException` -> `404`.
- `BadCredentialsException` -> `401`.
- `IllegalStateException` -> `400`.
- `UsernameNotFoundException` -> `401`.
- `ForbiddenException` -> `403`.
- `DataIntegrityViolationException` -> `400`, `409` o `500` segun causa.

El handler tiene una rama especifica para claves foraneas de `readings` o `alerts`, aunque el borrado actual de dispositivos ya elimina esos registros antes de borrar el dispositivo.
