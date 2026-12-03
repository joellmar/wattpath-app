# Anexo A. Backend Spring Boot: controladores REST, seguridad y DTOs

## 1. Vision general

El backend está en `backend/src/main/java/com/joselumartos/jwtauthbackenddemo`. La aplicación usa Spring Boot 4, Spring MVC, Spring Security, JPA y MapStruct. La API sigue el prefijo `/api/v1` y trabaja con JSON.

La regla principal de diseño es que el cliente no decide a que usuario pertenecen los datos. En las operaciones privadas, el backend toma el usuario desde `Principal`, que a su vez sale del JWT validado por `JwtValidatorFilter`. Esto reduce el riesgo de IDOR, sobre todo en dispositivos, lecturas, alertas y tarifa propia.

## 2. Seguridad HTTP

Archivo principal: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/config/SecurityConfig.java`.

| Aspecto | Implementacion |
|---|---|
| Sesión | `SessionCreationPolicy.STATELESS`, sin sesión de servidor para la API. |
| JWT | `JwtValidatorFilter` lee `Authorization: Bearer ...` y rellena el contexto de Spring Security. |
| CORS | Origenes desde `app.cors.allowed-origins`; en Docker se sobreescribe con `APP_CORS_ALLOWED_ORIGINS`. |
| Endpoints publicos | Login, registro, registro admin, intercambio OAuth2, rutas OAuth2 y `/ws-iot/**`. |
| Tarifas | Lectura autenticada; escritura reservada a `ROLE_ADMIN`. |
| Resto de API | Requiere autenticación. |

```java
// Extracto conceptual: las rutas de negocio pasan por JWT.
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/v1/auth/login", "...").permitAll()
    .requestMatchers(HttpMethod.GET, "/api/v1/tariffs/**").authenticated()
    .requestMatchers("/api/v1/tariffs/**").hasRole("ADMIN")
    .anyRequest().authenticated()
)
```

El intercambio OAuth2 se hace con un ticket de un solo uso. Angular recibe el `ticket` en `/auth/oauth/callback`, llama a `/api/v1/auth/oauth/exchange` y guarda el JWT definitivo.

## 3. Controladores REST activos

### 3.1. `AuthController`

Archivo: `controllers/AuthController.java`
Base path: `/api/v1/auth`

| Metodo | Ruta | Entrada | Salida | Intencion |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autentica credenciales y emite JWT. |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Registra usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Registra administrador si el secreto coincide. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Cambia ticket temporal OAuth2 por JWT. |

#### DTOs usados

| DTO | Campos |
|---|---|
| `LoginUser` | `username`, `password` |
| `LoginUserJwt` | `statusCode`, `jwt` |
| `RegisterRequest` | `username`, `password`, `confirmPassword`, `tariffId` |
| `OAuthTicketExchangeRequest` | `ticket` |

### 3.2. `DeviceController`

Archivo: `controllers/DeviceController.java`
Base path: `/api/v1/devices`

| Metodo | Ruta | Entrada | Salida | Autorizacion real |
|---|---|---|---|---|
| `GET` | `/` | - | `List<DeviceDto>` | Lista dispositivos de `principal.getName()`. |
| `GET` | `/{id}` | `id` path | `DeviceDto` | Devuelve `403` si el dispositivo no pertenece al usuario. |
| `POST` | `/` | `DeviceDto` | `201 DeviceDto` | Excepcion de diseño: no recibe `Principal`; delega en `DeviceService.save`. |
| `POST` | `/claim` | `DeviceDto` con `macAddress` y `name` | `DeviceDto` | Vincula o registra dispositivo para el usuario autenticado. |
| `POST` | `/simulated/demo-pack` | - | `201 List<DeviceDto>` | Crea simuladores de demostracion para el usuario. |
| `POST` | `/simulated` | `CreateSimulatedDeviceRequest` | `201 DeviceDto` | Crea un dispositivo simulado con perfil de consumo. |
| `PUT` | `/{id}` | `DeviceDto` | `DeviceDto` | El servicio valida propietario antes de modificar. |
| `DELETE` | `/{id}` | `id` path | `204 No Content` | Valida propietario y borra lecturas/alertas asociadas. |

`DeviceService.claimOrRegisterDevice` permite reclamar un dispositivo sin usuario o de la cuenta del propio usuario. Si el dispositivo ya pertenece a otro usuario real, lanza una regla de negocio. El borrado seguro se implementa en `DeviceService.deleteById`: primero borra lecturas por MAC y alertas por `device_id`, después elimina el dispositivo.

#### DTOs usados

| DTO | Campos |
|---|---|
| `DeviceDto` | `id`, `username`, `name`, `macAddress`, `isOn`, `simulated`, `simulationProfile` |
| `CreateSimulatedDeviceRequest` | `name`, `simulationProfile` |

### 3.3. `ReadingController`

Archivo: `controllers/ReadingController.java`
Base path: `/api/v1/readings`

| Metodo | Ruta | Parámetros | Salida | Autorizacion real |
|---|---|---|---|---|
| `GET` | `/` | - | `List<ReadingResponse>` | Filtra lecturas de dispositivos del usuario. |
| `GET` | `/latest/{macAddress}` | `macAddress` path | `ReadingResponse` | Comprueba que la MAC pertenece al usuario. |
| `GET` | `/device/{macAddress}/recent` | `macAddress`, query `seconds` por defecto `120` | `List<ReadingResponse>` | Comprueba propietario antes de consultar rango. |
| `GET` | `/search` | query `time` ISO, `macAddress` | `ReadingResponse` | Comprueba propietario antes de buscar lectura exacta. |
| `DELETE` | `/search` | query `time` ISO, `macAddress` | `204 No Content` | Comprueba propietario antes de borrar lectura exacta. |

`ReadingService.listRecentByMacAddress` calcula `start = Instant.now() - seconds` y llama a `ReadingRepository.findReadingsInInterval`. Es el mismo endpoint que usa el dashboard para cargar contexto antes de recibir eventos WebSocket.

#### DTO de salida

| DTO | Campos |
|---|---|
| `ReadingResponse` | `time`, `macAddress`, `powerW`, `energyTotalKwh`, `isOn` |

### 3.4. `ConsumptionController`

Archivo: `controllers/ConsumptionController.java`
Base path: `/api/v1/analytics`

| Metodo | Ruta | Query params | Salida | Logica |
|---|---|---|---|---|
| `GET` | `/cost` | `macAddress`, `start`, `end` | `Map` con `macAddress`, `totalCostEur`, `start`, `end` | Coste total por deltas de energía y precio del periodo. |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` | `Map` con `macAddress`, `ghostCostEur`, `start`, `end` | Mismo cálculo, pero solo entre 00:00 y 05:59 hora local. |

Antes de calcular, el controlador busca el dispositivo por MAC y compara `device.username()` con `principal.getName()`. Si no coincide, devuelve `403`.

`ConsumptionService` no usa `time_bucket` ni agregacion SQL. Carga las lecturas del intervalo, recorre pares consecutivos y calcula solo deltas positivos de `energy_total_kwh`. Este detalle es importante porque evita sumar reinicios de odometro como consumo real.

### 3.5. `AlertController`

Archivo: `controllers/AlertController.java`
Base path: `/api/v1/alerts`

| Metodo | Ruta | Entrada | Salida | Logica |
|---|---|---|---|---|
| `GET` | `/` | - | `List<AlertDto>` | Lista alertas del usuario autenticado. |
| `DELETE` | `/{id}` | `id` path | `204 No Content` | Borra solo si `id` y `username` coinciden. |

`AlertService.deleteAlertForUser` devuelve el numero de filas borradas. Si es `0`, el controlador lanza `EntityNotFoundException`, que se traduce a `404`.

#### DTO de salida

| DTO | Campos |
|---|---|
| `AlertDto` | `id`, `macAddress`, `username`, `type`, `message`, `createdAt` |

### 3.6. `TariffController`

Archivo: `controllers/TariffController.java`
Base path: `/api/v1/tariffs`

| Metodo | Ruta | Entrada | Salida | Autorizacion |
|---|---|---|---|---|
| `GET` | `/` | - | `List<TariffDto>` | Usuario autenticado. |
| `GET` | `/{id}` | `id` path | `TariffDto` | Usuario autenticado. |
| `POST` | `/` | `TariffDto` | `201 TariffDto` | `ROLE_ADMIN`. |
| `POST` | `/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN`. |
| `DELETE` | `/{id}` | `id` path | `204 No Content` | `ROLE_ADMIN`. |

La actualizacion usa `POST /{id}`, no `PUT`. El frontend lo respeta en `TariffService.updateCatalogTariff`.

#### DTOs usados

| DTO | Campos |
|---|---|
| `TariffDto` | `id`, `name`, `market`, `accessTariffCode`, `geographicZone`, `energyCompany`, `periods`, `contractedPowers` |
| `PeriodDto` | `id`, `periodCode`, `priceKwh` |
| `TariffContractedPowerDto` | `id`, `periodCode`, `contractedPowerKw` |

### 3.7. `UserTariffController`

Archivo: `controllers/UserTariffController.java`
Base path: `/api/v1/users/me/tariff`

| Metodo | Ruta | Entrada | Salida | Intencion |
|---|---|---|---|---|
| `GET` | `/` | - | `200 TariffDto` o `204 No Content` | Recupera la tarifa propia del usuario. |
| `POST` | `/` | `UserTariffRequest` | `TariffDto` | Asigna plantilla o guarda contrato personalizado. |
| `DELETE` | `/` | - | `204 No Content` | Desvincula tarifa del usuario. |

El diseño evita IDs de usuario en ruta. La clase lo documenta en comentarios: el propietario se toma exclusivamente del token JWT.

#### DTO de entrada

| DTO | Campos |
|---|---|
| `UserTariffRequest` | `templateTariffId`, `contract` |

## 4. Tratamiento global de errores

Archivo: `controllers/GlobalExceptionHandler.java`

| Excepcion | Estado | Cuerpo |
|---|---|---|
| `EntityNotFoundException` | `404` | `ErrorResponse` |
| `BadCredentialsException` | `401` | `ErrorResponse` |
| `IllegalStateException` | `400` | `ErrorResponse` |
| `UsernameNotFoundException` | `401` | `ErrorResponse` |
| `ForbiddenException` | `403` | `ErrorResponse` |
| `DataIntegrityViolationException` | `400`, `409` o `500` según caso | `ErrorResponse` |
| `Exception` | `500` | `ErrorResponse` |

`ErrorResponse` contiene `status`, `error`, `message` y `timestamp`. Para la UI es util porque permite mostrar mensajes concretos como error al reclamar dispositivo o guardar tarifa.

## 5. Controladores inactivos

Los siguientes archivos existen pero no exponen endpoints activos porque están comentados:

| Archivo | Estado |
|---|---|
| `DeviceCommandController.java` | Contiene una idea de comandos STOMP/MQTT, pero está comentado. |
| `DeviceStateController.java` | `@RestController` comentado. |
| `ReactiveDeviceStateController.java` | `@RestController` comentado. |

Por tanto, la aplicación actual no publica comandos MQTT hacia dispositivos ni expone endpoints reactivos de estado.

## 6. Flujo REST principal

```mermaid
sequenceDiagram
    participant UI as Angular
    participant API as Spring REST
    participant SEC as Spring Security
    participant DB as PostgreSQL/TimescaleDB

    UI->>API: POST /api/v1/auth/login
    API-->>UI: LoginUserJwt
    UI->>API: GET /api/v1/devices + Bearer JWT
    API->>SEC: Validar token
    SEC-->>API: Principal username
    API->>DB: devices por user.username
    DB-->>API: lista dispositivos
    API-->>UI: DeviceDto[]
```

Este patron se repite en lecturas, alertas y tarifa propia: el frontend envia el token, Spring obtiene el usuario y el servicio filtra o valida propiedad antes de tocar datos.
