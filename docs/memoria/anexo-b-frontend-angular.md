# Anexo B - Frontend Angular, RxJS y NgRx Signals

## 1. Vision general

El frontend de Wattimizer esta construido con Angular 21, componentes standalone, carga diferida de rutas y una capa de estado basada en NgRx Signals. La aplicacion no usa modulos clasicos de Angular para organizar pantallas; cada ruta carga su componente con `loadComponent`.

La comunicacion con el backend se divide en dos canales:

- **REST JSON** para autenticacion, dispositivos, tarifas, lecturas historicas, analitica y alertas.
- **WebSocket STOMP** para recibir lecturas de potencia en tiempo real.

Archivos principales:

- `frontend/src/app/app.routes.ts`
- `frontend/src/app/app.config.ts`
- `frontend/src/app/store/telemetry.store.ts`
- `frontend/src/app/store/tariff.store.ts`
- `frontend/src/app/services/*`
- `frontend/src/app/components/*`

## 2. Configuracion de aplicacion

Archivo: `app.config.ts`

La aplicacion registra:

- `provideRouter(routes)` para rutas SPA.
- `provideHttpClient(withInterceptors([httpInterceptor]))` para adjuntar cabeceras a HTTP.
- `providePrimeNG` con preset Aura adaptado a modo oscuro.
- `provideAnimationsAsync` para componentes PrimeNG.

El preset propio `WattimizerPreset` modifica colores de `message` y `toast` en modo oscuro. La razon es practica: los valores por defecto de Aura usan transparencias demasiado suaves sobre fondos oscuros y los mensajes pierden contraste.

## 3. Rutas y proteccion de navegacion

Archivo: `app.routes.ts`

| Ruta | Componente | Proteccion |
|---|---|---|
| `/login` | `LoginComponent` | Publica |
| `/register` | `RegisterComponent` | Publica |
| `/auth/oauth/callback` | `OAuthCallbackComponent` | Publica |
| `/dashboard` | `DashboardComponent` dentro de `MainLayoutComponent` | `authGuard` |
| `/devices` | `DevicesComponent` dentro de `MainLayoutComponent` | `authGuard` |
| `/tariffs` | `TariffComponent` dentro de `MainLayoutComponent` | `authGuard` |
| `/alerts` | `AlertsComponent` dentro de `MainLayoutComponent` | `authGuard` |

El layout autenticado usa `canActivate` y `canActivateChild`. Esto protege tanto la entrada inicial como la navegacion directa a rutas hijas.

Archivo: `auth.guard.ts`

```ts
export const authGuard: CanActivateFn = () => {
  const isLogged = sessionStorageService.isLoggedIn();
  return isLogged ? true : router.createUrlTree(["/login"]);
};
```

La decision es sencilla: si no hay JWT valido, el usuario no entra al area privada.

## 4. Sesion e interceptor HTTP

### 4.1. SessionStorageService

Archivo: `session-storage.service.ts`

Este servicio encapsula el acceso al `sessionStorage`:

- `saveToken(token)`: guarda el JWT.
- `getToken()`: lee el JWT.
- `logout()`: elimina solo la clave `auth_token`.
- `isLoggedIn()`: decodifica el JWT y comprueba `exp`.
- `getAuthorities()`: extrae roles desde el claim `authorities`.
- `hasRole(role)`: comprueba `ROLE_ADMIN` o `ROLE_USER`.
- `getUsername()`: extrae el usuario para mostrarlo en la interfaz.

Se usa `sessionStorage` en vez de `localStorage` para que la sesion quede ligada a la pestana del navegador. No es una solucion perfecta contra todos los riesgos de XSS, pero reduce persistencia innecesaria del token.

### 4.2. HttpInterceptor

Archivo: `http.interceptor.ts`

El interceptor:

1. anade `X-Requested-With: XMLHttpRequest`;
2. detecta si la URL pertenece a `/api/v1`;
3. excluye rutas publicas de autenticacion;
4. adjunta `Authorization: Bearer <token>` si hay JWT;
5. ante `401`, borra la sesion y redirige a `/login`.

Las rutas publicas excluidas son:

- `/api/v1/auth/login`
- `/api/v1/auth/register`
- `/api/v1/auth/oauth/exchange`

Esta separacion evita enviar tokens donde no hacen falta y centraliza el comportamiento ante sesion caducada.

## 5. Servicios HTTP

### 5.1. AuthService

Archivo: `auth.service.ts`

| Metodo | Endpoint backend | Uso |
|---|---|---|
| `authentication(user)` | `POST /api/v1/auth/login` | Login tradicional. |
| `register(user)` | `POST /api/v1/auth/register` | Registro de usuario. |
| `exchangeOAuthTicket(ticket)` | `POST /api/v1/auth/oauth/exchange` | Cambio de ticket OAuth2 por JWT. |

El servicio devuelve `Observable`, por lo que los componentes deciden que hacer en `next` y `error`.

### 5.2. TariffService

Archivo: `tariff.service.ts`

Gestiona dos grupos de endpoints:

- catalogo maestro: `/api/v1/tariffs`;
- tarifa privada: `/api/v1/users/me/tariff`.

Un detalle importante esta en `getMyTariff()`: el backend puede responder `204 No Content` si el usuario no tiene tarifa. El servicio convierte ese caso en `null`, para que el store y los componentes no traten la ausencia de tarifa como un error.

### 5.3. WebsocketService

Archivo: `websocket.service.ts`

El servicio crea una instancia de `RxStomp`, calcula la URL segun protocolo actual y se conecta a `/ws-iot`:

```ts
const protocol = window.location.protocol === "https:" ? "wss:" : "ws:";
const wsUrl = `${protocol}//${window.location.host}/ws-iot`;
```

La subscripcion a lecturas se hace por dispositivo:

```ts
watchReadings(macAddress: string): Observable<ReadingResponse> {
  return this.rxStomp
    .watch(`/topic/readings/${macAddress}`)
    .pipe(map((message) => JSON.parse(message.body) as ReadingResponse));
}
```

La decision de usar un topic por MAC permite que el dashboard solo reciba datos del dispositivo seleccionado.

## 6. Store de telemetria

Archivo: `store/telemetry.store.ts`

### 6.1. Estado

```ts
const initialState: TelemetryState = {
  devices: [],
  selectedMac: null,
  historicalReadings: {},
  isLoadingDevices: false,
};
```

`historicalReadings` es un mapa por MAC. Esto permite cambiar de dispositivo sin mezclar lecturas de equipos distintos.

### 6.2. Selector derivado

```ts
currentReadings: computed(() => {
  const mac = state.selectedMac();
  return mac
    ? (state.historicalReadings()[mac] ?? { timestamps: [], powerW: [] })
    : { timestamps: [], powerW: [] };
})
```

El componente no necesita filtrar manualmente. Lee `currentReadings` y el store decide que historico corresponde al dispositivo activo.

### 6.3. Metodos RxJS

El store usa `rxMethod` para encapsular efectos asíncronos:

| Metodo | Endpoint/canal | Funcion |
|---|---|---|
| `loadDevices` | `GET /api/v1/devices` | Carga equipos y selecciona la primera MAC si no hay seleccion previa. |
| `claimDevice` | `POST /api/v1/devices/claim` | Vincula un equipo fisico. |
| `createSimulatedDevice` | `POST /api/v1/devices/simulated` | Crea simulador. |
| `addDevice` | `POST /api/v1/devices` | Alta directa de dispositivo. |
| `updateDevice` | `PUT /api/v1/devices/{id}` | Actualiza nombre, estado o perfil. |
| `deleteDevice` | `DELETE /api/v1/devices/{id}` | Elimina dispositivo y ajusta seleccion. |
| `connectTelemetry` | STOMP `/topic/readings/{mac}` | Recibe lecturas en tiempo real. |

### 6.4. Logica reactiva de WebSocket

`connectTelemetry` aplica operadores RxJS:

- `distinctUntilChanged()` sobre la MAC seleccionada para no abrir la misma subscripcion dos veces.
- `switchMap()` para cancelar la subscripcion anterior al cambiar de dispositivo.
- `filter()` para descartar lecturas sin `powerW`.
- `distinctUntilChanged((prev, curr) => prev.time === curr.time)` para deduplicar por timestamp exacto.
- `tap()` para actualizar el historico de la MAC.

El store limita cada serie a 20 puntos. Esta decision mantiene la grafica legible y evita crecimiento indefinido en memoria durante una sesion larga.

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

- `hasMyTariff`: indica si hay contrato privado asignado.
- `isCatalogEmpty`: indica si el catalogo maestro esta vacio.

### 7.3. Operaciones

| Metodo | Funcion |
|---|---|
| `loadCatalog` | Carga plantillas de tarifas. |
| `loadMyTariff` | Carga contrato privado o `null`. |
| `saveMyTariff` | Guarda contrato privado. |
| `unlinkMyTariff` | Desvincula tarifa del usuario. |
| `refreshAfterCatalogMutation` | Recarga catalogo tras cambios de admin. |
| `reset` | Limpia el store al cerrar sesion. |

El store captura errores con `catchError(() => EMPTY)`. Asi se corta el flujo RxJS sin romper la interfaz, y el mensaje queda en `errorMessage`.

## 8. Componentes principales

### 8.1. LoginComponent

Archivo: `components/login/login.component.ts`

Usa formulario reactivo con:

- `username`: requerido y formato email;
- `password`: requerido y minimo de 4 caracteres.

Al autenticar correctamente:

1. guarda JWT con `SessionStorageService.saveToken`;
2. apaga `isLoading`;
3. navega a `/dashboard`.

El login OAuth2 redirige a `/oauth2/authorization/google` o `/oauth2/authorization/github`, rutas gestionadas por Spring Security.

### 8.2. RegisterComponent

Archivo: `components/register/register.component.ts`

Valida email, contrasena y confirmacion. El validador de grupo `passwordMatchValidator` compara `password` y `confirmPassword` en el `FormGroup`, no en un control aislado, porque necesita leer ambos campos.

### 8.3. MainLayoutComponent

Archivo: `components/main-layout/main-layout.component.ts`

Contiene la navegacion privada y el logout. Al cerrar sesion:

1. llama `telemetryStore.connectTelemetry(null)` para cortar el flujo WebSocket;
2. resetea stores de telemetria y tarifas;
3. elimina el JWT;
4. navega a `/login` con `replaceUrl`.

La limpieza de stores es importante para que otro usuario no vea datos cacheados del anterior si reutiliza el navegador.

### 8.4. DashboardComponent

Archivo: `components/dashboard/dashboard.component.ts`

El dashboard combina estado global y estado local:

- `TelemetryStore`: dispositivos, MAC seleccionada, historico y lecturas.
- `TariffStore`: si existe tarifa privada.
- Signals locales: `totalCostEur`, `ghostCostEur`, `isLoadingAnalytics`, `analyticsError`.

Efectos principales:

1. carga dispositivos y tarifa al construir el componente;
2. cuando cambia `selectedMac`, carga historico reciente y conecta STOMP;
3. si hay tarifa, calcula coste y consumo fantasma desde inicio del dia;
4. si se quita la tarifa, limpia importes y errores.

La grafica se construye con `computed()` a partir de timestamps y valores de potencia. No hay mutacion directa del grafico; Angular recalcula `chartData` cuando cambia el store.

### 8.5. DevicesComponent

Archivo: `components/devices/devices.component.ts`

Gestiona dos tipos de alta:

- **Fisico:** exige MAC hexadecimal de 12 caracteres y llama a `/api/v1/devices/claim`.
- **Simulado:** deshabilita campo MAC, exige `simulationProfile` y llama a `/api/v1/devices/simulated`.

El metodo `applyDeviceKindValidators` cambia validadores segun el tipo de dispositivo. Esta decision evita tener dos formularios separados con logica duplicada.

Tambien permite:

- crear pack demo con `/api/v1/devices/simulated/demo-pack`;
- borrar dispositivo;
- encender/apagar con `PUT /api/v1/devices/{id}`;
- abrir dialogos de detalle y edicion.

### 8.6. TariffComponent

Archivo: `components/tariff/tariff.component.ts`

El formulario esta tipado y contiene:

- datos generales de tarifa;
- `FormArray` de precios por periodo;
- `FormArray` de potencias contratadas.

Constantes importantes:

```ts
const ENERGY_PERIODS = {
  "2.0TD": ["P1", "P2", "P3"],
  "3.0TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.1TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
  "6.2TD": ["P1", "P2", "P3", "P4", "P5", "P6"],
};
```

La funcion `ascendingPowerValidator` impone que las potencias contratadas no bajen de un periodo al siguiente. Esto representa la regla tecnica esperada para tarifas con varios periodos.

El componente diferencia entre:

- edicion de catalogo maestro, permitida a administradores;
- edicion de tarifa privada, donde se bloquean campos estructurales y se permite modificar precios y potencias.

### 8.7. AlertsComponent

Archivo: `components/alerts/alerts.component.ts`

Carga `GET /api/v1/alerts` en el constructor y guarda el resultado en `alertsList`. Para descartar una alerta llama a `DELETE /api/v1/alerts/{id}` y recarga la tabla.

Los mensajes de exito y error se gestionan con signals y temporizadores dentro de `effect()`.

## 9. Flujo completo de datos en el frontend

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Angular
    participant S as TelemetryStore
    participant B as Backend REST
    participant W as STOMP

    U->>A: Abre dashboard
    A->>S: loadDevices()
    S->>B: GET /api/v1/devices
    B-->>S: Device[]
    S-->>A: selectedMac + devices
    A->>S: connectTelemetry(selectedMac)
    S->>W: watch /topic/readings/{mac}
    W-->>S: ReadingResponse
    S-->>A: currentReadings actualizado
    A-->>U: Grafica actualizada
```

## 10. Decisiones de UX y estado

- Se usan componentes standalone para reducir boilerplate.
- Las rutas privadas viven dentro de un layout comun.
- El token se borra ante `401`, evitando que el usuario siga navegando con sesion invalida.
- El dashboard no calcula costes si no hay tarifa, porque el resultado seria enganoso.
- La grafica muestra solo 20 puntos para mantener claridad visual.
- Los formularios de tarifas reconstruyen periodos al cambiar el peaje para que el usuario no introduzca combinaciones invalidas.
- Los stores se resetean al cerrar sesion para evitar fugas de datos entre usuarios.
