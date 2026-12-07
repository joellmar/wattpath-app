# Anexo A. Backend REST Spring Boot

## 1. Vision general

El backend de Wattimizer esta construido con **Spring Boot 4.0.5** y Java 26. Expone una API REST bajo el prefijo `/api/v1` y usa JSON como formato de entrada y salida. La mayoria de endpoints requieren JWT, salvo login, registro, intercambio OAuth2 y el handshake WebSocket.

La estructura principal es:

- `controllers`: endpoints REST.
- `services`: reglas de negocio.
- `repositories`: acceso JPA.
- `entities`: modelo persistente.
- `dtos`: contratos JSON.
- `mappers`: conversion entre entidades y DTOs mediante MapStruct.

## 2. Seguridad y tratamiento de errores

`SecurityConfig` configura sesiones **stateless**, desactiva CSRF para la API JSON, habilita CORS por propiedad `app.cors.allowed-origins` y anade `JwtValidatorFilter` antes de `BasicAuthenticationFilter`.

Rutas publicas:

- `POST /api/v1/auth/login`
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/register/admin`
- `POST /api/v1/auth/oauth/exchange`
- `/oauth2/authorization/**`
- `/login/oauth2/code/**`
- `/ws-iot/**`

Reglas relevantes:

- `GET /api/v1/tariffs/**` requiere usuario autenticado.
- Escritura en `/api/v1/tariffs/**` requiere `ROLE_ADMIN`.
- El resto de `/api/v1/**` requiere autenticacion.

Los errores se normalizan con `GlobalExceptionHandler` y el DTO:

```java
public record ErrorResponse(
        int status,
        String error,
        String message,
        LocalDateTime timestamp
) {}
```

Codigos gestionados:

| Excepcion | HTTP | Uso |
| --- | --- | --- |
| `EntityNotFoundException` | 404 | Recurso no encontrado. |
| `BadCredentialsException` | 401 | Credenciales invalidas. |
| `UsernameNotFoundException` | 401 | Usuario inexistente en sesion. |
| `ForbiddenException` | 403 | Secreto admin incorrecto. |
| `IllegalStateException` | 400 | Regla de negocio incumplida. |
| `DataIntegrityViolationException` | 400, 409 o 500 | Colisiones de unicidad o FK. |

## 3. DTOs principales

### 3.1. Autenticacion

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

### 3.2. Dispositivos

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

`SimulationProfile` se persiste como texto y actualmente permite:

```text
SINE_WAVE, OVEN, WASHING_MACHINE, TELEVISION, FAN,
DESKTOP_PC, FRIDGE, STANDBY, CONSTANT_HIGH_LOAD
```

### 3.3. Lecturas y alertas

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

### 3.4. Tarifas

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

public record PeriodDto(
        Long id,
        String periodCode,
        BigDecimal priceKwh
) {}

public record TariffContractedPowerDto(
        Long id,
        String periodCode,
        BigDecimal contractedPowerKw
) {}

public record UserTariffRequest(
        Long templateTariffId,
        TariffDto contract
) {}
```

## 4. Controladores REST activos

### 4.1. `AuthController`

Ruta base: `/api/v1/auth`

| Metodo | Endpoint | Entrada | Salida | Funcion |
| --- | --- | --- | --- | --- |
| POST | `/login` | `LoginUser` | `LoginUserJwt` | Autentica credenciales y genera JWT. |
| POST | `/register` | `RegisterRequest` | 201 sin cuerpo | Registra usuario normal. |
| POST | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | 201 sin cuerpo | Registra administrador si el secreto coincide. |
| POST | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Cambia un ticket OAuth2 de un solo uso por el JWT propio de la aplicacion. |

Decision tecnica importante: OAuth2 no entrega directamente el JWT al frontend. El backend genera un ticket temporal y Angular llama a `/oauth/exchange`. Esto evita exponer el token definitivo en el flujo de redireccion OAuth.

### 4.2. `DeviceController`

Ruta base: `/api/v1/devices`

| Metodo | Endpoint | Parametros | Body | Salida | Funcion |
| --- | --- | --- | --- | --- | --- |
| GET | `/` | `Principal` | - | `List<DeviceDto>` | Lista los dispositivos del usuario autenticado. |
| GET | `/{id}` | `id` path | - | `DeviceDto` | Devuelve un dispositivo si pertenece al usuario. |
| POST | `/` | - | `DeviceDto` | `DeviceDto` 201 | Crea dispositivo usando el DTO completo. Es una ruta historica y no aplica `Principal`; para uso normal se recomienda `/claim`. |
| POST | `/claim` | `Principal` | `DeviceDto` con `macAddress` y `name` | `DeviceDto` | Reclama o registra un dispositivo fisico para el usuario autenticado. |
| POST | `/simulated/demo-pack` | `Principal` | `{}` | `List<DeviceDto>` 201 | Crea un simulador por perfil que el usuario aun no tenga. |
| POST | `/simulated` | `Principal` | `CreateSimulatedDeviceRequest` | `DeviceDto` 201 | Crea un dispositivo simulado individual. |
| PUT | `/{id}` | `id`, `Principal` | `DeviceDto` | `DeviceDto` | Actualiza nombre, estado y perfil si es simulado. |
| DELETE | `/{id}` | `id`, `Principal` | - | 204 | Borra dispositivo del usuario. |

`DeviceService.deleteById` elimina primero lecturas y alertas asociadas:

```java
readingRepository.deleteAllByDeviceMacAddress(macAddress);
alertRepository.deleteByDeviceId(id);
deviceRepository.delete(device);
```

La razon es evitar fallos de integridad al borrar dispositivos que ya tienen historico en `readings` o incidencias en `alerts`.

### 4.3. `ReadingController`

Ruta base: `/api/v1/readings`

| Metodo | Endpoint | Parametros | Salida | Funcion |
| --- | --- | --- | --- | --- |
| GET | `/` | `Principal` | `List<ReadingResponse>` | Lista lecturas de los dispositivos del usuario. |
| GET | `/latest/{macAddress}` | `macAddress`, `Principal` | `ReadingResponse` | Obtiene la ultima lectura de un dispositivo propio. |
| GET | `/device/{macAddress}/recent` | `macAddress`, query `seconds` por defecto 120 | `List<ReadingResponse>` | Devuelve lecturas recientes ordenadas por tiempo. |
| GET | `/search` | query `time`, `macAddress` | `ReadingResponse` | Busca por clave compuesta temporal. |
| DELETE | `/search` | query `time`, `macAddress` | 204 | Borra una lectura concreta si el dispositivo pertenece al usuario. |

`time` usa formato ISO-8601 porque el controlador aplica `@DateTimeFormat(iso = DateTimeFormat.ISO.DATE_TIME)`.

### 4.4. `ConsumptionController`

Ruta base: `/api/v1/analytics`

| Metodo | Endpoint | Query params | Salida | Funcion |
| --- | --- | --- | --- | --- |
| GET | `/cost` | `macAddress`, `start`, `end` | `Map<String,Object>` con `macAddress`, `totalCostEur`, `start`, `end` | Calcula coste total de energia en el intervalo. |
| GET | `/ghost-consumption` | `macAddress`, `start`, `end` | `Map<String,Object>` con `macAddress`, `ghostCostEur`, `start`, `end` | Calcula coste de consumo entre 00:00 y 05:59 hora local del contrato. |

Ambos endpoints verifican que el dispositivo pertenece al usuario antes de calcular. Si no coincide `device.username()` con `principal.getName()`, devuelven 403.

### 4.5. `AlertController`

Ruta base: `/api/v1/alerts`

| Metodo | Endpoint | Parametros | Salida | Funcion |
| --- | --- | --- | --- | --- |
| GET | `/` | `Principal` | `List<AlertDto>` | Lista alertas del usuario. |
| DELETE | `/{id}` | `id`, `Principal` | 204 | Borra una alerta solo si pertenece al usuario. |

El borrado usa `deleteByIdAndUserUsername`, de forma que una alerta de otro usuario no se elimina aunque se conozca el ID.

### 4.6. `TariffController`

Ruta base: `/api/v1/tariffs`

| Metodo | Endpoint | Body | Salida | Permiso | Funcion |
| --- | --- | --- | --- | --- | --- |
| GET | `/` | - | `List<TariffDto>` | Autenticado | Lista catalogo maestro. |
| GET | `/{id}` | - | `TariffDto` | Autenticado | Consulta tarifa por ID. |
| POST | `/` | `TariffDto` | `TariffDto` 201 | `ROLE_ADMIN` | Crea plantilla de tarifa. |
| POST | `/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN` | Actualiza tarifa. Se usa POST en lugar de PUT en el codigo actual. |
| DELETE | `/{id}` | - | 204 | `ROLE_ADMIN` | Elimina tarifa si no esta asignada a usuarios. |

`TariffService` valida que:

- 2.0TD incluya energia P1-P3 y potencia P1-P2.
- 3.0TD, 6.1TD y 6.2TD incluyan P1-P6.
- Los precios y potencias sean mayores que cero.
- Las potencias P1-P6 no rompan el orden regulatorio.

### 4.7. `UserTariffController`

Ruta base: `/api/v1/users/me/tariff`

| Metodo | Endpoint | Body | Salida | Funcion |
| --- | --- | --- | --- | --- |
| GET | `/` | - | `TariffDto` o 204 | Devuelve la tarifa privada del usuario autenticado. |
| POST | `/` | `UserTariffRequest` | `TariffDto` | Asigna, clona o actualiza tarifa privada. |
| DELETE | `/` | - | 204 | Desvincula y elimina el clon privado. |

Decision de seguridad: no se acepta `userId` en path ni en body. El propietario se obtiene siempre desde `Principal`, reduciendo riesgo de IDOR.

## 5. Controladores no activos

Existen tres clases en `controllers` que estan completamente comentadas:

- `DeviceCommandController`
- `DeviceStateController`
- `ReactiveDeviceStateController`

No forman parte de la API real desplegada. Aparecen como restos o prototipos de una etapa anterior y no deben documentarse como endpoints disponibles.

## 6. Flujo de datos REST principal

```mermaid
sequenceDiagram
    participant U as Usuario Angular
    participant C as Controller
    participant S as Service
    participant R as Repository
    participant DB as PostgreSQL/TimescaleDB

    U->>C: HTTP /api/v1/... + JWT
    C->>C: Extrae Principal
    C->>S: Llama con username actual
    S->>R: Consulta entidades propias
    R->>DB: SQL/JPA
    DB-->>R: Filas
    R-->>S: Entidades
    S-->>C: DTOs
    C-->>U: JSON
```

El patron se repite en dispositivos, lecturas, alertas y tarifa privada. La excepcion historica es `POST /api/v1/devices`, que acepta `DeviceDto` completo y no usa `Principal`; por coherencia funcional, el flujo recomendado para el usuario es `/api/v1/devices/claim`.
