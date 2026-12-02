# Anexo A - Controladores REST de Spring Boot

## 1. Vision general

El backend de Wattimizer esta implementado con Spring Boot 4.0.5 y expone la API bajo el prefijo `/api/v1`. La aplicacion sigue una separacion sencilla:

- **Controladores:** reciben HTTP, validan propiedad basica y devuelven DTOs.
- **Servicios:** contienen reglas de negocio y transacciones.
- **Repositorios JPA:** acceden a PostgreSQL/TimescaleDB.
- **DTOs y mappers:** evitan exponer entidades JPA directamente.

La autenticacion normal usa JWT. En los endpoints protegidos, Spring Security rellena el `Principal` con el `username` del token, y ese valor se usa para limitar datos por usuario.

## 2. Seguridad REST

Archivo principal: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/SecurityConfig.java`.

| Elemento | Implementacion |
|---|---|
| Sesion | `SessionCreationPolicy.STATELESS`, sin sesion HTTP en servidor |
| Token | Cabecera `Authorization: Bearer <jwt>` |
| Filtro | `JwtValidatorFilter`, insertado antes de `BasicAuthenticationFilter` |
| CORS | `app.cors.allowed-origins`, configurable por entorno |
| Rutas publicas | Login, registro, registro admin, OAuth2, callback OAuth2 y `/ws-iot/**` |
| Roles | `ROLE_USER` y `ROLE_ADMIN` |
| Administracion | Mutaciones de catalogo de tarifas con `hasRole('ADMIN')` |

El registro de administradores no se abre libremente. Aunque la ruta es publica para que el filtro pueda evaluarla sin JWT, el controlador exige la cabecera `X-Wattimizer-Admin-Secret`.

## 3. DTOs principales

| DTO | Campos | Uso |
|---|---|---|
| `LoginUser` | `username`, `password` | Entrada de login |
| `LoginUserJwt` | `statusCode`, `jwt` | Respuesta de autenticacion |
| `RegisterRequest` | `username`, `password`, `confirmPassword`, `tariffId` | Alta de usuario |
| `OAuthTicketExchangeRequest` | `ticket` | Intercambio final tras OAuth2 |
| `DeviceDto` | `id`, `username`, `name`, `macAddress`, `isOn`, `simulated`, `simulationProfile` | Dispositivos fisicos y simulados |
| `CreateSimulatedDeviceRequest` | `name`, `simulationProfile` | Alta de simulador |
| `ReadingResponse` | `time`, `macAddress`, `powerW`, `energyTotalKwh`, `isOn` | Lecturas REST y WebSocket |
| `TariffDto` | `id`, `name`, `market`, `accessTariffCode`, `geographicZone`, `energyCompany`, `periods`, `contractedPowers` | Tarifa de catalogo o privada |
| `UserTariffRequest` | `templateTariffId`, `contract` | Asignacion o actualizacion de tarifa privada |
| `AlertDto` | `id`, `macAddress`, `username`, `type`, `message`, `createdAt` | Alertas de consumo |
| `ErrorResponse` | `status`, `error`, `message`, `timestamp` | Respuesta uniforme de error |

## 4. Endpoints de autenticacion

Controlador: `AuthController`
Ruta base: `/api/v1/auth`

| Metodo | Endpoint | Entrada | Salida | Seguridad |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Publico |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Publico |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Publico con secreto |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Publico; el ticket temporal actua como credencial |

Flujo de login local:

```mermaid
sequenceDiagram
  participant Angular
  participant AuthController
  participant UserProviderDetailsManager
  participant JwtTokenService

  Angular->>AuthController: POST /api/v1/auth/login
  AuthController->>UserProviderDetailsManager: authenticate(username,password)
  UserProviderDetailsManager-->>AuthController: Authentication
  AuthController->>JwtTokenService: generateJwt()
  AuthController-->>Angular: LoginUserJwt
```

La decision importante es que el backend devuelve un JWT corporativo propio incluso cuando el usuario entra por OAuth2. Asi el frontend trabaja igual despues de login local y login social.

## 5. Endpoints de dispositivos

Controlador: `DeviceController`
Ruta base: `/api/v1/devices`

| Metodo | Endpoint | Parametros | Body | Respuesta | Notas |
|---|---|---|---|---|---|
| `GET` | `/` | Ninguno | - | `List<DeviceDto>` | Lista solo dispositivos del `Principal` |
| `GET` | `/{id}` | `id` path | - | `DeviceDto` o `403` | Comprueba que `device.username == principal.name` |
| `POST` | `/` | - | `DeviceDto` | `201 DeviceDto` | Alta generica; excepcion de propiedad historica |
| `POST` | `/claim` | - | `DeviceDto` con `macAddress` y `name` | `200 DeviceDto` | Ruta recomendada para vincular hardware al usuario |
| `POST` | `/simulated` | - | `CreateSimulatedDeviceRequest` | `201 DeviceDto` | Crea simulador con MAC `SIM#########` |
| `POST` | `/simulated/demo-pack` | - | - | `201 List<DeviceDto>` | Crea un simulador por perfil si no existe ya |
| `PUT` | `/{id}` | `id` path | `DeviceDto` | `200 DeviceDto` | Permite cambiar nombre, estado y perfil si es simulado |
| `DELETE` | `/{id}` | `id` path | - | `204 No Content` | Borra antes lecturas y alertas asociadas |

La ruta `/claim` es la mas segura para el caso de uso real porque el propietario sale del token. Si el dispositivo ya pertenece a otro usuario, el servicio lanza `IllegalStateException`. Si esta libre o asociado a un usuario tecnico `SYSTEM`, se reasigna al usuario actual.

## 6. Endpoints de lecturas

Controlador: `ReadingController`
Ruta base: `/api/v1/readings`

| Metodo | Endpoint | Parametros | Respuesta | Uso |
|---|---|---|---|---|
| `GET` | `/` | - | `List<ReadingResponse>` | Lecturas del usuario autenticado |
| `GET` | `/latest/{macAddress}` | `macAddress` path | `ReadingResponse` | Ultima lectura de un dispositivo propio |
| `GET` | `/device/{macAddress}/recent` | `macAddress` path, `seconds` query opcional (`120`) | `List<ReadingResponse>` | Hidratar grafica antes del WebSocket |
| `GET` | `/search` | `time` ISO-8601, `macAddress` | `ReadingResponse` | Buscar lectura por clave compuesta |
| `DELETE` | `/search` | `time` ISO-8601, `macAddress` | `204 No Content` | Borrar una lectura concreta |

Todos estos endpoints comprueban que la MAC pertenece al usuario autenticado antes de devolver o borrar datos.

## 7. Endpoints de analitica

Controlador: `ConsumptionController`
Ruta base: `/api/v1/analytics`

| Metodo | Endpoint | Query params | Respuesta |
|---|---|---|---|
| `GET` | `/cost` | `macAddress`, `start`, `end` como `Instant` ISO-8601 | `macAddress`, `totalCostEur`, `start`, `end` |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` como `Instant` ISO-8601 | `macAddress`, `ghostCostEur`, `start`, `end` |

El calculo no estima energia solo desde la potencia instantanea. Usa diferencias positivas de `energy_total_kwh` entre lecturas consecutivas:

```java
deltaKwh = current.energyTotalKwh - previous.energyTotalKwh
coste = deltaKwh * precioKwhDelPeriodo
```

Si falta tarifa, dispositivo o calendario regulatorio, el servicio devuelve `0` en vez de romper el dashboard. Es una decision defensiva: el usuario puede seguir viendo telemetria aunque la parte economica no este completa.

## 8. Endpoints de tarifas

### 8.1. Catalogo maestro

Controlador: `TariffController`
Ruta base: `/api/v1/tariffs`

| Metodo | Endpoint | Body | Respuesta | Rol |
|---|---|---|---|---|
| `GET` | `/` | - | `List<TariffDto>` | Usuario autenticado |
| `GET` | `/{id}` | - | `TariffDto` | Usuario autenticado |
| `POST` | `/` | `TariffDto` | `201 TariffDto` | `ROLE_ADMIN` |
| `POST` | `/{id}` | `TariffDto` | `200 TariffDto` | `ROLE_ADMIN` |
| `DELETE` | `/{id}` | - | `204 No Content` | `ROLE_ADMIN` |

Aunque una actualizacion normalmente seria `PUT`, el frontend y el backend actuales usan `POST /api/v1/tariffs/{id}`. La documentacion lo refleja tal cual para no ocultar el contrato real.

### 8.2. Tarifa privada del usuario

Controlador: `UserTariffController`
Ruta base: `/api/v1/users/me/tariff`

| Metodo | Endpoint | Body | Respuesta |
|---|---|---|---|
| `GET` | `/` | - | `200 TariffDto` o `204 No Content` |
| `POST` | `/` | `UserTariffRequest` | `200 TariffDto` |
| `DELETE` | `/` | - | `204 No Content` |

Este controlador evita recibir `userId`. El propietario siempre se deduce del `Principal`, lo que reduce el riesgo de que un usuario manipule el ID de otro desde el navegador.

## 9. Endpoints de alertas

Controlador: `AlertController`
Ruta base: `/api/v1/alerts`

| Metodo | Endpoint | Respuesta | Logica |
|---|---|---|---|
| `GET` | `/` | `List<AlertDto>` | Devuelve alertas del usuario autenticado |
| `DELETE` | `/{id}` | `204 No Content` | Borra solo si la alerta pertenece al usuario |

Las alertas no se crean manualmente desde REST. Se generan durante el procesamiento de lecturas, cuando `AlertService.checkPowerThreshold` detecta una potencia superior a la contratada para el periodo aplicable.

## 10. Gestion de errores

Controlador global: `GlobalExceptionHandler`.

| Excepcion | Codigo HTTP | Mensaje |
|---|---|---|
| `EntityNotFoundException` | `404` | Recurso no localizado |
| `BadCredentialsException` | `401` | Credenciales incorrectas |
| `UsernameNotFoundException` | `401` | Usuario no localizado |
| `ForbiddenException` | `403` | Acceso denegado |
| `IllegalStateException` | `400` | Regla de negocio incumplida |
| `DataIntegrityViolationException` | `400`, `409` o `500` | Depende de la restriccion violada |
| `Exception` | `500` | Error interno generico |

El formato de error es:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Descripcion concreta del problema",
  "timestamp": "2026-12-02T22:00:00"
}
```

## 11. Endpoints no REST relacionados

Aunque no son controladores REST, forman parte del contrato de comunicacion:

| Canal | Ruta/destino | Uso |
|---|---|---|
| WebSocket STOMP | `/ws-iot` | Endpoint de conexion permitido sin JWT HTTP |
| Topic STOMP | `/topic/readings/{macAddress}` | Lecturas en tiempo real |
| Topic STOMP | `/topic/alerts/{username}` | Alertas en tiempo real |
| OAuth2 Spring Security | `/oauth2/authorization/google` y `/oauth2/authorization/github` | Inicio de login social |
| Callback OAuth2 | `/login/oauth2/code/{provider}` | Gestionado por Spring Security |
