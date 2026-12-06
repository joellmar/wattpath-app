# Anexo A - Backend REST con Spring Boot

## 1. Alcance del anexo

Este anexo documenta los controladores REST activos del backend de Wattimizer. El codigo analizado se encuentra en `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/controllers`.

No se documentan como API disponible las clases `DeviceCommandController`, `DeviceStateController` y `ReactiveDeviceStateController`, porque estan comentadas completas y no registran endpoints en Spring.

---

## 2. Convenciones generales de la API

- Prefijo principal: `/api/v1`.
- Formato de intercambio: JSON.
- Seguridad: JWT en cabecera `Authorization: Bearer <token>` para endpoints privados.
- Usuario actual: se obtiene desde `Principal`, no desde parametros manipulables por el cliente.
- Errores: `GlobalExceptionHandler` devuelve `ErrorResponse` con `status`, `error`, `message` y `timestamp`.

```java
public record ErrorResponse(
    int status,
    String error,
    String message,
    LocalDateTime timestamp
) {}
```

La decision de usar `Principal` en dispositivos, lecturas, tarifas privadas y alertas evita IDOR: el cliente no puede enviar un `userId` ajeno para consultar o modificar recursos de otra cuenta.

---

## 3. Seguridad y autenticacion

### 3.1. `AuthController`

Archivo: `AuthController.java`

Ruta base: `/api/v1/auth`

| Metodo | Endpoint | Entrada | Salida | Uso |
|---|---|---|---|---|
| `POST` | `/login` | `LoginUser` | `LoginUserJwt` | Autenticacion clasica con email y password. |
| `POST` | `/register` | `RegisterRequest` | `201 Created` sin cuerpo | Registro de usuario normal. |
| `POST` | `/register/admin` | `RegisterRequest` + header `X-Wattimizer-Admin-Secret` | `201 Created` sin cuerpo | Alta de administrador protegida por clave maestra. |
| `POST` | `/oauth/exchange` | `OAuthTicketExchangeRequest` | `LoginUserJwt` | Canjea el ticket OAuth2 temporal por JWT. |

#### DTOs de autenticacion

```java
public record LoginUser(
    String username,
    String password
) {}

public record LoginUserJwt(
    String statusCode,
    String jwt
) {}

public record RegisterRequest(
    String username,
    String password,
    String confirmPassword,
    Long tariffId
) {}

public record OAuthTicketExchangeRequest(String ticket) {}
```

### 3.2. Flujo de login clasico

1. Angular envia `username` y `password` a `/api/v1/auth/login`.
2. `UserProviderDetailsManager` autentica las credenciales.
3. `JwtTokenService` genera un JWT con `username` y `authorities`.
4. El frontend guarda el token en `sessionStorage`.

El JWT dura 8 horas (`EXPIRATION_MS = 8L * 60 * 60 * 1000`) y se firma con la clave `jwt.secret`.

### 3.3. Flujo OAuth2

El login social no devuelve el JWT directamente en la URL. El flujo real es:

1. Spring Security valida el login con Google o GitHub.
2. `OAuth2AuthenticationSuccessHandler` obtiene el email verificado.
3. Se busca o crea el usuario local.
4. Se genera un JWT corporativo.
5. `OAuth2LoginTicketService` crea un ticket aleatorio de un solo uso con TTL de 60 segundos.
6. Angular recibe `?ticket=...` y llama a `/api/v1/auth/oauth/exchange`.

Esta decision evita exponer el JWT completo en query string, historial del navegador o logs de proxy.

---

## 4. Dispositivos

### 4.1. `DeviceController`

Archivo: `DeviceController.java`

Ruta base: `/api/v1/devices`

| Metodo | Endpoint | Parametros | Body | Respuesta | Control de acceso |
|---|---|---|---|---|---|
| `GET` | `/` | Ninguno | - | `List<DeviceDto>` | Lista solo dispositivos del `Principal`. |
| `GET` | `/{id}` | `id: Long` | - | `DeviceDto` | Devuelve `403` si el dispositivo no pertenece al usuario. |
| `POST` | `/` | Ninguno | `DeviceDto` | `201 DeviceDto` | Guarda el DTO tal cual. Es una excepcion historica: no recibe `Principal`. |
| `POST` | `/claim` | Ninguno | `DeviceDto` | `DeviceDto` | Reclama o registra una MAC para el usuario autenticado. |
| `POST` | `/simulated/demo-pack` | Ninguno | - | `201 List<DeviceDto>` | Crea perfiles simulados que falten para el usuario. |
| `POST` | `/simulated` | Ninguno | `CreateSimulatedDeviceRequest` | `201 DeviceDto` | Crea un dispositivo simulado con MAC sintetica. |
| `PUT` | `/{id}` | `id: Long` | `DeviceDto` | `DeviceDto` | Solo modifica si pertenece al usuario. |
| `DELETE` | `/{id}` | `id: Long` | - | `204 No Content` | Verifica propietario y elimina lecturas/alertas antes del dispositivo. |

#### DTOs de dispositivos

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

#### Reglas de negocio relevantes

- Las MAC simuladas se generan con prefijo `SIM` y nueve digitos: `SIM000000001`.
- El pack demo intenta crear un dispositivo por cada `SimulationProfile`; si el usuario ya tiene uno de ese perfil, lo salta.
- `updateDevice` permite cambiar `simulationProfile` solo cuando el dispositivo es simulado.
- `deleteById` borra primero `readings` por MAC y `alerts` por `device_id`, evitando conflictos de clave foranea.
- Para propiedad de dispositivos reales se recomienda `/claim`; `POST /api/v1/devices` queda como excepcion historica porque no toma `Principal`.

---

## 5. Lecturas de telemetria

### 5.1. `ReadingController`

Archivo: `ReadingController.java`

Ruta base: `/api/v1/readings`

| Metodo | Endpoint | Parametros | Respuesta | Uso |
|---|---|---|---|---|
| `GET` | `/` | - | `List<ReadingResponse>` | Lista lecturas de dispositivos del usuario autenticado. |
| `GET` | `/latest/{macAddress}` | `macAddress` | `ReadingResponse` | Ultima lectura de un dispositivo propio. |
| `GET` | `/device/{macAddress}/recent` | `seconds` opcional, por defecto `120` | `List<ReadingResponse>` | Historico reciente para precargar la grafica. |
| `GET` | `/search` | `time: Instant`, `macAddress` | `ReadingResponse` | Busca por clave compuesta logica. |
| `DELETE` | `/search` | `time: Instant`, `macAddress` | `204 No Content` | Borra una lectura concreta si el dispositivo pertenece al usuario. |

#### DTO de salida

```java
public record ReadingResponse(
    Instant time,
    String macAddress,
    BigDecimal powerW,
    BigDecimal energyTotalKwh,
    Boolean isOn
) {}
```

La API no permite crear lecturas manualmente desde REST. Las lecturas entran por MQTT o por el job de simulacion, lo cual mantiene separado el plano de usuario del plano de telemetria.

---

## 6. Analitica energetica

### 6.1. `ConsumptionController`

Archivo: `ConsumptionController.java`

Ruta base: `/api/v1/analytics`

| Metodo | Endpoint | Query params | Respuesta | Uso |
|---|---|---|---|---|
| `GET` | `/cost` | `macAddress`, `start`, `end` | `Map<String,Object>` | Calcula coste total del periodo. |
| `GET` | `/ghost-consumption` | `macAddress`, `start`, `end` | `Map<String,Object>` | Calcula coste de consumo fantasma entre 00:00 y 05:59 hora local. |

Ejemplo de respuesta de coste:

```json
{
  "macAddress": "SIM000000001",
  "totalCostEur": 1.23,
  "start": "2026-12-06T00:00:00Z",
  "end": "2026-12-06T22:00:00Z"
}
```

Ejemplo de respuesta de consumo fantasma:

```json
{
  "macAddress": "SIM000000001",
  "ghostCostEur": 0.18,
  "start": "2026-12-06T00:00:00Z",
  "end": "2026-12-06T22:00:00Z"
}
```

### 6.2. Logica de calculo

`ConsumptionService` no calcula coste con la potencia instantanea directamente. Usa el odometro acumulado `energyTotalKwh`:

1. Recupera lecturas ordenadas por tiempo.
2. Compara cada lectura con la anterior.
3. Calcula `delta = current.energyTotalKwh - previous.energyTotalKwh`.
4. Ignora deltas nulos o negativos, porque pueden indicar reinicio de hardware.
5. Resuelve el periodo tarifario aplicable con `CalendarResolverService`.
6. Multiplica el delta por `priceKwh`.
7. Redondea el total a 2 decimales.

---

## 7. Alertas

### 7.1. `AlertController`

Archivo: `AlertController.java`

Ruta base: `/api/v1/alerts`

| Metodo | Endpoint | Parametros | Respuesta | Uso |
|---|---|---|---|---|
| `GET` | `/` | - | `List<AlertDto>` | Lista alertas del usuario autenticado. |
| `DELETE` | `/{id}` | `id: Long` | `204 No Content` | Elimina una alerta solo si pertenece al usuario. |

#### DTO de alerta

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

### 7.2. Generacion de alertas

`AlertService.checkPowerThreshold` se ejecuta tras guardar cada lectura real o simulada. El servicio:

1. Comprueba que la lectura tiene dispositivo, potencia y fecha.
2. Comprueba que el dispositivo tiene usuario y tarifa.
3. Resuelve el periodo tarifario del instante de lectura.
4. Busca la potencia contratada de ese periodo.
5. Convierte `powerW` a kW.
6. Si supera la potencia contratada, crea alerta `OVERPOWER` y la publica por WebSocket en `/topic/alerts/{username}`.

---

## 8. Tarifas

### 8.1. `TariffController`

Archivo: `TariffController.java`

Ruta base: `/api/v1/tariffs`

| Metodo | Endpoint | Body | Respuesta | Permiso |
|---|---|---|---|---|
| `GET` | `/` | - | `List<TariffDto>` | Usuario autenticado. |
| `GET` | `/{id}` | - | `TariffDto` | Usuario autenticado. |
| `POST` | `/` | `TariffDto` | `201 TariffDto` | `ROLE_ADMIN`. |
| `POST` | `/{id}` | `TariffDto` | `TariffDto` | `ROLE_ADMIN`. |
| `DELETE` | `/{id}` | - | `204 No Content` | `ROLE_ADMIN`. |

El endpoint de actualizacion usa `POST /{id}` en lugar de `PUT`. El frontend respeta esta decision en `TariffService.updateCatalogTariff`.

#### DTO de tarifa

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

```java
public record TariffContractedPowerDto(
    Long id,
    String periodCode,
    BigDecimal contractedPowerKw
) {}
```

### 8.2. Validaciones regulatorias

`TariffService.validateTariffContract` aplica reglas distintas segun peaje:

| Peaje | Periodos energia requeridos | Periodos potencia requeridos | Regla extra |
|---|---|---|---|
| `2.0TD` | `P1`, `P2`, `P3` | `P1`, `P2` | Precios y potencias mayores que cero. |
| `3.0TD`, `6.1TD`, `6.2TD` | `P1` a `P6` | `P1` a `P6` | Potencia ascendente: `P1 <= P2 <= ... <= P6`. |

Para actualizar una tarifa existente se usa el patron `clear + flush + rebuild`: primero se vacian las colecciones, se fuerza `entityManager.flush()` y despues se reconstruyen periodos y potencias. Esto evita que Hibernate inserte registros nuevos antes de borrar los antiguos y choque con la restriccion unica `(tariff_id, period_code)`.

---

## 9. Tarifa privada del usuario

### 9.1. `UserTariffController`

Archivo: `UserTariffController.java`

Ruta base: `/api/v1/users/me/tariff`

| Metodo | Endpoint | Body | Respuesta | Uso |
|---|---|---|---|---|
| `GET` | `/` | - | `200 TariffDto` o `204 No Content` | Consulta la tarifa activa del usuario. |
| `POST` | `/` | `UserTariffRequest` | `TariffDto` | Asigna, clona o actualiza tarifa privada. |
| `DELETE` | `/` | - | `204 No Content` | Desvincula y elimina la tarifa privada. |

```java
public record UserTariffRequest(
    Long templateTariffId,
    TariffDto contract
) {}
```

### 9.2. Decisiones de diseno

- El endpoint no acepta `userId`; siempre usa el `Principal`.
- Si llega `templateTariffId`, se clona la plantilla para que el usuario pueda modificar precios sin tocar el catalogo maestro.
- Si llega `contract` con `id`, solo se permite modificar la tarifa ya asignada a ese usuario.
- Al desvincular, se pone `user.tariff = null` y despues se borra la tarifa clonada para no dejar registros huerfanos.

---

## 10. Resumen de controladores activos

| Controlador | Responsabilidad |
|---|---|
| `AuthController` | Login, registro, registro admin y canje OAuth2. |
| `DeviceController` | Inventario de dispositivos fisicos y simulados. |
| `ReadingController` | Consulta y borrado puntual de lecturas. |
| `ConsumptionController` | Coste energetico y consumo fantasma. |
| `AlertController` | Consulta y descarte de alertas. |
| `TariffController` | Catalogo maestro de tarifas. |
| `UserTariffController` | Tarifa privada del usuario autenticado. |
| `GlobalExceptionHandler` | Respuestas de error homogeneas. |
