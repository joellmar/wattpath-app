# Memoria tecnica del proyecto Wattimizer

## Indice

1. [Introduccion y justificacion](#1-introduccion-y-justificacion)
2. [Fase 1: Analisis funcional](#2-fase-1-analisis-funcional)
3. [Fase 2: Diseno tecnico](#3-fase-2-diseno-tecnico)
4. [Fase 3: Implementacion y desarrollo](#4-fase-3-implementacion-y-desarrollo)
5. [Fase 4: Pruebas y despliegue](#5-fase-4-pruebas-y-despliegue)
6. [Conclusiones y lineas futuras](#6-conclusiones-y-lineas-futuras)
7. [Bibliografia y recursos](#7-bibliografia-y-recursos)
8. [Anexos tecnicos](#8-anexos-tecnicos)

---

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una aplicacion web B2B para monitorizar consumo electrico, estimar coste energetico y detectar situaciones de sobrepotencia en pequenas empresas.

### 1.2. Descripcion del problema

Muchas pymes conocen el importe final de la factura electrica cuando ya no pueden reaccionar. El consumo real queda repartido entre lecturas de contador, periodos tarifarios y conceptos tecnicos que no son faciles de interpretar en el dia a dia. Esto provoca tres problemas concretos:

- No se ve en tiempo real que equipo esta consumiendo mas energia.
- El gasto en euros se conoce tarde, cuando la factura ya se ha emitido.
- Las puntas de potencia pueden generar penalizaciones si superan la potencia contratada.

Wattimizer plantea una solucion practica: recoger telemetria de enchufes inteligentes Shelly por MQTT, persistirla como serie temporal en TimescaleDB y traducirla a informacion util para el usuario: potencia instantanea, coste estimado, consumo fantasma nocturno y alertas de maximetro.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una plataforma web full-stack que permita a un usuario autenticado vincular dispositivos IoT, visualizar su consumo electrico en tiempo real y estimar el impacto economico aplicando su tarifa electrica.

#### Objetivos especificos

- Implementar una API REST con Spring Boot para autenticacion, usuarios, dispositivos, tarifas, lecturas, analitica y alertas.
- Proteger los datos por usuario usando JWT y comprobaciones de propiedad sobre dispositivos, lecturas y alertas.
- Ingerir telemetria MQTT mediante Spring Integration, transformando mensajes Shelly en entidades persistentes.
- Guardar lecturas en TimescaleDB usando la tabla `readings` como hypertable temporal.
- Crear una SPA Angular con rutas privadas, formularios reactivos, estado con NgRx Signals y actualizacion en tiempo real mediante STOMP WebSocket.
- Calcular costes de energia y consumo fantasma a partir del odometro `energy_total_kwh` y del calendario tarifario CNMC cargado en `tariff_calendar_slots`.
- Incluir simuladores de consumo para poder demostrar la aplicacion sin depender de hardware fisico.

### 1.4. Tipos de usuarios

| Usuario | Descripcion | Capacidades principales |
|---|---|---|
| Usuario empresa (`ROLE_USER`) | Cuenta normal que monitoriza sus propios dispositivos. | Login, registro, vinculacion de dispositivos, creacion de simuladores, visualizacion de dashboard, asignacion de tarifa privada y consulta de alertas. |
| Administrador (`ROLE_ADMIN`) | Cuenta con permisos de gestion del catalogo tarifario. | Todo lo anterior y, ademas, crear, editar y borrar plantillas del catalogo maestro de tarifas. |
| Sistema IoT | No es un usuario final; representa el flujo tecnico de dispositivos y broker MQTT. | Publica telemetria por MQTT y provoca registros de lecturas, emisiones WebSocket y alertas. |

---

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades reales implementadas |
|---|---|
| Autenticacion | Registro clasico, login con email y password, login OAuth2 con Google/GitHub, emision de JWT y cierre de sesion en frontend. |
| Dispositivos IoT | Listado por usuario, alta/vinculacion por MAC, creacion de simuladores, pack de demostracion, edicion de nombre/estado/perfil y borrado seguro de lecturas/alertas asociadas. |
| Telemetria | Ingesta MQTT Shelly, persistencia de lecturas, simulacion programada, publicacion STOMP por dispositivo y consulta historica reciente. |
| Dashboard | Grafica de potencia activa, seleccion de dispositivo, carga de ultimas lecturas, metricas de coste diario y consumo fantasma. |
| Tarifas | Catalogo maestro, asignacion de tarifa privada, edicion de precios y potencias contratadas, validacion de periodos 2.0TD/3.0TD/6.xTD. |
| Alertas | Generacion de alertas de maximetro cuando la potencia supera el limite contratado y borrado de alertas por propietario. |
| Despliegue | Docker Compose con TimescaleDB, Mosquitto, backend, frontend y Nginx; CI/CD hacia Hetzner en push a `main`. |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos energeticos. | El registro valida email y password; el login devuelve JWT; las rutas privadas redirigen si no hay sesion valida. | MVP |
| HU-02 | Como usuario, quiero iniciar sesion con Google o GitHub para no depender solo de password local. | El backend valida OAuth2, crea/vincula usuario local, genera un ticket temporal y Angular lo canjea por JWT. | Opcional avanzada |
| HU-03 | Como usuario, quiero vincular un enchufe por MAC para verlo en mi cuenta. | La MAC se envia a `/api/v1/devices/claim`; si el dispositivo esta libre se asigna al usuario; si pertenece a otro usuario se rechaza. | MVP |
| HU-04 | Como usuario, quiero crear simuladores para probar el sistema sin hardware fisico. | El usuario puede crear un simulador individual o un pack de nueve perfiles; las lecturas aparecen en el dashboard. | MVP demo |
| HU-05 | Como usuario, quiero ver consumo en tiempo real para detectar picos. | El dashboard se suscribe a `/topic/readings/{macAddress}` y grafica las ultimas 20 lecturas. | MVP |
| HU-06 | Como usuario, quiero configurar mi tarifa para ver costes en euros. | Puede asignar una plantilla o editar su contrato privado; el dashboard desbloquea las metricas de coste. | MVP |
| HU-07 | Como administrador, quiero mantener un catalogo de tarifas para que los usuarios partan de plantillas. | `ROLE_ADMIN` puede crear, actualizar y borrar tarifas; usuarios normales solo leen el catalogo. | MVP |
| HU-08 | Como usuario, quiero conocer el consumo fantasma nocturno para reducir gasto fuera de horario. | El backend calcula coste entre 00:00 y 05:59 hora local de la zona del contrato. | MVP |
| HU-09 | Como usuario, quiero recibir alertas de maximetro para evitar penalizaciones. | Si `power_w / 1000` supera la potencia contratada del periodo vigente, se guarda y emite una alerta. | MVP |
| HU-10 | Como usuario, quiero borrar un dispositivo sin dejar datos colgando. | El servicio elimina primero lecturas y alertas asociadas y despues el dispositivo. | MVP |

### 2.3. Gestion del trabajo

- **Repositorio:** `https://github.com/joellmar/wattpath-app`
- **Rama principal:** `main`
- **Flujo observado:** commits pequenos con prefijos `feat`, `fix`, `docs` y `ci`.
- **Kanban:** la memoria academica requiere una captura del tablero. En este repositorio no hay imagen versionada del tablero; las columnas que se deben adjuntar en la entrega son: `Backlog`, `Por hacer`, `En progreso`, `En revision` y `Hecho`.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
|---|---|---|---|
| Fase 1 | HU-01, HU-03 | Media | Base de autenticacion y vinculacion de dispositivos. |
| Fase 2 | HU-05, HU-06 | Alta | Dashboard en tiempo real y modelo tarifario. |
| Fase 3 | HU-04, HU-08, HU-09 | Alta | Simuladores, analitica de coste y alertas de maximetro. |
| Fase 4 | HU-07, HU-10 | Media | Catalogo admin y borrado seguro. |
| Fase 5 | Todas | Alta | Despliegue Docker/Hetzner y documentacion de instalacion. |

---

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

```mermaid
erDiagram
    USERS ||--o{ DEVICES : owns
    USERS }o--|| TARIFFS : has_active_tariff
    USERS ||--o{ ALERTS : receives
    DEVICES ||--o{ READINGS : produces
    DEVICES ||--o{ ALERTS : triggers
    TARIFFS ||--o{ PERIODS : defines_energy_prices
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : defines_power_limits

    USERS {
      bigint id PK
      bigint tariff_id FK
      varchar username
      varchar password
      varchar role
      boolean active
    }

    DEVICES {
      bigint id PK
      bigint user_id FK
      varchar name
      varchar mac_address UK
      boolean is_on
      boolean is_simulated
      varchar simulation_profile
    }

    READINGS {
      timestamptz time PK
      bigint device_id PK,FK
      numeric power_w
      numeric energy_total_kwh
      boolean is_on
    }

    ALERTS {
      bigint id PK
      bigint user_id FK
      bigint device_id FK
      varchar type
      varchar message
    }

    TARIFFS {
      bigint id PK
      varchar name
      varchar market
      varchar access_tariff_code
      varchar geographic_zone
      varchar energy_company
    }
```

El modelo relacional completo se detalla en el [Anexo D](./anexo-d-timescaledb-analitica.md). La decision mas importante es que `readings` usa clave compuesta `(time, device_id)` y se convierte en hypertable de TimescaleDB por la columna `time`.

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
    Shelly[Shelly Plug S Gen 3] -->|MQTT 1883| Mosquitto[Eclipse Mosquitto]
    Mosquitto -->|Spring Integration MQTT| Backend[Spring Boot API]
    Backend -->|JPA/Hibernate| Timescale[(PostgreSQL + TimescaleDB)]
    Backend -->|STOMP /topic| Angular[Angular SPA]
    Angular -->|REST JSON /api/v1| Backend
    User[Usuario web] --> Angular
```

- **Backend:** Java 26, Spring Boot 4.0.5, Spring MVC, Spring Security, JPA, Spring Integration MQTT, WebSocket STOMP y MapStruct.
- **Frontend:** Angular 21, TypeScript, RxJS, NgRx Signals, PrimeNG, Chart.js y Tailwind/PrimeUI.
- **Base de datos:** PostgreSQL con extension TimescaleDB para lecturas temporales.
- **Mensajeria:** Mosquitto como broker MQTT y STOMP WebSocket para actualizacion de la interfaz.
- **Comunicacion:** REST JSON para operaciones de negocio; WebSocket para telemetria viva.

### 3.3. Diseno de interfaz

Los wireframes finales se reflejan en componentes Angular standalone:

| Pantalla | Ruta | Componente | Intencion de interfaz |
|---|---|---|---|
| Login | `/login` | `LoginComponent` | Formulario simple con email/password y acceso OAuth2. |
| Registro | `/register` | `RegisterComponent` | Alta de usuario con confirmacion de password. |
| Dashboard | `/dashboard` | `DashboardComponent` | Grafica principal, selector de medidor y tarjetas de coste. |
| Dispositivos | `/devices` | `DevicesComponent` | Formulario de alta fisica/simulada, pack demo y tabla CRUD. |
| Tarifas | `/tariffs` | `TariffComponent` | Catalogo, tarifa activa y formulario dinamico por peaje. |
| Alertas | `/alerts` | `AlertsComponent` | Tabla de incidencias de maximetro y accion de descarte. |

### 3.4. Relacion entre historias y diseno

| Historia | Tablas implicadas | Codigo principal |
|---|---|---|
| HU-01 | `users`, `federated_identities` | `AuthController`, `AuthRegistrationService`, `JwtTokenService`, `OAuth2AuthenticationSuccessHandler`, `LoginComponent`, `RegisterComponent`. |
| HU-03 | `devices` | `DeviceController`, `DeviceService`, `DevicesComponent`, `TelemetryStore`. |
| HU-04 | `devices`, `readings`, `alerts` | `DeviceService`, `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`, `DevicesComponent`. |
| HU-05 | `readings` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `WebsocketService`, `TelemetryStore`, `DashboardComponent`. |
| HU-06 | `tariffs`, `periods`, `tariff_contracted_powers`, `users` | `UserTariffController`, `UserTariffService`, `TariffStore`, `TariffComponent`. |
| HU-08 | `readings`, `tariff_calendar_slots`, `periods` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService`, `DashboardComponent`. |
| HU-09 | `alerts`, `tariff_contracted_powers` | `AlertService`, `AlertController`, `AlertsComponent`. |
| HU-10 | `devices`, `readings`, `alerts` | `DeviceService.deleteById`, `DeviceController.deleteDevice`. |

---

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Area | Tecnologia | Version observada |
|---|---|---|
| Backend | Java | 26 |
| Backend | Spring Boot | 4.0.5 |
| Backend | MapStruct | 1.6.3 |
| Backend | Eclipse Paho MQTT | 1.2.5 |
| Frontend | Angular | 21.x |
| Frontend | TypeScript | 5.9.x |
| Frontend | RxJS | 7.8.x |
| Frontend | NgRx Signals | 21.1.x |
| Frontend | PrimeNG | 21.1.x |
| Base de datos | TimescaleDB | Imagen `timescale/timescaledb-ha:pg17` |
| Broker | Eclipse Mosquitto | 2.1.2-alpine |
| Despliegue | Docker Compose, Nginx, GitHub Actions | Segun `docker-compose.yml` y `.github/workflows/deploy.yml` |

### 4.2. Desarrollo del backend

La API se organiza en controladores REST bajo `/api/v1`. Los servicios contienen la logica de negocio y los repositorios Spring Data JPA encapsulan la persistencia. La seguridad se basa en:

- Sesion stateless con JWT.
- Filtro `JwtValidatorFilter` antes de `BasicAuthenticationFilter`.
- Reglas HTTP en `SecurityConfig`: login, registro, OAuth y WebSocket son publicos; el catalogo de tarifas es lectura autenticada; las mutaciones de tarifas requieren `ROLE_ADMIN`.
- Comprobaciones de propiedad por `Principal` antes de devolver lecturas, dispositivos o alertas.

La gestion de errores se centraliza en `GlobalExceptionHandler`, que transforma errores de negocio y persistencia en respuestas JSON con `ErrorResponse`.

### 4.3. Desarrollo del frontend

Angular se ha construido con componentes standalone y carga perezosa por ruta. La logica compartida vive en stores:

- `TelemetryStore`: dispositivos, MAC seleccionada, historico por dispositivo y suscripcion WebSocket.
- `TariffStore`: catalogo, tarifa activa del usuario, estados de carga y mensajes de error.

Los componentes usan `signal`, `computed` y `effect` para actualizar la UI sin suscripciones manuales innecesarias. RxJS queda concentrado en llamadas HTTP, `rxMethod`, `switchMap`, `tap`, `catchError`, `filter` y `distinctUntilChanged`.

### 4.4. Control de versiones

El historial reciente muestra una estrategia incremental:

- `feat(...)` para funcionalidades nuevas como perfiles de simulacion o despliegue demo.
- `fix(...)` para correcciones de configuracion, despliegue, seguridad o consistencia de datos.
- `docs(...)` para guias tecnicas.
- `ci(...)` para automatizacion de despliegue.

La rama `main` despliega automaticamente en Hetzner mediante GitHub Actions solo cuando pasan la compilacion del frontend y el empaquetado del backend.

---

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Tipo | Codigo o evidencia | Resultado esperado |
|---|---|---|---|
| Validacion de formularios de dispositivos | Unit frontend | `devices.component.spec.ts` | No se envia alta fisica sin MAC ni simulada sin perfil. |
| Envio de alta fisica/simulada | Unit frontend | `devices.component.spec.ts` | Se llama a `/api/v1/devices/claim` o `/api/v1/devices/simulated` con el body correcto. |
| Dashboard sin tarifa | Unit frontend | `dashboard.component.spec.ts` | Muestra CTA de configuracion y placeholders de coste. |
| Formulario tarifario por peaje | Unit frontend | `tariff.component.spec.ts` | 2.0TD crea 3 periodos energia y 2 potencias; 3.0TD/6.1TD crean 6 y 6. |
| Simuladores de dispositivos | Unit backend | `DeviceServiceTest` | Genera MAC `SIM...`, asigna propietario, evita duplicar perfiles y borra lecturas/alertas antes del dispositivo. |
| Job de simulacion | Unit backend | `IotTelemetrySimulationJobTest` | No emite si esta desactivado y continua si falla un dispositivo. |
| Consumo fantasma | Unit backend | `ConsumptionServiceTest` | Respeta zona horaria del contrato, incluyendo Canarias. |
| Build frontend | CI | `.github/workflows/deploy.yml` | `npm ci --legacy-peer-deps` y `npm run build -- --configuration=production`. |
| Build backend | CI | `.github/workflows/deploy.yml` | `./mvnw -DskipTests clean package`. |

### 5.2. Manual de instalacion y uso

#### Instalacion local resumida

1. Instalar Java 26, Node.js 22, Docker y Angular CLI.
2. Crear `.env` a partir de `.env.example`.
3. Levantar infraestructura:

```bash
docker compose --env-file .env up -d timescaledb mosquitto
```

4. Arrancar backend desde `backend/` con Maven o IDE, definiendo `SPRING_DATASOURCE_*`, `MQTT_*`, `JWT_SECRET` y `ADMIN_KEY`.
5. Ejecutar SQL en orden:

```text
backend/src/main/resources/db/dev-seed/00-extensions.sql
backend/src/main/resources/db/dev-seed/01-hypertable.sql
backend/src/main/resources/db/tariffs-td-schema.sql
backend/src/main/resources/db/seed-tariff-calendar-slots.sql
```

6. Arrancar frontend:

```bash
cd frontend
npm install --legacy-peer-deps
npm start
```

La guia completa esta en [`GUIA_DESPLIEGUE_LOCAL_WINDOWS.md`](../../GUIA_DESPLIEGUE_LOCAL_WINDOWS.md).

#### Manual de usuario resumido

1. Registrarse o iniciar sesion.
2. Entrar en **Dispositivos**.
3. Vincular un Shelly fisico por MAC o crear simuladores.
4. Entrar en **Tarifas** y asignar una tarifa.
5. Volver al **Dashboard** para ver potencia y coste.
6. Revisar **Alertas** si se produce sobrepotencia.

### 5.3. Despliegue

El despliegue de produccion documentado usa:

- VPS Hetzner con Ubuntu 24.04 LTS.
- Dominio `wattimizer.com`.
- Docker Compose con servicios `timescaledb`, `mosquitto`, `backend`, `frontend` y `nginx`.
- Certbot en el host para certificados TLS.
- GitHub Actions en push a `main`.

La guia operativa completa esta en [`docs/deployment/hetzner-production.md`](../deployment/hetzner-production.md).

---

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP esta cubierto en sus partes principales: autenticacion, dispositivos, telemetria, dashboard, tarifas, costes, alertas, simuladores y despliegue. La aplicacion no se queda en un CRUD, porque incluye datos en tiempo real, calculo economico y persistencia temporal.

### 6.2. Dificultades encontradas

- **Telemetria asincrona:** fue necesario separar mensajes MQTT `events/rpc` y `status/switch:0` para mapear payloads distintos.
- **Series temporales:** Hibernate no crea hypertables, por lo que TimescaleDB requiere script SQL posterior al primer arranque.
- **Tarifas electricas:** los horarios no se dejaron dentro de `periods`; se separaron en `tariff_calendar_slots` para modelar peaje, zona, mes y tipo de dia.
- **Tiempo real en frontend:** se uso STOMP WebSocket y deduplicacion por timestamp para evitar duplicados cuando llegan mensajes similares.
- **Demo sin hardware:** se incorporaron simuladores con perfiles de consumo para poder validar el producto en clase y en produccion.

### 6.3. Mejoras futuras

- Migrar MQTT a TLS/8883 o VPN para cifrar telemetria de dispositivos fisicos.
- Sustituir `spring.jpa.hibernate.ddl-auto=update` por migraciones versionadas con Flyway o Liquibase.
- Ampliar el seed regulatorio a Canarias, Ceuta, Melilla y mas peajes si se van a usar en produccion.
- Crear agregados continuos de TimescaleDB para consultas historicas largas.
- Incorporar notificaciones push o email para alertas criticas.
- Crear aplicacion movil o PWA offline para consultas rapidas desde planta.

---

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot.
- Documentacion oficial de Spring Security.
- Documentacion de Spring Integration MQTT.
- Documentacion de TimescaleDB.
- Documentacion de Angular.
- Documentacion de NgRx Signals.
- Documentacion de RxJS.
- Documentacion de PrimeNG.
- Documentacion de Eclipse Mosquitto.
- Circular CNMC 3/2020 y documentacion regulatoria sobre peajes TD.

---

## 8. Anexos tecnicos

- [Anexo A - Backend REST Spring Boot](./anexo-a-backend-rest.md)
- [Anexo B - Frontend Angular, RxJS y NgRx Signals](./anexo-b-frontend-angular.md)
- [Anexo C - Ingesta asincrona MQTT y telemetria](./anexo-c-telemetria-mqtt.md)
- [Anexo D - TimescaleDB y consultas analiticas](./anexo-d-timescaledb-analitica.md)
