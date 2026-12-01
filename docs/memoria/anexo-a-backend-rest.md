# Anexo A - Controladores REST de Spring Boot

## 1. Vision general

La API REST de Wattimizer esta implementada con controladores Spring Boot bajo el prefijo `/api/v1`. La mayor parte de rutas requiere JWT, validado por `JwtValidatorFilter`. Las excepciones publicas se configuran en `SecurityConfig`: login, registro, registro de administrador, intercambio OAuth2, endpoints de OAuth2 y WebSocket.

La idea principal es que el usuario autenticado no envie su propio `userId`. En los recursos privados se usa `Principal principal` y `principal.getName()` para resolver el propietario. Esto evita que un usuario pueda consultar o modificar datos de otra cuenta cambiando un identificador en la URL.

## 2. DTOs principales

### 2.1. Autenticacion

```java
public record LoginUser(String username, String password) {}
public record LoginUserJwt(String statusCode, String jwt) {}
public record RegisterRequest(
    String username,
    String password,
    String confirmPassword,
    Long tariffId
) {}
public record OAuthTicketExchangeRequest(String ticket) {}
```

`LoginUserJwt` devuelve el token usado por Angular para autenticar las peticiones privadas. El campo `statusCode` se rellena con `HttpStatus.OK.toString()`.

### 2.2. Dispositivos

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

`DeviceDto` representa tanto dispositivos fisicos como simulados. Si `simulated` es `true`, `simulationProfile` define el perfil sintetico que usa el job de simulacion.

### 2.3. Lecturas y alertas

```java
public record ReadingResponse(
    Instant time,
    String macAddress,
    BigDecimal powerW,
    BigDecimal energyTotalKwh,
    Boolean isOn
) {}

public record AlertDto(
    Long id,
    String macAddress,
    String username,
    String type,
    String message,
    LocalDateTime createdAt
) {}
```

`ReadingResponse` expone solo los datos que necesita el frontend: instante, MAC, potencia, odometro energetico y estado. No expone el `device_id` interno.

### 2.4. Tarifas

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

public record UserTariffRequest(Long templateTariffId, TariffDto contract) {}
```

El diseno separa precio de energia y potencia contratada. Los horarios no se guardan en `PeriodDto`; se resuelven con `tariff_calendar_slots`, que actua como tabla regulatoria global.

### 2.5. Errores

```java
public record ErrorResponse(
    int status,
    String error,
    String message,
    LocalDateTime timestamp
) {}
```

`GlobalExceptionHandler` centraliza respuestas para `404`, `401`, `403`, `400`, `409` e internos. Esto mantiene una estructura estable para que Angular pueda mostrar `err.error.message`.

## 3. Seguridad y permisos

`SecurityConfig` declara una aplicacion stateless:

- `SessionCreationPolicy.STATELESS`.
- CSRF desactivado porque la API usa JWT.
- CORS configurable por `app.cors.allowed-origins`.
- `JwtValidatorFilter` antes de `BasicAuthenticationFilter`.
- `@EnableMethodSecurity` para poder usar `@PreAuthorize`.

Reglas relevantes:

| Ruta | Permiso |
| --- | --- |
| `/api/v1/auth/login` | Publica |
| `/api/v1/auth/register` | Publica |
| `/api/v1/auth/register/admin` | Publica a nivel de filtro, pero exige cabecera secreta en el controlador |
| `/api/v1/auth/oauth/exchange` | Publica porque el ticket temporal es la credencial |
| `/ws-iot/**` | Publica para handshake WebSocket |
| `GET /api/v1/tariffs/**` | Usuario autenticado |
| Escritura en `/api/v1/tariffs/**` | `ROLE_ADMIN` |
| Resto de rutas | Usuario autenticado |

## 4. AuthController

Base: `/api/v1/auth`.

| Metodo | Endpoint | Entrada | Salida | Intencion |
| --- | --- | --- | --- | --- |
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autentica credenciales y emite JWT. |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Registra usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + cabecera `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Registra administrador si la cabecera coincide con `app.admin.secret`. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Cambia un ticket OAuth2 de un solo uso por JWT. |

### Flujo de login clasico

1. Angular envia email y contrasena.
2. `UserProviderDetailsManager` autentica con `UsernamePasswordAuthenticationToken`.
3. Si la autenticacion es correcta, `JwtTokenService` genera JWT con usuario y authorities.
4. El frontend guarda el token en `sessionStorage`.

### Flujo OAuth2

El login social no entrega el JWT directamente en la URL. El backend genera un ticket temporal y Angular llama a `/oauth/exchange`. Es una decision importante porque reduce el tiempo de exposicion de la credencial real: el ticket es de un solo uso y caduca.

## 5. DeviceController

Base: `/api/v1/devices`.

| Metodo | Endpoint | Parametros | Entrada | Salida |
| --- | --- | --- | --- | --- |
| `GET` | `/` | `Principal` | - | `List<DeviceDto>` |
| `GET` | `/{id}` | `id`, `Principal` | - | `DeviceDto` o `403` |
| `POST` | `/` | - | `DeviceDto` | `201 DeviceDto` |
| `POST` | `/claim` | `Principal` | `DeviceDto` con `macAddress` y `name` | `DeviceDto` |
| `POST` | `/simulated/demo-pack` | `Principal` | - | `201 List<DeviceDto>` |
| `POST` | `/simulated` | `Principal` | `CreateSimulatedDeviceRequest` | `201 DeviceDto` |
| `PUT` | `/{id}` | `id`, `Principal` | `DeviceDto` | `DeviceDto` |
| `DELETE` | `/{id}` | `id`, `Principal` | - | `204 No Content` |

### Decisiones de diseno

- `GET /{id}` y `DELETE /{id}` comprueban que `device.username()` coincida con `principal.getName()`.
- `POST /claim` es la ruta recomendada para vincular dispositivos al usuario autenticado. Puede reclamar un dispositivo sin usuario asignado, del mismo usuario o de `SYSTEM` si existiera como propietario tecnico.
- `POST /` existe como alta directa de `DeviceDto`; es menos segura desde el punto de vista de propiedad porque el controlador no recibe `Principal`. La interfaz usa `/claim` para dispositivos fisicos.
- `DELETE /{id}` llama a `DeviceService.deleteById`, que borra lecturas y alertas asociadas antes de borrar el dispositivo.

### Perfiles de simulacion

`SimulationProfile` se persiste como texto y actualmente soporta:

- `SINE_WAVE`
- `OVEN`
- `WASHING_MACHINE`
- `TELEVISION`
- `FAN`
- `DESKTOP_PC`
- `FRIDGE`
- `STANDBY`
- `CONSTANT_HIGH_LOAD`

El pack de demostracion crea como maximo un dispositivo por perfil para el usuario. Asi se evita llenar la cuenta con duplicados cada vez que se pulsa el boton de demo.

## 6. ReadingController

Base: `/api/v1/readings`.

| Metodo | Endpoint | Parametros | Salida |
| --- | --- | --- | --- |
| `GET` | `/` | `Principal` | Lecturas del usuario autenticado. |
| `GET` | `/latest/{macAddress}` | `macAddress`, `Principal` | Ultima lectura de un dispositivo. |
| `GET` | `/device/{macAddress}/recent` | `macAddress`, `seconds` opcional, `Principal` | Lecturas recientes ordenadas por tiempo. |
| `GET` | `/search` | `time` ISO-8601, `macAddress`, `Principal` | Lectura exacta por clave compuesta. |
| `DELETE` | `/search` | `time` ISO-8601, `macAddress`, `Principal` | Borra lectura exacta. |

El controlador siempre localiza primero el dispositivo por MAC y comprueba su propietario. La lectura no se busca si el dispositivo no pertenece al usuario autenticado.

### Consulta reciente

```http
GET /api/v1/readings/device/SIM000000001/recent?seconds=120
Authorization: Bearer <jwt>
```

`ReadingService.listRecentByMacAddress` calcula `start = now - seconds` y llama a `ReadingRepository.findReadingsInInterval`. Esta ruta es la que usa `TelemetryStore` para precargar la grafica antes de recibir eventos WebSocket.

## 7. ConsumptionController

Base: `/api/v1/analytics`.

| Metodo | Endpoint | Parametros query | Salida |
| --- | --- | --- | --- |
| `GET` | `/cost` | `macAddress`, `start`, `end` | `macAddress`, `totalCostEur`, `start`, `end` |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` | `macAddress`, `ghostCostEur`, `start`, `end` |

Ambos endpoints validan propiedad del dispositivo antes de calcular nada.

### Calculo de coste

`ConsumptionService.calculateCostInPeriod` no multiplica cada lectura aislada por precio. Usa el odometro acumulado `energyTotalKwh` y calcula diferencias positivas entre lecturas consecutivas. Esta decision evita depender de una frecuencia de muestreo exacta:

```text
deltaKwh = lectura_actual.energyTotalKwh - lectura_anterior.energyTotalKwh
coste = deltaKwh * precio_del_periodo_aplicable
```

Si el delta es nulo o negativo, se ignora. Esto cubre reinicios de hardware o lecturas incompletas.

### Consumo fantasma

`calculateGhostCost` reutiliza el mismo criterio de delta, pero solo suma lecturas entre las 00:00 y las 05:59 de la zona local del contrato. No equivale al periodo valle regulatorio: es una ventana propia de inactividad empresarial.

## 8. TariffController

Base: `/api/v1/tariffs`.

| Metodo | Endpoint | Entrada | Salida | Permiso |
| --- | --- | --- | --- | --- |
| `GET` | `/` | - | `List<TariffDto>` | Autenticado |
| `GET` | `/{id}` | - | `TariffDto` | Autenticado |
| `POST` | `/` | `TariffDto` | `201 TariffDto` | `ROLE_ADMIN` |
| `POST` | `/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN` |
| `DELETE` | `/{id}` | - | `204 No Content` | `ROLE_ADMIN` |

La actualizacion usa `POST /{id}` en lugar de `PUT`. El frontend respeta esa decision en `TariffService.updateCatalogTariff`.

### Validacion regulatoria

`TariffService.validateTariffContract` aplica reglas:

- `2.0TD`: energia `P1`, `P2`, `P3`; potencia `P1`, `P2`.
- `3.0TD`, `6.1TD`, `6.2TD`: energia y potencia `P1` a `P6`.
- En tarifas de seis periodos, potencia ordenada: `P1 <= P2 <= P3 <= P4 <= P5 <= P6`.
- Precios y potencias deben ser positivos.
- No se permiten periodos duplicados dentro de una misma tarifa.

Esta validacion comprueba que el contrato tenga una estructura coherente. El calculo real de costes y alertas tambien necesita que `tariff_calendar_slots` tenga datos para el peaje y la zona elegidos. El seed actual se centra en `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`; si no hay slot aplicable, los servicios degradan el calculo y no generan alerta para ese instante.

## 9. UserTariffController

Base: `/api/v1/users/me/tariff`.

| Metodo | Endpoint | Entrada | Salida |
| --- | --- | --- | --- |
| `GET` | `/` | - | `200 TariffDto` o `204 No Content` |
| `POST` | `/` | `UserTariffRequest` | `200 TariffDto` |
| `DELETE` | `/` | - | `204 No Content` |

La ruta usa el patron `/me` porque la identidad sale del JWT. No acepta `userId` en path ni en body.

### Modos de guardado

`UserTariffRequest` permite tres casos:

1. `templateTariffId` sin contrato: clona una plantilla del catalogo.
2. `templateTariffId` con contrato: clona la plantilla y aplica overrides.
3. `contract` sin plantilla: crea o actualiza el contrato privado directamente.

Cuando el usuario desvincula su tarifa, `UserTariffService.unlinkMyTariff` primero pone `user.tariff = null`, guarda el usuario y despues borra la tarifa. El orden evita violar la clave foranea.

## 10. AlertController

Base: `/api/v1/alerts`.

| Metodo | Endpoint | Parametros | Salida |
| --- | --- | --- | --- |
| `GET` | `/` | `Principal` | `List<AlertDto>` |
| `DELETE` | `/{id}` | `id`, `Principal` | `204 No Content` o `404` |

El borrado se hace con `alertRepository.deleteByIdAndUserUsername(id, username)`. Si no se borra ninguna fila, el controlador lanza `EntityNotFoundException`. Asi se evita revelar si la alerta existe pero pertenece a otro usuario.

## 11. Manejo de errores

`GlobalExceptionHandler` convierte excepciones tecnicas en respuestas controladas:

| Excepcion | HTTP | Uso |
| --- | --- | --- |
| `EntityNotFoundException` | `404` | Recurso inexistente. |
| `BadCredentialsException` | `401` | Login incorrecto. |
| `UsernameNotFoundException` | `401` | Usuario no localizado en sesion. |
| `ForbiddenException` | `403` | Acceso denegado. |
| `IllegalStateException` | `400` | Regla de negocio incumplida. |
| `DataIntegrityViolationException` | `400`, `409` o `500` | Conflictos de unicidad, FK o error interno. |
| `Exception` | `500` | Fallback general. |

La respuesta mantiene la forma `ErrorResponse`, lo que simplifica mostrar mensajes en Angular.

## 12. Resumen de flujo de datos REST

```mermaid
sequenceDiagram
    participant Angular
    participant Security as JwtValidatorFilter
    participant Controller
    participant Service
    participant Repo as Repository/JPA
    participant DB as PostgreSQL/TimescaleDB

    Angular->>Security: Peticion /api/v1 con Bearer JWT
    Security->>Controller: Principal autenticado
    Controller->>Service: DTO + username
    Service->>Repo: Operacion de dominio
    Repo->>DB: SQL generado por JPA o query JPQL
    DB-->>Repo: Entidades
    Repo-->>Service: Entidades
    Service-->>Controller: DTO
    Controller-->>Angular: JSON
```
