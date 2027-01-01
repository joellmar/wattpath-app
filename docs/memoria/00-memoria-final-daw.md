# Memoria tecnica del proyecto DAW: Wattimizer

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una plataforma web B2B de inteligencia financiera energetica. El
objetivo del producto es que una pequena empresa pueda ver su consumo electrico
como dinero real, no solo como vatios o kWh.

### 1.2. Descripcion del problema

En muchas pymes el gasto electrico se revisa cuando llega la factura, es decir,
cuando ya no hay margen para corregir consumos anormales. El problema no es solo
consumir mucho, sino no saber que dispositivo consume, en que momento lo hace y
si ese consumo esta generando penalizaciones por potencia o gasto fantasma.

Wattimizer cubre esa necesidad conectando dispositivos IoT tipo Shelly Plug al
backend mediante MQTT, guardando lecturas en TimescaleDB y mostrando en Angular
una lectura comprensible para el usuario: potencia instantanea, coste estimado,
consumo fantasma, alertas de maximetro y gestion de tarifas TD espanolas.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una aplicacion web capaz de monitorizar dispositivos electricos,
calcular el coste economico del consumo y ayudar a detectar desviaciones antes de
que aparezcan en la factura.

#### Objetivos especificos

- Implementar autenticacion con JWT y login social OAuth2 para proteger las
  rutas privadas.
- Registrar y vincular dispositivos fisicos mediante direccion MAC.
- Crear dispositivos simulados para demostrar el producto sin depender siempre de
  hardware real.
- Ingerir telemetria MQTT de Shelly Plug mediante Spring Integration.
- Persistir lecturas electricas en una hypertable de TimescaleDB.
- Resolver periodos tarifarios TD a partir de zona geografica, mes, tipo de dia y
  hora local.
- Calcular coste de energia y coste de consumo fantasma sobre rangos temporales.
- Emitir lecturas y alertas en tiempo real hacia Angular mediante STOMP
  WebSocket.
- Gestionar un catalogo maestro de tarifas y contratos privados por usuario.
- Desplegar el sistema completo en un VPS Hetzner con Docker Compose, Nginx,
  Mosquitto, Spring Boot, Angular y TimescaleDB.

### 1.4. Tipos de usuarios

| Usuario | Uso principal | Permisos reales en el codigo |
|---|---|---|
| Usuario empresa | Consulta dashboard, dispositivos, alertas y tarifa propia. | Accede a rutas privadas con `ROLE_USER`, gestiona solo recursos asociados a su `Principal`. |
| Administrador | Mantiene el catalogo maestro de tarifas. | Puede crear, editar y borrar `/api/v1/tariffs/**` gracias a `hasRole('ADMIN')`. |
| Sistema IoT | Publica telemetria desde broker MQTT. | No entra por REST: el backend escucha topics MQTT y transforma payloads Shelly a entidades `Reading`. |

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades implementadas |
|---|---|
| Autenticacion | Registro, login con usuario/password, intercambio de ticket OAuth2, guardado del JWT en `sessionStorage`, guard de rutas privadas. |
| Dispositivos | Listado por usuario, alta fisica por claim de MAC, alta simulada, pack demo, edicion de nombre/perfil, encendido logico y borrado con limpieza de lecturas/alertas. |
| Dashboard | Seleccion de dispositivo, grafica de potencia, carga de historial reciente, WebSocket en tiempo real, coste diario y consumo fantasma. |
| Tarifas | Catalogo maestro, contrato privado del usuario, validacion de periodos TD, potencias contratadas y zonas geograficas. |
| Alertas | Generacion por sobrepasar potencia contratada, listado del usuario y descarte individual. |
| Telemetria | Ingestion MQTT real, simulador programado, persistencia en `readings`, difusion STOMP. |
| Analitica | Calculo de coste por delta positivo de kWh y deteccion de consumo fantasma entre las 00:00 y las 05:59 locales. |
| Despliegue | Docker Compose, Nginx, Mosquitto, TimescaleDB y pipeline GitHub Actions hacia Hetzner. |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mi panel privado. | Registro valida email/password; login devuelve JWT; rutas privadas redirigen a `/login` si no hay token valido. | MVP |
| HU-02 | Como usuario, quiero vincular un enchufe por MAC para asociarlo a mi empresa. | El formulario exige MAC de 12 caracteres hexadecimales; el backend usa `/api/v1/devices/claim`; no permite apropiarse de un dispositivo de otra cuenta. | MVP |
| HU-03 | Como usuario, quiero ver mi consumo en tiempo real para detectar picos. | El dashboard carga historial reciente y se suscribe a `/topic/readings/{macAddress}`. | MVP |
| HU-04 | Como usuario, quiero configurar mi tarifa para convertir kWh en euros. | Puede clonar una tarifa del catalogo o guardar contrato propio en `/api/v1/users/me/tariff`. | MVP |
| HU-05 | Como usuario, quiero ver coste diario y consumo fantasma para entender mi factura. | El dashboard llama a `/api/v1/analytics/cost` y `/api/v1/analytics/ghost-consumption` solo si hay tarifa asignada. | MVP |
| HU-06 | Como usuario, quiero recibir alertas de maximetro para evitar penalizaciones. | `AlertService` compara potencia actual con potencia contratada del periodo y guarda alertas `OVERPOWER`. | MVP |
| HU-07 | Como administrador, quiero mantener el catalogo de tarifas para ofrecer plantillas reutilizables. | Solo `ROLE_ADMIN` puede escribir en `/api/v1/tariffs`; cualquier usuario autenticado puede leer el catalogo. | MVP |
| HU-08 | Como usuario, quiero crear simuladores para probar la plataforma sin hardware. | `/api/v1/devices/simulated` crea MAC `SIM...`; el job programado genera lecturas cada `simulation.interval-ms`. | MVP |
| HU-09 | Como usuario, quiero un pack demo para probar varios perfiles. | `/api/v1/devices/simulated/demo-pack` crea un simulador por perfil que aun no tenga el usuario. | Opcional |
| HU-10 | Como usuario, quiero borrar un dispositivo sin dejar datos colgando. | `DeviceService.deleteById` elimina primero lecturas por MAC y alertas por dispositivo antes de borrar `devices`. | MVP |

### 2.3. Gestion del trabajo

- **Repositorio GitHub:** `https://github.com/joellmar/wattpath-app`
- **Flujo observado en Git:** ramas de funcionalidad fusionadas en `main`, commits de
  tipo `feat`, `fix`, `ci`, `docs` y despliegue automatico solo al hacer push a
  `main`.
- **Kanban:** el repositorio no contiene una captura del tablero. Para la memoria
  final se debe insertar una captura externa con columnas equivalentes a:
  `Backlog`, `Por hacer`, `En progreso`, `En revision` y `Hecho`.

### 2.4. Planificacion inicial

| Fase | Historias relacionadas | Dificultad estimada |
|---|---|---|
| Fase 1: base de autenticacion | HU-01 | Media |
| Fase 2: modelo IoT y dispositivos | HU-02, HU-10 | Media-alta |
| Fase 3: telemetria y dashboard | HU-03 | Alta |
| Fase 4: tarifas y analitica economica | HU-04, HU-05, HU-06, HU-07 | Alta |
| Fase 5: simuladores y demo | HU-08, HU-09 | Media |
| Fase 6: despliegue | Pipeline, Docker, Nginx y guia Hetzner | Alta |

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

El modelo combina tablas relacionales clasicas con una tabla de series
temporales. La decision importante es separar los datos de negocio de la tabla
`readings`: los usuarios, tarifas y dispositivos cambian poco; las lecturas
llegan continuamente y por eso se convierten en hypertable de TimescaleDB.

```mermaid
erDiagram
    users ||--o{ devices : owns
    users }o--|| tariffs : assigned_tariff
    users ||--o{ alerts : receives
    users ||--o{ federated_identities : logs_in_with
    tariffs ||--o{ periods : has_prices
    tariffs ||--o{ tariff_contracted_powers : has_power_limits
    devices ||--o{ readings : produces
    devices ||--o{ alerts : triggers

    users {
      bigint id PK
      varchar username UK
      varchar password
      varchar role
      boolean active
      bigint tariff_id FK
    }

    devices {
      bigint id PK
      bigint user_id FK
      varchar name
      varchar mac_address UK
      boolean is_on
      boolean is_simulated
      varchar simulation_profile
    }

    readings {
      timestamptz time PK
      bigint device_id PK,FK
      numeric power_w
      numeric energy_total_kwh
      boolean is_on
    }
```

El detalle completo de tablas, claves y consultas se desarrolla en
[Anexo D: TimescaleDB y analitica](./anexo-d-timescaledb-analitica.md).

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
    A[Angular 21] -->|REST JSON /api/v1| B[Spring Boot 4]
    A <-->|STOMP WebSocket /ws-iot| B
    C[Shelly Plug] -->|MQTT topics Shelly| D[Eclipse Mosquitto]
    D -->|Spring Integration MQTT| B
    B -->|JPA/Hibernate| E[(PostgreSQL + TimescaleDB)]
    B -->|mensajes /topic| A
```

- **Backend:** Java 26 con Spring Boot 4.0.5, Spring Security, OAuth2 Client,
  Spring Integration MQTT, Spring WebSocket, JPA/Hibernate, MapStruct y Lombok.
- **Frontend:** Angular 21 con componentes standalone, formularios reactivos,
  RxJS, NgRx Signals, PrimeNG, Chart.js y STOMP.
- **Comunicacion:** API REST en JSON para operaciones CRUD y analiticas; STOMP
  WebSocket para lecturas y alertas en tiempo real; MQTT para la entrada de
  telemetria IoT.
- **Base de datos:** PostgreSQL con extension TimescaleDB. Hibernate crea la
  estructura base y los scripts SQL activan extensiones, constraints y la
  hypertable.

### 3.3. Diseno de interfaz

No hay wireframes originales versionados en el repositorio. La interfaz actual se
puede describir desde las rutas Angular reales:

| Ruta | Pantalla | Decisiones de UX implementadas |
|---|---|---|
| `/login` | Acceso | Formulario reactivo con validacion de email/password y botones OAuth2. |
| `/register` | Registro | Valida coincidencia de password y confirmacion antes de enviar al backend. |
| `/dashboard` | Panel energetico | Grafica de potencia, selector de dispositivo, metricas economicas y llamada a configurar tarifa si falta contrato. |
| `/devices` | Gestion IoT | Alta fisica/simulada, pack demo, tabla de dispositivos, dialogos de detalle y edicion. |
| `/tariffs` | Tarifas | Formulario dinamico que reconstruye periodos segun `2.0TD`, `3.0TD`, `6.1TD` o `6.2TD`. |
| `/alerts` | Incidencias | Tabla de alertas y accion para descartar incidencias del usuario. |

### 3.4. Relacion entre historias y diseno

| Historia | Tablas implicadas | Codigo principal |
|---|---|---|
| HU-01 | `users`, `federated_identities` | `AuthController`, `SecurityConfig`, `SessionStorageService`, `authGuard` |
| HU-02 | `devices` | `DeviceController`, `DeviceService`, `DevicesComponent`, `TelemetryStore` |
| HU-03 | `readings`, `devices` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `WebsocketService`, `DashboardComponent` |
| HU-04 | `tariffs`, `periods`, `tariff_contracted_powers`, `users` | `TariffController`, `UserTariffController`, `TariffStore`, `TariffComponent` |
| HU-05 | `readings`, `tariff_calendar_slots`, `periods` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService` |
| HU-06 | `alerts`, `readings`, `tariff_contracted_powers` | `AlertService`, `AlertController`, `AlertsComponent` |
| HU-08/HU-09 | `devices`, `readings` | `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`, calculadoras de `simulation/` |

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Capa | Tecnologia | Version observada |
|---|---|---|
| Backend | Java | 26 |
| Backend | Spring Boot | 4.0.5 |
| Backend | MapStruct | 1.6.3 |
| Backend | JJWT | 0.12.5 |
| Backend | Eclipse Paho MQTT | 1.2.5 |
| Frontend | Angular | 21.x |
| Frontend | TypeScript | 5.9.x |
| Frontend | RxJS | 7.8.x |
| Frontend | NgRx Signals | 21.1.x |
| Frontend | PrimeNG | 21.1.x |
| Frontend | Chart.js | 4.5.x |
| Base de datos | TimescaleDB | Imagen `timescale/timescaledb-ha:pg17` |
| Mensajeria | Mosquitto | `eclipse-mosquitto:2.1.2-alpine` |
| Despliegue | Docker Compose, Nginx, GitHub Actions | Definido en `docker-compose.yml` y `.github/workflows/deploy.yml` |

### 4.2. Desarrollo del backend

El backend esta organizado en controladores REST, servicios de negocio,
repositorios JPA, entidades y mappers. La seguridad se centraliza en
`SecurityConfig`: las rutas de autenticacion y el endpoint WebSocket quedan
permitidos, mientras que el resto exige JWT. Las operaciones sensibles del
catalogo de tarifas usan `@PreAuthorize("hasRole('ADMIN')")`.

La gestion de errores se realiza en `GlobalExceptionHandler`, que convierte
excepciones de negocio y persistencia en respuestas JSON `ErrorResponse`. Esto
evita que Angular dependa de trazas internas y permite mostrar mensajes de error
limpios al usuario.

Los detalles de endpoints y DTOs estan en
[Anexo A: Backend REST](./anexo-a-backend-rest.md).

### 4.3. Desarrollo del frontend

Angular usa componentes standalone y servicios inyectables. El estado compartido
se concentra en dos stores:

- `TelemetryStore`: dispositivos, MAC seleccionada e historico de potencia por
  dispositivo.
- `TariffStore`: catalogo maestro, tarifa privada del usuario y errores de
  carga/guardado.

RxJS se utiliza para componer llamadas HTTP, apagar flujos fallidos con `EMPTY`,
evitar duplicados con `distinctUntilChanged` y cambiar la suscripcion WebSocket
cuando el usuario cambia de dispositivo mediante `switchMap`.

El detalle de componentes y flujos esta en
[Anexo B: Frontend Angular](./anexo-b-frontend-angular.md).

### 4.4. Control de versiones

El historial reciente muestra un flujo de trabajo incremental:

- `feat(devices)`: perfiles de simulacion y CRUD simulado.
- `feat(prod)`: activacion de simuladores en demo y pack de demostracion.
- `fix(simulators)`: borrado en cascada, telemetria por perfil y panel
  multi-dispositivo.
- `fix(deploy)`: reinicio de Nginx tras `docker compose up` para evitar 502.
- `docs(deployment)`: guia de despliegue en Hetzner.

Los commits usan prefijos semanticos y la rama `main` dispara el pipeline de
validacion y despliegue.

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Codigo asociado | Validacion |
|---|---|---|
| Login sin token en ruta privada | `auth.guard.ts`, `SessionStorageService` | Redireccion a `/login`. |
| Parseo de roles JWT | `session-storage.service.spec.ts` | `hasRole()` reconoce `ROLE_ADMIN` y `ROLE_USER`. |
| Tarifa privada sin contenido | `tariff.service.spec.ts` | Un 204 en `/api/v1/users/me/tariff` se transforma en `null`. |
| Formulario TD dinamico | `tariff.component.spec.ts` | `2.0TD` crea 3 periodos de energia y 2 potencias; `3.0TD/6.xTD` crea 6 y 6. |
| Alta fisica/simulada | `devices.component.spec.ts`, `DeviceServiceTest` | MAC obligatoria para fisicos y perfil obligatorio para simulados. |
| Coste y consumo fantasma | `ConsumptionServiceTest` | Se calculan deltas positivos y se descartan casos sin tarifa o sin periodo calendario. |
| Simulacion IoT | `IotTelemetrySimulationJobTest`, `SimulationProfileRegistryTest` | Se comprueba calculo de odometro y perfiles sinteticos. |
| Dashboard con tarifa | `dashboard.component.spec.ts` | La presencia de tarifa habilita metricas economicas. |

El test `JwtAuthBackendDemoApplicationTests.contextLoads` esta deshabilitado y el
pipeline de backend empaqueta con `-DskipTests`, por lo que la memoria no debe
presentar la CI como una ejecucion completa de tests automatizados.

### 5.2. Manual de instalacion y uso

#### Arranque local orientativo

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm install
npm start
```

Para disponer de TimescaleDB y Mosquitto se recomienda usar el entorno Docker del
proyecto. Tras el primer arranque de Hibernate, los scripts SQL relevantes son:

1. `backend/src/main/resources/db/dev-seed/00-extensions.sql`
2. `backend/src/main/resources/db/dev-seed/01-hypertable.sql`
3. `backend/src/main/resources/db/tariffs-td-schema.sql`
4. `backend/src/main/resources/db/seed-tariff-calendar-slots.sql`
5. Scripts de seed de usuarios y dispositivos en `db/dev-seed/`.

#### Uso basico

1. Registrarse o iniciar sesion.
2. Crear un dispositivo simulado o vincular un dispositivo fisico por MAC.
3. Configurar una tarifa propia desde `/tariffs`.
4. Revisar el dashboard para ver potencia, coste y consumo fantasma.
5. Consultar `/alerts` si hay picos por encima de la potencia contratada.

### 5.3. Despliegue

El despliegue esta documentado en
[Guia de primer despliegue en produccion - Hetzner VPS](../deployment/hetzner-production.md).
La infraestructura definida en `docker-compose.yml` levanta:

- TimescaleDB en red interna.
- Mosquitto con puerto 1883 expuesto para hardware fisico.
- Backend Spring Boot accesible solo desde Nginx.
- Frontend Angular servido por Nginx interno.
- Proxy Nginx publico en 80/443 con certificados de Certbot montados desde el
  host.

El pipeline `.github/workflows/deploy.yml` valida frontend, empaqueta backend y
despliega por SSH al VPS solo cuando hay push directo a `main`.

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP esta cubierto en las areas principales: autenticacion, dispositivos,
telemetria, dashboard, tarifas, analitica, alertas, simuladores y despliegue. El
punto mas limitado es la cobertura regulatoria del calendario: el seed actual
cubre `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`, aunque el modelo
permite mas zonas y peajes.

### 6.2. Dificultades encontradas

- **Telemetria heterogenea:** Shelly publica payloads distintos en `events/rpc`
  y `status/switch:0`; se resolvio con rutas separadas en Spring Integration.
- **Series temporales:** Hibernate no crea hypertables, asi que se separo la
  creacion JPA de los scripts TimescaleDB.
- **Tarifas TD:** los horarios no se embebieron en `periods`; se modelaron como
  calendario regulatorio en `tariff_calendar_slots`.
- **Demo sin hardware:** se incorporaron dispositivos simulados y perfiles de
  consumo para poder ensenar el producto de forma estable.
- **Proxy en despliegue:** al recrear contenedores, Nginx podia quedarse con IPs
  antiguas; el pipeline reinicia Nginx tras `docker compose up -d --build`.

### 6.3. Mejoras futuras

- Completar el seed de calendario para Canarias, Ceuta, Melilla y peajes `6.1TD`
  y `6.2TD`.
- Anadir politicas TimescaleDB de compresion, retencion y agregados continuos.
- Incorporar autenticacion del WebSocket con token en el handshake.
- Crear informes PDF mensuales de ahorro y penalizaciones evitadas.
- Ampliar el sistema de alertas con reglas configurables por usuario.
- Anadir app movil o PWA para avisos push de consumo anomalo.

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security, Spring Integration MQTT
  y Spring WebSocket.
- Documentacion oficial de Angular, RxJS y NgRx Signals.
- Documentacion oficial de TimescaleDB y PostgreSQL.
- Documentacion de Eclipse Mosquitto y Shelly Plug.
- Circular CNMC 3/2020 para estructura de peajes TD.
- Codigo fuente del repositorio `joellmar/wattpath-app`.

## Anexos tecnicos

- [Anexo A: Backend REST](./anexo-a-backend-rest.md)
- [Anexo B: Frontend Angular](./anexo-b-frontend-angular.md)
- [Anexo C: Telemetria MQTT](./anexo-c-telemetria-mqtt.md)
- [Anexo D: TimescaleDB y analitica](./anexo-d-timescaledb-analitica.md)
