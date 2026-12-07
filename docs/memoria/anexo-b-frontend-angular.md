# Anexo B. Frontend Angular, RxJS y NgRx Signals

## 1. Vision general

El frontend esta desarrollado con **Angular 21**, componentes standalone, PrimeNG para interfaz, Chart.js para graficas, RxJS para flujos asincronos y **NgRx Signals** para estado compartido.

La aplicacion no llama a URLs absolutas. Usa rutas relativas como `/api/v1/devices`, de forma que en desarrollo se puede trabajar con proxy y en produccion Nginx enruta frontend y backend bajo el mismo dominio.

## 2. Configuracion base

`app.config.ts` registra:

- `provideRouter(routes)` para rutas lazy.
- `provideHttpClient(withInterceptors([httpInterceptor]))` para inyectar JWT.
- `providePrimeNG(...)` con un preset propio sobre Aura.
- `provideAnimationsAsync()`.

El preset `WattimizerPreset` ajusta colores de `p-message` y `p-toast` en modo oscuro. La razon es practica: los tokens por defecto de Aura generaban mensajes con poco contraste sobre fondos oscuros.

## 3. Rutas y proteccion de navegacion

`app.routes.ts` define rutas publicas y privadas:

| Ruta | Componente | Proteccion |
| --- | --- | --- |
| `/login` | `LoginComponent` | Publica |
| `/register` | `RegisterComponent` | Publica |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publica |
| `/dashboard` | `DashboardComponent` | `authGuard` |
| `/devices` | `DevicesComponent` | `authGuard` |
| `/tariffs` | `TariffComponent` | `authGuard` |
| `/alerts` | `AlertsComponent` | `authGuard` |

La ruta raiz carga `MainLayoutComponent` y aplica `canActivate` y `canActivateChild`. Asi se valida tanto la entrada inicial como la navegacion interna.

`authGuard` llama a `SessionStorageService.isLoggedIn()`. Si no hay JWT valido, devuelve un `UrlTree` hacia `/login`.

## 4. Gestion de sesion e interceptor HTTP

### 4.1. `SessionStorageService`

Guarda el JWT en `sessionStorage` con la clave `auth_token`. Sus responsabilidades son:

- `saveToken(token)`: reemplaza el token anterior.
- `getToken()`: lee el token actual.
- `logout()`: elimina solo la clave de sesion.
- `isLoggedIn()`: decodifica `exp` y comprueba caducidad.
- `getAuthorities()`: convierte el CSV de roles del JWT en array.
- `hasRole(role)`: comprueba `ROLE_ADMIN` o `ROLE_USER`.
- `getUsername()`: extrae el usuario del token.

### 4.2. `httpInterceptor`

El interceptor anade siempre:

```ts
headers: req.headers.set("X-Requested-With", "XMLHttpRequest")
```

Y solo anade `Authorization: Bearer ...` cuando la URL incluye `/api/v1` y no es una ruta publica de auth:

- `/api/v1/auth/login`
- `/api/v1/auth/register`
- `/api/v1/auth/oauth/exchange`

La lectura del token ocurre dentro del interceptor en tiempo de peticion. Esto evita usar un token antiguo si el usuario acaba de iniciar sesion o cerrar sesion.

Si recibe `401`, borra la sesion y navega a `/login`.

## 5. Servicios Angular

### 5.1. `AuthService`

| Metodo | Endpoint | Funcion |
| --- | --- | --- |
| `authentication(user)` | `POST /api/v1/auth/login` | Login con email/password. |
| `register(user)` | `POST /api/v1/auth/register` | Registro normal. |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | Cambia ticket OAuth temporal por JWT. |

### 5.2. `TariffService`

| Metodo | Endpoint | Funcion |
| --- | --- | --- |
| `getCatalog()` | `GET /api/v1/tariffs` | Carga catalogo maestro. |
| `getById(id)` | `GET /api/v1/tariffs/{id}` | Lee una tarifa. |
| `createCatalogTariff(payload)` | `POST /api/v1/tariffs` | Crea plantilla admin. |
| `updateCatalogTariff(id, payload)` | `POST /api/v1/tariffs/{id}` | Actualiza plantilla. El backend actual no usa PUT aqui. |
| `deleteCatalogTariff(id)` | `DELETE /api/v1/tariffs/{id}` | Borra plantilla. |
| `getMyTariff()` | `GET /api/v1/users/me/tariff` | Devuelve tarifa privada o `null` si el backend responde 204. |
| `saveMyTariff(payload)` | `POST /api/v1/users/me/tariff` | Asigna o actualiza tarifa privada. |
| `unlinkMyTariff()` | `DELETE /api/v1/users/me/tariff` | Desvincula tarifa privada. |

Decision tecnica: `getMyTariff()` usa `observe: "response"` para distinguir entre 200 con cuerpo y 204 sin cuerpo.

### 5.3. `WebsocketService`

Construye la URL STOMP segun el protocolo actual:

```ts
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

Configura `RxStomp` con:

- `heartbeatOutgoing: 20000`
- `reconnectDelay: 5000`
- broker `/ws-iot`

El metodo principal es:

```ts
watchReadings(macAddress: string): Observable<ReadingResponse> {
  const destination = `/topic/readings/${macAddress}`;
  return this.rxStomp
    .watch(destination)
    .pipe(map((message) => JSON.parse(message.body) as ReadingResponse));
}
```

### 5.4. `DeviceService`

Actualmente contiene un `httpResource<Device[]>` apuntando a `/api/v1/devices`. La logica principal de dispositivos esta en `TelemetryStore` y en `DevicesComponent`, por lo que este servicio queda como recurso ligero para evolucion futura.

## 6. Stores con NgRx Signals

### 6.1. `TelemetryStore`

Estado:

```ts
interface TelemetryState {
  devices: Device[];
  selectedMac: string | null;
  historicalReadings: Record<string, ReadingsHistory>;
  isLoadingDevices: boolean;
}
```

Computed principal:

- `currentReadings`: devuelve el historico de la MAC seleccionada o arrays vacios si no hay seleccion.

Metodos principales:

| Metodo | Tipo | Funcion |
| --- | --- | --- |
| `setSelectedMac(mac)` | sincronico | Cambia seleccion y carga historico reciente. |
| `loadRecentReadings(mac)` | HTTP interno | Consulta `/api/v1/readings/device/{mac}/recent?seconds=120`. |
| `loadDevices` | `rxMethod<void>` | Carga dispositivos y selecciona la primera MAC si no hay una previa. |
| `claimDevice` | `rxMethod<ClaimDeviceRequest>` | Vincula dispositivo fisico. |
| `createSimulatedDevice` | `rxMethod<CreateSimulatedDeviceRequest>` | Crea simulador. |
| `addDevice` | `rxMethod<{name, macAddress}>` | Alta historica por `POST /api/v1/devices`. |
| `updateDevice` | `rxMethod<Device>` | Actualiza dispositivo por PUT. |
| `deleteDevice` | `rxMethod<number>` | Borra dispositivo y reajusta seleccion. |
| `connectTelemetry` | `rxMethod<string | null>` | Se suscribe a STOMP segun MAC. |
| `reset` | sincronico | Limpia el store al cerrar sesion. |

Flujo reactivo de telemetria:

```mermaid
sequenceDiagram
    participant D as DashboardComponent
    participant S as TelemetryStore
    participant H as HTTP
    participant W as WebsocketService
    participant B as Backend STOMP

    D->>S: loadDevices()
    S->>H: GET /api/v1/devices
    H-->>S: Device[]
    D->>S: setSelectedMac(mac)
    S->>H: GET /api/v1/readings/device/{mac}/recent
    H-->>S: historico reciente
    S->>W: watchReadings(mac)
    W->>B: subscribe /topic/readings/{mac}
    B-->>W: ReadingResponse
    W-->>S: Observable<ReadingResponse>
    S-->>D: currentReadings computed
```

Detalle RxJS:

- `distinctUntilChanged()` evita reconectar si la MAC no cambia.
- `switchMap()` cancela la suscripcion anterior cuando cambia la MAC.
- `filter()` descarta lecturas sin `powerW`.
- `distinctUntilChanged((prev, curr) => prev.time === curr.time)` evita duplicados exactos por timestamp.
- `tap()` aplica `patchState()` manteniendo solo las ultimas 20 muestras.

### 6.2. `TariffStore`

Estado:

```ts
interface TariffState {
  catalog: TariffResponse[];
  myTariff: TariffResponse | null;
  isLoadingCatalog: boolean;
  isLoadingMyTariff: boolean;
  errorMessage: string | null;
}
```

Computed:

- `hasMyTariff`: verdadero cuando el usuario tiene contrato asignado.
- `isCatalogEmpty`: verdadero cuando el catalogo esta vacio.

Metodos:

| Metodo | Funcion |
| --- | --- |
| `loadCatalog` | Carga tarifas maestras. |
| `loadMyTariff` | Carga tarifa privada. |
| `saveMyTariff` | Guarda contrato privado. |
| `unlinkMyTariff` | Desvincula contrato. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras cambios admin. |
| `setCatalogTariff`, `addToCatalog`, `removeFromCatalog` | Actualizaciones locales tras respuestas HTTP. |
| `patchMyTariff` | Actualiza tarifa privada tras guardar desde componente. |
| `clearError`, `reset` | Limpieza de estado. |

Usa `catchError(() => EMPTY)` para cortar el flujo sin romper la cadena del store cuando hay errores HTTP ya representados en `errorMessage`.

## 7. Componentes principales

### 7.1. `LoginComponent`

Formulario reactivo:

- `username`: requerido y formato email.
- `password`: requerido, minimo 4 caracteres.

Al enviar:

1. Valida el formulario.
2. Activa `isLoading`.
3. Llama a `AuthService.authentication`.
4. Guarda JWT con `SessionStorageService.saveToken`.
5. Navega a `/dashboard`.

Tambien permite iniciar OAuth2 redirigiendo a `/oauth2/authorization/google` o `/oauth2/authorization/github`.

### 7.2. `RegisterComponent`

Formulario reactivo:

- `username`: requerido y email.
- `password`: requerido, minimo 6.
- `confirmPassword`: requerido, minimo 6.
- Validador de grupo `passwordMatchValidator`.

La validacion de confirmacion esta en el `FormGroup` porque necesita comparar dos controles, no un solo campo aislado.

### 7.3. `OAuthCallbackComponent`

Lee `ticket` de la URL. Si existe:

1. Llama a `AuthService.exchangeOAuthTicket(ticket)`.
2. Guarda el JWT recibido.
3. Redirige a `/dashboard`.

Si no hay ticket o el ticket ha caducado, muestra un mensaje y un boton para volver al login.

### 7.4. `DashboardComponent`

Responsabilidades:

- Cargar dispositivos y tarifa privada en el constructor.
- Conectar telemetria en tiempo real segun MAC seleccionada.
- Cargar historico reciente al cambiar dispositivo.
- Calcular metricas economicas del dia si el usuario tiene tarifa.
- Construir `chartData` y `chartOptions` para Chart.js.

Signals relevantes:

- `totalCostEur`: coste total del dia o `null` si no hay dato.
- `ghostCostEur`: coste fantasma o `null`.
- `isLoadingAnalytics`: estado de carga de metricas.
- `analyticsError`: mensaje temporal de error.

El componente no calcula precios en cliente. Solo pide al backend:

- `GET /api/v1/analytics/cost`
- `GET /api/v1/analytics/ghost-consumption`

La decision es correcta porque el backend conoce calendario regulatorio, zona horaria y tarifa persistida.

### 7.5. `DevicesComponent`

Permite alta fisica y simulada desde el mismo formulario. Usa `deviceKind` para activar validadores:

- Fisico: exige `macAddress` con regex `^[0-9A-Fa-f]{12}$` y desactiva perfil.
- Simulado: desactiva MAC y exige `simulationProfile`.

Operaciones:

| Accion | Endpoint |
| --- | --- |
| Alta fisica | `POST /api/v1/devices/claim` |
| Alta simulada | `POST /api/v1/devices/simulated` |
| Pack demo | `POST /api/v1/devices/simulated/demo-pack` |
| Borrado | `DELETE /api/v1/devices/{id}` |
| Encender/apagar | `PUT /api/v1/devices/{id}` |
| Editar nombre/perfil | `PUT /api/v1/devices/{id}` |

El componente usa mensajes temporales con `effect()` y `setTimeout()` para limpiar feedback de exito o error.

### 7.6. `TariffComponent`

Gestiona catalogo maestro y tarifa privada.

La parte mas importante es el formulario dinamico:

```ts
const ENERGY_PERIODS = {
  "2.0TD": ["P1", "P2", "P3"],
  "3.0TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.1TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.2TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
};
```

Cuando cambia `accessTariffCode`, se reconstruyen `periods` y `contractedPowers`. Para editar una tarifa existente se usa `patchValue(..., { emitEvent: false })`, porque si no Angular dispararia `valueChanges` y reconstruiria arrays perdiendo precios reales.

Tambien se bloquean campos estructurales al editar la tarifa privada del usuario. La razon es que un usuario debe poder cambiar precios y potencias de su contrato, pero no convertir una plantilla 2.0TD en 3.0TD sin pasar por una nueva asignacion.

### 7.7. `AlertsComponent`

Carga alertas con `GET /api/v1/alerts` y permite descartarlas con `DELETE /api/v1/alerts/{id}`. El estado local se mantiene con Signals:

- `alertsList`
- `isLoading`
- `errorMessage`
- `successMessage`

## 8. Interfaces TypeScript y simetria con DTOs Java

`device.interface.ts` refleja `DeviceDto`:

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

`tariff-request.interface.ts` refleja `TariffDto`, `PeriodDto`, `TariffContractedPowerDto` y `UserTariffRequest`.

Esta simetria simplifica el proyecto: no hay transformaciones complejas en frontend, solo serializacion JSON directa. La logica de validacion fuerte se mantiene en backend y el frontend se encarga de experiencia de usuario, formularios y estado.

## 9. Pruebas frontend existentes

El repositorio incluye specs para:

- Creacion de la app.
- Dashboard con y sin tarifa.
- Alta fisica y simulada de dispositivos.
- Formulario dinamico de tarifas por peaje.
- Lectura de roles y username desde JWT.
- `TariffService` y conversion de 204 a `null`.

Estas pruebas cubren la parte mas critica de la UI: formularios, rutas HTTP esperadas y reglas de presentacion segun rol/tarifa.
