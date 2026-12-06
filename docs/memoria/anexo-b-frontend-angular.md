# Anexo B - Frontend Angular, RxJS y NgRx Signals

## 1. Alcance del anexo

Este anexo describe la implementacion frontend de Wattimizer ubicada en `frontend/src/app`. La aplicacion esta construida con Angular 21, componentes standalone, rutas perezosas, servicios HTTP, WebSocket STOMP y stores con NgRx Signals.

---

## 2. Arquitectura general del frontend

```mermaid
flowchart TD
    Routes[app.routes.ts] --> Layout[MainLayoutComponent]
    Routes --> Login[LoginComponent]
    Routes --> Register[RegisterComponent]
    Routes --> OAuth[OAuthCallbackComponent]
    Layout --> Dashboard[DashboardComponent]
    Layout --> Devices[DevicesComponent]
    Layout --> Tariff[TariffComponent]
    Layout --> Alerts[AlertsComponent]

    Dashboard --> TelemetryStore[TelemetryStore]
    Devices --> TelemetryStore
    Dashboard --> TariffStore[TariffStore]
    Tariff --> TariffStore
    TelemetryStore --> WebsocketService[WebsocketService]
    TelemetryStore --> API[/REST API/]
    TariffStore --> TariffService[TariffService]
    TariffService --> API
```

La aplicacion separa tres tipos de estado:

1. **Estado de sesion:** token JWT y roles en `SessionStorageService`.
2. **Estado compartido:** dispositivos, lecturas y tarifas en stores de NgRx Signals.
3. **Estado local de UI:** loading, mensajes temporales, dialogos y formularios dentro de cada componente.

Esta separacion evita que un componente tenga que conocer toda la aplicacion y facilita reiniciar el estado al cerrar sesion.

---

## 3. Configuracion de aplicacion

### 3.1. `app.config.ts`

El arranque configura:

- `provideRouter(routes)` para rutas standalone.
- `provideHttpClient(withInterceptors([httpInterceptor]))` para inyectar JWT.
- `provideAnimationsAsync()` para PrimeNG.
- `providePrimeNG()` con preset Aura adaptado a modo oscuro.

El preset `WattimizerPreset` cambia tokens de `p-message` y `p-toast` en modo oscuro. La razon es practica: los colores por defecto de Aura usan transparencias muy bajas y los mensajes quedaban casi invisibles sobre el fondo oscuro de la aplicacion.

### 3.2. `app.routes.ts`

| Ruta | Componente cargado | Proteccion |
|---|---|---|
| `/login` | `LoginComponent` | Publica |
| `/register` | `RegisterComponent` | Publica |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publica |
| `/dashboard` | `DashboardComponent` | `authGuard` |
| `/devices` | `DevicesComponent` | `authGuard` |
| `/tariffs` | `TariffComponent` | `authGuard` |
| `/alerts` | `AlertsComponent` | `authGuard` |

El layout privado aplica `canActivate` y `canActivateChild`. Asi se valida tanto la entrada inicial al area privada como las navegaciones internas si el token caduca.

---

## 4. Seguridad en cliente

### 4.1. `SessionStorageService`

Este servicio guarda el JWT bajo la clave `auth_token` en `sessionStorage`.

Funciones principales:

| Metodo | Uso |
|---|---|
| `saveToken(token)` | Reemplaza el token actual por el recibido tras login. |
| `getToken()` | Recupera el JWT para el interceptor. |
| `logout()` | Borra solo `auth_token`, sin limpiar todo el storage del navegador. |
| `isLoggedIn()` | Decodifica `exp` con `jwt-decode` y valida caducidad. |
| `getAuthorities()` | Lee el claim `authorities`, serializado como CSV por el backend. |
| `hasRole(role)` | Permite adaptar la UI segun `ROLE_ADMIN` o `ROLE_USER`. |
| `getUsername()` | Muestra el email en el layout. |

### 4.2. `http.interceptor.ts`

El interceptor:

1. Anade siempre `X-Requested-With: XMLHttpRequest`.
2. Detecta rutas publicas de autenticacion:
   - `/api/v1/auth/login`
   - `/api/v1/auth/register`
   - `/api/v1/auth/oauth/exchange`
3. Para el resto de rutas `/api/v1`, lee el token en el momento de la peticion y anade `Authorization: Bearer ...`.
4. Si el backend responde `401`, borra la sesion y redirige a `/login`.

Leer el token dentro del interceptor y no al construirlo evita usar un token antiguo si el usuario ha iniciado sesion despues de cargar la aplicacion.

### 4.3. `auth.guard.ts`

El guardia es deliberadamente simple: si `SessionStorageService.isLoggedIn()` devuelve `true`, deja pasar; si no, devuelve un `UrlTree` a `/login`.

---

## 5. Servicios Angular

### 5.1. `AuthService`

Ruta base: `/api/v1/auth`

| Metodo | Endpoint | Devuelve | Uso |
|---|---|---|---|
| `authentication(user)` | `POST /login` | `Observable<LoginUserJwt>` | Login clasico. |
| `register(user)` | `POST /register` | `Observable<void>` | Registro normal. |
| `exchangeOAuthTicket(ticket)` | `POST /oauth/exchange` | `Observable<LoginUserJwt>` | Canje OAuth2. |

### 5.2. `DeviceService`

Define `devicesResource` con `httpResource<Device[]>("/api/v1/devices")`. En el codigo actual, el store y los componentes usan sobre todo `HttpClient` directo, pero este recurso deja preparada una forma declarativa de consultar dispositivos.

### 5.3. `TariffService`

Rutas:

- Catalogo maestro: `/api/v1/tariffs`
- Tarifa privada: `/api/v1/users/me/tariff`

| Metodo | Endpoint | Detalle |
|---|---|---|
| `getCatalog()` | `GET /api/v1/tariffs` | Lista plantillas globales. |
| `getById(id)` | `GET /api/v1/tariffs/{id}` | Lee una tarifa concreta. |
| `createCatalogTariff(payload)` | `POST /api/v1/tariffs` | Alta admin. |
| `updateCatalogTariff(id,payload)` | `POST /api/v1/tariffs/{id}` | Actualizacion admin; el backend no usa `PUT`. |
| `deleteCatalogTariff(id)` | `DELETE /api/v1/tariffs/{id}` | Borrado admin. |
| `getMyTariff()` | `GET /api/v1/users/me/tariff` | Mapea `204 No Content` a `null`. |
| `saveMyTariff(payload)` | `POST /api/v1/users/me/tariff` | Asigna o actualiza tarifa privada. |
| `unlinkMyTariff()` | `DELETE /api/v1/users/me/tariff` | Desvincula tarifa privada. |

El metodo `getMyTariff()` usa `observe: "response"` para distinguir una tarifa real de un `204` sin cuerpo. Esta decision evita que el componente trate la ausencia de tarifa como un error.

### 5.4. `WebsocketService`

Usa `RxStomp` con:

- `brokerURL`: `ws://host/ws-iot` o `wss://host/ws-iot` segun protocolo actual.
- `heartbeatOutgoing`: 20000 ms.
- `reconnectDelay`: 5000 ms.

El metodo principal es:

```ts
watchReadings(macAddress: string): Observable<ReadingResponse>
```

Se suscribe a `/topic/readings/{macAddress}` y transforma `message.body` desde JSON a `ReadingResponse`.

---

## 6. Store de telemetria

Archivo: `store/telemetry.store.ts`

### 6.1. Estado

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

El historico se guarda por MAC. Asi el usuario puede cambiar de dispositivo sin mezclar lecturas de distintos medidores.

### 6.2. Selectores computados

`currentReadings` devuelve el historico del dispositivo seleccionado. Si no hay MAC, devuelve arrays vacios:

```ts
currentReadings: computed(() => {
  const mac = state.selectedMac();
  return mac
    ? (state.historicalReadings()[mac] ?? { timestamps: [], powerW: [] })
    : { timestamps: [], powerW: [] };
})
```

### 6.3. Metodos principales

| Metodo | Tipo | Funcion |
|---|---|---|
| `setSelectedMac(mac)` | Sincrono | Cambia dispositivo activo y precarga lecturas recientes. |
| `loadRecentReadings(mac)` | HTTP directo | Pide `/api/v1/readings/device/{mac}/recent?seconds=120`. |
| `loadDevices` | `rxMethod<void>` | Consulta dispositivos y selecciona la primera MAC si no habia una activa. |
| `claimDevice` | `rxMethod<ClaimDeviceRequest>` | Vincula dispositivo fisico. |
| `createSimulatedDevice` | `rxMethod<CreateSimulatedDeviceRequest>` | Crea simulador. |
| `addDevice` | `rxMethod<{name, macAddress}>` | Alta directa via `POST /api/v1/devices`. |
| `updateDevice` | `rxMethod<Device>` | Actualiza nombre, estado o perfil. |
| `deleteDevice` | `rxMethod<number>` | Borra dispositivo y reajusta la seleccion. |
| `connectTelemetry` | `rxMethod<string | null>` | Cambia la suscripcion STOMP segun MAC activa. |
| `reset()` | Sincrono | Vacia estado al cerrar sesion. |

### 6.4. Uso de RxJS

`connectTelemetry` combina varias decisiones reactivas:

- `distinctUntilChanged()` evita reconectar si la MAC no cambia.
- `switchMap()` cancela la suscripcion anterior cuando el usuario cambia de dispositivo.
- `filter()` descarta lecturas sin `powerW`.
- `distinctUntilChanged((prev, curr) => prev.time === curr.time)` deduplica por timestamp.
- `tap()` aplica `patchState` manteniendo solo las ultimas 20 muestras.

Este flujo es importante porque el backend puede emitir datos desde ramas distintas de telemetria y la grafica no debe duplicar puntos identicos.

---

## 7. Store de tarifas

Archivo: `store/tariff.store.ts`

### 7.1. Estado

```ts
interface TariffState {
  catalog: TariffResponse[];
  myTariff: TariffResponse | null;
  isLoadingCatalog: boolean;
  isLoadingMyTariff: boolean;
  errorMessage: string | null;
}
```

### 7.2. Selectores

| Selector | Uso |
|---|---|
| `hasMyTariff` | Activa o bloquea metricas economicas del dashboard. |
| `isCatalogEmpty` | Muestra estado vacio en pantalla de tarifas. |

### 7.3. Metodos reactivos

| Metodo | Funcion |
|---|---|
| `loadCatalog` | Carga plantillas del catalogo. |
| `loadMyTariff` | Carga tarifa privada o `null`. |
| `saveMyTariff` | Asigna una plantilla o guarda contrato privado. |
| `unlinkMyTariff` | Elimina asociacion de tarifa. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras mutacion admin. |
| `reset` | Limpia estado al cerrar sesion. |

Se usa `catchError(() => EMPTY)` para cerrar flujos HTTP fallidos despues de dejar el mensaje de error en el store. Asi se evita propagar errores sin manejar al componente.

---

## 8. Componentes principales

### 8.1. `LoginComponent`

Responsabilidades:

- Formulario reactivo con email obligatorio y password minimo de 4 caracteres.
- Login clasico mediante `AuthService.authentication`.
- Guardado del JWT con `SessionStorageService.saveToken`.
- Redireccion a `/dashboard`.
- Inicio OAuth2 por redireccion a `/oauth2/authorization/google` o `/oauth2/authorization/github`.

### 8.2. `RegisterComponent`

Responsabilidades:

- Formulario reactivo con email, password y confirmacion.
- Validador de grupo `passwordMatchValidator`.
- Envio a `AuthService.register`.
- Redireccion a `/login` tras registro correcto.

La validacion de igualdad de passwords se implementa en el `FormGroup`, no en un control individual, porque necesita comparar dos campos a la vez.

### 8.3. `OAuthCallbackComponent`

Responsabilidades:

- Lee `ticket` de la URL.
- Si no existe, muestra error.
- Si existe, llama a `AuthService.exchangeOAuthTicket`.
- Guarda el JWT y redirige al dashboard.

Este componente es el punto final del flujo OAuth2 seguro basado en ticket temporal.

### 8.4. `MainLayoutComponent`

Responsabilidades:

- Renderizar navegacion privada y `RouterOutlet`.
- Mostrar usuario desde el JWT.
- Cerrar sesion limpiando token, `TelemetryStore` y `TariffStore`.
- Desconectar telemetria llamando `connectTelemetry(null)` antes de purgar el contexto.

La limpieza de stores evita que un usuario vea datos cacheados de otro si se reutiliza el mismo navegador.

### 8.5. `DashboardComponent`

Responsabilidades:

- Cargar dispositivos y tarifa activa al montar.
- Suscribirse a telemetria del dispositivo seleccionado.
- Preparar datos de Chart.js con `computed`.
- Consultar:
  - `/api/v1/analytics/cost`
  - `/api/v1/analytics/ghost-consumption`
- Mostrar banner si no hay tarifa activa.

El dashboard usa tres efectos:

1. Autodescartar errores de analitica.
2. Reaccionar al cambio de MAC para cargar historico, conectar WebSocket y recalcular.
3. Reaccionar al cambio de tarifa para desbloquear o resetear metricas.

### 8.6. `DevicesComponent`

Responsabilidades:

- Formulario de alta fisica o simulada.
- Validacion de MAC fisica con regex `^[0-9A-Fa-f]{12}$`.
- Cambio dinamico de validadores segun `deviceKind`.
- Creacion de pack demo con `POST /api/v1/devices/simulated/demo-pack`.
- Tabla de dispositivos, detalles, edicion, encendido/apagado y borrado.

La funcion `applyDeviceKindValidators` es clave: cuando el usuario elige simulador, se deshabilita la MAC porque el backend genera una MAC sintetica; cuando elige fisico, se exige la MAC real.

### 8.7. `TariffComponent`

Responsabilidades:

- Mostrar catalogo para admin y usuarios.
- Crear/editar/borrar plantillas si `isAdmin()`.
- Asignar plantilla como tarifa privada.
- Editar precios y potencias de la tarifa activa.
- Reconstruir arrays del formulario segun peaje.

Periodos configurados:

| Peaje | Energia | Potencia |
|---|---|---|
| `2.0TD` | `P1`, `P2`, `P3` | `P1`, `P2` |
| `3.0TD` | `P1` a `P6` | `P1` a `P6` |
| `6.1TD` | `P1` a `P6` | `P1` a `P6` |
| `6.2TD` | `P1` a `P6` | `P1` a `P6` |

El validador `ascendingPowerValidator` comprueba el orden ascendente de potencias, coherente con la validacion del backend.

### 8.8. `AlertsComponent`

Responsabilidades:

- Cargar alertas del usuario desde `/api/v1/alerts`.
- Mostrar historial de mensajes de maximetro.
- Descartar alerta con `DELETE /api/v1/alerts/{id}`.
- Mostrar mensajes temporales de exito o error.

---

## 9. Interfaces TypeScript y equivalencia con DTOs Java

| Interface TypeScript | DTO Java equivalente | Uso |
|---|---|---|
| `Device` | `DeviceDto` | Dispositivos fisicos y simulados. |
| `ClaimDeviceRequest` | Uso parcial de `DeviceDto` | Vinculacion por nombre y MAC. |
| `CreateSimulatedDeviceRequest` | `CreateSimulatedDeviceRequest` | Alta simulada. |
| `ReadingResponse` | `ReadingResponse` | Lecturas para grafica. |
| `TariffRequest` / `TariffResponse` | `TariffDto` | Catalogo y tarifa privada. |
| `UserTariffRequest` | `UserTariffRequest` | Asignacion o edicion de contrato. |
| `Alert` | `AlertDto` | Tabla de alertas. |
| `EnergyCostResponse` | `Map<String,Object>` de `/analytics/cost` | Widget de coste diario. |
| `GhostCostResponse` | `Map<String,Object>` de `/analytics/ghost-consumption` | Widget de consumo fantasma. |

---

## 10. Pruebas frontend existentes

| Fichero | Cobertura principal |
|---|---|
| `devices.component.spec.ts` | Valida alta fisica/simulada, requisitos de MAC y perfil, y endpoints llamados. |
| `dashboard.component.spec.ts` | Comprueba integracion con `TariffStore`, placeholders y banner sin tarifa. |
| `tariff.component.spec.ts` | Comprueba periodos por peaje y rol admin/user. |
| `tariff.service.spec.ts` | Cubre llamadas del servicio de tarifas. |
| `session-storage.service.spec.ts` | Cubre persistencia y lectura del JWT. |
| `app.spec.ts` | Prueba base de la aplicacion. |

---

## 11. Flujo completo de datos en la UI

```mermaid
sequenceDiagram
    participant U as Usuario
    participant D as DashboardComponent
    participant S as TelemetryStore
    participant API as Spring REST
    participant WS as STOMP WebSocket

    U->>D: Abre /dashboard
    D->>S: loadDevices()
    S->>API: GET /api/v1/devices
    API-->>S: Device[]
    S-->>D: selectedMac + devices
    D->>S: loadRecentReadings(mac)
    S->>API: GET /api/v1/readings/device/{mac}/recent
    API-->>S: ReadingResponse[]
    D->>S: connectTelemetry(mac)
    S->>WS: watch /topic/readings/{mac}
    WS-->>S: ReadingResponse en tiempo real
    S-->>D: currentReadings()
    D-->>U: Grafica actualizada
```

Este flujo explica la decision de mezclar REST y WebSocket: REST carga el estado inicial y WebSocket mantiene viva la grafica sin refrescar toda la pagina.
