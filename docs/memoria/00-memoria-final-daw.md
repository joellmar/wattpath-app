# Memoria tecnica del proyecto Wattimizer

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una plataforma web B2B para monitorizacion energetica, calculo de costes electricos y deteccion de consumos anormales en pequenas empresas.

El repositorio del proyecto es: `https://github.com/joellmar/wattpath-app`.

### 1.2. Descripcion del problema

Muchas pymes reciben una factura electrica mensual, pero no tienen una lectura clara de que equipos estan generando el gasto, en que tramo horario se produce el consumo y si la potencia contratada se ajusta realmente a su actividad. Esta falta de visibilidad provoca tres problemas practicos:

- se detectan tarde los picos de potencia que pueden acabar en penalizaciones;
- se mantienen equipos encendidos fuera del horario util, generando consumo fantasma;
- se toman decisiones sobre tarifas o potencia contratada sin datos propios.

Wattimizer intenta resolver esa necesidad conectando enchufes inteligentes Shelly mediante MQTT, guardando lecturas temporales en PostgreSQL con TimescaleDB y traduciendo la potencia y la energia acumulada a informacion economica: coste en euros, consumo nocturno y alertas de maximetro.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una aplicacion web capaz de registrar dispositivos IoT, recibir telemetria electrica en tiempo real y convertirla en informacion util para la gestion energetica de una empresa.

#### Objetivos especificos

- Implementar una API REST segura con Spring Boot, JWT y control de propiedad por usuario.
- Registrar usuarios, administradores y sesiones OAuth2 con Google/GitHub mediante ticket temporal.
- Gestionar dispositivos fisicos y simulados desde Angular.
- Ingerir mensajes MQTT del Shelly Plug S Gen 3 con Spring Integration.
- Persistir lecturas temporales en la tabla `readings`, convertida en hypertable de TimescaleDB.
- Calcular coste electrico y consumo fantasma a partir del odometro `energy_total_kwh`.
- Resolver periodos tarifarios espanoles mediante `tariff_calendar_slots`.
- Mostrar graficas reactivas en Angular usando NgRx Signals, RxJS y STOMP WebSocket.
- Desplegar la aplicacion en un VPS Hetzner con Docker Compose, Nginx y GitHub Actions.

### 1.4. Tipos de usuarios

| Usuario | Responsabilidades dentro de la aplicacion |
|---|---|
| Usuario empresa (`ROLE_USER`) | Registra dispositivos, consulta dashboard, asigna su tarifa privada, revisa alertas y analiza costes. |
| Administrador (`ROLE_ADMIN`) | Ademas de lo anterior, mantiene el catalogo maestro de tarifas y puede registrar otros administradores mediante secreto. |
| Sistema IoT | No es un usuario interactivo. Representa la entrada tecnica de mensajes MQTT y del job de simulacion. |

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades principales | Archivos representativos |
|---|---|---|
| Autenticacion | Login, registro, registro admin, OAuth2 con ticket temporal y JWT | `AuthController.java`, `SecurityConfig.java`, `auth.service.ts`, `oauth-callback.component.ts` |
| Dispositivos | Alta por claim, simuladores, pack demo, edicion, borrado seguro y selector de MAC | `DeviceController.java`, `DeviceService.java`, `devices.component.ts`, `telemetry.store.ts` |
| Telemetria | Ingesta MQTT, lectura reciente, ultima lectura, WebSocket STOMP y grafica de potencia | `MqttConfig.java`, `DeviceMessageHandler.java`, `ReadingController.java`, `WebsocketService` |
| Tarifas | Catalogo admin, tarifa privada de usuario, periodos P1-P6 y potencias contratadas | `TariffController.java`, `UserTariffController.java`, `TariffComponent`, `TariffStore` |
| Analitica | Coste del dia y consumo fantasma por dispositivo y rango temporal | `ConsumptionController.java`, `ConsumptionService.java`, `dashboard.component.ts` |
| Alertas | Generacion de alertas de maximetro y listado/borrado por usuario | `AlertService.java`, `AlertController.java`, `alerts.component.ts` |
| Despliegue | Build, empaquetado, compose, Nginx y reinicio controlado en VPS | `.github/workflows/deploy.yml`, `docker-compose.yml`, `nginx/default.conf` |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos energeticos. | Registro con email y contrasena; login devuelve JWT; rutas privadas redirigen a login si no hay token valido. | Imprescindible |
| HU-02 | Como administrador, quiero mantener el catalogo de tarifas para que los usuarios puedan partir de plantillas reales. | Solo `ROLE_ADMIN` crea, edita y borra tarifas; los usuarios autenticados pueden leer el catalogo. | Imprescindible |
| HU-03 | Como usuario, quiero asignar una tarifa a mi cuenta para calcular costes reales. | `GET /users/me/tariff` devuelve 200 con tarifa o 204; `POST` guarda contrato; `DELETE` desvincula. | Imprescindible |
| HU-04 | Como usuario, quiero reclamar un dispositivo fisico por MAC para vincularlo a mi empresa. | El endpoint `/devices/claim` vincula un dispositivo libre o lo crea si no existe; no permite robar dispositivos de otra cuenta. | Imprescindible |
| HU-05 | Como usuario, quiero crear simuladores para probar el sistema sin hardware fisico. | Se pueden crear dispositivos `SIM...` con perfil; el pack demo evita duplicar perfiles ya existentes. | Imprescindible |
| HU-06 | Como usuario, quiero ver una grafica de potencia en tiempo real. | El dashboard carga historial reciente por REST y actualiza la serie mediante STOMP `/topic/readings/{mac}`. | Imprescindible |
| HU-07 | Como usuario, quiero calcular el coste del consumo diario. | El dashboard llama a `/analytics/cost` con MAC e intervalo; sin tarifa se muestran placeholders. | Imprescindible |
| HU-08 | Como usuario, quiero detectar consumo fantasma nocturno. | Se calcula sobre la ventana local 00:00-05:59 usando la zona del contrato. | Opcional avanzado |
| HU-09 | Como usuario, quiero recibir alertas si supero la potencia contratada. | `AlertService` compara potencia actual con la potencia contratada del periodo vigente y guarda alertas `OVERPOWER`. | Imprescindible |
| HU-10 | Como usuario, quiero borrar un dispositivo sin dejar lecturas o alertas colgando. | `DeviceService.deleteById` borra primero lecturas por MAC y alertas por `device_id`, despues elimina el dispositivo. | Imprescindible |
| HU-11 | Como desarrollador, quiero desplegar automaticamente en produccion tras validar builds. | GitHub Actions compila Angular, empaqueta Spring Boot con `-DskipTests` y actualiza el VPS por SSH. | Imprescindible |

### 2.3. Gestion del trabajo

- **Repositorio:** `https://github.com/joellmar/wattpath-app`
- **Rama principal:** `main`
- **CI/CD:** `.github/workflows/deploy.yml`, ejecutado en push a `main`.
- **Flujo observado:** commits pequenos con prefijos `feat`, `fix`, `ci` y `docs`. Los cambios recientes incorporan simuladores, pack demo, borrado seguro de dispositivos, telemetria por perfil y correcciones de despliegue.

El tablero Kanban de clase se puede documentar con estas columnas:

| Columna | Uso propuesto |
|---|---|
| Backlog | Historias pendientes o mejoras futuras. |
| Por hacer | Historias seleccionadas para la fase actual. |
| En progreso | Desarrollo activo en rama de trabajo. |
| En revision | Cambios subidos a PR o pendientes de pruebas. |
| Hecho | Cambios integrados en `main` y desplegados. |

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
|---|---|---|---|
| Base del proyecto | HU-01, HU-02 | Media | Spring Boot, Angular, JWT y catalogo basico. |
| IoT y persistencia | HU-04, HU-06 | Alta | MQTT, readings y WebSocket. |
| Tarifas y analitica | HU-03, HU-07, HU-08 | Alta | Periodos tarifarios, coste y consumo fantasma. |
| Simulacion y demo | HU-05, HU-10 | Media | Perfiles simulados y pack de demostracion. |
| Alertas y despliegue | HU-09, HU-11 | Alta | Maximetro, Docker, Nginx y CI/CD. |

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

La base de datos combina tablas relacionales clasicas con una hypertable para lecturas temporales. Hibernate crea las tablas principales con `ddl-auto=update`; despues se ejecutan scripts SQL para activar extensiones, constraints y la hypertable.

```mermaid
erDiagram
  users ||--o{ devices : posee
  users }o--|| tariffs : "tarifa privada"
  tariffs ||--o{ periods : define
  tariffs ||--o{ tariff_contracted_powers : define
  devices ||--o{ readings : genera
  users ||--o{ alerts : recibe
  devices ||--o{ alerts : provoca
  tariff_calendar_slots }o--|| periods : "resuelve period_code"
```

Modelo relacional principal:

| Tabla | Clave primaria | Relaciones importantes | Uso |
|---|---|---|---|
| `users` | `id` heredado de `BaseEntity` | `tariff_id` hacia `tariffs` | Cuenta, rol y tarifa activa. |
| `devices` | `id` | `user_id` hacia `users` | Dispositivos fisicos y simulados. |
| `readings` | `(time, device_id)` | `device_id` hacia `devices` | Lecturas de potencia y energia. Se convierte en hypertable por `time`. |
| `tariffs` | `id` | Uno a muchos con `periods` y `tariff_contracted_powers` | Plantillas o contratos privados. |
| `periods` | `id` | `tariff_id` hacia `tariffs` | Precio `price_kwh` por periodo P1-P6. |
| `tariff_contracted_powers` | `id` | `tariff_id` hacia `tariffs` | Potencia contratada por periodo. |
| `tariff_calendar_slots` | `id` | Sin FK directa | Dimension regulatoria: zona, mes, tipo de dia, hora y periodo. |
| `alerts` | `id` | `user_id`, `device_id` | Alertas de maximetro persistidas. |

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
  Browser[Angular SPA] -->|REST JSON /api/v1| Backend[Spring Boot]
  Browser <-->|STOMP /ws-iot| Backend
  Shelly[Shelly Plug S Gen 3] -->|MQTT QoS 1| Mosquitto[Eclipse Mosquitto]
  Mosquitto -->|Spring Integration MQTT| Backend
  Backend -->|JPA/JPQL| DB[(PostgreSQL + TimescaleDB)]
  Backend -->|SimpleBroker /topic| Browser
```

- **Backend:** Java 26, Spring Boot 4.0.5, Spring Security, JPA, Spring Integration MQTT, WebSocket STOMP y MapStruct.
- **Frontend:** Angular 21, TypeScript, PrimeNG, Chart.js, RxJS y NgRx Signals.
- **Base de datos:** PostgreSQL con extension TimescaleDB; la tabla `readings` se convierte manualmente en hypertable.
- **Mensajeria:** Mosquitto recibe MQTT en el puerto 1883. La deuda tecnica esta documentada: falta TLS/8883 o VPN para produccion real con hardware compatible.
- **Comunicacion:** REST JSON para comandos/consultas y STOMP WebSocket para telemetria en tiempo real.

### 3.3. Diseno de interfaz

Las pantallas reales estan implementadas como componentes standalone de Angular:

| Pantalla | Objetivo UX | Componente |
|---|---|---|
| Login/registro | Entrar con credenciales u OAuth2 y guardar JWT en `sessionStorage`. | `LoginComponent`, `RegisterComponent`, `OAuthCallbackComponent` |
| Dashboard | Ver potencia actual, grafica de los ultimos 20 puntos, coste y consumo fantasma. | `DashboardComponent` |
| Dispositivos | Registrar hardware, crear simuladores, crear pack demo, editar y borrar equipos. | `DevicesComponent` |
| Tarifas | Mantener catalogo admin y editar tarifa privada del usuario. | `TariffComponent` |
| Alertas | Revisar y descartar incidencias de maximetro. | `AlertsComponent` |

### 3.4. Relacion entre historias y diseno

| Historia | Tablas implicadas | Codigo principal |
|---|---|---|
| HU-01 | `users` | `AuthController`, `AuthRegistrationService`, `JwtTokenService`, `auth.guard.ts` |
| HU-02 | `tariffs`, `periods`, `tariff_contracted_powers` | `TariffController`, `TariffService`, `TariffComponent` |
| HU-03 | `users.tariff_id`, `tariffs` | `UserTariffController`, `UserTariffService`, `TariffStore` |
| HU-04 | `devices` | `DeviceController`, `DeviceService.claimOrRegisterDevice`, `DevicesComponent` |
| HU-05 | `devices`, `readings` | `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`, `SimulationProfileRegistry` |
| HU-06 | `readings` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `TelemetryStore` |
| HU-07 | `readings`, `tariffs`, `periods`, `tariff_calendar_slots` | `ConsumptionService.calculateCostInPeriod`, `DashboardComponent` |
| HU-08 | `readings`, `tariff_calendar_slots` | `ConsumptionService.calculateGhostCost` |
| HU-09 | `alerts`, `tariff_contracted_powers` | `AlertService.checkPowerThreshold`, `AlertController` |
| HU-10 | `devices`, `readings`, `alerts` | `DeviceService.deleteById` |
| HU-11 | No aplica a modelo de dominio | `.github/workflows/deploy.yml`, `docker-compose.yml` |

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Area | Tecnologia |
|---|---|
| Backend | Java 26, Spring Boot 4.0.5, Maven Wrapper |
| Seguridad | Spring Security, JWT (`jjwt`), OAuth2 Client |
| Persistencia | Spring Data JPA, PostgreSQL, TimescaleDB |
| Mensajeria | Spring Integration MQTT, Eclipse Paho, Mosquitto |
| Tiempo real | Spring WebSocket STOMP, `@stomp/rx-stomp` |
| Frontend | Angular 21, TypeScript 5.9, RxJS 7.8, NgRx Signals 21 |
| UI | PrimeNG 21, Chart.js, Tailwind/PrimeUI |
| Calidad | Vitest en frontend, JUnit 5/Mockito/AssertJ en backend, Biome |
| Despliegue | Docker Compose, Nginx, Certbot, GitHub Actions, Hetzner VPS |

### 4.2. Desarrollo del backend

La API esta versionada bajo `/api/v1`. La seguridad es stateless: cada llamada privada se valida con JWT y la identidad del usuario se obtiene desde `Principal.getName()`. En los recursos multiusuario no se acepta un `userId` en la URL; el backend filtra por email del token y comprueba propiedad antes de devolver lecturas, dispositivos o analiticas.

La gestion de errores se centraliza en `GlobalExceptionHandler`, que transforma errores de dominio en `ErrorResponse`. Hay excepciones practicas: algunos 403 de ownership devuelven cuerpo vacio, y el filtro JWT puede devolver 401 directamente si el token ha caducado.

Los detalles de endpoints y DTOs estan en [Anexo A - Backend REST](./anexo-a-backend-rest.md).

### 4.3. Desarrollo del frontend

Angular esta organizado como SPA standalone con rutas lazy-loaded. El estado global se limita a dos stores:

- `TelemetryStore`, para dispositivos, MAC seleccionada e historico de potencia.
- `TariffStore`, para catalogo de tarifas y tarifa privada del usuario.

El resto de estado de pantalla se gestiona con `signal()` local. Esta decision mantiene simple la UI: las partes compartidas viven en stores y los formularios o mensajes temporales se quedan en el componente.

Los detalles de componentes, RxJS y NgRx estan en [Anexo B - Frontend Angular](./anexo-b-frontend-angular.md).

### 4.4. Control de versiones

El historial reciente muestra una evolucion incremental:

| Commit reciente | Aporte documentado |
|---|---|
| `d77851b fix(simulators)` | Borrado en cascada, telemetria por perfil y panel multi-dispositivo. |
| `eff9456 feat(prod)` | Activacion de simuladores en demo y pack de demostracion. |
| `2db18a4 feat(devices)` | CRUD simulado y perfiles de consumo. |
| `ee032fd fix(deploy)` | Reinicio de Nginx tras `compose up` para evitar 502 por cache de IP interna. |

El flujo de trabajo combina ramas de cambio, commits descriptivos y despliegue automatico tras push a `main`.

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Tipo | Evidencia en repo | Criterio validado |
|---|---|---|---|
| Crear simulador con perfil | Unit backend | `DeviceServiceTest` | Se asigna usuario, perfil y MAC sintetica `SIM...`. |
| Evitar modificacion de dispositivo ajeno | Unit backend | `DeviceServiceTest` | Ownership protegido con `IllegalStateException`. |
| Borrado seguro de dispositivo | Unit backend | `DeviceServiceTest` | Se eliminan lecturas y alertas antes del dispositivo. |
| Coste fantasma en Canarias | Unit backend | `ConsumptionServiceTest` | La zona horaria no se fuerza a Madrid. |
| Perfil de simulacion | Unit backend | `SimulationProfileRegistryTest` | Cada perfil calcula potencia esperada. |
| Tarifas privadas | Unit backend | `UserTariffServiceTest` | Alta, edicion y desvinculacion de contrato. |
| Alta fisica y simulada en UI | Unit frontend | `devices.component.spec.ts` | Valida MAC, perfil y endpoints correctos. |
| Dashboard sin tarifa | Unit frontend | `dashboard.component.spec.ts` | Muestra CTA y placeholders de coste. |
| Servicio de tarifa 204 | Unit frontend | `tariff.service.spec.ts` | Mapea `204 No Content` a `null`. |
| Build de produccion | CI | `.github/workflows/deploy.yml` | Angular compila en modo produccion. |
| Backend empaquetado | CI | `.github/workflows/deploy.yml` | Maven empaqueta con `-DskipTests`. |

Nota: `JwtAuthBackendDemoApplicationTests` esta deshabilitado y el workflow de backend empaqueta con `-DskipTests` porque algunas pruebas de contexto necesitan infraestructura externa.

### 5.2. Manual de instalacion y uso

Desarrollo local resumido:

```bash
# 1. Levantar infraestructura minima
docker compose up -d timescaledb mosquitto

# 2. Inicializar base tras primer arranque de Hibernate
docker compose exec -T timescaledb psql -U postgres -d wattimizer_db < backend/src/main/resources/db/dev-seed/00-extensions.sql
docker compose exec -T timescaledb psql -U postgres -d wattimizer_db < backend/src/main/resources/db/dev-seed/01-hypertable.sql
docker compose exec -T timescaledb psql -U postgres -d wattimizer_db < backend/src/main/resources/db/tariffs-td-schema.sql
docker compose exec -T timescaledb psql -U postgres -d wattimizer_db < backend/src/main/resources/db/seed-tariff-calendar-slots.sql

# 3. Backend
cd backend
./mvnw spring-boot:run

# 4. Frontend
cd frontend
npm ci
npm start
```

La guia completa para Windows esta en `GUIA_DESPLIEGUE_LOCAL_WINDOWS.md`.

Uso basico:

1. Registrarse o iniciar sesion.
2. Configurar una tarifa desde "Tarifas".
3. Registrar un Shelly fisico por MAC o crear simuladores.
4. Entrar al dashboard, seleccionar dispositivo y revisar potencia/costes.
5. Consultar alertas si se supera la potencia contratada.

### 5.3. Despliegue

Produccion se documenta para un VPS Hetzner con Ubuntu 24.04:

- `docker-compose.yml` levanta TimescaleDB, Mosquitto, backend, frontend y Nginx.
- Certbot gestiona certificados en el host.
- Nginx expone HTTP/HTTPS y proxya `/api`, `/oauth2` y `/ws-iot`.
- GitHub Actions compila frontend/backend y por SSH ejecuta `git reset --hard origin/main`, regenera `.env`, reconstruye contenedores y reinicia Nginx para evitar 502.

La URL documentada del proyecto es `https://wattimizer.com`.

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP esta cubierto: autenticacion, dispositivos, telemetria, dashboard, tarifas, calculo de costes, consumo fantasma, alertas, simuladores y despliegue. Los simuladores recientes ayudan a demostrar el proyecto sin depender siempre del hardware fisico.

### 6.2. Dificultades encontradas

- **Series temporales:** Hibernate no crea hypertables, por lo que se separa la creacion de tablas de la conversion TimescaleDB.
- **Zonas horarias:** el consumo fantasma no puede calcularse con una zona fija; Canarias necesita `Atlantic/Canary`.
- **Tiempo real:** se combina bootstrap REST con STOMP para evitar una grafica vacia hasta que llegue el siguiente mensaje.
- **Despliegue:** Nginx podia mantener IPs antiguas de contenedores recreados; se soluciono reiniciando el proxy tras `docker compose up -d --build`.

### 6.3. Mejoras futuras

- Parametrizar los topics MQTT para soportar varios Shelly sin cambiar codigo.
- Activar TLS en MQTT o aislar el broker por VPN.
- Mover parte de la analitica a TimescaleDB con `time_bucket`, vistas continuas y politicas de retencion.
- Anadir suscripcion STOMP a alertas en Angular para notificaciones en vivo.
- Mejorar la cobertura CI ejecutando tests con contenedores de PostgreSQL/TimescaleDB.
- Crear una app movil ligera para avisos de maximetro y consumo fantasma.

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security, Spring Integration MQTT y Spring WebSocket.
- Documentacion oficial de Angular, RxJS y NgRx Signals.
- Documentacion de TimescaleDB sobre hypertables.
- Documentacion de Eclipse Mosquitto.
- Circular CNMC 3/2020, usada como referencia para periodos tarifarios TD.
- Documentacion de Docker Compose, Nginx, Certbot y GitHub Actions.

## Anexos tecnicos

- [Anexo A - Backend REST](./anexo-a-backend-rest.md)
- [Anexo B - Frontend Angular](./anexo-b-frontend-angular.md)
- [Anexo C - Telemetria MQTT](./anexo-c-telemetria-mqtt.md)
- [Anexo D - TimescaleDB y analitica](./anexo-d-timescaledb-analitica.md)
