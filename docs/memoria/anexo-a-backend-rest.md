# Anexo A. Backend REST con Spring Boot

## 1. Vision general

El backend de Wattimizer esta construido con **Spring Boot 4.0.5** y expone una
API REST bajo el prefijo `/api/v1`. La aplicacion combina controladores REST,
servicios de negocio, repositorios JPA y DTOs definidos como `record` de Java.

La decision principal de diseno es que el usuario propietario de los recursos se
obtiene desde `Principal`, es decir, desde el JWT validado por Spring Security.
Asi se evita recibir `userId` en el cuerpo o en la URL de las operaciones
multitenant.

Ficheros principales:

- `backend/src/main/java/.../config/SecurityConfig.java`
- `backend/src/main/java/.../controllers/*Controller.java`
- `backend/src/main/java/.../services/*Service.java`
- `backend/src/main/java/.../dtos/*.java`

## 2. Seguridad de la API

`SecurityConfig` configura la aplicacion como stateless:

- desactiva CSRF porque el backend no mantiene sesion de servidor,
- activa CORS con `app.cors.allowed-origins`,
- inserta `JwtValidatorFilter` antes de `BasicAuthenticationFilter`,
- permite rutas publicas de autenticacion y OAuth2,
- protege el resto de rutas con autenticacion,
- exige `ROLE_ADMIN` para escritura en `/api/v1/tariffs/**`.

Rutas publicas:

```text
POST /api/v1/auth/login
POST /api/v1/auth/register
POST /api/v1/auth/register/admin
POST /api/v1/auth/oauth/exchange
GET  /oauth2/authorization/**
GET  /login/oauth2/code/**
GET  /ws-iot/**
```

Aunque `/api/v1/auth/register/admin` es publico en el filtro HTTP, el controlador
exige la cabecera `X-Wattimizer-Admin-Secret`. Es una proteccion adicional para
crear administradores sin abrir esa capacidad a cualquier usuario.

## 3. Gestion de errores

`GlobalExceptionHandler` centraliza las respuestas de error con `ErrorResponse`:

| Excepcion | HTTP | Mensaje practico |
|---|---:|---|
| `EntityNotFoundException` | 404 | Recurso no localizado. |
| `BadCredentialsException` | 401 | Credenciales incorrectas. |
| `IllegalStateException` | 400 | Regla de negocio incumplida. |
| `UsernameNotFoundException` | 401 | Usuario no localizado en sesion. |
| `ForbiddenException` | 403 | Acceso denegado. |
| `DataIntegrityViolationException` | 400, 409 o 500 | Colisiones de unicidad, FK o error interno. |
| `Exception` | 500 | Error interno generico. |

DTO de error:

```java
public record ErrorResponse(
    int status,
    String error,
    String message,
    LocalDateTime timestamp
) {}
```

## 4. Controlador de autenticacion

Archivo: `AuthController.java`

Base path: `/api/v1/auth`

| Metodo | Endpoint | Entrada | Salida | Intencion |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autentica email y contrasena, genera JWT con roles. |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Crea usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Crea usuario administrador si la clave coincide. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Intercambia ticket temporal OAuth2 por JWT propio. |

DTOs:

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

Flujo de login:

```mermaid
sequenceDiagram
    participant Angular
    participant AuthController
    participant UserProviderDetailsManager
    participant JwtTokenService

    Angular->>AuthController: POST /api/v1/auth/login
    AuthController->>UserProviderDetailsManager: authenticate(username, password)
    UserProviderDetailsManager-->>AuthController: Authentication con authorities
    AuthController->>JwtTokenService: generateJwt(name, authorities)
    JwtTokenService-->>AuthController: JWT firmado
    AuthController-->>Angular: LoginUserJwt
```

## 5. Controlador de dispositivos

Archivo: `DeviceController.java`

Base path: `/api/v1/devices`

| Metodo | Endpoint | Parametros | Entrada | Salida | Seguridad |
|---|---|---|---|---|---|
| `GET` | `/` | `Principal` | - | `List<DeviceDto>` | Lista solo dispositivos del usuario. |
| `GET` | `/{id}` | `id` path | - | `DeviceDto` | Comprueba que `device.username == Principal.name`. |
| `POST` | `/` | - | `DeviceDto` | `201 DeviceDto` | Alta directa historica; no usa `Principal`. |
| `POST` | `/claim` | `Principal` | `DeviceDto` con `macAddress`, `name` | `DeviceDto` | Recomendada para vincular fisicos al usuario actual. |
| `POST` | `/simulated/demo-pack` | `Principal` | body vacio | `201 List<DeviceDto>` | Crea perfiles simulados que falten. |
| `POST` | `/simulated` | `Principal` | `CreateSimulatedDeviceRequest` | `201 DeviceDto` | Crea simulador individual. |
| `PUT` | `/{id}` | `id`, `Principal` | `DeviceDto` | `DeviceDto` | Edita solo si pertenece al usuario. |
| `DELETE` | `/{id}` | `id`, `Principal` | - | `204 No Content` | Borra si pertenece al usuario. |

DTOs:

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

Perfiles de simulacion permitidos:

```java
SINE_WAVE, OVEN, WASHING_MACHINE, TELEVISION, FAN,
DESKTOP_PC, FRIDGE, STANDBY, CONSTANT_HIGH_LOAD
```

Detalles de negocio:

- `claimOrRegisterDevice` acepta una MAC fisica y la asocia al usuario actual.
- Si el dispositivo ya pertenece a otro usuario distinto de `SYSTEM` y distinto
  del usuario actual, lanza `IllegalStateException`.
- `createSimulatedDevice` genera MAC sintetica con prefijo `SIM`.
- `createDemoSimulatorPack` evita duplicados por perfil.
- `deleteById` elimina primero lecturas y alertas asociadas, y despues el dispositivo.

La ruta `POST /api/v1/devices` se mantiene en el codigo, pero para el flujo real
de usuario es mas segura la ruta `/claim`, porque obtiene el propietario desde el
JWT.

## 6. Controlador de lecturas

Archivo: `ReadingController.java`

Base path: `/api/v1/readings`

| Metodo | Endpoint | Parametros | Salida | Intencion |
|---|---|---|---|---|
| `GET` | `/` | `Principal` | `List<ReadingResponse>` | Lista lecturas de dispositivos del usuario. |
| `GET` | `/latest/{macAddress}` | `macAddress` path | `ReadingResponse` | Ultima lectura de un dispositivo propio. |
| `GET` | `/device/{macAddress}/recent` | `macAddress`, query `seconds` por defecto `120` | `List<ReadingResponse>` | Historico reciente para pintar la grafica. |
| `GET` | `/search` | query `time` ISO, `macAddress` | `ReadingResponse` | Busca por clave compuesta logica. |
| `DELETE` | `/search` | query `time` ISO, `macAddress` | `204 No Content` | Borra una lectura concreta. |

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

Validacion de propiedad:

1. El controlador busca el dispositivo por MAC con `DeviceService`.
2. Compara `device.username()` con `principal.getName()`.
3. Si no coincide, devuelve `403 Forbidden`.
4. Si coincide, delega en `ReadingService`.

## 7. Controlador de analitica

Archivo: `ConsumptionController.java`

Base path: `/api/v1/analytics`

| Metodo | Endpoint | Query params | Salida | Calculo |
|---|---|---|---|---|
| `GET` | `/cost` | `macAddress`, `start`, `end` | `macAddress`, `totalCostEur`, `start`, `end` | Coste total por delta positivo de kWh. |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` | `macAddress`, `ghostCostEur`, `start`, `end` | Coste entre 00:00 y 05:59 hora local del contrato. |

Ejemplo de respuesta:

```json
{
  "macAddress": "SIM000000001",
  "totalCostEur": 1.25,
  "start": "2026-12-09T00:00:00Z",
  "end": "2026-12-09T22:00:00Z"
}
```

El servicio no calcula el coste desde potencia instantanea para el endpoint
publico, sino desde diferencias del contador acumulado `energyTotalKwh`. Esto es
mas estable porque evita depender de una frecuencia de muestreo exacta.

## 8. Controlador de alertas

Archivo: `AlertController.java`

Base path: `/api/v1/alerts`

| Metodo | Endpoint | Parametros | Salida | Intencion |
|---|---|---|---|---|
| `GET` | `/` | `Principal` | `List<AlertDto>` | Lista alertas del usuario autenticado. |
| `DELETE` | `/{id}` | `id`, `Principal` | `204 No Content` | Descarta una alerta si pertenece al usuario. |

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

La alerta se genera en `AlertService.checkPowerThreshold`, no en el controlador.
El controlador solo expone lectura y borrado. Esta separacion evita duplicar la
regla de maximetro en varias rutas.

## 9. Controlador de tarifas

Archivo: `TariffController.java`

Base path: `/api/v1/tariffs`

| Metodo | Endpoint | Entrada | Salida | Rol |
|---|---|---|---|---|
| `GET` | `/` | - | `List<TariffDto>` | Usuario autenticado |
| `GET` | `/{id}` | - | `TariffDto` | Usuario autenticado |
| `POST` | `/` | `TariffDto` | `201 TariffDto` | `ROLE_ADMIN` |
| `POST` | `/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN` |
| `DELETE` | `/{id}` | - | `204 No Content` | `ROLE_ADMIN` |

El backend usa `POST /{id}` para actualizar en lugar de `PUT`. El frontend lo
respeta en `TariffService.updateCatalogTariff`.

DTOs principales:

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
```

## 10. Controlador de tarifa privada del usuario

Archivo: `UserTariffController.java`

Base path: `/api/v1/users/me/tariff`

| Metodo | Endpoint | Entrada | Salida | Intencion |
|---|---|---|---|---|
| `GET` | `/` | - | `200 TariffDto` o `204 No Content` | Devuelve la tarifa privada del usuario. |
| `POST` | `/` | `UserTariffRequest` | `TariffDto` | Guarda o actualiza tarifa privada. |
| `DELETE` | `/` | - | `204 No Content` | Desvincula la tarifa del usuario. |

DTO:

```java
public record UserTariffRequest(
    Long templateTariffId,
    TariffDto contract
) {}
```

Modos de uso:

- `templateTariffId` sin contrato: clona una plantilla del catalogo.
- `templateTariffId` con contrato: clona y aplica cambios.
- `contract` sin plantilla: crea o actualiza el contrato privado enviado por el usuario.

No se acepta `userId`; el propietario siempre sale de `Principal`.

## 11. Controladores comentados

Hay dos controladores comentados:

- `DeviceStateController.java`
- `ReactiveDeviceStateController.java`

No forman parte de la API activa. La lectura actual del estado del dispositivo se
resuelve con `ReadingController` y la actualizacion en vivo con STOMP WebSocket.
Por eso no se documentan como endpoints disponibles.
