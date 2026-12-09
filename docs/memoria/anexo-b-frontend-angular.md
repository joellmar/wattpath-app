# Anexo B. Frontend Angular, RxJS y NgRx Signals

## 1. Vision general

El frontend esta desarrollado con **Angular 21**, componentes standalone,
formularios reactivos, PrimeNG y Chart.js. La aplicacion no concentra todo el
estado en componentes; las partes compartidas se gestionan con **NgRx Signals**:

- `TelemetryStore`: dispositivos, MAC seleccionada e historico de lecturas.
- `TariffStore`: catalogo de tarifas, tarifa privada y estados de carga/error.

RxJS se utiliza para llamadas HTTP, WebSocket STOMP y metodos reactivos de los
stores. La idea de arquitectura es simple: los componentes se encargan de la
interfaz y los stores/servicios concentran comunicacion y estado reutilizable.

## 2. Rutas principales

Archivo: `frontend/src/app/app.routes.ts`

| Ruta | Componente cargado | Proteccion | Funcion |
|---|---|---|---|
| `/login` | `LoginComponent` | Publica | Inicio de sesion con email/password u OAuth2. |
| `/register` | `RegisterComponent` | Publica | Registro de usuario. |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publica | Intercambio del ticket OAuth2. |
| `/dashboard` | `DashboardComponent` | `authGuard` | Panel de consumo, grafica y costes. |
| `/devices` | `DevicesComponent` | `authGuard` | Gestion de fisicos y simuladores. |
| `/tariffs` | `TariffComponent` | `authGuard` | Catalogo y tarifa privada. |
| `/alerts` | `AlertsComponent` | `authGuard` | Historial de alertas. |

`authGuard` comprueba `SessionStorageService.isLoggedIn()`. Si no hay sesion, el
usuario se redirige a `/login`.

## 3. Interceptor HTTP

Archivo: `frontend/src/app/interceptors/http.interceptor.ts`

El interceptor aplica dos reglas:

1. Anade siempre `X-Requested-With: XMLHttpRequest`.
2. Anade `Authorization: Bearer <token>` a rutas `/api/v1`, excepto:
   - `/api/v1/auth/login`
   - `/api/v1/auth/register`
   - `/api/v1/auth/oauth/exchange`

Cuando el backend responde `401`, limpia la sesion y redirige al login. Esta
decision evita que el usuario siga navegando con un token caducado o invalido.

## 4. Servicios Angular

### 4.1. `AuthService`

Archivo: `frontend/src/app/services/auth.service.ts`

| Metodo | Endpoint | Tipo RxJS | Uso |
|---|---|---|---|
| `authentication(user)` | `POST /api/v1/auth/login` | `Observable<LoginUserJwt>` | Login clasico. |
| `register(user)` | `POST /api/v1/auth/register` | `Observable<void>` | Registro. |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | `Observable<LoginUserJwt>` | OAuth2. |

### 4.2. `TariffService`

Archivo: `frontend/src/app/services/tariff.service.ts`

| Metodo | Endpoint | Detalle |
|---|---|---|
| `getCatalog()` | `GET /api/v1/tariffs` | Carga plantillas visibles para usuarios autenticados. |
| `getById(id)` | `GET /api/v1/tariffs/{id}` | Lee una tarifa concreta. |
| `createCatalogTariff(payload)` | `POST /api/v1/tariffs` | Solo admin. |
| `updateCatalogTariff(id, payload)` | `POST /api/v1/tariffs/{id}` | Respeta el endpoint actual del backend. |
| `deleteCatalogTariff(id)` | `DELETE /api/v1/tariffs/{id}` | Solo admin. |
| `getMyTariff()` | `GET /api/v1/users/me/tariff` | Mapea `204 No Content` a `null`. |
| `saveMyTariff(payload)` | `POST /api/v1/users/me/tariff` | Guarda contrato privado. |
| `unlinkMyTariff()` | `DELETE /api/v1/users/me/tariff` | Desvincula tarifa privada. |

### 4.3. `WebsocketService`

Archivo: `frontend/src/app/services/websocket.service.ts`

Construye la URL WebSocket a partir del host actual:

```ts
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

Usa `RxStomp` con:

- `heartbeatOutgoing: 20000`
- `reconnectDelay: 5000`
- destino de lectura: `/topic/readings/{macAddress}`

Metodo principal:

```ts
watchReadings(macAddress: string): Observable<ReadingResponse>
```

Este servicio solo escucha lecturas en vivo. Las alertas tambien se publican por
STOMP desde el backend, pero el componente actual de alertas carga por HTTP.

## 5. `TelemetryStore`

Archivo: `frontend/src/app/store/telemetry.store.ts`

### 5.1. Estado

```ts
interface TelemetryState {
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

El historico se guarda por MAC para permitir cambiar de dispositivo sin mezclar
lecturas. Cada serie se limita a 20 puntos, suficiente para una grafica viva sin
sobrecargar el navegador.

### 5.2. Selector computado

`currentReadings` deriva la serie de la MAC seleccionada:

```ts
currentReadings: computed(() => {
  const mac = state.selectedMac();
  return mac
    ? (state.historicalReadings()[mac] ?? { timestamps: [], powerW: [] })
    : { timestamps: [], powerW: [] };
})
```

La ventaja es que `DashboardComponent` no necesita saber como esta estructurado
el mapa interno; solo consume timestamps y potencias.

### 5.3. Metodos RxJS

| Metodo | Operadores clave | Funcion |
|---|---|---|
| `loadDevices` | `tap`, `switchMap` | Carga `/api/v1/devices`, marca loading y selecciona primera MAC si no habia una. |
| `claimDevice` | `switchMap`, `tap` | Vincula fisico por `/api/v1/devices/claim` y actualiza lista local. |
| `createSimulatedDevice` | `switchMap`, `tap` | Crea simulador y lo anade al estado. |
| `addDevice` | `switchMap`, `tap` | Alta directa historica en `/api/v1/devices`. |
| `updateDevice` | `switchMap`, `tap` | Reemplaza el dispositivo actualizado en la lista. |
| `deleteDevice` | `switchMap`, `tap` | Elimina del estado y reajusta `selectedMac`. |
| `connectTelemetry` | `distinctUntilChanged`, `switchMap`, `filter`, `tap` | Escucha STOMP por MAC y anade puntos a la grafica. |

El flujo de telemetria en vivo:

```mermaid
sequenceDiagram
    participant Dashboard
    participant TelemetryStore
    participant WebsocketService
    participant Backend

    Dashboard->>TelemetryStore: selectedMac cambia
    TelemetryStore->>TelemetryStore: loadRecentReadings(mac)
    TelemetryStore->>WebsocketService: watchReadings(mac)
    WebsocketService->>Backend: STOMP subscribe /topic/readings/{mac}
    Backend-->>WebsocketService: ReadingResponse
    WebsocketService-->>TelemetryStore: Observable<ReadingResponse>
    TelemetryStore->>TelemetryStore: patchState(historicalReadings[mac])
    TelemetryStore-->>Dashboard: currentReadings computado
```

Decisiones reactivas importantes:

- `distinctUntilChanged()` evita reconectar si la MAC no cambia.
- `filter()` descarta lecturas sin `powerW` para no crear huecos en la grafica.
- Otro `distinctUntilChanged()` deduplica por `time`, util cuando dos ramas del
  backend pudieran emitir datos muy cercanos.

## 6. `TariffStore`

Archivo: `frontend/src/app/store/tariff.store.ts`

### 6.1. Estado

```ts
interface TariffState {
  catalog: TariffResponse[];
  myTariff: TariffResponse | null;
  isLoadingCatalog: boolean;
  isLoadingMyTariff: boolean;
  errorMessage: string | null;
}
```

### 6.2. Selectores

- `hasMyTariff`: verdadero si el usuario tiene contrato asignado.
- `isCatalogEmpty`: verdadero si el catalogo esta vacio.

### 6.3. Metodos

| Metodo | Uso |
|---|---|
| `loadCatalog` | Carga el catalogo global y gestiona errores en `errorMessage`. |
| `loadMyTariff` | Recupera la tarifa privada o deja `null` si el backend devuelve 204. |
| `saveMyTariff` | Guarda contrato privado desde plantilla o formulario. |
| `unlinkMyTariff` | Desvincula tarifa y limpia `myTariff`. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras cambios admin. |
| `setCatalogTariff`, `addToCatalog`, `removeFromCatalog` | Helpers sincronicos para actualizar el estado tras respuestas HTTP. |
| `patchMyTariff` | Actualiza tarifa privada despues de una edicion directa. |
| `reset` | Limpia el store al cerrar sesion. |

Se usa `catchError(() => EMPTY)` para cortar el flujo sin romper la subscripcion
del componente cuando ya se ha guardado el mensaje de error en el store.

## 7. Componentes principales

### 7.1. `DashboardComponent`

Archivo: `frontend/src/app/components/dashboard/dashboard.component.ts`

Responsabilidades:

- cargar dispositivos y tarifa privada al entrar,
- conectar telemetria en vivo para la MAC seleccionada,
- pintar grafica de potencia con Chart.js,
- consultar coste total y consumo fantasma si hay tarifa configurada.

Signals principales:

| Signal/computed | Tipo | Uso |
|---|---|---|
| `devices` | `Signal<Device[]>` | Lista del store. |
| `totalCostEur` | `signal<number \| null>` | Coste del dia. |
| `ghostCostEur` | `signal<number \| null>` | Coste fantasma. |
| `isLoadingAnalytics` | `signal<boolean>` | Estado de carga de widgets. |
| `chartData` | `computed` | Datos para Chart.js. |

La carga de analitica se lanza con `HttpParams`:

```ts
const params = new HttpParams()
  .set("macAddress", macAddress)
  .set("start", startOfToday.toISOString())
  .set("end", now.toISOString());
```

Endpoints usados:

- `GET /api/v1/analytics/cost`
- `GET /api/v1/analytics/ghost-consumption`

### 7.2. `DevicesComponent`

Archivo: `frontend/src/app/components/devices/devices.component.ts`

Gestiona dos modos de alta:

| Modo | Campos activos | Endpoint |
|---|---|---|
| Fisico | `name`, `macAddress` | `POST /api/v1/devices/claim` |
| Simulado | `name`, `simulationProfile` | `POST /api/v1/devices/simulated` |

El metodo `applyDeviceKindValidators` cambia validadores segun el tipo:

- fisico: MAC obligatoria con patron de 12 caracteres hexadecimales,
- simulado: MAC deshabilitada y perfil obligatorio.

Tambien permite:

- crear pack demo con `/api/v1/devices/simulated/demo-pack`,
- borrar dispositivo con `DELETE /api/v1/devices/{id}`,
- alternar encendido/apagado con `PUT /api/v1/devices/{id}`,
- editar nombre y perfil si es simulado.

### 7.3. `TariffComponent`

Archivo: `frontend/src/app/components/tariff/tariff.component.ts`

El componente construye un formulario reactivo tipado con:

- datos estructurales de tarifa,
- `FormArray` de periodos de energia,
- `FormArray` de potencias contratadas.

La estructura de periodos se reconstruye segun el peaje:

| Peaje | Periodos energia | Periodos potencia |
|---|---|---|
| `2.0TD` | `P1`, `P2`, `P3` | `P1`, `P2` |
| `3.0TD` | `P1` a `P6` | `P1` a `P6` |
| `6.1TD` | `P1` a `P6` | `P1` a `P6` |
| `6.2TD` | `P1` a `P6` | `P1` a `P6` |

Incluye `ascendingPowerValidator`, que impone que las potencias contratadas no
disminuyan al avanzar por periodos. Esta validacion se hace en frontend para
guiar al usuario antes de enviar el contrato al backend.

Modos:

- admin: crear, editar o eliminar plantillas del catalogo,
- usuario: asignar plantilla o editar su contrato privado,
- edicion privada: bloquea campos estructurales y permite tocar precios/potencias.

### 7.4. `AlertsComponent`

Archivo: `frontend/src/app/components/alerts/alerts.component.ts`

Es un componente directo:

- `loadAlerts()` llama a `GET /api/v1/alerts`,
- `onDismissAlert(id)` llama a `DELETE /api/v1/alerts/{id}`,
- usa signals para lista, loading y mensajes.

La logica de generacion de alertas no esta en Angular. El frontend solo muestra
las incidencias ya calculadas por el backend.

### 7.5. `LoginComponent` y `RegisterComponent`

Los formularios usan `ReactiveFormsModule`:

- login: email obligatorio y password minimo de 4 caracteres,
- registro: email obligatorio, password minimo de 6 y validador de coincidencia.

Ambos componentes muestran errores temporales mediante `effect()` y `setTimeout`.
La decision mejora la experiencia de usuario sin crear un servicio global de
notificaciones para una necesidad pequena.

## 8. Interfaces TypeScript y simetria con DTOs Java

El proyecto mantiene interfaces frontend alineadas con los records del backend:

| TypeScript | Java | Uso |
|---|---|---|
| `Device` | `DeviceDto` | Dispositivos fisicos y simulados. |
| `CreateSimulatedDeviceRequest` | `CreateSimulatedDeviceRequest` | Alta de simulador. |
| `ReadingResponse` | `ReadingResponse` | Grafica y WebSocket. |
| `TariffRequest` / `TariffResponse` | `TariffDto` | Catalogo y contrato privado. |
| `UserTariffRequest` | `UserTariffRequest` | Asignacion o edicion de tarifa. |
| `EnergyCostResponse` | `Map<String,Object>` del backend | Coste total. |
| `GhostCostResponse` | `Map<String,Object>` del backend | Consumo fantasma. |

Esta simetria reduce transformaciones innecesarias. El coste es que, si cambia
un record Java, hay que actualizar la interfaz TypeScript correspondiente.

## 9. Flujo completo del dashboard

```mermaid
flowchart TD
    A[Usuario entra en /dashboard] --> B[TelemetryStore.loadDevices]
    A --> C[TariffStore.loadMyTariff]
    B --> D[Selecciona primera MAC si no habia una]
    D --> E[loadRecentReadings]
    D --> F[connectTelemetry STOMP]
    C --> G{Tiene tarifa?}
    G -->|Si| H[GET analytics/cost y ghost-consumption]
    G -->|No| I[Widgets de coste en placeholder]
    F --> J[Actualiza historicalReadings]
    J --> K[chartData computed]
    H --> L[Coste diario y fantasma]
```

El dashboard depende de dos condiciones:

1. tener al menos un dispositivo,
2. tener tarifa privada para calcular euros.

Si falta tarifa, la grafica de potencia sigue funcionando, pero los widgets de
coste se dejan en `null` para mostrar placeholder en la interfaz.
