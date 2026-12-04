# Anexo A - Controladores REST del backend Spring Boot

## 1. Vision general

El backend de Wattimizer esta implementado con Spring Boot 4 y Java 26. La API publica de aplicacion se agrupa bajo `/api/v1` y usa JSON como formato de intercambio. Las operaciones privadas se protegen con JWT; el frontend lo envia en la cabecera `Authorization: Bearer <token>` mediante el interceptor HTTP.

La decision principal de seguridad es que el usuario propietario se obtiene desde `Principal`, es decir, desde el token validado por Spring Security. Por eso las rutas de usuario no reciben `userId` en path ni en body. Esto reduce el riesgo de IDOR, porque un usuario no puede pedir datos de otro cambiando un identificador.

Archivos principales:

- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/controllers/*`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/dtos/*`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/*`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/security/*`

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

`LoginUser` y `RegisterRequest` son DTOs de entrada. `LoginUserJwt` es salida del login y contiene el JWT corporativo que Angular guarda en `sessionStorage`.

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

`DeviceDto` se usa tanto para respuesta como para algunas operaciones de entrada. En dispositivos simulados, el cliente no envia MAC: el backend genera una MAC unica con prefijo `SIM`.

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

`ReadingResponse` representa una muestra temporal ya normalizada para el frontend. Incluye potencia instantanea (`powerW`) y energia acumulada (`energyTotalKwh`), que es la base para calcular diferencias de consumo.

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

La tarifa separa dos conceptos: precios de energia por periodo (`periods`) y potencia contratada por periodo (`contractedPowers`). Los horarios no se guardan en la tarifa, sino en `tariff_calendar_slots`, porque dependen de regulacion, zona geografica y calendario.

## 3. Controlador de autenticacion

Archivo: `AuthController.java`

Base path: `/api/v1/auth`

| Metodo | Endpoint | Entrada | Salida | Intencion |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autentica email y contrasena, genera JWT con roles. |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Crea usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | `201 Created` | Crea administrador si la clave administrativa coincide. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Cambia un ticket OAuth2 temporal por un JWT propio de la aplicacion. |

Flujo de login:

1. El controlador construye un `UsernamePasswordAuthenticationToken`.
2. `UserProviderDetailsManager` valida credenciales.
3. `JwtTokenService` genera el token con nombre de usuario y authorities.
4. Angular recibe el JWT y lo guarda para futuras llamadas.

El endpoint OAuth2 no recibe directamente los datos del proveedor. El backend genera un ticket temporal y Angular lo intercambia. Esta decision evita exponer en la URL el JWT final de la aplicacion.

## 4. Controlador de dispositivos

Archivo: `DeviceController.java`

Base path: `/api/v1/devices`

| Metodo | Endpoint | Parametros | Body | Respuesta |
|---|---|---|---|---|
| `GET` | `/` | `Principal` | - | `List<DeviceDto>` del usuario autenticado. |
| `GET` | `/{id}` | `id`, `Principal` | - | `DeviceDto` si pertenece al usuario; `403` si no. |
| `POST` | `/` | - | `DeviceDto` | `201 DeviceDto`. Alta directa. |
| `POST` | `/claim` | `Principal` | `DeviceDto` con `macAddress` y `name` | `DeviceDto` vinculado al usuario. |
| `POST` | `/simulated/demo-pack` | `Principal` | - | Lista de simuladores creados. |
| `POST` | `/simulated` | `Principal` | `CreateSimulatedDeviceRequest` | Simulador creado. |
| `PUT` | `/{id}` | `id`, `Principal` | `DeviceDto` | Dispositivo actualizado. |
| `DELETE` | `/{id}` | `id`, `Principal` | - | `204 No Content`. |

### 4.1. Vinculacion fisica por MAC

`claimDevice` llama a `DeviceService.claimOrRegisterDevice`. Si la MAC no existe, crea el equipo como fisico. Si ya existe, solo permite vincularlo cuando no pertenece a otro usuario real. El codigo contempla equipos sin usuario o asociados a `SYSTEM`, pero la documentacion no debe asumir que `SYSTEM` siempre exista como usuario real.

### 4.2. Simuladores

`createSimulatedDevice` exige nombre y perfil de simulacion. `createDemoSimulatorPack` recorre todos los valores de `SimulationProfile` y evita duplicar perfiles que el usuario ya tiene.

La MAC simulada se genera en backend con formato `SIM000000001`, `SIM000000002`, etc. Esto evita que el cliente pueda elegir identificadores inconsistentes.

### 4.3. Borrado seguro

Antes de borrar un dispositivo, `DeviceService.deleteById` elimina:

1. lecturas asociadas por MAC (`ReadingRepository.deleteAllByDeviceMacAddress`);
2. alertas asociadas por `device_id`;
3. el propio dispositivo.

Esta secuencia evita conflictos de claves foraneas en `readings` y `alerts`.

## 5. Controlador de lecturas

Archivo: `ReadingController.java`

Base path: `/api/v1/readings`

| Metodo | Endpoint | Parametros | Respuesta |
|---|---|---|---|
| `GET` | `/` | `Principal` | Todas las lecturas de dispositivos del usuario. |
| `GET` | `/latest/{macAddress}` | `macAddress`, `Principal` | Ultima lectura de un dispositivo propio. |
| `GET` | `/device/{macAddress}/recent` | `macAddress`, `seconds` opcional | Lecturas recientes ordenadas por tiempo ascendente. |
| `GET` | `/search` | `time`, `macAddress` | Lectura exacta por clave compuesta. |
| `DELETE` | `/search` | `time`, `macAddress` | Borra una lectura exacta propia. |

La ruta reciente se usa en Angular para rellenar la grafica antes de que llegue la siguiente lectura WebSocket:

```http
GET /api/v1/readings/device/SIM000000001/recent?seconds=120
```

Antes de leer o borrar, el controlador comprueba que la MAC pertenece al usuario autenticado. Esta comprobacion se realiza buscando el dispositivo y comparando `device.username()` con `principal.getName()`.

## 6. Controlador de analitica

Archivo: `ConsumptionController.java`

Base path: `/api/v1/analytics`

| Metodo | Endpoint | Query params | Respuesta |
|---|---|---|---|
| `GET` | `/cost` | `macAddress`, `start`, `end` | `macAddress`, `totalCostEur`, `start`, `end`. |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` | `macAddress`, `ghostCostEur`, `start`, `end`. |

Ambos endpoints reciben `Instant` en formato ISO-8601. Ejemplo:

```http
GET /api/v1/analytics/cost?macAddress=SIM000000001&start=2026-12-04T00:00:00.000Z&end=2026-12-04T12:00:00.000Z
```

La logica esta en `ConsumptionService`:

- consulta lecturas del intervalo con `ReadingRepository.findReadingsInInterval`;
- calcula deltas positivos entre `energyTotalKwh` consecutivos;
- resuelve el periodo tarifario aplicable con `CalendarResolverService`;
- multiplica el delta de kWh por `priceKwh`;
- redondea el resultado a dos decimales.

El consumo fantasma no usa directamente el periodo valle regulatorio. El codigo define una ventana propia de inactividad entre las 00:00 y las 05:59 hora local del contrato.

## 7. Controladores de tarifas

### 7.1. Catalogo maestro

Archivo: `TariffController.java`

Base path: `/api/v1/tariffs`

| Metodo | Endpoint | Seguridad | Body | Respuesta |
|---|---|---|---|---|
| `GET` | `/` | Usuario autenticado | - | `List<TariffDto>`. |
| `GET` | `/{id}` | Usuario autenticado | - | `TariffDto`. |
| `POST` | `/` | `ROLE_ADMIN` | `TariffDto` | `201 TariffDto`. |
| `POST` | `/{id}` | `ROLE_ADMIN` | `TariffDto` | `TariffDto` actualizado. |
| `DELETE` | `/{id}` | `ROLE_ADMIN` | - | `204 No Content`. |

La actualizacion usa `POST /{id}` en lugar de `PUT`. El frontend lo respeta en `TariffService.updateCatalogTariff`.

### 7.2. Tarifa privada del usuario

Archivo: `UserTariffController.java`

Base path: `/api/v1/users/me/tariff`

| Metodo | Endpoint | Body | Respuesta |
|---|---|---|---|
| `GET` | `/` | - | `200 TariffDto` o `204 No Content`. |
| `POST` | `/` | `UserTariffRequest` | `200 TariffDto`. |
| `DELETE` | `/` | - | `204 No Content`. |

El diseno evita rutas como `/users/{id}/tariff`. La tarifa se busca usando siempre `principal.getName()`.

`UserTariffRequest` permite tres casos:

1. solo `templateTariffId`: clonar plantilla;
2. `templateTariffId` + `contract`: clonar y sobrescribir valores;
3. solo `contract`: crear o actualizar un contrato privado desde el formulario.

## 8. Controlador de alertas

Archivo: `AlertController.java`

Base path: `/api/v1/alerts`

| Metodo | Endpoint | Parametros | Respuesta |
|---|---|---|---|
| `GET` | `/` | `Principal` | Lista de `AlertDto` del usuario. |
| `DELETE` | `/{id}` | `id`, `Principal` | `204 No Content` si la alerta era propia. |

El borrado se delega a `AlertService.deleteAlertForUser`. Si no borra ninguna fila, se lanza `EntityNotFoundException`, lo que evita confirmar como correcto un borrado no autorizado.

## 9. Gestion de errores

Archivo: `GlobalExceptionHandler.java`

El backend normaliza errores en `ErrorResponse`:

```java
public record ErrorResponse(
    int status,
    String error,
    String message,
    LocalDateTime timestamp
) {}
```

Casos tratados:

- `EntityNotFoundException` -> `404`.
- `BadCredentialsException` -> `401`.
- `IllegalStateException` -> `400`.
- `UsernameNotFoundException` -> `401`.
- `ForbiddenException` -> `403`.
- `DataIntegrityViolationException` -> `400`, `409` o `500` segun causa.
- `Exception` generica -> `500`.

La intencion es que Angular pueda mostrar mensajes de negocio sin depender de excepciones HTML ni trazas internas.

## 10. Seguridad REST

La seguridad se apoya en:

- JWT validado por filtro propio.
- Roles `ROLE_USER` y `ROLE_ADMIN`.
- `@PreAuthorize("hasRole('ADMIN')")` en mutaciones del catalogo.
- comprobaciones de propiedad por `Principal` en dispositivos, lecturas y alertas.
- interceptor Angular que adjunta el token solo a rutas `/api/v1` privadas.

El punto mas importante es que la seguridad no se deja solo en el frontend. Aunque Angular oculte opciones, el backend vuelve a comprobar permisos antes de modificar datos.
