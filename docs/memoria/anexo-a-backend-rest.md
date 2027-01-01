# Anexo A: Controladores REST de Spring Boot

Este anexo documenta los controladores activos del backend Spring Boot. No se
incluyen controladores comentados, como `DeviceCommandController`,
`DeviceStateController` o `ReactiveDeviceStateController`, porque no forman parte
de la API disponible.

## 1. Seguridad comun de la API

La seguridad se define en `SecurityConfig`:

- Rutas publicas: `/api/v1/auth/login`, `/api/v1/auth/register`,
  `/api/v1/auth/register/admin`, `/api/v1/auth/oauth/exchange`,
  `/oauth2/authorization/**`, `/login/oauth2/code/**` y `/ws-iot/**`.
- Rutas autenticadas: el resto de endpoints REST bajo `/api/v1`.
- Rutas de catalogo de tarifas: los `GET` requieren usuario autenticado; las
  operaciones de escritura requieren `ROLE_ADMIN`.
- El filtro `JwtValidatorFilter` valida el JWT antes del filtro basico de Spring
  Security.

Angular envia el token con:

```http
Authorization: Bearer <jwt>
X-Requested-With: XMLHttpRequest
```

Los errores se normalizan con `GlobalExceptionHandler` y el DTO:

```java
public record ErrorResponse(
    int status,
    String error,
    String message,
    LocalDateTime timestamp
) {}
```

## 2. `AuthController` - `/api/v1/auth`

Gestiona autenticacion local, registro e intercambio del ticket OAuth2.

| Metodo | Endpoint | Entrada | Salida | Notas |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autentica con `UserProviderDetailsManager` y genera JWT. |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Crea usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Solo registra admin si el secreto coincide con `app.admin.secret`. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Consume un ticket OAuth2 de un solo uso y devuelve JWT propio. |

### DTOs

```java
public record LoginUser(String username, String password) {}

public record RegisterRequest(
    String username,
    String password,
    String confirmPassword,
    Long tariffId
) {}

public record LoginUserJwt(String statusCode, String jwt) {}

public record OAuthTicketExchangeRequest(String ticket) {}
```

La decision de usar un ticket OAuth2 intermedio evita poner el JWT definitivo en
la redireccion directa del proveedor. Angular recibe el `ticket` en
`/auth/oauth/callback`, llama a `/oauth/exchange` y guarda el JWT final en
`sessionStorage`.

## 3. `DeviceController` - `/api/v1/devices`

Controla dispositivos fisicos y simulados. Casi todos los metodos extraen el
propietario desde `Principal`, lo cual evita que el cliente pueda mandar un
`userId` arbitrario.

| Metodo | Endpoint | Parametros | Entrada | Salida | Uso |
|---|---|---|---|---|---|
| `GET` | `/api/v1/devices` | - | - | `List<DeviceDto>` | Lista dispositivos del usuario autenticado. |
| `GET` | `/api/v1/devices/{id}` | `id` path | - | `DeviceDto` | Devuelve el dispositivo solo si pertenece al usuario. |
| `POST` | `/api/v1/devices` | - | `DeviceDto` | `201 DeviceDto` | Alta directa. Es la ruta historica; no usa `Principal`. |
| `POST` | `/api/v1/devices/claim` | - | `DeviceDto` con `macAddress` y `name` | `DeviceDto` | Registra o reclama un dispositivo fisico para el usuario actual. |
| `POST` | `/api/v1/devices/simulated` | - | `CreateSimulatedDeviceRequest` | `201 DeviceDto` | Crea simulador con MAC `SIM...`. |
| `POST` | `/api/v1/devices/simulated/demo-pack` | - | - | `201 List<DeviceDto>` | Crea un simulador por perfil que el usuario no tenga ya. |
| `PUT` | `/api/v1/devices/{id}` | `id` path | `DeviceDto` | `DeviceDto` | Actualiza nombre, estado y perfil si es simulado. |
| `DELETE` | `/api/v1/devices/{id}` | `id` path | - | `204 No Content` | Borra dispositivo tras verificar propiedad. |

### DTOs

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

public record CreateSimulatedDeviceRequest(
    String name,
    SimulationProfile simulationProfile
) {}
```

`DeviceService.deleteById` elimina primero lecturas por MAC y alertas por
dispositivo. Esta limpieza previa es importante porque `readings` y `alerts`
tienen relacion con `devices`, y un borrado directo podria fallar por claves
foraneas o dejar datos incoherentes.

## 4. `ReadingController` - `/api/v1/readings`

Expone consultas de telemetria ya persistida. Las lecturas no se crean por REST
en el flujo normal; entran por MQTT o por el simulador.

| Metodo | Endpoint | Parametros | Salida | Uso |
|---|---|---|---|---|
| `GET` | `/api/v1/readings` | - | `List<ReadingResponse>` | Devuelve todas las lecturas de dispositivos del usuario. |
| `GET` | `/api/v1/readings/latest/{macAddress}` | `macAddress` path | `ReadingResponse` | Ultima lectura de un dispositivo propio. |
| `GET` | `/api/v1/readings/device/{macAddress}/recent` | `macAddress` path, `seconds` query opcional (`120`) | `List<ReadingResponse>` | Historial reciente para precargar la grafica. |
| `GET` | `/api/v1/readings/search` | `time` ISO date-time, `macAddress` | `ReadingResponse` | Busca por clave compuesta logica. |
| `DELETE` | `/api/v1/readings/search` | `time` ISO date-time, `macAddress` | `204 No Content` | Borra una lectura concreta si el dispositivo pertenece al usuario. |

### DTO de salida

```java
public record ReadingResponse(
    Instant time,
    String macAddress,
    BigDecimal powerW,
    BigDecimal energyTotalKwh,
    Boolean isOn
) {}
```

La API siempre valida que la MAC pertenezca al `Principal` antes de devolver o
borrar datos. Esta decision es clave porque la MAC es un identificador conocido
por el cliente y no debe servir para leer telemetria de otra empresa.

## 5. `ConsumptionController` - `/api/v1/analytics`

Agrupa consultas analiticas calculadas sobre lecturas de TimescaleDB.

| Metodo | Endpoint | Query params | Salida | Logica |
|---|---|---|---|---|
| `GET` | `/api/v1/analytics/cost` | `macAddress`, `start`, `end` | `Map` con `macAddress`, `totalCostEur`, `start`, `end` | Suma deltas positivos de `energy_total_kwh` multiplicados por el precio del periodo. |
| `GET` | `/api/v1/analytics/ghost-consumption` | `macAddress`, `start`, `end` | `Map` con `macAddress`, `ghostCostEur`, `start`, `end` | Misma base que el coste, filtrando lecturas entre 00:00 y 05:59 hora local del contrato. |

El servicio devuelve `0` si no hay al menos dos lecturas, si el dispositivo no
tiene tarifa o si el calendario regulatorio no puede resolver un periodo. Esto
mantiene el dashboard funcional aunque el seed de tarifas no este completo.

## 6. `AlertController` - `/api/v1/alerts`

| Metodo | Endpoint | Parametros | Salida | Uso |
|---|---|---|---|---|
| `GET` | `/api/v1/alerts` | - | `List<AlertDto>` | Lista alertas del usuario autenticado. |
| `DELETE` | `/api/v1/alerts/{id}` | `id` path | `204 No Content` | Borra una alerta si pertenece al usuario. |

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

Las alertas se crean en `AlertService.checkPowerThreshold`. El servicio resuelve
el periodo tarifario aplicable, recupera la potencia contratada de ese periodo y
genera `OVERPOWER` si la potencia en kW supera el limite.

## 7. `TariffController` - `/api/v1/tariffs`

Gestiona el catalogo maestro. El catalogo no incluye clones privados asignados a
usuarios, porque `TariffRepository.findAllCatalog()` excluye tarifas enlazadas
desde `users.tariff_id`.

| Metodo | Endpoint | Entrada | Salida | Seguridad |
|---|---|---|---|---|
| `GET` | `/api/v1/tariffs` | - | `List<TariffDto>` | Usuario autenticado. |
| `GET` | `/api/v1/tariffs/{id}` | - | `TariffDto` | Usuario autenticado. |
| `POST` | `/api/v1/tariffs` | `TariffDto` | `201 TariffDto` | `ROLE_ADMIN`. |
| `POST` | `/api/v1/tariffs/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN`. El backend usa `POST` para actualizar. |
| `DELETE` | `/api/v1/tariffs/{id}` | - | `204 No Content` | `ROLE_ADMIN`. |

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

public record PeriodDto(Long id, String periodCode, BigDecimal priceKwh) {}

public record TariffContractedPowerDto(
    Long id,
    String periodCode,
    BigDecimal contractedPowerKw
) {}
```

`TariffService` valida las reglas regulatorias:

- `2.0TD`: energia `P1`, `P2`, `P3`; potencia `P1`, `P2`.
- `3.0TD`, `6.1TD`, `6.2TD`: energia y potencia `P1` a `P6`.
- En tarifas de seis periodos, la potencia debe respetar el orden `P1 <= P2 <=
  ... <= P6`.

## 8. `UserTariffController` - `/api/v1/users/me/tariff`

Gestiona la tarifa privada del usuario autenticado. La decision arquitectonica
mas importante es que no se acepta `userId` ni en ruta ni en cuerpo; el usuario
sale siempre del JWT.

| Metodo | Endpoint | Entrada | Salida | Uso |
|---|---|---|---|---|
| `GET` | `/api/v1/users/me/tariff` | - | `200 TariffDto` o `204 No Content` | Recupera contrato privado del usuario. |
| `POST` | `/api/v1/users/me/tariff` | `UserTariffRequest` | `TariffDto` | Clona plantilla, aplica overrides o guarda contrato directo. |
| `DELETE` | `/api/v1/users/me/tariff` | - | `204 No Content` | Desvincula y elimina la tarifa privada. |

```java
public record UserTariffRequest(
    Long templateTariffId,
    TariffDto contract
) {}
```

Modos de uso:

1. `templateTariffId` sin contrato: clona una plantilla del catalogo.
2. `templateTariffId` con `contract`: clona y aplica cambios.
3. `contract` sin plantilla: crea o actualiza un contrato privado directamente.

El clon profundo de periodos y potencias evita modificar la plantilla global del
catalogo cuando un usuario adapta precios a su contrato real.
