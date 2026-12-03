# Memoria técnica del proyecto DAW: Wattimizer

## 1. Introducción y justificación

### 1.1. Titulo del proyecto

**Wattimizer** es una aplicación web B2B para monitorizar consumo eléctrico mediante dispositivos IoT, transformar lecturas de potencia y energía en coste económico y ayudar a una empresa a detectar picos de potencia o consumos fantasma.

### 1.2. Descripcion del problema

Muchas pequeñas empresas conocen el importe final de la factura eléctrica, pero no tienen una lectura clara de que dispositivos provocan ese gasto ni en que momentos se producen los picos. Está falta de información hace difícil ajustar potencias contratadas, detectar equipos encendidos de madrugada o justificar una decisión energética con datos.

El proyecto resuelve ese problema conectando enchufes inteligentes tipo Shelly a un backend Spring Boot. Las lecturas llegan por MQTT, se guardan en una base de datos TimescaleDB y se muestran en Angular casi en tiempo real mediante WebSocket STOMP. Además, la aplicación permite configurar tarifas 2.0TD y 3.0TD con precios por periodo para estimar costes reales.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una plataforma web capaz de registrar dispositivos IoT, almacenar su telemetría eléctrica y presentar al usuario información economica util sobre su consumo.

#### Objetivos especificos

- Implementar autenticación con JWT y OAuth2 social para proteger los datos de cada usuario.
- Crear una API REST en Spring Boot para usuarios, dispositivos, lecturas, alertas, tarifas y analitica.
- Ingerir telemetría asíncrona con Spring Integration MQTT desde Mosquitto.
- Guardar lecturas temporales en TimescaleDB usando la tabla `readings` como hypertable.
- Mostrar en Angular un panel con gráfica de potencia, coste del dia y consumo fantasma.
- Permitir registrar dispositivos físicos o simulados para facilitar demostraciones sin depender siempre de hardware real.
- Generar alertas cuando una lectura supera la potencia contratada del periodo tarifario aplicable.
- Desplegar la aplicación con Docker Compose, Nginx y un flujo CI/CD hacia un VPS de Hetzner.

### 1.4. Tipos de usuarios

| Usuario | Uso principal | Capacidades en el código |
|---|---|---|
| Usuario empresa (`ROLE_USER`) | Gestiónar sus propios dispositivos y tarifa | Accede a dashboard, dispositivos, alertas y contrato tarifario propio. |
| Administrador (`ROLE_ADMIN`) | Mantener el catalogo maestro de tarifas | Puede crear, editar y borrar plantillas de tarifa en `/api/v1/tariffs`. |
| Sistema IoT | Enviar telemetría desde broker MQTT | Publica mensajes en topics Shelly consumidos por Spring Integration. No es un usuario de interfaz. |

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades implementadas |
|---|---|
| Autenticación | Login por usuario y contraseña, registro, intercambio de ticket OAuth2, roles en JWT. |
| Dispositivos | Listado por usuario, vinculacion por MAC, creacion de simuladores, pack de demostracion, edicion, encendido logico y borrado seguro. |
| Telemetría | Recepcion MQTT, persistencia de lecturas, histórico reciente, ultima lectura y broadcast por WebSocket. |
| Dashboard | Gráfica de potencia, selector multi-dispositivo, coste diario, coste fantasma y aviso si falta tarifa. |
| Tarifas | Catalogo maestro, contrato privado del usuario, precios por periodo y potencias contratadas por periodo. |
| Alertas | Generación de alertas de maxímetro y descarte por usuario propietario. |
| Despliegue | Docker Compose, Nginx, Mosquitto, TimescaleDB, GitHub Actions y guía de despliegue en Hetzner. |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero iniciar sesión para acceder a mis datos energeticos. | Login devuelve JWT; las rutas privadas quedan bloqueadas sin token; un 401 limpia la sesión en Angular. | Imprescindible |
| HU-02 | Como usuario, quiero registrar un dispositivo físico por MAC para vincularlo a mi cuenta. | El formulario valida 12 caracteres hexadecimales; el backend usa `/api/v1/devices/claim`; no permite reclamar dispositivos de otra cuenta. | Imprescindible |
| HU-03 | Como usuario, quiero ver lecturas recientes de un dispositivo para interpretar su consumo. | El dashboard carga `/api/v1/readings/device/{mac}/recent`; el grafico muestra hasta 20 puntos; el WebSocket actualiza la serie. | Imprescindible |
| HU-04 | Como usuario, quiero configurar mi tarifa para calcular costes. | Se puede asignar una plantilla o editar contrato propio; el dashboard solo calcula costes si `TariffStore.hasMyTariff` es verdadero. | Imprescindible |
| HU-05 | Como administrador, quiero mantener el catalogo de tarifas. | Solo `ROLE_ADMIN` puede hacer POST/DELETE sobre `/api/v1/tariffs`; los usuarios autenticados pueden leer el catalogo. | Imprescindible |
| HU-06 | Como usuario, quiero recibir alertas si supero potencia contratada. | `AlertService.checkPowerThreshold` resuelve periodo, compara kW contra contrato y guarda alerta `OVERPOWER`. | Imprescindible |
| HU-07 | Como usuario, quiero ver el coste fantasma nocturno. | `/api/v1/analytics/ghost-consumption` filtra lecturas entre 00:00 y 05:59 hora local del contrato. | Opcional |
| HU-08 | Como desarrollador, quiero crear simuladores para probar sin hardware. | Existen perfiles `SimulationProfile`; el job programado genera lecturas y el pack demo crea un simulador por perfil. | Imprescindible para demo |
| HU-09 | Como usuario, quiero borrar un dispositivo sin dejar datos huerfanos. | `DeviceService.deleteById` elimina lecturas y alertas relacionadas antes de borrar el dispositivo. | Imprescindible |

### 2.3. Gestión del trabajo

- **Repositorio:** <https://github.com/joellmar/wattpath-app>
- **Flujo usado:** commits pequenos en `main`, con ramás de trabajo para documentación y despliegue cuando procede.
- **Tablero Kanban:** el proyecto se organiza con columnas equivalentes a backlog, por hacer, en progreso, revisión y hecho. La evidencia visual del tablero pertenece a la entrega académica externa y no se versiona dentro del repositorio.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
|---|---|---|---|
| Analisis y autenticación | HU-01 | Media | Base de seguridad JWT/OAuth2. |
| Modelo energetico | HU-04, HU-05 | Alta | Tarifas, periodos y calendario regulatorio. |
| Ingestá IoT | HU-02, HU-03 | Alta | MQTT, lecturas y WebSocket. |
| Analitica y alertas | HU-06, HU-07 | Alta | Coste, consumo fantasma y maxímetro. |
| Simuladores y demo | HU-08 | Media | Perfiles de consumo y pack demo. |
| Robustez y despliegue | HU-09 | Media | Borrado seguro, Docker, Nginx y CI/CD. |

## 3. Fase 2: Diseño técnico

### 3.1. Diseño de base de datos

El modelo combina tablas relacionales normales con una hypertable de TimescaleDB:

```mermaid
erDiagram
    users ||--o{ devices : owns
    users }o--|| tariffs : contract
    tariffs ||--o{ periods : prices
    tariffs ||--o{ tariff_contracted_powers : limits
    devices ||--o{ readings : telemetry
    users ||--o{ alerts : receives
    devices ||--o{ alerts : triggers
    users ||--o{ federated_identities : oauth
```

La tabla temporal principal es `readings`, con clave compuestá por `time` y `device_id`. Después de que Hibernate cree la tabla, el script `backend/src/main/resources/db/dev-seed/01-hypertable.sql` ejecuta `create_hypertable('readings', 'time')`.

El detalle completo de tablas, claves, restricciones y consultas se desarrolla en [Anexo D](./anexo-d-timescaledb-analitica.md).

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
    A[Angular 21] -->|HTTP JSON /api/v1| B[Spring Boot 4]
    A -->|STOMP WebSocket /ws-iot| B
    C[Shelly / Mosquitto] -->|MQTT| B
    B -->|JPA| D[(PostgreSQL + TimescaleDB)]
    B -->|Simple Broker /topic| A
```

- **Backend:** Java 26, Spring Boot 4.0.5, Spring MVC, Spring Security, JPA, Spring Integration MQTT y WebSocket STOMP.
- **Frontend:** Angular 21, componentes standalone, Signals, RxJS, `@ngrx/signals`, PrimeNG y Chart.js.
- **Comunicacion:** REST JSON para operaciones de negocio; MQTT para entrada de telemetría; WebSocket STOMP para refresco en tiempo real.
- **Despliegue:** Docker Compose con servicios `timescaledb`, `mosquitto`, `backend`, `frontend` y `nginx`.

### 3.3. Diseño de interfaz

Los wireframes no están versionados como imagenes separadas, pero la interfaz implementada se organiza en estas pantallas:

| Pantalla | Componente Angular | Intencion de diseño |
|---|---|---|
| Login / Registro | `login.component`, `register.component` | Acceso simple con credenciales u OAuth2. |
| Dashboard | `dashboard.component` | Vista principal con gráfica, metricas economicas y selector de dispositivo. |
| Dispositivos | `devices.component` | Tabla CRUD, alta fisica, simuladores y dialogos de detalle/edicion. |
| Tarifas | `tariff.component` | Gestión de catalogo para admin y contrato propio para usuario. |
| Alertas | `alerts.component` | Historial de incidencias y descarte controlado. |

### 3.4. Relacion entre historias y diseño

| Historia | Tablas | Código principal |
|---|---|---|
| HU-01 | `users`, `federated_identities` | `AuthController`, `SecurityConfig`, `SessionStorageService`, `httpInterceptor`. |
| HU-02 | `devices` | `DeviceController`, `DeviceService`, `DevicesComponent`. |
| HU-03 | `readings`, `devices` | `ReadingController`, `TelemetryStore`, `WebsocketService`, `DashboardComponent`. |
| HU-04 | `tariffs`, `periods`, `tariff_contracted_powers`, `users` | `UserTariffController`, `TariffStore`, `TariffComponent`. |
| HU-05 | `tariffs`, `periods`, `tariff_contracted_powers` | `TariffController`, `TariffService`, rol `ROLE_ADMIN`. |
| HU-06 | `alerts`, `readings`, `tariff_calendar_slots` | `AlertService`, `CalendarResolverService`, `AlertsComponent`. |
| HU-07 | `readings`, `tariffs` | `ConsumptionController`, `ConsumptionService`, `DashboardComponent`. |
| HU-08 | `devices`, `readings` | `SimulationProfile`, `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`. |
| HU-09 | `devices`, `readings`, `alerts` | `DeviceService.deleteById`, `ReadingRepository.deleteAllByDeviceMacAddress`, `AlertRepository.deleteByDeviceId`. |

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Area | Tecnologia |
|---|---|
| Backend | Java 26, Spring Boot 4.0.5, Spring Security, Spring Data JPA, Spring Integration MQTT, MapStruct, Lombok. |
| Frontend | Angular 21, TypeScript 5.9, RxJS 7.8, `@ngrx/signals`, PrimeNG 21, Chart.js 4, TailwindCSS 4. |
| Datos | PostgreSQL 17 con TimescaleDB, Hibernate `ddl-auto=update` y scripts SQL complementarios. |
| IoT | Eclipse Mosquitto 2.1.2 y mensajes MQTT de Shelly Plug S Gen3. |
| Despliegue | Docker Compose, Nginx, Certbot, GitHub Actions, VPS Hetzner Ubuntu 24.04. |

### 4.2. Desarrollo del backend

El backend separa controladores REST, servicios de negocio, repositorios JPA y mappers. La seguridad se basa en JWT stateless; los endpoints publicos son autenticación, OAuth2 y el handshake WebSocket. Las operaciones sensibles usan `Principal` para obtener el usuario del token y evitar que el cliente envie IDs de usuario.

La telemetría se guarda como `Reading` y se emite después por STOMP. Las alertas se calculan después de cada lectura, usando el periodo tarifario aplicable y la potencia contratada del contrato del usuario.

El detalle de endpoints y DTOs está en [Anexo A](./anexo-a-backend-rest.md), y la ingesta MQTT en [Anexo C](./anexo-c-telemetria-mqtt.md).

### 4.3. Desarrollo del frontend

Angular usa componentes standalone y lazy loading. El estado compartido no se ha resuelto con reducers clasicos, sino con `signalStore`, `computed` y `rxMethod`. Esto encaja bien con una interfaz que mezcla datos de REST y eventos WebSocket: el store conserva el histórico por MAC, limita la gráfica a 20 puntos y reactiva la suscripcion cuando cambia el dispositivo seleccionado.

La explicacion completa de componentes, servicios, RxJS y NgRx Signals está en [Anexo B](./anexo-b-frontend-angular.md).

### 4.4. Control de versiones

Los últimos commits reflejan una evolucion incremental:

- `feat(devices): perfiles de simulacion de consumo y CRUD simulado`: incorpora perfiles de consumo, entidad `SimulationProfile`, formularios de alta simulada y tests.
- `feat(prod): activar simuladores en demo y pack de demostracion`: permite crear un pack de demostracion y habilita simulacion en producción por variable de entorno.
- `fix(simulators): borrado en cascada, telemetría por perfil y panel multi-dispositivo`: extrae `SimulatedTelemetryProcessor`, evita fallos cruzados entre simuladores, borra lecturas/alertas antes del dispositivo y mejora el dashboard multi-dispositivo.
- `fix(deploy): reiniciar nginx tras compose up para evitar 502`: reinicia el proxy después de recrear contenedores para resolver nuevas IP internas.

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Archivo o mecanismo | Validacion |
|---|---|---|
| Contexto Spring | `JwtAuthBackendDemoApplicationTests.java` | Existe como test de carga de contexto, pero está anotado con `@Disabled`; no se cuenta como validación activa. |
| Coste energetico | `ConsumptionServiceTest.java` | Deltas positivos de energía y coste por periodo. |
| Dispositivos | `DeviceServiceTest.java` | Simuladores, pack demo, claim y borrado seguro. |
| Simulacion IoT | `IotTelemetrySimulationJobTest.java`, `SimulationProfileRegistryTest.java` | Perfiles de potencia y generación periodica. |
| Tarifas | `TariffServiceTest.java`, `UserTariffServiceTest.java` | Catalogo y contrato privado. |
| Sesión Angular | `session-storage.service.spec.ts` | Expiracion de JWT y roles. |
| Tarifas Angular | `tariff.service.spec.ts`, `tariff.component.spec.ts` | Respuestas 204 y formularios. |
| Dashboard/dispositivos Angular | `dashboard.component.spec.ts`, `devices.component.spec.ts` | Seleccion multi-dispositivo y flujos de alta simulada. |
| CI/CD | `.github/workflows/deploy.yml` | Compila Angular y empaqueta Spring Boot con `-DskipTests`; valida build/despliegue, no ejecución de tests backend. |

### 5.2. Manual de instalacion y uso basico

#### Levantar en local con Docker

```bash
cp .env.example .env
docker compose --env-file .env up -d --build
```

Tras levantar el backend por primera vez, los scripts de base de datos se aplican según la guía del repositorio para crear extensiones, convertir `readings` en hypertable y cargar seeds de usuarios, dispositivos y calendario tarifario.

#### Frontend en desarrollo

```bash
cd frontend
npm ci
npm start
```

El proxy `frontend/proxy.conf.json` redirige `/api`, `/oauth2` y `/ws-iot` al backend local.

#### Backend en desarrollo

```bash
cd backend
./mvnw spring-boot:run
```

Las variables sensibles se inyectan por entorno. La documentación no incluye valores reales de secretos.

### 5.3. Despliegue

El despliegue de producción documentado usa un VPS Hetzner con Ubuntu 24.04, Docker Compose y Nginx. La guía principal está en [`docs/deployment/hetzner-production.md`](../deployment/hetzner-production.md).

El workflow de GitHub Actions se ejecuta en `push` a `main`, compila Angular con Node 22, empaqueta Spring Boot con Java 26 y actualiza el servidor por SSH. Después de `docker compose up -d --build`, reinicia Nginx para evitar errores 502 por cache de IPs internas.

## 6. Conclusiones y líneas futuras

### 6.1. Grado de cumplimiento

El MVP queda cubierto: hay autenticación, gestión de dispositivos, telemetría real/simulada, dashboard, tarifas, alertas, almacenamiento temporal y despliegue automatizado. La parte de simuladores mejora la defensa del proyecto porque permite demostrar la aplicación sin depender de un enchufe físico conectado en ese momento.

### 6.2. Dificultades encontradas

- **Sincronizacion IoT:** se separo MQTT real de simulacion interna para evitar acoplar la demo al broker.
- **Series temporales:** Hibernate no crea hypertables, por lo que se documento un script SQL posterior a la creacion de tablas.
- **Multi-dispositivo:** el dashboard paso a mantener histórico por MAC para no mezclar lecturas de equipos distintos.
- **Borrado seguro:** se ajusto `DeviceService.deleteById` para borrar primero lecturas y alertas asociadas.
- **Despliegue con Nginx:** se detecto que recrear contenedores podia cambiar IPs internas; el workflow reinicia Nginx tras el `compose up`.

### 6.3. Mejoras futuras

- Sustituir el topic MQTT fijo por una configuración multi-dispositivo.
- Autenticar suscripciones STOMP con JWT para no depender solo del conocimiento de la MAC.
- Mover consultas analiticas pesadas a SQL con `time_bucket` o agregados continuos de TimescaleDB.
- Añadir políticas de retención y compresión para lecturas antiguas.
- Conectar las alertas en tiempo real al frontend mediante `/topic/alerts/{username}`.
- Crear una app movil ligera para consultar consumo fuera del navegador.

## 7. Bibliografia y recursos

- Documentación oficial de Spring Boot, Spring Security, Spring Integration MQTT y Spring Data JPA.
- Documentación oficial de Angular, RxJS, Angular Signals y NgRx Signals.
- Documentación de TimescaleDB sobre hypertables.
- Documentación de Eclipse Mosquitto.
- Documentación de PrimeNG y Chart.js.
- Código fuente real del repositorio `joellmar/wattpath-app`.
