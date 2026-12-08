# Anexo B. Frontend Angular, RxJS y NgRx Signals

## B.1. Estructura general

El frontend esta implementado con Angular 21, componentes standalone, PrimeNG y NgRx Signals. La aplicacion se organiza en rutas protegidas por `authGuard`:

| Ruta | Componente | Funcion |
| --- | --- | --- |
| `/login` | `LoginComponent` | Inicio de sesion con email/contrasena. |
| `/register` | `RegisterComponent` | Alta de usuario. |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Recepcion del ticket OAuth2 y canje por JWT. |
| `/dashboard` | `DashboardComponent` | Panel principal de telemetria, grafica y costes. |
| `/devices` | `DevicesComponent` | Alta, edicion, simulacion y borrado de dispositivos. |
| `/tariffs` | `TariffComponent` | Catalogo de tarifas y contrato privado. |
| `/alerts` | `AlertsComponent` | Historial de alertas y descarte. |

El layout principal se carga en la ruta raiz y las rutas hijas quedan protegidas con `canActivate` y `canActivateChild`. Esta decision evita que un usuario con token caducado entre directamente escribiendo una URL interna.

## B.2. Servicios HTTP

### AuthService

Archivo: `frontend/src/app/services/auth.service.ts`

`AuthService` encapsula las llamadas a `/api/v1/auth`:

```ts
authentication(user: LoginUser): Observable<LoginUserJwt> {
  return this.http.post<LoginUserJwt>(`${this.baseUrl}/login`, user);
}
```

Tambien registra usuarios y canjea tickets OAuth2. No guarda estado por si mismo; delega la persistencia del token en el servicio de sesion/interceptor.

### TariffService

Archivo: `frontend/src/app/services/tariff.service.ts`

Separa dos superficies:

- Catalogo maestro: `/api/v1/tariffs`.
- Tarifa privada del usuario: `/api/v1/users/me/tariff`.

El metodo `getMyTariff` trata de forma explicita el `204 No Content` del backend:

```ts
map((res) => res.status === 204 || res.body === null ? null : res.body)
```

Esto evita que el componente tenga que interpretar una respuesta vacia como error. Es una decision practica porque un usuario sin tarifa configurada es un estado normal de la aplicacion.

### DeviceService

Archivo: `frontend/src/app/services/device.service.ts`

Expone un `httpResource<Device[]>` para `/api/v1/devices`. En la practica, la gestion mas completa de dispositivos se realiza desde `TelemetryStore` y `DevicesComponent`, pero este servicio deja preparado un recurso reactivo simple para lecturas directas.

### WebsocketService

Archivo: `frontend/src/app/services/websocket.service.ts`

Usa `RxStomp` para conectarse al endpoint `/ws-iot` con `ws://` o `wss://` segun el protocolo actual:

```ts
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

La suscripcion por dispositivo se hace en `/topic/readings/{macAddress}`. El servicio parsea `message.body` y lo devuelve como `ReadingResponse`.

## B.3. Estado reactivo con NgRx Signals

### TelemetryStore

Archivo: `frontend/src/app/store/telemetry.store.ts`

Estado:

```ts
const initialState: TelemetryState = {
  devices: [],
  selectedMac: null,
  historicalReadings: {},
  isLoadingDevices: false,
};
```

`historicalReadings` es un mapa por MAC:

```ts
historicalReadings: {
  [mac: string]: {
    timestamps: string[];
    powerW: number[];
  };
}
```

Esta estructura es importante porque el dashboard permite cambiar de dispositivo sin mezclar lecturas de distintas MAC. Antes de este enfoque seria facil que una lectura entrante de un dispositivo contaminase la grafica de otro.

Computed principal:

```ts
currentReadings: computed(() => {
  const mac = state.selectedMac();
  return mac
    ? (state.historicalReadings()[mac] ?? { timestamps: [], powerW: [] })
    : { timestamps: [], powerW: [] };
})
```

Metodos relevantes:

| Metodo | Tipo | Efecto |
| --- | --- | --- |
| `setSelectedMac` | Sincrono | Cambia la MAC activa y carga historico reciente. |
| `loadRecentReadings` | HTTP interno | Consulta `/api/v1/readings/device/{mac}/recent?seconds=120`. |
| `loadDevices` | `rxMethod<void>` | Carga `/api/v1/devices`, asigna primera MAC si no hay seleccion. |
| `claimDevice` | `rxMethod<ClaimDeviceRequest>` | Vincula dispositivo fisico por `/api/v1/devices/claim`. |
| `createSimulatedDevice` | `rxMethod<CreateSimulatedDeviceRequest>` | Crea simulador por `/api/v1/devices/simulated`. |
| `addDevice` | `rxMethod<{name, macAddress}>` | Usa el endpoint directo `/api/v1/devices`. |
| `updateDevice` | `rxMethod<Device>` | Actualiza dispositivo por `PUT /api/v1/devices/{id}`. |
| `deleteDevice` | `rxMethod<number>` | Borra dispositivo y reajusta la seleccion. |
| `connectTelemetry` | `rxMethod<string | null>` | Escucha WebSocket para la MAC seleccionada. |
| `reset` | Sincrono | Limpia el estado al cerrar sesion. |

Flujo reactivo de telemetria:

```mermaid
sequenceDiagram
    participant UI as DashboardComponent
    participant Store as TelemetryStore
    participant REST as API REST
    participant WS as WebSocket STOMP

    UI->>Store: setSelectedMac(mac)
    Store->>REST: GET /readings/device/{mac}/recent
    REST-->>Store: ultimas lecturas
    Store->>WS: watch /topic/readings/{mac}
    WS-->>Store: ReadingResponse
    Store-->>UI: currentReadings()
```

En `connectTelemetry` se aplican tres decisiones reactivas:

- `distinctUntilChanged()` evita reconectar si la MAC no cambia.
- `filter` descarta lecturas sin `powerW` para no romper la linea de la grafica.
- Otro `distinctUntilChanged` por `time` evita duplicados exactos si dos canales emiten en el mismo instante.

El store limita cada serie a 20 puntos, de forma que la grafica mantiene una ventana clara y no crece indefinidamente en memoria.

### TariffStore

Archivo: `frontend/src/app/store/tariff.store.ts`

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

- `hasMyTariff`: indica si el usuario tiene contrato asignado.
- `isCatalogEmpty`: permite adaptar la vista si no hay plantillas.

Metodos con `rxMethod`:

| Metodo | Funcion |
| --- | --- |
| `loadCatalog` | Carga catalogo maestro. |
| `loadMyTariff` | Carga tarifa privada y admite `null` como estado valido. |
| `saveMyTariff` | Crea, clona o actualiza tarifa privada. |
| `unlinkMyTariff` | Desvincula tarifa del usuario. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras cambios admin. |

La gestion de errores combina `tap({ error })` y `catchError(() => EMPTY)`. Asi se actualiza el mensaje visible y se corta el flujo RxJS sin lanzar errores sin tratar al componente.

## B.4. DashboardComponent

Archivo: `frontend/src/app/components/dashboard/dashboard.component.ts`

Responsabilidades:

- Cargar dispositivos y tarifa privada en el constructor.
- Conectar telemetria cuando cambia `selectedMac`.
- Mostrar grafica Chart.js con potencia activa.
- Calcular coste total y consumo fantasma si existe tarifa.
- Mostrar CTA si el usuario aun no ha configurado contrato.

El dashboard usa `effect` para reaccionar a cambios de estado:

```ts
effect(() => {
  const mac = this.store.selectedMac();
  if (mac) {
    this.store.loadRecentReadings(mac);
    this.store.connectTelemetry(mac);
    if (this.hasMyTariff()) {
      this.loadAnalyticsMetrics(mac);
    }
  }
});
```

La analitica se calcula para el dia actual, desde las 00:00 locales del navegador hasta `now`, enviando fechas ISO al backend:

```ts
const params = new HttpParams()
  .set("macAddress", macAddress)
  .set("start", startOfToday.toISOString())
  .set("end", now.toISOString());
```

Esta decision encaja con el backend, que recibe `Instant` y despues convierte a zona local de la tarifa para la ventana de consumo fantasma.

## B.5. DevicesComponent

Archivo: `frontend/src/app/components/devices/devices.component.ts`

Este componente concentra la gestion de dispositivos fisicos y simulados. El formulario principal tiene un selector `deviceKind`:

- `physical`: exige `macAddress` con regex de 12 caracteres hexadecimales.
- `simulated`: desactiva `macAddress` y exige `simulationProfile`.

El metodo `applyDeviceKindValidators` cambia validadores y habilitacion de controles. Se hace en el frontend para mejorar experiencia de usuario, pero el backend vuelve a validar nombre y perfil al crear simuladores.

Operaciones principales:

| Accion | Endpoint | Resultado UI |
| --- | --- | --- |
| Alta fisica | `POST /api/v1/devices/claim` | Mensaje de exito y recarga de dispositivos. |
| Alta simulada | `POST /api/v1/devices/simulated` | Crea simulador y avisa que ya genera lecturas. |
| Pack demo | `POST /api/v1/devices/simulated/demo-pack` | Crea perfiles faltantes o informa si ya existen. |
| Encender/apagar | `PUT /api/v1/devices/{id}` | Alterna `isOn`; si esta apagado, la simulacion guarda potencia 0. |
| Editar | `PUT /api/v1/devices/{id}` | Cambia nombre y, en simulados, perfil. |
| Borrar | `DELETE /api/v1/devices/{id}` | Elimina dispositivo y recarga listado. |

## B.6. TariffComponent

Archivo: `frontend/src/app/components/tariff/tariff.component.ts`

El componente implementa dos modos:

1. **Catalogo maestro**, visible para administradores.
2. **Tarifa privada**, disponible para cualquier usuario autenticado.

La forma de los formularios refleja la normativa:

```ts
const ENERGY_PERIODS = {
  "2.0TD": ["P1", "P2", "P3"],
  "3.0TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.1TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.2TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
};
```

`ascendingPowerValidator` exige que las potencias contratadas de tarifas multiperiodo no bajen segun avanza el periodo. La misma regla se valida tambien en backend con `TariffService`, por lo que Angular no es la unica barrera.

Cuando se edita la tarifa privada del usuario, el componente deshabilita campos estructurales (`name`, `market`, `accessTariffCode`, `geographicZone`, `energyCompany`) y deja editar precios y potencias. El motivo es proteger la coherencia del contrato asignado desde plantilla, sin impedir ajustar importes.

## B.7. AlertsComponent

Archivo: `frontend/src/app/components/alerts/alerts.component.ts`

El componente carga `/api/v1/alerts` al construirse y muestra una tabla. La accion de descarte llama a `DELETE /api/v1/alerts/{id}` y recarga el listado. El backend comprueba la propiedad mediante `deleteByIdAndUserUsername`, asi que aunque se manipule el id desde el cliente no se puede borrar una alerta de otro usuario.

## B.8. Interfaces TypeScript y simetria con DTOs Java

El frontend mantiene interfaces equivalentes a los records Java:

| TypeScript | Java | Uso |
| --- | --- | --- |
| `Device` | `DeviceDto` | Listado, alta, edicion y seleccion de dispositivos. |
| `CreateSimulatedDeviceRequest` | `CreateSimulatedDeviceRequest` | Alta simulada. |
| `TariffRequest`/`TariffResponse` | `TariffDto` | Catalogo y tarifa privada. |
| `UserTariffRequest` | `UserTariffRequest` | Clonado/asignacion de contrato. |
| `ReadingResponse` | `ReadingResponse` | Historico y WebSocket. |
| `Alert` | `AlertDto` | Tabla de alertas. |

Esta simetria reduce transformaciones manuales y hace que los cambios de DTO sean faciles de localizar. El coste es que cualquier cambio en records Java debe reflejarse en interfaces TypeScript y tests de componentes.
