# Anexo B: Componentes, servicios y estado Angular

Este anexo describe el frontend real de Wattimizer. La aplicacion usa Angular 21
con componentes standalone, formularios reactivos, `HttpClient`, RxJS, NgRx
Signals y PrimeNG.

## 1. Rutas y proteccion de navegacion

Las rutas se definen en `frontend/src/app/app.routes.ts`.

| Ruta | Componente cargado | Proteccion |
|---|---|---|
| `/login` | `LoginComponent` | Publica |
| `/register` | `RegisterComponent` | Publica |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publica |
| `/dashboard` | `DashboardComponent` dentro de `MainLayoutComponent` | `authGuard` |
| `/devices` | `DevicesComponent` dentro de `MainLayoutComponent` | `authGuard` |
| `/tariffs` | `TariffComponent` dentro de `MainLayoutComponent` | `authGuard` |
| `/alerts` | `AlertsComponent` dentro de `MainLayoutComponent` | `authGuard` |

`authGuard` consulta `SessionStorageService.isLoggedIn()`. Si el JWT no existe,
esta caducado o no se puede decodificar, devuelve un `UrlTree` hacia `/login`.

## 2. Servicios Angular

### 2.1. `AuthService`

Servicio fino sobre HTTP para autenticacion:

| Metodo | Endpoint | Resultado |
|---|---|---|
| `authentication(user)` | `POST /api/v1/auth/login` | `Observable<LoginUserJwt>` |
| `register(user)` | `POST /api/v1/auth/register` | `Observable<void>` |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | `Observable<LoginUserJwt>` |

El servicio no guarda estado por si mismo. Esa separacion es intencionada: el
almacenamiento del token vive en `SessionStorageService`, asi el login local y el
login OAuth2 terminan en el mismo punto.

### 2.2. `SessionStorageService`

Encapsula el acceso a `window.sessionStorage` con la clave `auth_token`.

Responsabilidades:

- `saveToken(token)`: reemplaza el token anterior.
- `getToken()`: devuelve el JWT actual.
- `logout()`: borra solo `auth_token`, respetando otros datos del navegador.
- `isLoggedIn()`: decodifica `exp` y valida caducidad.
- `getAuthorities()`: lee el claim `authorities` como CSV.
- `hasRole(role)`: comprueba `ROLE_ADMIN` o `ROLE_USER`.
- `getUsername()`: extrae `username` del JWT.

La decision de borrar solo la clave de sesion evita limpiar datos no relacionados
del usuario o de otras partes de la aplicacion.

### 2.3. `httpInterceptor`

El interceptor anade siempre `X-Requested-With: XMLHttpRequest`. Para rutas
`/api/v1` que no sean login, registro ni exchange OAuth2, tambien anade:

```http
Authorization: Bearer <token>
```

Si una respuesta devuelve `401`, el interceptor elimina el token y redirige a
`/login`. Con esto se centraliza el tratamiento de sesion caducada.

### 2.4. `DeviceService`

Contiene un `httpResource<Device[]>` para `/api/v1/devices`. Aunque parte de la
pantalla de dispositivos usa `HttpClient` directamente, este recurso queda como
acceso declarativo a la lista de dispositivos.

### 2.5. `TariffService`

Servicio dedicado a tarifas. Separa catalogo maestro y tarifa privada:

| Metodo | Endpoint | Comentario |
|---|---|---|
| `getCatalog()` | `GET /api/v1/tariffs` | Lee plantillas globales. |
| `getById(id)` | `GET /api/v1/tariffs/{id}` | Lee una plantilla. |
| `createCatalogTariff(payload)` | `POST /api/v1/tariffs` | Solo admin. |
| `updateCatalogTariff(id, payload)` | `POST /api/v1/tariffs/{id}` | El backend actualiza con `POST`, no `PUT`. |
| `deleteCatalogTariff(id)` | `DELETE /api/v1/tariffs/{id}` | Solo admin. |
| `getMyTariff()` | `GET /api/v1/users/me/tariff` | Convierte `204 No Content` a `null`. |
| `saveMyTariff(payload)` | `POST /api/v1/users/me/tariff` | Guarda contrato privado. |
| `unlinkMyTariff()` | `DELETE /api/v1/users/me/tariff` | Desvincula contrato. |

`getMyTariff()` usa `observe: "response"` porque necesita distinguir entre un
`200` con cuerpo y un `204` sin cuerpo. Despues aplica `map()` para devolver
`TariffResponse | null` y `catchError(() => EMPTY)` para cortar el flujo si la
sesion se gestiona ya en el interceptor.

### 2.6. `WebsocketService`

Inicializa `RxStomp` con:

- `brokerURL`: `ws://<host>/ws-iot` o `wss://<host>/ws-iot` segun protocolo.
- `heartbeatOutgoing`: 20 segundos.
- `reconnectDelay`: 5 segundos.

Su metodo principal es:

```ts
watchReadings(macAddress: string): Observable<ReadingResponse> {
  const destination = `/topic/readings/${macAddress}`;
  return this.rxStomp
    .watch(destination)
    .pipe(map((message) => JSON.parse(message.body) as ReadingResponse));
}
```

El servicio no decide que MAC se escucha. Esa responsabilidad la tiene
`TelemetryStore`, que cambia la suscripcion cuando cambia `selectedMac`.

## 3. Estado global con NgRx Signals

### 3.1. `TelemetryStore`

Estado inicial:

```ts
{
  devices: [],
  selectedMac: null,
  historicalReadings: {},
  isLoadingDevices: false
}
```

#### Selectores

- `currentReadings`: devuelve `timestamps` y `powerW` del dispositivo
  seleccionado. Si no hay MAC, devuelve arrays vacios.

#### Metodos HTTP y RxJS

| Metodo | Flujo | Decision tecnica |
|---|---|---|
| `loadDevices` | `rxMethod<void>` + `switchMap` a `GET /api/v1/devices` | Activa `isLoadingDevices` y selecciona la primera MAC si no habia ninguna. |
| `claimDevice` | `POST /api/v1/devices/claim` | Anade el dispositivo devuelto a la lista local. |
| `createSimulatedDevice` | `POST /api/v1/devices/simulated` | Permite alta de simuladores desde el estado compartido. |
| `addDevice` | `POST /api/v1/devices` | Ruta historica para alta directa. |
| `updateDevice` | `PUT /api/v1/devices/{id}` | Sustituye el elemento actualizado en `devices`. |
| `deleteDevice` | `DELETE /api/v1/devices/{id}` | Quita el dispositivo y reajusta `selectedMac`. |
| `connectTelemetry` | `switchMap` a `WebsocketService.watchReadings(mac)` | Cambia automaticamente de suscripcion al cambiar la MAC. |

#### Logica reactiva de telemetria

`connectTelemetry` combina varias piezas de RxJS:

- `distinctUntilChanged()` evita reabrir la misma suscripcion si la MAC no cambia.
- `switchMap()` cancela la escucha anterior cuando se selecciona otro
  dispositivo.
- `filter()` descarta lecturas sin `powerW`.
- `distinctUntilChanged((prev, curr) => prev.time === curr.time)` evita duplicar
  puntos si el backend emite el mismo instante desde dos canales.
- `tap()` actualiza `historicalReadings` de forma inmutable y conserva solo los
  20 ultimos puntos.

`loadRecentReadings(mac)` precarga hasta 20 lecturas desde
`/api/v1/readings/device/{mac}/recent?seconds=120`. Esta precarga permite que la
grafica no empiece vacia al entrar al dashboard.

### 3.2. `TariffStore`

Estado inicial:

```ts
{
  catalog: [],
  myTariff: null,
  isLoadingCatalog: false,
  isLoadingMyTariff: false,
  errorMessage: null
}
```

#### Selectores

- `hasMyTariff`: verdadero si `myTariff !== null`.
- `isCatalogEmpty`: verdadero si el catalogo no tiene plantillas.

#### Metodos

| Metodo | Funcion |
|---|---|
| `loadCatalog` | Carga catalogo maestro y gestiona errores. |
| `loadMyTariff` | Carga tarifa privada; acepta `null` si backend devuelve 204. |
| `saveMyTariff` | Guarda plantilla clonada o contrato privado. |
| `unlinkMyTariff` | Desvincula tarifa y limpia `myTariff`. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras cambios de admin. |
| `setCatalogTariff`, `addToCatalog`, `removeFromCatalog`, `patchMyTariff` | Mutaciones sincronas para no recargar todo si ya se tiene la respuesta. |
| `reset` | Limpia estado al cerrar sesion. |

El uso de `catchError(() => EMPTY)` evita que un error HTTP rompa la cadena de
RxJS del store. El error queda en `errorMessage` y el componente decide como
mostrarlo.

## 4. Componentes principales

### 4.1. `LoginComponent`

Usa formulario reactivo con:

- `username`: obligatorio y formato email.
- `password`: obligatorio y minimo 4 caracteres.

Al enviar, llama a `AuthService.authentication()`, guarda el JWT con
`SessionStorageService.saveToken()` y navega a `/dashboard`. Tambien ofrece
login con `google` o `github` redirigiendo a `/oauth2/authorization/{provider}`.

### 4.2. `RegisterComponent`

Valida:

- email obligatorio,
- password y confirmacion con minimo 6 caracteres,
- coincidencia entre `password` y `confirmPassword` mediante validador de grupo.

Si el registro funciona, navega a `/login`. El componente no inicia sesion
automaticamente, lo que obliga a que el usuario valide sus credenciales despues
de registrarse.

### 4.3. `OAuthCallbackComponent`

Lee `ticket` de la query string. Si existe, llama a
`AuthService.exchangeOAuthTicket(ticket)`, guarda el JWT y redirige a
`/dashboard`. Si falta o ha caducado, muestra un mensaje de error y boton para
volver al login.

### 4.4. `MainLayoutComponent`

Actua como chasis de rutas privadas. En logout:

1. Envia `null` a `TelemetryStore.connectTelemetry()` para cortar la escucha.
2. Resetea `TelemetryStore` y `TariffStore`.
3. Borra el JWT.
4. Navega a `/login` con `replaceUrl: true`.

Esta limpieza evita que un segundo usuario vea datos cacheados del anterior.

### 4.5. `DashboardComponent`

Responsabilidades:

- Cargar dispositivos y tarifa propia al construir el componente.
- Exponer `devices`, `selectedMac`, `currentReadings` y `hasMyTariff`.
- Construir `chartData` y `chartOptions` para Chart.js.
- Suscribirse a telemetria cuando cambia la MAC.
- Calcular coste diario y consumo fantasma si hay tarifa configurada.

Flujo de datos:

```mermaid
sequenceDiagram
    participant U as Usuario
    participant D as DashboardComponent
    participant S as TelemetryStore
    participant W as WebsocketService
    participant B as Backend

    U->>D: entra en /dashboard
    D->>S: loadDevices()
    D->>S: loadRecentReadings(mac)
    D->>S: connectTelemetry(mac)
    S->>W: watchReadings(mac)
    W-->>S: ReadingResponse por STOMP
    S-->>D: signals actualizadas
    D-->>U: grafica y metricas
```

El coste se calcula desde el inicio del dia local del navegador hasta `now`,
enviando `macAddress`, `start` y `end` a los endpoints de analitica.

### 4.6. `DevicesComponent`

Pantalla de gestion de medidores. Usa un formulario con dos modos:

- **Fisico:** exige nombre y MAC hexadecimal de 12 caracteres.
- **Simulado:** desactiva MAC y exige `simulationProfile`.

Metodos principales:

| Metodo | Accion |
|---|---|
| `onSubmit()` | Decide entre alta simulada y claim fisico. |
| `addDemoPack()` | Crea pack de simuladores desde `/simulated/demo-pack`. |
| `onDelete(id)` | Borra dispositivo tras confirmacion. |
| `toggleDeviceStatus(device)` | Alterna `isOn` con `PUT /devices/{id}`. |
| `openDetails(device)` | Muestra dialogo de detalle. |
| `openEdit(device)` / `saveDeviceEdit()` | Edita nombre y perfil si procede. |

La funcion `applyDeviceKindValidators()` cambia validadores al vuelo. Es una
decision importante porque evita tener dos formularios distintos para fisicos y
simulados.

### 4.7. `TariffComponent`

Gestiona catalogo y tarifa privada. Es el componente con mas logica de formulario
porque las tarifas TD tienen estructura distinta segun peaje.

Reglas del formulario:

- `2.0TD`: energia `P1`, `P2`, `P3`; potencia `P1`, `P2`.
- `3.0TD`, `6.1TD`, `6.2TD`: energia y potencia `P1` a `P6`.
- `ascendingPowerValidator`: impone orden ascendente de potencias contratadas.

Cuando cambia `accessTariffCode`, `rebuildPeriodArrays()` reconstruye los
`FormArray`. Cuando se carga una tarifa existente, `loadTariffIntoForm()` usa
`patchValue(..., { emitEvent: false })` para que el cambio no borre los precios
reales recien cargados.

El componente diferencia:

- modo admin: crear/editar/borrar plantillas de catalogo;
- modo usuario: asignar plantilla, editar precios propios o desvincular tarifa.

### 4.8. `AlertsComponent`

Carga `/api/v1/alerts` al entrar y mantiene la lista en una signal local
`alertsList`. Al descartar una alerta, llama a `DELETE /api/v1/alerts/{id}` y
recarga la tabla. Los mensajes de exito y error se limpian automaticamente con
`effect()` y `setTimeout`.

## 5. Interfaces TypeScript principales

### `Device`

```ts
export interface Device {
  id: number;
  username: string;
  name: string;
  macAddress: string;
  isOn: boolean;
  simulated: boolean;
  simulationProfile: SimulationProfile | null;
}
```

### `TariffRequest` / `TariffResponse`

```ts
export interface TariffRequest {
  id: number | null;
  name: string;
  market: string;
  accessTariffCode: AccessTariffCode;
  geographicZone: GeographicZone;
  energyCompany: string;
  periods: PeriodRequest[];
  contractedPowers: TariffContractedPowerRequest[];
}
```

La interfaz replica el `TariffDto` del backend. Esto reduce transformaciones
innecesarias entre Angular y Java.

### `TelemetryState`

```ts
export interface TelemetryState {
  devices: Device[];
  selectedMac: string | null;
  historicalReadings: {
    [mac: string]: {
      timestamps: string[];
      powerW: number[];
    };
  };
  isLoadingDevices: boolean;
}
```

La clave de `historicalReadings` es la MAC. Asi el dashboard puede cambiar de
dispositivo sin perder inmediatamente el historial ya cargado para cada uno.
