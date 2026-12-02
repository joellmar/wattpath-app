# Anexo B - Frontend Angular, RxJS y NgRx

## 1. Vision general

El frontend esta en `frontend/` y usa Angular 21 con componentes standalone. La aplicacion no utiliza modulos clasicos de Angular para organizar pantallas; las rutas cargan componentes directamente con `loadComponent`.

La interfaz esta orientada a cuatro zonas privadas:

- Dashboard energetico.
- Gestion de dispositivos.
- Gestion de tarifas.
- Alertas.

La autenticacion se guarda en `sessionStorage` y se aplica mediante un interceptor HTTP. El estado energetico y tarifario se centraliza en dos stores de NgRx Signals.

## 2. Rutas y estructura de navegacion

Archivo: `frontend/src/app/app.routes.ts`.

| Ruta | Componente | Proteccion | Objetivo |
|---|---|---|---|
| `/login` | `LoginComponent` | Publica | Acceso por credenciales y OAuth2 |
| `/register` | `RegisterComponent` | Publica | Alta de usuario |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publica | Intercambia ticket OAuth2 por JWT |
| `/dashboard` | `DashboardComponent` | `authGuard` | Panel principal |
| `/devices` | `DevicesComponent` | `authGuard` | Dispositivos fisicos y simulados |
| `/tariffs` | `TariffComponent` | `authGuard` | Catalogo y tarifa privada |
| `/alerts` | `AlertsComponent` | `authGuard` | Alertas del usuario |

El layout autenticado se monta en `MainLayoutComponent`. Se protege tanto con `canActivate` como con `canActivateChild`, de modo que un acceso directo por URL tambien pasa por el guard.

## 3. Servicios frontend

### 3.1. `AuthService`

Archivo: `frontend/src/app/services/auth.service.ts`.

| Metodo | Endpoint | Entrada | Salida |
|---|---|---|---|
| `authentication(user)` | `POST /api/v1/auth/login` | `LoginUser` | `LoginUserJwt` |
| `register(user)` | `POST /api/v1/auth/register` | `RegisterRequest` | `void` |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | `{ ticket }` | `LoginUserJwt` |

El servicio solo encapsula HTTP. La persistencia del token se delega a `SessionStorageService`.

### 3.2. `TariffService`

Archivo: `frontend/src/app/services/tariff.service.ts`.

| Metodo | Endpoint | Comentario |
|---|---|---|
| `getCatalog()` | `GET /api/v1/tariffs` | Lista plantillas globales |
| `getById(id)` | `GET /api/v1/tariffs/{id}` | Lee una tarifa concreta |
| `createCatalogTariff(payload)` | `POST /api/v1/tariffs` | Solo admin |
| `updateCatalogTariff(id,payload)` | `POST /api/v1/tariffs/{id}` | El backend actual usa POST para actualizar |
| `deleteCatalogTariff(id)` | `DELETE /api/v1/tariffs/{id}` | Solo admin |
| `getMyTariff()` | `GET /api/v1/users/me/tariff` | Mapea `204 No Content` a `null` |
| `saveMyTariff(payload)` | `POST /api/v1/users/me/tariff` | Crea o actualiza tarifa privada |
| `unlinkMyTariff()` | `DELETE /api/v1/users/me/tariff` | Desvincula tarifa |

La gestion de `204` en `getMyTariff()` es importante porque permite que el dashboard sepa si debe ocultar o mostrar metricas economicas.

### 3.3. `WebsocketService`

Archivo: `frontend/src/app/services/websocket.service.ts`.

El servicio crea un `RxStomp` singleton al arrancar. La URL se calcula segun el protocolo de la pagina:

```ts
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

El metodo principal es:

```ts
watchReadings(macAddress: string): Observable<ReadingResponse>
```

Se suscribe a `/topic/readings/{macAddress}` y transforma cada mensaje STOMP con `JSON.parse`.

### 3.4. Interceptor HTTP

Archivo: `frontend/src/app/interceptors/http.interceptor.ts`.

El interceptor:

1. Anade `X-Requested-With: XMLHttpRequest`.
2. Si la URL contiene `/api/v1` y no es una ruta publica de auth, lee el token actual.
3. Anade `Authorization: Bearer <token>`.
4. Si recibe `401`, ejecuta logout y navega a `/login`.

La lectura del token ocurre dentro de la funcion interceptora, no al crearla. Asi se evita quedarse con un token antiguo tras login/logout.

## 4. Stores NgRx Signals

### 4.1. `TelemetryStore`

Archivo: `frontend/src/app/store/telemetry.store.ts`.

Estado:

```ts
{
  devices: Device[],
  selectedMac: string | null,
  historicalReadings: Record<string, { timestamps: string[]; powerW: number[] }>,
  isLoadingDevices: boolean
}
```

Selector computado:

| Computed | Funcion |
|---|---|
| `currentReadings` | Devuelve la serie de la MAC seleccionada o arrays vacios |

Metodos principales:

| Metodo | Tipo | Funcion |
|---|---|---|
| `loadDevices` | `rxMethod<void>` | Carga `/api/v1/devices` y selecciona la primera MAC si no habia una |
| `setSelectedMac` | Sincrono | Cambia MAC seleccionada y carga historial reciente |
| `loadRecentReadings` | HTTP con `subscribe` | Carga los ultimos 120 segundos y deja maximo 20 puntos |
| `connectTelemetry` | `rxMethod<string \| null>` | Abre/cambia/cierra flujo WebSocket segun MAC |
| `claimDevice` | `rxMethod` | Reclama dispositivo fisico |
| `createSimulatedDevice` | `rxMethod` | Crea simulador |
| `addDevice` | `rxMethod` | Alta generica de dispositivo |
| `updateDevice` | `rxMethod` | Actualiza dispositivo |
| `deleteDevice` | `rxMethod` | Borra dispositivo y ajusta `selectedMac` |
| `reset` | Sincrono | Limpia el store al cerrar sesion |

Flujo reactivo de telemetria:

```mermaid
flowchart LR
  Mac[selectedMac] --> Rx[connectTelemetry]
  Rx --> Distinct[distinctUntilChanged]
  Distinct --> Switch[switchMap]
  Switch --> WS[WebsocketService.watchReadings]
  WS --> Filter[filter powerW != null]
  Filter --> Dedupe[distinctUntilChanged por time]
  Dedupe --> Patch[patchState historico max 20]
```

`switchMap` es clave: cuando cambia la MAC seleccionada, se cancela la suscripcion anterior y se escucha el nuevo topic. Si se pasa `null`, el store devuelve `of(null)` y corta el flujo.

### 4.2. `TariffStore`

Archivo: `frontend/src/app/store/tariff.store.ts`.

Estado:

```ts
{
  catalog: TariffResponse[],
  myTariff: TariffResponse | null,
  isLoadingCatalog: boolean,
  isLoadingMyTariff: boolean,
  errorMessage: string | null
}
```

Computeds:

| Computed | Funcion |
|---|---|
| `hasMyTariff` | Indica si el usuario tiene tarifa privada |
| `isCatalogEmpty` | Ayuda a pintar estados vacios |

Los metodos `loadCatalog`, `loadMyTariff`, `saveMyTariff`, `unlinkMyTariff` y `refreshAfterCatalogMutation` usan `rxMethod` con `switchMap`, `tap` y `catchError(() => EMPTY)`. Esta combinacion deja el estado de carga controlado y evita que un error rompa el stream del store.

## 5. Componentes principales

### 5.1. `DashboardComponent`

Archivo: `frontend/src/app/components/dashboard/dashboard.component.ts`.

Responsabilidades:

- Cargar dispositivos (`store.loadDevices()`).
- Cargar tarifa privada (`tariffStore.loadMyTariff()`).
- Conectar telemetria en tiempo real segun `selectedMac`.
- Mostrar grafica de potencia con PrimeNG/Chart.js.
- Consultar coste diario y consumo fantasma.
- Mostrar aviso si no hay tarifa configurada.

Signals y computeds relevantes:

| Propiedad | Tipo | Uso |
|---|---|---|
| `totalCostEur` | `signal<number \| null>` | Coste acumulado del dia |
| `ghostCostEur` | `signal<number \| null>` | Coste nocturno 00:00-05:59 |
| `isLoadingAnalytics` | `signal<boolean>` | Spinner de metricas |
| `analyticsError` | `signal<string \| null>` | Mensaje temporal de error |
| `chartData` | `computed` | Dataset de Chart.js |
| `formattedTime` | `computed` | Etiquetas del eje X en formato espanol |

El componente tiene dos `effect` importantes:

1. Al cambiar la MAC seleccionada, carga historial reciente, conecta WebSocket y pide analiticas si hay tarifa.
2. Al cambiar la existencia de tarifa, limpia o recalcula las metricas economicas.

### 5.2. `DevicesComponent`

Archivo: `frontend/src/app/components/devices/devices.component.ts`.

Gestiona dos modos de alta:

- **Fisico:** exige nombre y MAC hexadecimal de 12 caracteres. Llama a `POST /api/v1/devices/claim`.
- **Simulado:** desactiva la MAC y exige `simulationProfile`. Llama a `POST /api/v1/devices/simulated`.

Tambien permite:

- Crear pack demo con `POST /api/v1/devices/simulated/demo-pack`.
- Editar nombre y perfil de simulacion.
- Encender/apagar cambiando `isOn`.
- Eliminar dispositivo.

El componente usa formularios reactivos tipados y cambia validadores segun `deviceKind`. Esa decision evita pedir una MAC falsa cuando el usuario solo quiere un simulador.

### 5.3. `TariffComponent`

Archivo: `frontend/src/app/components/tariff/tariff.component.ts`.

Construye un formulario reactivo para tarifas TD:

- `accessTariffCode`: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`.
- `geographicZone`: peninsula, Baleares, Canarias, Ceuta o Melilla.
- `periods`: precios `priceKwh` por P1-P6.
- `contractedPowers`: potencia contratada por periodo.

Al cambiar el peaje, `rebuildPeriodArrays()` reconstruye los arrays de periodos aplicables. Por ejemplo, `2.0TD` usa tres periodos de energia y dos de potencia, mientras que `3.0TD` usa seis.

La validacion `ascendingPowerValidator` impone que las potencias contratadas no bajen de un periodo al siguiente. Esto representa la regla practica de los peajes con potencias crecientes.

### 5.4. `AlertsComponent`

Archivo: `frontend/src/app/components/alerts/alerts.component.ts`.

Su logica es simple:

- `GET /api/v1/alerts` para cargar alertas del usuario.
- `DELETE /api/v1/alerts/{id}` para descartarlas.
- Mensajes de exito/error temporales con `signal` y `effect`.

### 5.5. Login, registro y OAuth callback

| Componente | Funcion |
|---|---|
| `LoginComponent` | Llama a `AuthService.authentication`, guarda token y redirige al dashboard |
| `RegisterComponent` | Valida contrasenas y registra usuario |
| `OAuthCallbackComponent` | Lee `ticket` de la URL y llama a `exchangeOAuthTicket` |

## 6. Interfaces TypeScript

| Archivo | Tipos | Relacion con backend |
|---|---|---|
| `device.interface.ts` | `Device`, `ClaimDeviceRequest`, `CreateSimulatedDeviceRequest` | `DeviceDto` y request de simulacion |
| `reading-response.interface.ts` | `ReadingResponse` | `ReadingResponse` Java |
| `telemetry-state.interface.ts` | `TelemetryState` | Estado interno de frontend |
| `tariff-request.interface.ts` | `TariffRequest`, `TariffResponse`, `UserTariffRequest` | `TariffDto` y `UserTariffRequest` |
| `simulation-profile.interface.ts` | `SimulationProfile`, `DeviceKind`, opciones de UI | Enum `SimulationProfile` del backend |
| `energy-cost-response.interface.ts` | `EnergyCostResponse` | Respuesta de `/analytics/cost` |
| `ghost-cost-response.interface.ts` | `GhostCostResponse` | Respuesta de `/analytics/ghost-consumption` |
| `alert.interface.ts` | `Alert` | `AlertDto` |

## 7. Flujo completo del dashboard

```mermaid
sequenceDiagram
  participant U as Usuario
  participant D as DashboardComponent
  participant TS as TelemetryStore
  participant WS as WebsocketService
  participant API as Spring Boot API

  U->>D: Abre /dashboard
  D->>TS: loadDevices()
  TS->>API: GET /api/v1/devices
  API-->>TS: Device[]
  TS-->>D: selectedMac
  D->>TS: loadRecentReadings(mac)
  TS->>API: GET /api/v1/readings/device/{mac}/recent
  D->>TS: connectTelemetry(mac)
  TS->>WS: watchReadings(mac)
  WS-->>TS: ReadingResponse en tiempo real
  TS-->>D: chartData recalculado
  D->>API: GET /api/v1/analytics/cost
  D->>API: GET /api/v1/analytics/ghost-consumption
```

La separacion REST + WebSocket es intencionada. REST da contexto inicial y analiticas bajo demanda; WebSocket evita hacer polling para cada lectura nueva.

## 8. Observaciones tecnicas reales

- `DeviceService` existe como servicio Angular con `httpResource`, pero la carga real de dispositivos se hace desde `TelemetryStore` y `DevicesComponent`.
- No se usa `combineLatest` ni polling con `interval`. El refresco principal es push por STOMP.
- Hay varias suscripciones HTTP directas en componentes. En el proyecto actual funcionan, pero una mejora futura seria usar `takeUntilDestroyed` para cancelar peticiones si el usuario navega rapido.
- `connectTelemetry(null)` se usa al cerrar sesion para cortar el flujo antes de limpiar el estado.
- El buffer de grafica se limita a 20 puntos para mantener la interfaz legible y ligera.
