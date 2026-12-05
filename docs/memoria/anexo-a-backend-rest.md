# Anexo A - Controladores REST de Spring Boot

## 1. Vision general

El backend de Wattimizer expone una API REST versionada bajo `/api/v1`. Esta API no intenta ser publica para terceros: esta pensada para la SPA Angular del proyecto y para operar siempre con autenticacion JWT salvo las rutas de login, registro y OAuth2.

La aplicacion principal esta en:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/JwtAuthBackendDemoApplication.java
```

Los controladores activos estan en:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/controllers/
```

## 2. Seguridad aplicada a la API

La seguridad se define en `SecurityConfig.java`.

| Aspecto | Implementacion real |
|---|---|
| Sesion | `SessionCreationPolicy.STATELESS`; el servidor no mantiene sesion HTTP. |
| Token | JWT en cabecera `Authorization: Bearer <token>`. |
| Identidad | `Principal.getName()`, que corresponde al email del usuario. |
| CORS | Origenes desde `app.cors.allowed-origins`. |
| Rutas publicas | Login, registro, registro admin, OAuth exchange, endpoints OAuth2 y `/ws-iot/**`. |
| Tarifas | `GET /api/v1/tariffs/**` requiere autenticacion; mutaciones requieren `ROLE_ADMIN`. |
| Resto de API | Requiere usuario autenticado. |

Decision importante: los recursos propios del usuario no aceptan `userId` en la URL. Por ejemplo, la tarifa privada esta en `/api/v1/users/me/tariff`, y el backend deduce el propietario desde el JWT. Esto reduce el riesgo de IDOR, porque un usuario no puede pedir datos cambiando un identificador numerico en el path.

## 3. Gestion de errores

`GlobalExceptionHandler.java` convierte excepciones frecuentes a `ErrorResponse`:

```java
public record ErrorResponse(
    int status,
    String error,
    String message,
    LocalDateTime timestamp
) {}
```

| Excepcion | HTTP | Uso principal |
|---|---:|---|
| `EntityNotFoundException` | 404 | Recurso inexistente. |
| `BadCredentialsException` | 401 | Login incorrecto. |
| `UsernameNotFoundException` | 401 | Usuario no localizado desde sesion. |
| `IllegalStateException` | 400 | Reglas de negocio: claim, tarifa, registro, etc. |
| `ForbiddenException` | 403 | Registro admin sin secreto correcto. |
| `DataIntegrityViolationException` | 400/409/500 | Email duplicado, conflictos de FK o error interno. |
| `Exception` | 500 | Error no controlado. |

Matices reales:

- Algunos endpoints devuelven `403` con cuerpo vacio cuando el dispositivo no pertenece al usuario.
- El filtro JWT puede devolver `401` directamente si el token esta caducado.
- `createSimulatedDevice` lanza `IllegalArgumentException` si faltan nombre o perfil; actualmente esa excepcion cae en el handler generico si no se transforma antes.

## 4. Controladores y endpoints

### 4.1. `AuthController`

Ruta base:

```text
/api/v1/auth
```

Archivo:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/controllers/AuthController.java
```

| Metodo | Endpoint | Entrada | Salida | Comentario |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autentica email/contrasena y devuelve JWT. |
| `POST` | `/register` | `RegisterRequest` | Sin cuerpo, `201` | Registra usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | Sin cuerpo, `201` | Crea admin si el secreto coincide con `app.admin.secret`. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Canjea el ticket temporal generado tras OAuth2. |

DTOs:

| DTO | Campos | Direccion |
|---|---|---|
| `LoginUser` | `username`, `password` | Entrada |
| `LoginUserJwt` | `statusCode`, `jwt` | Salida |
| `RegisterRequest` | `username`, `password`, `confirmPassword`, `tariffId` | Entrada |
| `OAuthTicketExchangeRequest` | `ticket` | Entrada |

Flujo de login:

```mermaid
sequenceDiagram
  participant A as Angular
  participant C as AuthController
  participant U as UserProviderDetailsManager
  participant J as JwtTokenService
  A->>C: POST /api/v1/auth/login
  C->>U: authenticate(username,password)
  U-->>C: Authentication
  C->>J: generateJwt(name, authorities)
  C-->>A: LoginUserJwt
```

### 4.2. `DeviceController`

Ruta base:

```text
/api/v1/devices
```

| Metodo | Endpoint | Parametros | Entrada | Salida | Seguridad funcional |
|---|---|---|---|---|---|
| `GET` | `/` | `Principal` | No | `List<DeviceDto>` | Lista solo dispositivos del usuario autenticado. |
| `GET` | `/{id}` | `id` | No | `DeviceDto` | Devuelve 403 si el usuario no es propietario. |
| `POST` | `/` | No | `DeviceDto` | `DeviceDto`, `201` | Persiste el DTO tal cual. Para propiedad de usuario se recomienda `/claim`. |
| `POST` | `/claim` | `Principal` | `DeviceDto` con `macAddress`, `name` | `DeviceDto` | Crea o vincula dispositivo al usuario autenticado. |
| `POST` | `/simulated/demo-pack` | `Principal` | No | `List<DeviceDto>`, `201` | Crea un simulador por perfil no existente para el usuario. |
| `POST` | `/simulated` | `Principal` | `CreateSimulatedDeviceRequest` | `DeviceDto`, `201` | Genera MAC `SIM...` y activa simulacion. |
| `PUT` | `/{id}` | `id`, `Principal` | `DeviceDto` | `DeviceDto` | `DeviceService` valida propietario. |
| `DELETE` | `/{id}` | `id`, `Principal` | No | `204` | Borra lecturas y alertas asociadas antes del dispositivo. |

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

Decision de diseno: existen dos altas distintas porque no significan lo mismo. `/claim` representa "este equipo fisico es mio", mientras que `/simulated` crea un equipo virtual controlado por el backend. Esto evita mezclar MAC reales con MAC sinteticas y hace mas clara la demo sin hardware.

### 4.3. `ReadingController`

Ruta base:

```text
/api/v1/readings
```

| Metodo | Endpoint | Parametros | Salida | Uso en la aplicacion |
|---|---|---|---|---|
| `GET` | `/` | `Principal` | `List<ReadingResponse>` | Listado de lecturas del usuario. |
| `GET` | `/latest/{macAddress}` | `macAddress`, `Principal` | `ReadingResponse` | Ultima lectura de un dispositivo. |
| `GET` | `/device/{macAddress}/recent` | `macAddress`, `seconds` por defecto `120`, `Principal` | `List<ReadingResponse>` | Bootstrap de la grafica del dashboard. |
| `GET` | `/search` | `time`, `macAddress`, `Principal` | `ReadingResponse` | Busqueda por clave compuesta. |
| `DELETE` | `/search` | `time`, `macAddress`, `Principal` | `204` | Borrado puntual por clave compuesta. |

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

El controlador siempre comprueba que la MAC pertenece al usuario antes de devolver o borrar datos. La clave real de la entidad `Reading` es `(time, device_id)`, aunque la API usa `macAddress` para que Angular no tenga que conocer el `device_id`.

### 4.4. `TariffController`

Ruta base:

```text
/api/v1/tariffs
```

| Metodo | Endpoint | Entrada | Salida | Rol |
|---|---|---|---|---|
| `GET` | `/` | No | `List<TariffDto>` | Usuario autenticado |
| `GET` | `/{id}` | No | `TariffDto` | Usuario autenticado |
| `POST` | `/` | `TariffDto` | `TariffDto`, `201` | `ROLE_ADMIN` |
| `POST` | `/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN` |
| `DELETE` | `/{id}` | No | `204` | `ROLE_ADMIN` |

Aunque una actualizacion normalmente se modelaria con `PUT`, el backend actual usa `POST /{id}`. El frontend respeta esa decision en `TariffService.updateCatalogTariff`.

### 4.5. `UserTariffController`

Ruta base:

```text
/api/v1/users/me/tariff
```

| Metodo | Endpoint | Entrada | Salida |
|---|---|---|---|
| `GET` | `/` | No | `200 TariffDto` o `204 No Content` |
| `POST` | `/` | `UserTariffRequest` | `TariffDto` |
| `DELETE` | `/` | No | `204 No Content` |

`UserTariffRequest` permite tres escenarios:

| Caso | `templateTariffId` | `contract` | Resultado |
|---|---:|---|---|
| Asignar plantilla | ID de tarifa | `null` | Clona una tarifa del catalogo. |
| Crear contrato propio | `null` | `TariffDto` | Guarda contrato privado. |
| Clonar y ajustar | ID de tarifa | `TariffDto` | Parte de plantilla y aplica datos propios. |

### 4.6. `AlertController`

Ruta base:

```text
/api/v1/alerts
```

| Metodo | Endpoint | Parametros | Salida |
|---|---|---|---|
| `GET` | `/` | `Principal` | `List<AlertDto>` |
| `DELETE` | `/{id}` | `id`, `Principal` | `204` o `404` |

Las alertas no se crean por REST. Se generan desde `AlertService.checkPowerThreshold` cuando entra una lectura MQTT o simulada.

### 4.7. `ConsumptionController`

Ruta base:

```text
/api/v1/analytics
```

| Metodo | Endpoint | Query params | Salida |
|---|---|---|---|
| `GET` | `/cost` | `macAddress`, `start`, `end` | `macAddress`, `totalCostEur`, `start`, `end` |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` | `macAddress`, `ghostCostEur`, `start`, `end` |

Los dos endpoints validan ownership mediante `DeviceService.findByMacAddress`. Si no hay tarifa, no hay suficientes lecturas o no se resuelve periodo tarifario, `ConsumptionService` devuelve coste `0` en vez de lanzar error.

## 5. DTOs principales

| DTO | Campos relevantes | Uso |
|---|---|---|
| `DeviceDto` | `id`, `username`, `name`, `macAddress`, `isOn`, `simulated`, `simulationProfile` | Dispositivos fisicos y simulados. |
| `CreateSimulatedDeviceRequest` | `name`, `simulationProfile` | Alta de simulador. |
| `ReadingResponse` | `time`, `macAddress`, `powerW`, `energyTotalKwh`, `isOn` | Lecturas REST y WebSocket. |
| `TariffDto` | `name`, `market`, `accessTariffCode`, `geographicZone`, `periods`, `contractedPowers` | Catalogo y contrato privado. |
| `PeriodDto` | `periodCode`, `priceKwh` | Precio por periodo. |
| `TariffContractedPowerDto` | `periodCode`, `contractedPowerKw` | Potencia contratada por periodo. |
| `AlertDto` | `id`, `macAddress`, `username`, `type`, `message`, `createdAt` | Alertas de maximetro. |

## 6. Flujo completo de una consulta del dashboard

```mermaid
sequenceDiagram
  participant UI as Dashboard Angular
  participant I as HTTP Interceptor
  participant API as Spring REST
  participant S as Services
  participant DB as PostgreSQL/TimescaleDB
  UI->>I: GET /api/v1/readings/device/{mac}/recent
  I->>API: Authorization Bearer JWT
  API->>S: validar MAC contra Principal
  S->>DB: JPQL findReadingsInInterval
  DB-->>S: lecturas ordenadas por time
  S-->>API: List<ReadingResponse>
  API-->>UI: JSON
```

## 7. Controladores no REST

`DeviceCommandController.java` usa STOMP con `@MessageMapping`, no expone endpoints REST. Ademas, `DeviceStateController` y `ReactiveDeviceStateController` tienen anotaciones comentadas, por lo que no forman parte de la API HTTP activa.
