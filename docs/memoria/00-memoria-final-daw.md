# Memoria tecnica del proyecto DAW - Wattimizer

## Indice detallado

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

**Wattimizer**: plataforma B2B de inteligencia financiera energetica para pymes.

### 1.2. Descripcion del problema

Muchas pequenas y medianas empresas consumen electricidad sin tener una lectura clara de cuanto dinero representa ese consumo en cada momento. Normalmente revisan la factura cuando ya ha pasado el periodo de consumo, asi que llegan tarde para corregir picos de potencia, equipos encendidos fuera de horario o consumos fantasma durante la noche.

Wattimizer intenta resolver ese problema conectando dispositivos IoT tipo Shelly Plug S Gen 3 con una aplicacion web. La plataforma recibe telemetria electrica, la guarda como serie temporal y la cruza con la tarifa contratada del usuario. De esta forma, el dato tecnico en vatios o kWh se convierte en informacion economica: coste en euros, alertas por exceso de potencia y deteccion de consumo nocturno.

El proyecto tambien incorpora simuladores de consumo para que la aplicacion pueda demostrarse sin depender siempre de hardware fisico. Esta parte es importante para una entrega academica y para una demo publica, porque permite probar horno, lavadora, nevera, PC, standby y cargas altas desde la propia interfaz.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una aplicacion web completa que permita monitorizar consumo electrico en tiempo real y estimar su impacto economico aplicando tarifas electricas configurables.

#### Objetivos especificos

- Implementar una API REST segura con Spring Boot para autenticacion, usuarios, dispositivos, lecturas, tarifas, alertas y analiticas.
- Integrar telemetria IoT mediante MQTT y Spring Integration, separando mensajes `events/rpc` y `status/switch:0`.
- Persistir las lecturas en TimescaleDB para tratar el consumo como serie temporal.
- Crear una interfaz Angular con rutas protegidas, formularios reactivos y estado compartido mediante NgRx Signal Store.
- Mostrar graficas en tiempo real mediante WebSocket STOMP.
- Calcular costes diarios y consumo fantasma a partir de lecturas acumuladas y calendario tarifario.
- Incorporar dispositivos simulados para validar la experiencia sin enchufe fisico.
- Automatizar despliegue en un VPS Hetzner con Docker Compose, Nginx y GitHub Actions.

### 1.4. Tipos de usuarios

| Usuario | Uso principal | Permisos reales en la aplicacion |
|---|---|---|
| Visitante | Acceder a login, registro y OAuth2 | Solo rutas publicas de autenticacion |
| Usuario empresa (`ROLE_USER`) | Gestionar sus dispositivos, tarifa privada, dashboard y alertas | Lectura de catalogo de tarifas, CRUD de sus recursos propios |
| Administrador (`ROLE_ADMIN`) | Mantener el catalogo maestro de tarifas | Escritura en `/api/v1/tariffs/**` y registro de administradores mediante secreto |

---

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades implementadas |
|---|---|
| Autenticacion | Login por credenciales, registro, registro admin protegido, OAuth2 Google/GitHub, emision de JWT |
| Dispositivos | Listado por usuario, vinculacion por MAC, alta simulada, pack demo, edicion, encendido/apagado y borrado seguro |
| Telemetria | Ingesta MQTT Shelly, simulacion programada, persistencia de lecturas y emision WebSocket |
| Dashboard | Selector de dispositivo, grafica de potencia, historico reciente, coste diario y consumo fantasma |
| Tarifas | Catalogo maestro, tarifa privada del usuario, precios por periodo P1-P6 y potencias contratadas |
| Alertas | Generacion por maximetro y eliminacion de alertas propias |
| Despliegue | Docker Compose, Nginx, Mosquitto, contenedor unico con imagen `timescale/timescaledb-ha:pg17` y CI/CD hacia Hetzner |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos energeticos. | Login devuelve JWT valido; rutas privadas redirigen a login si no hay sesion; errores de credenciales devuelven 401. | Imprescindible |
| HU-02 | Como empresa, quiero vincular un dispositivo fisico por MAC para monitorizar mi consumo real. | El formulario valida MAC de 12 caracteres hexadecimales; el backend asocia el dispositivo al `Principal`; no permite reclamar dispositivos de otra cuenta. | Imprescindible |
| HU-03 | Como usuario, quiero ver lecturas en tiempo real para detectar cambios de consumo al momento. | El dashboard se suscribe a `/topic/readings/{macAddress}`; la grafica se actualiza sin recargar; se conserva un buffer de 20 puntos. | Imprescindible |
| HU-04 | Como usuario, quiero configurar mi tarifa para traducir kWh a euros. | Se pueden asignar plantillas y editar precios/potencias propias; la API no acepta `userId` en el body. | Imprescindible |
| HU-05 | Como usuario, quiero ver el coste acumulado del dia y el consumo fantasma. | El dashboard llama a `/api/v1/analytics/cost` y `/api/v1/analytics/ghost-consumption`; si no hay tarifa muestra placeholder. | Imprescindible |
| HU-06 | Como usuario, quiero recibir alertas cuando supere la potencia contratada. | `AlertService.checkPowerThreshold` genera alertas al procesar lecturas; `/alerts` lista y permite descartarlas. | Imprescindible |
| HU-07 | Como administrador, quiero mantener el catalogo de tarifas para que los usuarios puedan partir de plantillas. | `ROLE_ADMIN` puede crear, actualizar y borrar tarifas; usuarios normales solo leen catalogo. | Opcional |
| HU-08 | Como evaluador, quiero probar la app sin hardware fisico. | El usuario puede crear simuladores o un pack demo; el job genera lecturas y usa el mismo pipeline que las lecturas reales. | Imprescindible para demo |

### 2.3. Gestion del trabajo

- **Repositorio:** `https://github.com/joellmar/wattpath-app`
- **Ramas recientes analizadas:** `main` y la rama de automatizacion actual.
- **Commits recientes relevantes:**
  - `2db18a4 feat(devices): perfiles de simulacion de consumo y CRUD simulado`
  - `eff9456 feat(prod): activar simuladores en demo y pack de demostracion`
  - `d77851b fix(simulators): borrado en cascada, telemetria por perfil y panel multi-dispositivo`
  - `ee032fd fix(deploy): reiniciar nginx tras compose up para evitar 502`

El tablero Kanban se gestiona fuera del codigo fuente. En esta memoria se documenta el flujo usado en GitHub y se mantiene el repositorio como evidencia tecnica versionada.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
|---|---|---|---|
| Analisis y seguridad | HU-01 | Media | Registro/login con JWT y OAuth2 |
| IoT y persistencia | HU-02, HU-03 | Alta | MQTT, TimescaleDB y WebSocket |
| Tarifas y analitica | HU-04, HU-05, HU-06 | Alta | Calculo de coste, consumo fantasma y alertas |
| Frontend | HU-03, HU-04, HU-05, HU-06 | Media-alta | Dashboard, dispositivos, tarifas y alertas |
| Demo y despliegue | HU-08 | Media | Simuladores, Docker Compose y Hetzner |

---

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

El modelo combina tablas relacionales tradicionales con una hypertable para lecturas. La decision tiene sentido porque usuarios, dispositivos, tarifas y alertas son datos de negocio, mientras que `readings` crece de forma continua con el tiempo.

```mermaid
erDiagram
  users ||--o{ devices : owns
  users }o--|| tariffs : has_private_tariff
  devices ||--o{ readings : emits
  devices ||--o{ alerts : triggers
  tariffs ||--o{ periods : defines_energy_price
  tariffs ||--o{ tariff_contracted_powers : defines_power_limit
  tariff_calendar_slots }o--|| periods : resolves_period_code
```

Las tablas principales son:

- `users`: credenciales, rol y tarifa privada asignada.
- `devices`: medidores fisicos o simulados, MAC unica y propietario.
- `readings`: hypertable de TimescaleDB con clave compuesta `(time, device_id)`.
- `alerts`: avisos asociados a usuario y dispositivo.
- `tariffs`, `periods`, `tariff_contracted_powers`: contrato energetico.
- `tariff_calendar_slots`: calendario regulatorio que resuelve zona, mes, tipo de dia y hora local a periodo P1-P6.
- `federated_identities`: vinculo entre usuarios locales y proveedores OAuth2.

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
  Shelly[Shelly Plug S Gen 3] -->|MQTT 1883| Mosquitto[Eclipse Mosquitto]
  Mosquitto --> Spring[Spring Boot API]
  Spring --> Timescale[(PostgreSQL + TimescaleDB)]
  Spring -->|STOMP /ws-iot| Angular[Angular SPA]
  Angular -->|REST JSON /api/v1| Spring
  GitHub[GitHub Actions] --> Hetzner[VPS Hetzner + Docker Compose]
```

- **Backend:** Java 26, Spring Boot 4.0.5, Spring Security, Spring MVC, Spring Data JPA, Spring Integration MQTT, WebSocket STOMP y MapStruct.
- **Frontend:** Angular 21, TypeScript, PrimeNG, Tailwind CSS, RxJS, NgRx Signals y Chart.js.
- **Base de datos:** PostgreSQL con extension TimescaleDB para series temporales.
- **Mensajeria:** Mosquitto como broker MQTT.
- **Comunicacion:** REST JSON para operaciones de negocio; WebSocket STOMP para lecturas en vivo.

### 3.3. Diseno de interfaz

Las pantallas reales del proyecto se organizan por rutas:

| Ruta | Pantalla | Objetivo |
|---|---|---|
| `/login` | Acceso | Login local y botones OAuth2 |
| `/register` | Registro | Alta de usuario |
| `/dashboard` | Panel principal | Grafica, selector de dispositivo y metricas economicas |
| `/devices` | Dispositivos | Alta fisica/simulada, pack demo, edicion y borrado |
| `/tariffs` | Tarifas | Catalogo y tarifa privada |
| `/alerts` | Alertas | Listado y descarte de avisos |

### 3.4. Relacion entre historias y diseno

| Historia | Tablas | Codigo principal |
|---|---|---|
| HU-01 | `users`, `federated_identities` | `AuthController`, `SecurityConfig`, `JwtValidatorFilter`, `AuthService`, `authGuard` |
| HU-02 | `devices` | `DeviceController`, `DeviceService`, `DevicesComponent`, `TelemetryStore` |
| HU-03 | `readings` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `WebsocketService`, `DashboardComponent` |
| HU-04 | `tariffs`, `periods`, `tariff_contracted_powers`, `users` | `TariffController`, `UserTariffController`, `TariffStore`, `TariffComponent` |
| HU-05 | `readings`, `tariff_calendar_slots`, `periods` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService`, `DashboardComponent` |
| HU-06 | `alerts`, `devices`, `tariff_contracted_powers` | `AlertService`, `AlertController`, `AlertsComponent` |
| HU-08 | `devices`, `readings` | `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`, `SimulationProfileRegistry`, `DevicesComponent` |

---

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Area | Tecnologia |
|---|---|
| Backend | Java 26, Spring Boot 4.0.5, Maven Wrapper |
| Seguridad | Spring Security, JWT con `jjwt` 0.12.5, OAuth2 Client |
| Persistencia | Spring Data JPA, PostgreSQL, TimescaleDB |
| IoT | Spring Integration MQTT, Eclipse Paho v3, Mosquitto |
| Frontend | Angular 21, TypeScript 5.9, RxJS 7.8, NgRx Signals 21 |
| UI | PrimeNG 21, PrimeIcons, Tailwind CSS 4, Chart.js 4 |
| Calidad | Vitest, Maven tests, Biome |
| Despliegue | Docker Compose, Nginx, GitHub Actions, Hetzner VPS |

### 4.2. Desarrollo del backend

El backend expone una API REST bajo `/api/v1`. La seguridad se basa en JWT stateless; el `JwtValidatorFilter` valida el token y deja el `username` disponible como `Principal`. La propiedad de recursos se comprueba por usuario en controladores y servicios.

La logica de negocio se concentra en servicios:

- `DeviceService`: alta, reclamacion, simuladores y borrado seguro.
- `ReadingService`: persistencia de lecturas reales y simuladas.
- `ConsumptionService`: calculo de coste mediante deltas positivos del contador acumulado.
- `CalendarResolverService`: resolucion de periodo regulatorio segun zona, mes, tipo de dia y hora.
- `AlertService`: alertas por superar potencia contratada.

La gestion de errores se centraliza en `GlobalExceptionHandler`, que transforma excepciones de dominio, autenticacion e integridad en `ErrorResponse` JSON.

### 4.3. Desarrollo del frontend

El frontend usa componentes standalone y lazy loading en rutas. Las rutas privadas cuelgan de `MainLayoutComponent` y estan protegidas por `authGuard`.

El estado compartido se divide en dos stores:

- `TelemetryStore`: dispositivos, MAC seleccionada e historico de lecturas por MAC.
- `TariffStore`: catalogo, tarifa privada, indicadores de carga y mensajes de error.

La parte reactiva combina `signal`, `computed`, `effect`, formularios reactivos y `rxMethod`. El dashboard escucha cambios de MAC y tarifa para conectar WebSocket, cargar historial reciente y recalcular analiticas.

### 4.4. Control de versiones

El flujo observado en el historial reciente separa funcionalidades y arreglos en commits concretos. Los cambios mas importantes de la ultima evolucion son:

- Perfiles de simulacion y CRUD simulado.
- Pack de demostracion para crear simuladores por usuario.
- Refactor de simulacion para procesar cada dispositivo de forma aislada.
- Borrado en cascada de lecturas y alertas antes de eliminar un dispositivo.
- Reinicio de Nginx en despliegue para evitar errores 502 por cache de IP interna de Docker.

---

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Criterio validado | Evidencia en codigo |
|---|---|---|
| Login correcto e incorrecto | JWT valido o error 401 | `AuthController`, `GlobalExceptionHandler` |
| Acceso a ruta privada sin token | Redireccion a login | `authGuard`, `httpInterceptor` |
| Alta de simulador sin perfil | Error de validacion | `DeviceService.createSimulatedDevice` |
| Pack demo repetido | No duplica perfiles existentes | `DeviceService.createDemoSimulatorPack` |
| Borrado de dispositivo con lecturas | Elimina lecturas y alertas asociadas antes del device | `DeviceService.deleteById` |
| Dashboard con MAC seleccionada | Carga ultimas lecturas y abre WebSocket | `TelemetryStore`, `DashboardComponent` |
| Tarifa sin usuario en body | Se usa el `Principal` | `UserTariffController`, `UserTariffService` |
| Coste sin calendario seed | Devuelve 0 y no rompe la API | `ConsumptionService`, `CalendarResolverService` |
| Despliegue tras recrear contenedores | Nginx se reinicia para resolver IP nueva | `.github/workflows/deploy.yml` |

### 5.2. Manual de instalacion y uso

La instalacion local completa esta documentada en [`GUIA_DESPLIEGUE_LOCAL_WINDOWS.md`](../../GUIA_DESPLIEGUE_LOCAL_WINDOWS.md). El resumen tecnico es:

```bash
# Infraestructura local
docker compose --env-file .env up -d timescaledb mosquitto

# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm install --legacy-peer-deps
npm start
```

Para inicializar la base de datos se ejecutan los scripts SQL en este orden:

1. `backend/src/main/resources/db/dev-seed/00-extensions.sql`
2. `backend/src/main/resources/db/dev-seed/01-hypertable.sql`
3. `backend/src/main/resources/db/tariffs-td-schema.sql`
4. `backend/src/main/resources/db/seed-tariff-calendar-slots.sql`
5. Seeds de desarrollo si se trabaja en local.

### 5.3. Despliegue

El despliegue de produccion esta documentado en [`docs/deployment/hetzner-production.md`](../deployment/hetzner-production.md). El entorno usa:

- VPS Hetzner con Ubuntu 24.04.
- Docker Compose con TimescaleDB, Mosquitto, backend, frontend y Nginx.
- Certbot en el host para certificados Let's Encrypt.
- GitHub Actions para compilar frontend/backend y desplegar en cada `push` a `main`.
- Dominio de produccion: `https://wattimizer.com`.

---

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP queda cubierto: hay autenticacion, dispositivos, telemetria, dashboard, tarifas, coste economico, alertas, simuladores y despliegue. Los ultimos cambios refuerzan la demo publica porque permiten crear un pack de dispositivos simulados por usuario y comprobar el flujo completo sin hardware.

### 6.2. Dificultades encontradas

- **Series temporales:** Hibernate no crea hypertables, por eso se anade un script SQL manual.
- **Coste energetico real:** no basta con guardar W; se calcula el delta de `energy_total_kwh` entre lecturas consecutivas para evitar estimaciones pobres.
- **Tiempo real frontend:** se separa la carga inicial por REST del flujo vivo por WebSocket, evitando que la grafica empiece vacia si ya habia lecturas.
- **Despliegue Docker:** Nginx podia quedarse apuntando a una IP interna antigua despues de recrear contenedores; el workflow reinicia Nginx tras `docker compose up`.
- **Demo sin hardware:** la simulacion se implementa en backend para que use la misma persistencia, alertas y WebSocket que la telemetria real.

### 6.3. Mejoras futuras

- Ampliar la suscripcion MQTT para multiples Shelly sin dejar el topic hardcoded.
- Anadir TLS al broker MQTT o encapsularlo en VPN.
- Sustituir `spring.jpa.hibernate.ddl-auto=update` por migraciones versionadas.
- Crear continuous aggregates o politicas de retencion/compresion de TimescaleDB.
- Mejorar cancelacion de suscripciones HTTP en componentes Angular con `takeUntilDestroyed`.
- Anadir app movil o notificaciones push para alertas criticas.
- Ampliar el seed regulatorio a Canarias, Ceuta, Melilla y peajes 6.1TD/6.2TD.

---

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security, Spring Data JPA y Spring Integration.
- Documentacion oficial de Angular, RxJS y NgRx Signals.
- Documentacion de TimescaleDB sobre hypertables.
- Documentacion de Eclipse Mosquitto y MQTT.
- Circular CNMC 3/2020 y documentacion tarifaria usada para el calendario TD.
- Documentacion de Docker Compose, Nginx y GitHub Actions.

---

## 8. Anexos tecnicos

- [Anexo A - Controladores REST de Spring Boot](./anexo-a-backend-rest.md)
- [Anexo B - Frontend Angular, RxJS y NgRx](./anexo-b-frontend-angular.md)
- [Anexo C - Ingesta de telemetria MQTT](./anexo-c-telemetria-mqtt.md)
- [Anexo D - TimescaleDB y consultas analiticas](./anexo-d-timescaledb-analitica.md)
