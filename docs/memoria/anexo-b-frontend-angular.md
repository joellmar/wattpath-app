# Anexo B - Frontend Angular, RxJS y NgRx Signals

## 1. Vision general

El frontend esta en `frontend/` y se ha construido como una SPA Angular 21 con componentes standalone. No hay un `AppModule` tradicional; el arranque se hace en `main.ts` y la configuracion global en `app.config.ts`.

La aplicacion usa tres ideas principales:

1. **Rutas lazy-loaded**, para cargar cada pantalla cuando se necesita.
2. **Signals de Angular**, para estado local de componentes y calculos derivados.
3. **NgRx Signals Store**, para estado compartido de telemetria y tarifas.

Esta combinacion encaja con el tamano del proyecto: no se fuerza un store global para todo, pero si se centraliza lo que se comparte entre varias pantallas.

## 2. Estructura de carpetas

```text
frontend/src/app/
  components/
    alerts/
    dashboard/
    devices/
    login/
    main-layout/
    oauth-callback/
    register/
    tariff/
  guards/
  interceptors/
  interfaces/
  services/
  store/
```

| Carpeta | Responsabilidad |
|---|---|
| `components` | Pantallas y layout visual de la aplicacion. |
| `services` | Acceso a API, sesion y WebSocket. |
| `store` | Estado global reactivo con NgRx Signals. |
| `interfaces` | Contratos TypeScript equivalentes a DTOs Java. |
| `guards` | Proteccion de rutas privadas. |
| `interceptors` | Cabecera JWT y gestion global de 401. |

## 3. Rutas y proteccion de navegacion

Archivo:

```text
frontend/src/app/app.routes.ts
```

```mermaid
flowchart TD
  Login["/login"] --> Publicas
  Register["/register"] --> Publicas
  OAuth["/auth/oauth/callback"] --> Publicas
  Root["/"] --> Guard["authGuard"]
  Guard --> Layout["MainLayoutComponent"]
  Layout --> Dashboard["/dashboard"]
  Layout --> Devices["/devices"]
  Layout --> Tariffs["/tariffs"]
  Layout --> Alerts["/alerts"]
```

`authGuard` usa `SessionStorageService.isLoggedIn()`. Si no hay token o esta caducado, devuelve un `UrlTree` hacia `/login`. El layout tambien aplica `canActivateChild`, asi que una navegacion directa a `/devices` o `/tariffs` vuelve a comprobar la sesion.

## 4. Servicios de infraestructura

### 4.1. `SessionStorageService`

Archivo:

```text
frontend/src/app/services/session-storage.service.ts
```

Guarda el JWT en `sessionStorage` bajo la clave `auth_token`. Se eligio `sessionStorage` porque el token se elimina al cerrar la pestana o sesion del navegador, lo que reduce persistencia respecto a `localStorage`.

Funciones relevantes:

| Metodo | Uso |
|---|---|
| `saveToken(token)` | Sustituye el token actual tras login u OAuth2. |
| `getToken()` | Recupera el JWT para el interceptor. |
| `logout()` | Borra solo `auth_token`, sin limpiar todo el storage del usuario. |
| `isLoggedIn()` | Decodifica `exp` y valida caducidad. |
| `hasRole(role)` | Comprueba `ROLE_ADMIN` o `ROLE_USER`. |
| `getUsername()` | Muestra el email en el layout. |

### 4.2. `httpInterceptor`

Archivo:

```text
frontend/src/app/interceptors/http.interceptor.ts
```

Flujo real:

```mermaid
sequenceDiagram
  participant C as Componente/Store
  participant I as httpInterceptor
  participant S as SessionStorage
  participant B as Backend
  C->>I: HttpClient request
  I->>I: anade X-Requested-With
  I->>S: getToken() si URL incluye /api/v1
  I->>B: Authorization Bearer token
  B-->>I: 401 si token invalido
  I->>S: logout()
  I-->>C: redirect /login y rethrow
```

No anade Bearer a `login`, `register` ni `oauth/exchange`, porque esas rutas son publicas.

### 4.3. `AuthService`

Archivo:

```text
frontend/src/app/services/auth.service.ts
```

| Metodo | Endpoint |
|---|---|
| `authentication(user)` | `POST /api/v1/auth/login` |
| `register(user)` | `POST /api/v1/auth/register` |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` |

El flujo OAuth2 no guarda directamente un token en la URL. El backend redirige con un ticket temporal y Angular lo canjea por JWT en `OAuthCallbackComponent`.

### 4.4. `WebsocketService`

Archivo:

```text
frontend/src/app/services/websocket.service.ts
```

Configura un cliente `RxStomp` con:

| Propiedad | Valor |
|---|---|
| URL | `ws://host/ws-iot` o `wss://host/ws-iot` |
| Heartbeat saliente | 20 segundos |
| Reconexion | 5 segundos |
| Destino por dispositivo | `/topic/readings/{macAddress}` |

Metodo principal:

```typescript
watchReadings(macAddress: string): Observable<ReadingResponse>
```

El servicio solo convierte el mensaje STOMP a `ReadingResponse`. La acumulacion de puntos de grafica se hace en `TelemetryStore`.

## 5. Stores con NgRx Signals

### 5.1. `TelemetryStore`

Archivo:

```text
frontend/src/app/store/telemetry.store.ts
```

Estado:

| Campo | Tipo | Uso |
|---|---|---|
| `devices` | `Device[]` | Lista de dispositivos del usuario. |
| `selectedMac` | `string \| null` | MAC activa para dashboard. |
| `historicalReadings` | `Record<mac, { timestamps, powerW }>` | Series de grafica por dispositivo. |
| `isLoadingDevices` | `boolean` | Spinner/carga de dispositivos. |

Computed:

| Computed | Resultado |
|---|---|
| `currentReadings` | Devuelve la serie de la MAC seleccionada o arrays vacios. |

Metodos principales:

| Metodo | Tipo | Endpoint/origen |
|---|---|---|
| `loadDevices` | `rxMethod<void>` | `GET /api/v1/devices` |
| `setSelectedMac` | Sincrono | Cambia MAC y carga lecturas recientes. |
| `loadRecentReadings` | HTTP con `subscribe` interno | `GET /api/v1/readings/device/{mac}/recent?seconds=120` |
| `connectTelemetry` | `rxMethod<string \| null>` | STOMP `/topic/readings/{mac}` |
| `claimDevice` | `rxMethod` | `POST /api/v1/devices/claim` |
| `createSimulatedDevice` | `rxMethod` | `POST /api/v1/devices/simulated` |
| `updateDevice` | `rxMethod` | `PUT /api/v1/devices/{id}` |
| `deleteDevice` | `rxMethod` | `DELETE /api/v1/devices/{id}` |
| `reset` | Sincrono | Limpia el store al cerrar sesion. |

Flujo reactivo de `connectTelemetry`:

```mermaid
flowchart LR
  MAC[selectedMac] --> D[distinctUntilChanged]
  D --> S{mac null?}
  S -->|si| Empty[of null]
  S -->|no| WS[watchReadings mac]
  WS --> F[filter powerW != null]
  F --> U[distinctUntilChanged por time]
  U --> P[patchState historico max 20 puntos]
```

La ventana de 20 puntos evita que la grafica crezca sin limite durante una sesion larga.

### 5.2. `TariffStore`

Archivo:

```text
frontend/src/app/store/tariff.store.ts
```

Estado:

| Campo | Uso |
|---|---|
| `catalog` | Catalogo maestro de tarifas. |
| `myTariff` | Tarifa privada asignada al usuario. |
| `isLoadingCatalog` | Carga del catalogo. |
| `isLoadingMyTariff` | Carga o guardado de tarifa propia. |
| `errorMessage` | Error compartido para la pantalla de tarifas. |

Computed:

| Computed | Uso |
|---|---|
| `hasMyTariff` | Activa analiticas de coste en dashboard. |
| `isCatalogEmpty` | Ayuda a la vista a mostrar estados vacios. |

Metodos:

| Metodo | Endpoint |
|---|---|
| `loadCatalog` | `GET /api/v1/tariffs` |
| `loadMyTariff` | `GET /api/v1/users/me/tariff` |
| `saveMyTariff` | `POST /api/v1/users/me/tariff` |
| `unlinkMyTariff` | `DELETE /api/v1/users/me/tariff` |
| `refreshAfterCatalogMutation` | Recarga catalogo tras mutaciones admin. |

El servicio `TariffService.getMyTariff()` trata `204 No Content` como `null`. Esta decision es importante porque simplifica la UI: no tener tarifa es un estado normal, no un error.

## 6. Componentes principales

### 6.1. `MainLayoutComponent`

Archivo:

```text
frontend/src/app/components/main-layout/main-layout.component.ts
```

Responsabilidades:

- Muestra el usuario extraido del JWT.
- Contiene navegacion privada.
- Al hacer logout:
  1. llama a `telemetryStore.connectTelemetry(null)`;
  2. resetea `TelemetryStore` y `TariffStore`;
  3. borra el JWT;
  4. redirige a `/login` con `replaceUrl`.

La limpieza de stores evita que un segundo usuario vea datos cacheados del anterior.

### 6.2. `DashboardComponent`

Archivo:

```text
frontend/src/app/components/dashboard/dashboard.component.ts
```

Fuentes de datos:

| Dato | Fuente |
|---|---|
| Lista de dispositivos | `TelemetryStore.devices` |
| Grafica de potencia | `TelemetryStore.currentReadings` |
| Tarifa disponible | `TariffStore.hasMyTariff` |
| Coste diario | `GET /api/v1/analytics/cost` |
| Consumo fantasma | `GET /api/v1/analytics/ghost-consumption` |

Al montar el componente:

```typescript
this.store.loadDevices();
this.tariffStore.loadMyTariff();
```

Despues, dos `effect()` coordinan la pantalla:

- si cambia la MAC seleccionada, carga historial reciente, conecta WebSocket y calcula analiticas si hay tarifa;
- si cambia `hasMyTariff`, limpia placeholders o recalcula costes.

### 6.3. `DevicesComponent`

Archivo:

```text
frontend/src/app/components/devices/devices.component.ts
```

Gestiona un formulario reactivo con dos modos:

| Modo | Validaciones | Endpoint |
|---|---|---|
| Fisico | Nombre minimo 3 caracteres y MAC hexadecimal de 12 caracteres. | `POST /api/v1/devices/claim` |
| Simulado | Nombre minimo 3 caracteres y perfil obligatorio. | `POST /api/v1/devices/simulated` |

Tambien permite:

- crear pack demo con `/api/v1/devices/simulated/demo-pack`;
- alternar `isOn` con `PUT /api/v1/devices/{id}`;
- editar nombre y perfil si el dispositivo es simulado;
- borrar dispositivo con confirmacion.

Aunque `TelemetryStore` tiene metodos `rxMethod` para mutaciones, esta pantalla realiza algunas llamadas HTTP directamente y luego refresca `loadDevices()`. Es una duplicidad aceptable para el estado actual del proyecto, pero se podria unificar en el store en una refactorizacion futura.

### 6.4. `TariffComponent`

Archivo:

```text
frontend/src/app/components/tariff/tariff.component.ts
```

Tiene dos modos de uso:

| Usuario | Capacidades |
|---|---|
| `ROLE_ADMIN` | Crear, editar y borrar plantillas de catalogo. |
| Cualquier usuario autenticado | Asignar plantilla, editar precios/potencias propias y desvincular tarifa. |

El formulario reconstruye arrays segun el peaje:

| Peaje | Periodos energia | Periodos potencia |
|---|---|---|
| `2.0TD` | P1, P2, P3 | P1, P2 |
| `3.0TD`, `6.1TD`, `6.2TD` | P1-P6 | P1-P6 |

Incluye un validador `ascendingPowerValidator` para imponer que las potencias contratadas no bajen de un periodo al siguiente.

### 6.5. `AlertsComponent`

Archivo:

```text
frontend/src/app/components/alerts/alerts.component.ts
```

No usa store global porque las alertas solo se muestran en una pantalla. Usa signals locales:

| Signal | Uso |
|---|---|
| `alertsList` | Tabla de alertas. |
| `isLoading` | Estado de carga. |
| `errorMessage` | Mensaje temporal de error. |
| `successMessage` | Mensaje temporal de exito. |

Endpoints:

- `GET /api/v1/alerts`
- `DELETE /api/v1/alerts/{id}`

## 7. Flujo completo de datos del dashboard

```mermaid
flowchart LR
  A[Dashboard] --> B[TelemetryStore.loadDevices]
  B --> C[GET /api/v1/devices]
  C --> D[selectedMac]
  D --> E[GET recent readings]
  D --> F[STOMP watchReadings]
  E --> G[historicalReadings]
  F --> G
  G --> H[currentReadings]
  H --> I[Chart.js PrimeNG]
  A --> J[TariffStore.loadMyTariff]
  J --> K[hasMyTariff]
  K --> L[GET analytics cost]
  K --> M[GET ghost consumption]
```

El dashboard no calcula el coste en cliente. El frontend solo decide cuando llamar a la API; el calculo queda en backend para usar la misma logica tarifaria en todos los clientes.

## 8. Contratos TypeScript

Los contratos se mantienen en `frontend/src/app/interfaces/`.

| Interface | Equivalente backend | Uso |
|---|---|---|
| `Device` | `DeviceDto` | Tabla de dispositivos, selector de dashboard. |
| `ReadingResponse` | `ReadingResponse` Java | Grafica y WebSocket. |
| `TariffRequest` / `TariffResponse` | `TariffDto` | Catalogo y tarifa privada. |
| `UserTariffRequest` | `UserTariffRequest` Java | Guardado de tarifa de usuario. |
| `Alert` | `AlertDto` | Tabla de alertas. |
| `EnergyCostResponse` | `Map` de `/analytics/cost` | Widget de coste diario. |
| `GhostCostResponse` | `Map` de `/analytics/ghost-consumption` | Widget de consumo fantasma. |

## 9. Pruebas frontend existentes

| Spec | Cobertura |
|---|---|
| `devices.component.spec.ts` | Validaciones de alta fisica/simulada y endpoints usados. |
| `dashboard.component.spec.ts` | Estado sin tarifa, placeholders y CTA. |
| `tariff.component.spec.ts` | Formulario y comportamiento de tarifas. |
| `tariff.service.spec.ts` | Mapeo de `204` a `null`. |
| `session-storage.service.spec.ts` | Gestion de token y sesion. |
| `app.spec.ts` | Creacion basica de la app. |

La verificacion de produccion se hace con:

```bash
cd frontend
npm run build -- --configuration=production
```
