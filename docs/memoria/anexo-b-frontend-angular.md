# Anexo B - Frontend Angular, RxJS y NgRx Signals

## 1. Vision general

El frontend de Wattimizer esta construido con Angular 21, componentes standalone y rutas lazy. La aplicacion no concentra toda la logica en los componentes: el estado compartido vive en dos stores de NgRx Signals:

- `TelemetryStore`: dispositivos, MAC seleccionada e historico de lecturas.
- `TariffStore`: catalogo de tarifas, tarifa privada del usuario y estados de carga/error.

Los servicios (`AuthService`, `TariffService`, `WebsocketService`, `DeviceService`) encapsulan comunicacion externa. Los componentes se centran en formularios, presentacion, mensajes de usuario y coordinacion de pantalla.

## 2. Rutas y proteccion de navegacion

`app.routes.ts` define rutas publicas y privadas:

| Ruta | Componente | Acceso |
| --- | --- | --- |
| `/login` | `LoginComponent` | Publico |
| `/register` | `RegisterComponent` | Publico |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publico |
| `/dashboard` | `DashboardComponent` | Privado |
| `/devices` | `DevicesComponent` | Privado |
| `/tariffs` | `TariffComponent` | Privado |
| `/alerts` | `AlertsComponent` | Privado |

El bloque privado carga `MainLayoutComponent` y aplica `authGuard` tanto con `canActivate` como con `canActivateChild`. Esta doble proteccion cubre la entrada inicial al layout y las navegaciones internas.

```typescript
export const authGuard: CanActivateFn = () => {
  const router = inject(Router);
  const sessionStorageService = inject(SessionStorageService);

  const isLogged = sessionStorageService.isLoggedIn();
  return isLogged ? true : router.createUrlTree(["/login"]);
};
```

La decision es sencilla: si no hay sesion valida, no se monta la parte privada y se redirige al login.

## 3. Interceptor HTTP

`http.interceptor.ts` anade dos cosas a las peticiones:

1. Cabecera `X-Requested-With: XMLHttpRequest`.
2. Cabecera `Authorization: Bearer <token>` para rutas `/api/v1` que no sean publicas de autenticacion.

Tambien captura `401`. Cuando el backend responde no autorizado, se borra la sesion y se fuerza navegacion a `/login`.

La lectura del token se hace dentro del interceptor en tiempo de peticion, no una sola vez al inicializar la aplicacion. Esto evita usar un JWT antiguo si el usuario ha iniciado sesion despues de que Angular ya estuviera cargado.

## 4. Servicios Angular

### 4.1. AuthService

`AuthService` encapsula `/api/v1/auth`:

| Metodo | Endpoint | Devuelve |
| --- | --- | --- |
| `authentication(user)` | `POST /api/v1/auth/login` | `Observable<LoginUserJwt>` |
| `register(user)` | `POST /api/v1/auth/register` | `Observable<void>` |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | `Observable<LoginUserJwt>` |

El servicio no guarda el token. Esa responsabilidad queda en `SessionStorageService`, que se usa desde `LoginComponent` y `OAuthCallbackComponent`.

### 4.2. TariffService

`TariffService` separa catalogo maestro y tarifa privada:

```typescript
private readonly catalogUrl = "/api/v1/tariffs";
private readonly myTariffUrl = "/api/v1/users/me/tariff";
```

Metodos principales:

- `getCatalog()`: lee plantillas del catalogo.
- `getById(id)`: recupera una tarifa por id.
- `createCatalogTariff(payload)`: crea plantilla, solo usable por admin.
- `updateCatalogTariff(id, payload)`: actualiza con `POST /api/v1/tariffs/{id}` porque asi esta expuesto el backend.
- `deleteCatalogTariff(id)`: elimina plantilla.
- `getMyTariff()`: lee tarifa privada y convierte `204 No Content` en `null`.
- `saveMyTariff(payload)`: asigna o actualiza tarifa privada.
- `unlinkMyTariff()`: desvincula tarifa del usuario.

La conversion de `204` a `null` es importante para el dashboard: no se trata como error, sino como estado valido "sin tarifa configurada".

### 4.3. WebsocketService

`WebsocketService` usa `RxStomp` y construye la URL segun protocolo actual:

```typescript
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

La suscripcion principal es:

```typescript
watchReadings(macAddress: string): Observable<ReadingResponse> {
  const destination = `/topic/readings/${macAddress}`;
  return this.rxStomp
    .watch(destination)
    .pipe(map((message) => JSON.parse(message.body) as ReadingResponse));
}
```

El frontend no abre una conexion por endpoint REST, sino una conexion STOMP que escucha topicos publicados por el backend.

### 4.4. DeviceService

`DeviceService` contiene un `httpResource<Device[]>` apuntando a `/api/v1/devices`. En la practica, gran parte de la logica de dispositivos esta en `TelemetryStore` y `DevicesComponent`, por lo que este servicio queda como recurso ligero para lectura declarativa.

## 5. TelemetryStore

`TelemetryStore` es el centro del estado energetico.

### 5.1. Estado

```typescript
const initialState: TelemetryState = {
  devices: [],
  selectedMac: null,
  historicalReadings: {},
  isLoadingDevices: false,
};
```

`historicalReadings` es un diccionario por MAC:

```typescript
{
  [mac: string]: {
    timestamps: string[];
    powerW: number[];
  }
}
```

La razon de guardar el historico por MAC es que el usuario puede cambiar de dispositivo sin mezclar lecturas de equipos distintos.

### 5.2. Selectores calculados

```typescript
currentReadings: computed(() => {
  const mac = state.selectedMac();
  return mac
    ? (state.historicalReadings()[mac] ?? { timestamps: [], powerW: [] })
    : { timestamps: [], powerW: [] };
})
```

`currentReadings` simplifica los componentes: el dashboard no necesita saber como esta organizado el diccionario interno.

### 5.3. Carga inicial de dispositivos

`loadDevices` usa `rxMethod<void>`:

1. Activa `isLoadingDevices`.
2. Llama a `GET /api/v1/devices`.
3. Guarda la lista.
4. Si no habia MAC seleccionada, selecciona la primera.
5. Desactiva el loading.

```mermaid
sequenceDiagram
    participant Dashboard
    participant Store as TelemetryStore
    participant API as GET /api/v1/devices

    Dashboard->>Store: loadDevices()
    Store->>Store: isLoadingDevices = true
    Store->>API: HTTP GET
    API-->>Store: Device[]
    Store->>Store: devices + selectedMac
```

### 5.4. Historico reciente

`loadRecentReadings(mac)` llama a:

```text
GET /api/v1/readings/device/{mac}/recent?seconds=120
```

Luego limita la serie a 20 puntos. Esta decision mantiene la grafica legible y evita que Chart.js repinte un historico demasiado grande en cada actualizacion.

### 5.5. Dispositivos fisicos y simulados

El store ofrece metodos reactivos:

| Metodo | Endpoint | Efecto en estado |
| --- | --- | --- |
| `claimDevice` | `POST /api/v1/devices/claim` | Anade dispositivo reclamado. |
| `createSimulatedDevice` | `POST /api/v1/devices/simulated` | Anade simulador creado. |
| `addDevice` | `POST /api/v1/devices` | Anade dispositivo creado directamente. |
| `updateDevice` | `PUT /api/v1/devices/{id}` | Sustituye el dispositivo actualizado. |
| `deleteDevice` | `DELETE /api/v1/devices/{id}` | Elimina de la lista y reajusta `selectedMac`. |

En `deleteDevice`, si el dispositivo borrado era el seleccionado, se escoge la primera MAC restante o `null`. Esto evita que el dashboard se quede apuntando a un dispositivo inexistente.

### 5.6. Conexion en tiempo real

`connectTelemetry` usa `rxMethod<string | null>` y RxJS:

- `distinctUntilChanged()` evita reconectar si la MAC no cambia.
- `switchMap()` cancela la suscripcion anterior cuando se selecciona otro dispositivo.
- Si la MAC es `null`, devuelve `of(null)` para apagar el flujo.
- `filter()` descarta lecturas sin `powerW`.
- `distinctUntilChanged((prev, curr) => prev.time === curr.time)` deduplica por timestamp.
- `tap()` anade el punto a `historicalReadings`.

El limite de 20 puntos se aplica tanto a `timestamps` como a `powerW`.

```mermaid
flowchart LR
    MAC[selectedMac] --> Rx[connectTelemetry]
    Rx --> WS[WebsocketService.watchReadings]
    WS --> Clean[filter + distinctUntilChanged]
    Clean --> Store[patchState historicalReadings]
    Store --> Chart[Dashboard Chart.js]
```

## 6. TariffStore

### 6.1. Estado

```typescript
interface TariffState {
  catalog: TariffResponse[];
  myTariff: TariffResponse | null;
  isLoadingCatalog: boolean;
  isLoadingMyTariff: boolean;
  errorMessage: string | null;
}
```

Selectores:

- `hasMyTariff`: `true` si el usuario tiene contrato activo.
- `isCatalogEmpty`: `true` si no hay plantillas cargadas.

### 6.2. Metodos reactivos

| Metodo | Uso |
| --- | --- |
| `loadCatalog` | Carga plantillas globales. |
| `loadMyTariff` | Carga tarifa privada del usuario. |
| `saveMyTariff` | Guarda contrato privado. |
| `unlinkMyTariff` | Desvincula contrato privado. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras cambios admin. |
| `reset` | Limpia el store al cerrar sesion. |

Los metodos usan `catchError(() => EMPTY)`. Esto evita que el stream se cierre de forma definitiva despues de un error HTTP. El error se guarda en `errorMessage` para que el componente lo muestre.

### 6.3. Helpers sincronicos

`setCatalogTariff`, `addToCatalog`, `removeFromCatalog` y `patchMyTariff` actualizan el estado local sin repetir necesariamente una llamada HTTP. Se usan tras respuestas exitosas de formularios.

## 7. Componentes principales

### 7.1. LoginComponent

Responsabilidades:

- Formulario reactivo con `username` email y `password`.
- Llamada a `AuthService.authentication`.
- Guardado del JWT con `SessionStorageService.saveToken`.
- Navegacion a `/dashboard`.
- Mensaje de error temporal con `signal` y `effect`.

### 7.2. RegisterComponent

Responsabilidades:

- Formulario reactivo con email, password y confirmacion.
- Validador de grupo `passwordMatchValidator`.
- Llamada a `AuthService.register`.
- Navegacion a `/login` tras registro correcto.

El validador de grupo se usa porque la coincidencia depende de dos controles, no de uno solo.

### 7.3. OAuthCallbackComponent

Lee `ticket` de la query string. Si existe, llama a `AuthService.exchangeOAuthTicket`. Si el ticket falta, caduca o ya se uso, muestra error y permite volver al login.

### 7.4. MainLayoutComponent

Envuelve la zona privada. En `logout()`:

1. Llama a `telemetryStore.connectTelemetry(null)` para cerrar el flujo activo.
2. Resetea `TelemetryStore` y `TariffStore`.
3. Borra el JWT.
4. Redirige a `/login` con `replaceUrl`.

La limpieza de stores evita que otro usuario vea datos cacheados del anterior en el mismo navegador.

### 7.5. DashboardComponent

El dashboard combina telemetria, tarifa y analitica.

Datos calculados:

- `devices`: sale de `TelemetryStore`.
- `powerW` y `timestamps`: salen de `currentReadings`.
- `formattedTime`: convierte timestamps a hora `es-ES`.
- `chartData`: construye dataset de Chart.js.
- `hasMyTariff`: sale de `TariffStore`.

En el constructor:

- Carga dispositivos.
- Carga tarifa privada.
- Con un `effect`, cuando hay MAC seleccionada, carga historico reciente, conecta WebSocket y calcula analiticas si hay tarifa.
- Con otro `effect`, si cambia la existencia de tarifa, activa o limpia metricas.

La analitica diaria usa el inicio del dia local y `now`:

```typescript
const params = new HttpParams()
  .set("macAddress", macAddress)
  .set("start", startOfToday.toISOString())
  .set("end", now.toISOString());
```

Despues llama a:

- `/api/v1/analytics/cost`
- `/api/v1/analytics/ghost-consumption`

### 7.6. DevicesComponent

Gestiona dispositivos fisicos y simulados.

Formulario de creacion:

- `deviceKind`: `physical` o `simulated`.
- `name`: obligatorio y minimo 3 caracteres.
- `macAddress`: obligatorio solo si es fisico.
- `simulationProfile`: obligatorio solo si es simulado.

`applyDeviceKindValidators` cambia validaciones segun tipo. Para simuladores deshabilita MAC porque el backend genera una MAC unica `SIM...`. Para fisicos deshabilita perfil porque no participa en el hardware real.

Acciones:

| Accion | Endpoint |
| --- | --- |
| Crear fisico | `POST /api/v1/devices/claim` |
| Crear simulado | `POST /api/v1/devices/simulated` |
| Crear pack demo | `POST /api/v1/devices/simulated/demo-pack` |
| Eliminar | `DELETE /api/v1/devices/{id}` |
| Encender/apagar | `PUT /api/v1/devices/{id}` |
| Editar nombre/perfil | `PUT /api/v1/devices/{id}` |

### 7.7. TariffComponent

`TariffComponent` es el componente mas complejo del frontend. Usa formularios reactivos tipados para construir `TariffRequest`.

Define los periodos esperados por peaje:

```typescript
const ENERGY_PERIODS = {
  "2.0TD": ["P1", "P2", "P3"],
  "3.0TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.1TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.2TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
};
```

Para potencias contratadas, `ascendingPowerValidator` impide que una potencia posterior sea inferior a la anterior. Esto refleja la regla aplicada tambien por el backend.

El formulario ofrece peajes y zonas que el modelo admite, pero la analitica depende de que existan slots en `tariff_calendar_slots`. Con los datos semilla actuales, la cobertura de calendario esta centrada en `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`; otras combinaciones pueden guardarse si superan validacion, pero no tendran calculo completo hasta cargar su calendario regulatorio.

Decisiones importantes:

- Al cambiar `accessTariffCode`, se reconstruyen los `FormArray` de periodos.
- Al cargar una tarifa existente, se usa `{ emitEvent: false }` para que el cambio de `accessTariffCode` no borre los valores reales.
- Al editar tarifa privada, se bloquean campos estructurales: nombre, mercado, peaje, zona y comercializadora. El usuario modifica precios y potencias.
- El admin puede crear, editar y borrar plantillas de catalogo.

### 7.8. AlertsComponent

Carga alertas con `GET /api/v1/alerts` y descarta una incidencia con `DELETE /api/v1/alerts/{id}`. Usa signals locales para lista, loading y mensajes temporales.

## 8. Interfaces TypeScript y simetria con backend

El frontend mantiene interfaces equivalentes a los records Java:

| Interface TS | DTO Java |
| --- | --- |
| `Device` | `DeviceDto` |
| `ClaimDeviceRequest` | Uso parcial de `DeviceDto` en `/claim` |
| `CreateSimulatedDeviceRequest` | `CreateSimulatedDeviceRequest` |
| `TariffRequest` / `TariffResponse` | `TariffDto` |
| `PeriodRequest` | `PeriodDto` |
| `TariffContractedPowerRequest` | `TariffContractedPowerDto` |
| `UserTariffRequest` | `UserTariffRequest` |
| `ReadingResponse` | `ReadingResponse` |
| `Alert` | `AlertDto` |

Mantener la simetria reduce errores de integracion: si cambia un record en Java, se sabe que hay que revisar su interface equivalente en Angular.

## 9. Flujo completo del dashboard

```mermaid
sequenceDiagram
    participant User as Usuario
    participant Dashboard
    participant TStore as TelemetryStore
    participant Tariff as TariffStore
    participant API as API REST
    participant WS as WebSocket STOMP

    User->>Dashboard: Entra en /dashboard
    Dashboard->>TStore: loadDevices()
    Dashboard->>Tariff: loadMyTariff()
    TStore->>API: GET /api/v1/devices
    API-->>TStore: Device[]
    TStore->>TStore: selectedMac = primera MAC
    Dashboard->>TStore: loadRecentReadings(selectedMac)
    TStore->>API: GET /api/v1/readings/device/{mac}/recent
    API-->>TStore: ReadingResponse[]
    Dashboard->>TStore: connectTelemetry(selectedMac)
    TStore->>WS: /topic/readings/{mac}
    WS-->>TStore: ReadingResponse
    TStore-->>Dashboard: chartData reactivo
    Dashboard->>API: GET /api/v1/analytics/cost
    Dashboard->>API: GET /api/v1/analytics/ghost-consumption
```

## 10. Valoracion tecnica

La decision mas importante del frontend es combinar signals para estado local y NgRx Signals para estado compartido. Esto encaja bien con Angular moderno: los componentes leen valores como funciones (`store.devices()`, `hasMyTariff()`) y los cambios se propagan sin usar un `Subject` manual por cada pantalla.

RxJS queda reservado para lo que realmente es asincrono: HTTP, WebSocket y flujos derivados. Esta separacion hace que el codigo sea mas facil de seguir: signals describen estado actual; RxJS describe eventos que llegan con el tiempo.
