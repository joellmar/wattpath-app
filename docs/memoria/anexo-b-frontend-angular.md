# Anexo B. Frontend Angular: componentes, servicios, RxJS y NgRx Signals

## 1. Vision general

El frontend está en `frontend/src/app` y usa Angular 21 con componentes standalone. La aplicación no utiliza modulos Angular tradicionales ni NgRx Store clasico con reducers; el estado compartido se gestióna con `@ngrx/signals` y operaciones asíncronas mediante `rxMethod`.

La interfaz se centra en cuatro areas privadas:

- Dashboard energetico.
- Gestión de dispositivos.
- Gestión de tarifas.
- Gestión de alertas.

El acceso se protege con `authGuard`, que comprueba si existe un JWT valido en `sessionStorage`.

## 2. Arranque y configuración

| Archivo | Responsabilidad |
|---|---|
| `main.ts` | Arranca la aplicación con `bootstrapApplication(App, appConfig)`. |
| `app.config.ts` | Configura router, `HttpClient` con interceptor, animaciones y PrimeNG. |
| `app.ts` | Componente raiz con `RouterOutlet`. |
| `proxy.conf.json` | En desarrollo reenvia `/api`, `/oauth2` y `/ws-iot` al backend local. |

`frontend/package.json` declara Angular 21, RxJS 7.8, `@ngrx/signals`, PrimeNG, Chart.js, `@stomp/rx-stomp` y `jwt-decode`.

## 3. Rutas de la aplicación

Archivo: `frontend/src/app/app.routes.ts`

| Ruta | Componente cargado | Proteccion |
|---|---|---|
| `/login` | `login.component` | Publica |
| `/register` | `register.component` | Publica |
| `/auth/oauth/callback` | `oauth-callback.component` | Publica |
| `/dashboard` | `dashboard.component` dentro de `main-layout` | `authGuard` |
| `/devices` | `devices.component` dentro de `main-layout` | `authGuard` |
| `/tariffs` | `tariff.component` dentro de `main-layout` | `authGuard` |
| `/alerts` | `alerts.component` dentro de `main-layout` | `authGuard` |
| `**` | redireccion a `dashboard` | Depende de guard al entrar al layout |

`MainLayoutComponent` contiene la navegacion privada y el logout. Al cerrar sesión, primero llama a `telemetryStore.connectTelemetry(null)` para cortar el flujo WebSocket, después resetea stores y finalmente borra el token.

## 4. Servicios de infraestructura

### 4.1. `AuthService`

Archivo: `services/auth.service.ts`

| Metodo | Endpoint | Uso |
|---|---|---|
| `authentication(user)` | `POST /api/v1/auth/login` | Login con usuario y contraseña. |
| `register(user)` | `POST /api/v1/auth/register` | Registro normal. |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | Cambia ticket OAuth2 por JWT. |

### 4.2. `SessionStorageService`

Archivo: `services/session-storage.service.ts`

Guarda el JWT en `sessionStorage` con la clave `auth_token`. El servicio descodifica el token con `jwt-decode` para:

- Saber si el token ha expirado (`exp`).
- Obtener roles desde `authorities`, que el backend serializa como CSV.
- Obtener el `username` para mostrarlo en el layout.

La decisión de usar `sessionStorage` y no `localStorage` reduce persistencia entre sesiónes del navegador. Si el usuario cierra la pestana, el token no queda guardado de forma indefinida.

### 4.3. Interceptor HTTP

Archivo: `interceptors/http.interceptor.ts`

El interceptor:

1. Anade siempre `X-Requested-With: XMLHttpRequest`.
2. Anade `Authorization: Bearer <token>` a rutas `/api/v1`, excepto login, registro e intercambio OAuth.
3. Si recibe `401`, borra la sesión y redirige a `/login`.

La lectura del token se hace dentro de cada peticion. Esto evita usar un valor antiguo si el usuario inicia o cierra sesión durante la vida de la aplicación.

### 4.4. `WebsocketService`

Archivo: `services/websocket.service.ts`

Usa `RxStomp` con URL dinamica:

```ts
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

Metodo principal:

| Metodo | Destino STOMP | Salida |
|---|---|---|
| `watchReadings(macAddress)` | `/topic/readings/{macAddress}` | `Observable<ReadingResponse>` |

El servicio activa reconexión cada 5 segúndos y heartbeat saliente cada 20 segúndos.

## 5. Stores con NgRx Signals

### 5.1. `TelemetryStore`

Archivo: `store/telemetry.store.ts`

#### Estado

| Campo | Tipo | Uso |
|---|---|---|
| `devices` | `Device[]` | Lista de dispositivos del usuario. |
| `selectedMac` | `string | null` | MAC activa para gráfica y analitica. |
| `historicalReadings` | mapa por MAC | Series `timestamps` y `powerW` separadas por dispositivo. |
| `isLoadingDevices` | `boolean` | Estado de carga de tabla/lista. |

#### Computed

| Computed | Funcion |
|---|---|
| `currentReadings` | Devuelve la serie asociada a `selectedMac`; si no hay MAC, devuelve arrays vacios. |

#### Metodos principales

| Metodo | Tipo | Endpoint o flujo | Detalle |
|---|---|---|---|
| `setSelectedMac(mac)` | sincronico | - | Cambia MAC y carga lecturas recientes. |
| `loadRecentReadings(mac)` | suscripcion HTTP interna | `GET /api/v1/readings/device/{mac}/recent?seconds=120` | Carga hasta 20 puntos iniciales. |
| `loadDevices` | `rxMethod<void>` | `GET /api/v1/devices` | Carga dispositivos y selecciona la primera MAC si no hay una previa. |
| `claimDevice` | `rxMethod<ClaimDeviceRequest>` | `POST /api/v1/devices/claim` | Implementado en store, aunque la pantalla de dispositivos usa HTTP directo. |
| `createSimulatedDevice` | `rxMethod<CreateSimulatedDeviceRequest>` | `POST /api/v1/devices/simulated` | Alta simulada desde store. |
| `addDevice` | `rxMethod` | `POST /api/v1/devices` | Alta generica. |
| `updateDevice` | `rxMethod<Device>` | `PUT /api/v1/devices/{id}` | Actualiza lista local tras respuestá. |
| `deleteDevice` | `rxMethod<number>` | `DELETE /api/v1/devices/{id}` | Quita el dispositivo y reajusta `selectedMac`. |
| `connectTelemetry` | `rxMethod<string | null>` | WebSocket STOMP | Cambia la suscripcion según la MAC seleccionada. |
| `reset` | sincronico | - | Vuelve al estado inicial en logout. |

#### Flujo reactivo de telemetría

```mermaid
sequenceDiagram
    participant D as DashboardComponent
    participant S as TelemetryStore
    participant R as ReadingController
    participant W as WebsocketService
    participant B as Backend STOMP

    D->>S: loadDevices()
    S->>R: GET /api/v1/devices
    R-->>S: Device[]
    D->>S: setSelectedMac(mac)
    S->>R: GET /readings/device/{mac}/recent
    R-->>S: histórico inicial
    D->>S: connectTelemetry(mac)
    S->>W: watchReadings(mac)
    W->>B: subscribe /topic/readings/{mac}
    B-->>S: ReadingResponse
    S-->>D: currentReadings actualizado
```

Dentro de `connectTelemetry` se aplican tres decisiónes importantes:

- `distinctUntilChanged()` evita reabrir la misma suscripcion si la MAC no cambia.
- `filter` descarta lecturas sin `powerW`, para no pintar huecos por mensajes incompletos.
- Otro `distinctUntilChanged` deduplica por `time`, porque una lectura podria llegar desde distintos canales de entrada.

### 5.2. `TariffStore`

Archivo: `store/tariff.store.ts`

#### Estado

| Campo | Uso |
|---|---|
| `catalog` | Plantillas globales de tarifa. |
| `myTariff` | Contrato del usuario autenticado. |
| `isLoadingCatalog` | Carga de catalogo. |
| `isLoadingMyTariff` | Carga/guardado de tarifa propia. |
| `errorMessage` | Error centralizado del store. |

#### Computed

| Computed | Funcion |
|---|---|
| `hasMyTariff` | Verdadero si el usuario tiene contrato configurado. |
| `isCatalogEmpty` | Verdadero si no hay plantillas cargadas. |

#### Metodos asincronos

| Metodo | Servicio usado | Intencion |
|---|---|---|
| `loadCatalog` | `TariffService.getCatalog` | Cargar plantillas. |
| `loadMyTariff` | `TariffService.getMyTariff` | Cargar contrato propio, aceptando `204` como `null`. |
| `saveMyTariff` | `TariffService.saveMyTariff` | Asignar o actualizar contrato propio. |
| `unlinkMyTariff` | `TariffService.unlinkMyTariff` | Desvincular tarifa. |
| `refreshAfterCatalogMutation` | `TariffService.getCatalog` | Recargar catalogo, aunque actualmente no se referencia desde componentes. |

También hay helpers sincronicos (`setCatalogTariff`, `addToCatalog`, `removeFromCatalog`, `patchMyTariff`) para actualizar estado después de llamadas hechas directamente desde `TariffComponent`.

## 6. Componentes principales

### 6.1. `DashboardComponent`

Archivo: `components/dashboard/dashboard.component.ts`

Responsabilidades:

- Cargar dispositivos con `TelemetryStore.loadDevices`.
- Cargar tarifa propia con `TariffStore.loadMyTariff`.
- Observar `selectedMac` con `effect`.
- Cargar lecturas recientes y conectar WebSocket al cambiar de MAC.
- Calcular metricas llamando directamente a:
  - `GET /api/v1/analytics/cost`
  - `GET /api/v1/analytics/ghost-consumption`
- Construir `chartData` para Chart.js a partir de `store.currentReadings`.

El componente no calcula costes en frontend. Solo pide al backend el resultado, porque la resolucion de periodos tarifarios vive en `CalendarResolverService` y depende del seed SQL.

### 6.2. `DevicesComponent`

Archivo: `components/devices/devices.component.ts`

Gestióna el formulario de alta con dos modos:

| Modo | Validaciones | Endpoint |
|---|---|---|
| Físico | Nombre minimo 3, MAC con regex `^[0-9A-Fa-f]{12}$` | `POST /api/v1/devices/claim` |
| Simulado | Nombre minimo 3, `simulationProfile` obligatorio | `POST /api/v1/devices/simulated` |

También permite:

- Crear pack de demostracion con `POST /api/v1/devices/simulated/demo-pack`.
- Borrar dispositivo con `DELETE /api/v1/devices/{id}`.
- Cambiar estado logico con `PUT /api/v1/devices/{id}`.
- Editar nombre y perfil simulado.

Aunque `TelemetryStore` tiene metodos CRUD, este componente usa `HttpClient` directo y después llama a `store.loadDevices()`. Es una decisión practica del estado actual: el store actua como fuente compartida para dashboard, pero la pantalla mantiene mensajes de exito/error y dialogos localmente.

### 6.3. `TariffComponent`

Archivo: `components/tariff/tariff.component.ts`

El formulario está tipado con `FormGroup` y `FormArray`. Define reglas regulatorias en el propio componente:

- `ENERGY_PERIODS`: periodos de energía por peaje.
- `POWER_PERIODS`: periodos de potencia por peaje.
- `ascendingPowerValidator`: obliga a que las potencias contratadas no bajen de un periodo al siguiente.

Flujos:

| Flujo | Metodo | Backend |
|---|---|---|
| Crear plantilla admin | `onSubmitCatalogForm` sin `editing.id` | `POST /api/v1/tariffs` |
| Editar plantilla admin | `onSubmitCatalogForm` con `editing.id` | `POST /api/v1/tariffs/{id}` |
| Borrar plantilla | `onDeleteCatalogTariff` | `DELETE /api/v1/tariffs/{id}` |
| Asignar plantilla a usuario | `onAssignTemplate` | `POST /api/v1/users/me/tariff` |
| Editar contrato propio | `onSubmitMyTariff` | `POST /api/v1/users/me/tariff` |
| Desvincular tarifa | `onUnlinkMyTariff` | `DELETE /api/v1/users/me/tariff` |

Cuando se edita la tarifa propia, el componente deshabilita campos estructurales (`name`, `market`, `accessTariffCode`, `geographicZone`, `energyCompany`) para que el usuario ajuste precios y potencias sin convertir su contrato en otra plantilla incoherente.

### 6.4. `AlertsComponent`

Archivo: `components/alerts/alerts.component.ts`

Mantiene estado local con signals:

- `alertsList`
- `isLoading`
- `errorMessage`
- `successMessage`

Endpoints:

| Accion | Endpoint |
|---|---|
| Cargar alertas | `GET /api/v1/alerts` |
| Descartar alerta | `DELETE /api/v1/alerts/{id}` |

El backend ya emite alertas por STOMP en `/topic/alerts/{username}`, pero la UI actual no se suscribe a ese canal. La pantalla refresca por HTTP al entrar y después de borrar.

## 7. Interfaces TypeScript y correspondencia con DTOs Java

| Archivo TypeScript | DTO Java equivalente |
|---|---|
| `device.interface.ts` | `DeviceDto`, `CreateSimulatedDeviceRequest` |
| `reading-response.interface.ts` | `ReadingResponse` |
| `tariff-request.interface.ts` | `TariffDto`, `PeriodDto`, `TariffContractedPowerDto`, `UserTariffRequest` |
| `alert.interface.ts` | `AlertDto` |
| `login-user.interface.ts` | `LoginUser` |
| `login-user-jwt.interface.ts` | `LoginUserJwt` |
| `register-request.interface.ts` | `RegisterRequest` |

Mantener estos contratos alineados es importante porque no hay generación automatica de cliente desde OpenAPI. La compatibilidad depende de que ambos lados conserven los mismos nombres de campo.

## 8. Flujo completo de usuario

```mermaid
flowchart TD
    A[Login o OAuth callback] --> B[Guardar JWT en SessionStorage]
    B --> C[authGuard permite main-layout]
    C --> D[Dashboard carga dispositivos y tarifa]
    D --> E{Hay dispositivo?}
    E -- No --> F[Ir a Devices]
    F --> G[Claim físico o crear simulado]
    E -- Si --> H[Histórico REST + WebSocket STOMP]
    H --> I{Hay tarifa propia?}
    I -- No --> J[CTA a Tariffs]
    I -- Si --> K[Coste diario y consumo fantasma]
    K --> L[Alertas disponibles en Alerts]
```

Este flujo refleja el uso real del código: primero se establece identidad, después se vinculan dispositivos, luego se cargan lecturas y finalmente se activan metricas economicas si el usuario tiene tarifa.

## 9. Observaciones técnicas

- El frontend usa signals locales para mensajes temporales de exito/error. Los temporizadores se limpian de forma sencilla reiniciando cada vez que cambia el mensaje.
- El dashboard está preparado para varios dispositivos porque el histórico se guarda por MAC, no como una unica serie global.
- El coste se solicita dos veces desde dashboard: una para coste total y otra para consumo fantasma. Ambas llamadas usan la misma ventana temporal del dia actual.
- `DeviceService` de Angular existe con `httpResource`, pero no se usa en los componentes actuales.
- La UI de alertas no consume aun el canal STOMP de alertas, aunque el backend lo publica.
