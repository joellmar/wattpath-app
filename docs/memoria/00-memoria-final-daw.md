# Memoria tecnica del proyecto Wattimizer

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

El proyecto se presenta con el nombre comercial **Wattimizer**. La aplicacion esta orientada a la monitorizacion energetica de pequenas empresas mediante dispositivos IoT, calculo de costes electricos y deteccion de consumos anormales.

### 1.2. Descripcion del problema

Muchas pymes conocen el importe final de su factura electrica, pero no tienen una vision clara de que equipos generan el gasto, en que franjas se produce el mayor consumo o cuando se supera la potencia contratada. Esta falta de informacion provoca decisiones poco precisas: mantener maquinaria encendida fuera de horario, contratar potencias que no se ajustan al uso real o detectar tarde un consumo fantasma.

Wattimizer aborda ese problema conectando lecturas de potencia y energia de enchufes inteligentes con una plataforma web. El backend recibe telemetria, la almacena como serie temporal en TimescaleDB y aplica la tarifa del usuario para traducir kWh a euros. El frontend muestra el estado de cada dispositivo, graficas en tiempo real, costes estimados y alertas de maximetro.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una aplicacion web full-stack que permita a una empresa controlar el consumo electrico de sus dispositivos, estimar el coste economico asociado y detectar situaciones de riesgo como picos por encima de la potencia contratada.

#### Objetivos especificos

- Implementar autenticacion con JWT, registro convencional y login social mediante OAuth2.
- Gestionar dispositivos IoT fisicos y dispositivos simulados para poder probar el sistema sin hardware real.
- Ingerir telemetria asincrona con Spring Integration MQTT desde topics de dispositivos Shelly.
- Persistir las lecturas en PostgreSQL con TimescaleDB, usando la tabla `readings` como hypertable.
- Calcular coste total y consumo fantasma a partir de deltas de `energy_total_kwh`.
- Permitir que cada usuario asigne o modifique su tarifa privada sin alterar el catalogo maestro.
- Mostrar en Angular una grafica reactiva por dispositivo usando WebSocket STOMP y NgRx Signals.
- Generar alertas cuando una lectura supera la potencia contratada del periodo tarifario aplicable.

### 1.4. Tipos de usuarios

| Usuario | Uso principal | Restricciones |
| --- | --- | --- |
| Usuario empresa (`ROLE_USER`) | Consulta dashboard, vincula dispositivos, crea simuladores, asigna su tarifa y revisa alertas. | Solo accede a sus dispositivos, lecturas, tarifa privada y alertas. |
| Administrador (`ROLE_ADMIN`) | Mantiene el catalogo maestro de tarifas y puede usar el mismo panel funcional. | Las escrituras sobre `/api/v1/tariffs` requieren rol administrador. |
| Dispositivo IoT | Publica telemetria por MQTT. | No usa la API REST; el backend procesa sus mensajes desde el broker. |

## 2. Fase 1: analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades reales implementadas |
| --- | --- |
| Autenticacion | Login JWT, registro de usuario, registro admin con cabecera secreta, intercambio de ticket OAuth2. |
| Dispositivos | Listado por usuario, vinculacion por MAC, alta simulada, pack demo, edicion de nombre/estado/perfil, borrado seguro. |
| Telemetria | Lecturas MQTT desde `events/rpc` y `status/switch:0`, lecturas simuladas programadas, difusion STOMP por MAC. |
| Dashboard | Seleccion de dispositivo, historico reciente, grafica de potencia, coste del dia y consumo fantasma. |
| Tarifas | Catalogo maestro, tarifa privada por usuario, validacion de periodos 2.0TD/3.0TD/6.xTD. |
| Alertas | Generacion de alerta `OVERPOWER` y borrado de alertas propias. |
| Base de datos | Tabla `readings` como hypertable, calendario regulatorio por slots, consultas por intervalo temporal. |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
| --- | --- | --- | --- |
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos energeticos. | El registro valida email, contrasena y confirmacion; el login devuelve un JWT usado por el frontend. | MVP |
| HU-02 | Como usuario, quiero vincular un dispositivo por MAC para empezar a monitorizarlo. | `POST /api/v1/devices/claim` asocia el dispositivo al `Principal`; si pertenece a otro usuario, el servicio rechaza la operacion. | MVP |
| HU-03 | Como usuario, quiero crear dispositivos simulados para probar la aplicacion sin hardware. | `POST /api/v1/devices/simulated` genera una MAC `SIM...`, asigna propietario y perfil de consumo. | MVP |
| HU-04 | Como usuario, quiero ver lecturas en tiempo real para comprobar el consumo activo. | Angular se suscribe a `/topic/readings/{macAddress}` y mantiene las ultimas 20 muestras. | MVP |
| HU-05 | Como usuario, quiero calcular el coste del consumo de un periodo. | `/api/v1/analytics/cost` devuelve `totalCostEur` para una MAC y rango temporal autorizados. | MVP |
| HU-06 | Como usuario, quiero detectar consumo fantasma nocturno. | `/api/v1/analytics/ghost-consumption` calcula coste entre las 00:00 y 05:59 segun la zona de la tarifa. | MVP |
| HU-07 | Como usuario, quiero recibir avisos por exceso de potencia. | Al guardar una lectura, `AlertService` compara W convertidos a kW con la potencia contratada del periodo. | MVP |
| HU-08 | Como administrador, quiero mantener el catalogo de tarifas. | Los endpoints de escritura de `/api/v1/tariffs` estan protegidos con `ROLE_ADMIN`. | MVP |
| HU-09 | Como usuario, quiero asignar una tarifa propia desde una plantilla. | `UserTariffService` clona la plantilla y evita mutar el catalogo maestro. | MVP |
| HU-10 | Como usuario, quiero borrar un dispositivo sin dejar residuos. | `DeviceService.deleteById` elimina lecturas y alertas asociadas antes de borrar el dispositivo. | MVP |
| HU-11 | Como usuario, quiero cargar un pack demo para ensenar el sistema. | `POST /api/v1/devices/simulated/demo-pack` crea un simulador por perfil si el usuario no lo tiene ya. | Opcional |

### 2.3. Gestion del trabajo

- **Repositorio:** `https://github.com/joellmar/wattpath-app`
- **Ramas observadas en este analisis:** la documentacion se ha generado desde la rama de automatizacion basada en `main`.
- **Kanban:** para la memoria academica se debe adjuntar una captura del tablero usado en GitHub Projects o herramienta equivalente. Esta captura no se incluye en el repositorio porque depende del entorno visual del autor.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
| --- | --- | --- | --- |
| Autenticacion y seguridad | HU-01 | Media | Registro, login, JWT y control de roles. |
| Modelo energetico | HU-08, HU-09 | Alta | Tarifas, periodos, potencias contratadas y calendario regulatorio. |
| IoT y telemetria | HU-02, HU-04 | Alta | MQTT, persistencia de lecturas y WebSocket STOMP. |
| Simulacion | HU-03, HU-11 | Media | Perfiles sinteticos para pruebas sin Shelly fisico. |
| Analitica | HU-05, HU-06, HU-07 | Alta | Coste, consumo fantasma y alertas de maximetro. |
| Interfaz Angular | HU-02 a HU-11 | Media | Dashboard, dispositivos, tarifas y alertas. |

## 3. Fase 2: diseno tecnico

### 3.1. Diseno de base de datos

El modelo combina entidades relacionales clasicas con una tabla temporal especializada:

- `users`: usuarios autenticados, rol y tarifa asignada.
- `federated_identities`: relacion entre usuario local y proveedores OAuth2.
- `devices`: dispositivos fisicos o simulados, vinculados a un usuario.
- `readings`: lecturas de telemetria, convertida en hypertable de TimescaleDB.
- `alerts`: alertas asociadas a usuario y dispositivo.
- `tariffs`, `periods`, `tariff_contracted_powers`: contrato energetico y precios por periodo.
- `tariff_calendar_slots`: tabla regulatoria que resuelve zona, mes, tipo de dia y hora local a un periodo `P1`-`P6`.

```mermaid
erDiagram
    USERS ||--o{ DEVICES : posee
    USERS }o--|| TARIFFS : tiene_tarifa
    USERS ||--o{ ALERTS : recibe
    USERS ||--o{ FEDERATED_IDENTITIES : vincula
    DEVICES ||--o{ READINGS : genera
    DEVICES ||--o{ ALERTS : provoca
    TARIFFS ||--o{ PERIODS : define_precios
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : define_potencias
```

### 3.2. Arquitectura del sistema

| Capa | Tecnologia | Papel en el proyecto |
| --- | --- | --- |
| Frontend | Angular 21, RxJS, NgRx Signals, PrimeNG, Chart.js | Interfaz de usuario, formularios, graficas y estado reactivo. |
| Backend | Java 26, Spring Boot 4.0.5, Spring Security, JPA, Spring Integration MQTT | API REST, seguridad, ingestion IoT, reglas de negocio y eventos STOMP. |
| Base de datos | PostgreSQL + TimescaleDB | Persistencia relacional y almacenamiento de series temporales. |
| Mensajeria IoT | Eclipse Mosquitto + MQTT | Entrada asincrona de lecturas de dispositivos Shelly. |
| Tiempo real | WebSocket STOMP | Salida de lecturas y alertas desde backend hacia Angular. |
| Despliegue | Docker Compose, Nginx, GitHub Actions | Orquestacion de servicios y despliegue en servidor. |

### 3.3. Diseno de interfaz

Las pantallas reales del frontend se agrupan en:

- **Login y registro:** acceso con email/contrasena y callback OAuth.
- **Dashboard:** seleccion de MAC, grafica de potencia, coste del dia y coste fantasma.
- **Dispositivos:** alta fisica por MAC, alta simulada por perfil, pack demo, edicion y borrado.
- **Tarifas:** catalogo, asignacion de plantilla y edicion de precios/potencias.
- **Alertas:** tabla de incidencias de maximetro y accion para descartarlas.

### 3.4. Relacion entre historias y diseno

| Historia | Tablas principales | Codigo responsable |
| --- | --- | --- |
| HU-01 | `users`, `federated_identities` | `AuthController`, `AuthRegistrationService`, `OAuth2LoginTicketService`, `SecurityConfig` |
| HU-02 | `devices` | `DeviceController`, `DeviceService`, `DevicesComponent`, `TelemetryStore` |
| HU-03/HU-11 | `devices`, `readings` | `DeviceService`, `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor` |
| HU-04 | `readings` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `WebsocketService`, `TelemetryStore` |
| HU-05/HU-06 | `readings`, `tariffs`, `periods`, `tariff_calendar_slots` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService`, `DashboardComponent` |
| HU-07 | `alerts`, `tariff_contracted_powers` | `AlertService`, `AlertController`, `AlertsComponent` |
| HU-08/HU-09 | `tariffs`, `periods`, `tariff_contracted_powers`, `users` | `TariffController`, `UserTariffController`, `TariffService`, `UserTariffService`, `TariffStore` |

## 4. Fase 3: implementacion y desarrollo

### 4.1. Tecnologias utilizadas

- **Java:** 26.
- **Spring Boot:** 4.0.5.
- **MapStruct:** 1.6.3.
- **JWT:** `jjwt` 0.12.5.
- **MQTT:** Spring Integration MQTT y Eclipse Paho 1.2.5.
- **Angular:** 21.x.
- **NgRx Signals:** 21.1.0.
- **RxJS:** 7.8.x.
- **STOMP:** `@stomp/rx-stomp` 2.4.0 y `@stomp/stompjs` 7.3.0.
- **UI:** PrimeNG 21.1.7 y Chart.js 4.5.1.
- **Base de datos:** PostgreSQL con TimescaleDB.

### 4.2. Desarrollo del backend

El backend separa controladores REST, servicios de negocio, repositorios y mappers. La seguridad se basa en sesiones stateless con JWT; los endpoints publicos son login, registro, intercambio OAuth y WebSocket. El resto exige usuario autenticado, y las escrituras sobre el catalogo de tarifas requieren `ROLE_ADMIN`.

Las decisiones principales son:

- Usar el `Principal` como fuente de propiedad para evitar que el cliente envie `userId`.
- Clonar tarifas del catalogo cuando se asignan a un usuario, evitando modificar plantillas globales.
- Guardar lecturas en `readings` con clave compuesta `(time, device_id)` porque cada muestra pertenece a un instante y un dispositivo.
- Separar la ingestion MQTT de la emision al frontend: MQTT entra por Spring Integration y STOMP sale por `TelemetryBroadcaster`.
- Simular dispositivos dentro del backend para poder probar demo, dashboard, costes y alertas sin depender de un enchufe fisico.

### 4.3. Desarrollo del frontend

Angular usa componentes standalone y estado centralizado con NgRx Signals. `TelemetryStore` guarda dispositivos, MAC seleccionada e historico por MAC; `TariffStore` guarda catalogo, tarifa privada, estados de carga y mensajes de error.

El dashboard no consulta todos los datos continuamente. Primero pide un historico corto por HTTP y despues se queda escuchando el WebSocket del dispositivo seleccionado. Esa mezcla reduce latencia inicial y evita refrescos manuales.

### 4.4. Control de versiones

Los cambios recientes analizados incluyen:

- `feat(devices): perfiles de simulacion de consumo y CRUD simulado`
- `feat(prod): activar simuladores en demo y pack de demostracion`
- `fix(simulators): borrado en cascada, telemetria por perfil y panel multi-dispositivo`
- `fix(deploy): reiniciar nginx tras compose up para evitar 502`

Estos commits muestran un flujo por incrementos: primero se implementan perfiles y UI de simuladores, despues se habilita el pack demo en produccion y finalmente se corrigen casos de persistencia, panel multi-dispositivo y despliegue.

## 5. Fase 4: pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Tipo | Validacion |
| --- | --- | --- |
| `DeviceServiceTest.createSimulatedDeviceAssignsOwnerProfileAndSyntheticMac` | Unit backend | El simulador recibe propietario, perfil y MAC sintetica unica. |
| `DeviceServiceTest.deleteByIdRemovesReadingsAndAlertsBeforeDevice` | Unit backend | El borrado elimina lecturas y alertas antes del dispositivo. |
| `IotTelemetrySimulationJobTest.publishSimulatedTelemetryContinuesWhenOneDeviceFails` | Unit backend | Un fallo en un simulador no detiene el tick del resto. |
| `SimulationProfileRegistryTest` | Unit backend | Cada perfil de consumo calcula potencia valida. |
| `ConsumptionServiceTest` | Unit backend | Coste y consumo fantasma se calculan sobre deltas positivos. |
| `devices.component.spec.ts` | Unit frontend | El formulario diferencia alta fisica y simulada. |
| `dashboard.component.spec.ts` | Unit frontend | El dashboard responde a la existencia o ausencia de tarifa. |
| `tariff.component.spec.ts` | Unit frontend | El formulario tarifario respeta periodos y validaciones. |

### 5.2. Manual de instalacion y uso tecnico

Instalacion local resumida:

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm install
npm start
```

Para un entorno completo hacen falta tambien PostgreSQL/TimescaleDB y Mosquitto. La guia detallada de despliegue local se encuentra en `GUIA_DESPLIEGUE_LOCAL_WINDOWS.md` y la guia de produccion en `docs/deployment/hetzner-production.md`.

Orden recomendado de base de datos:

1. Arrancar backend para que Hibernate cree tablas.
2. Ejecutar `db/dev-seed/00-extensions.sql`.
3. Ejecutar `db/dev-seed/01-hypertable.sql` antes de recibir telemetria.
4. Ejecutar `db/tariffs-td-schema.sql`.
5. Cargar usuarios, tarifas, calendario y simuladores segun el entorno.

### 5.3. Despliegue

El despliegue usa Docker Compose con servicios para base de datos TimescaleDB, broker MQTT, backend, frontend/Nginx y certificados. Los commits recientes incluyen una correccion para reiniciar Nginx tras `docker compose up`, evitando errores 502 por cache de upstream cuando los contenedores cambian de IP interna.

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP esta cubierto en sus partes principales: autenticacion, dispositivos, telemetria, dashboard, tarifas, analitica y alertas. La simulacion amplifica el valor del proyecto porque permite demostrarlo sin depender siempre de hardware fisico.

### 6.2. Dificultades encontradas

- **Series temporales:** Hibernate no crea hypertables, por eso se usa un script SQL posterior.
- **Tarifas reguladas:** los periodos no son simples rangos horarios fijos; dependen de zona, mes, tipo de dia y peaje.
- **Tiempo real:** el frontend necesita combinar historico HTTP y WebSocket para evitar pantallas vacias al entrar.
- **Borrado de dispositivos:** habia que eliminar lecturas y alertas antes para respetar claves foraneas.
- **Simuladores:** se separo el procesado por dispositivo en transacciones independientes para que un fallo no detenga todo el tick.

### 6.3. Mejoras futuras

- Anadir politicas de retencion y compresion de TimescaleDB cuando el volumen de lecturas crezca.
- Incorporar agregados continuos o endpoints con `time_bucket` para graficas de largo plazo.
- Persistir tickets OAuth en Redis si se despliega en varias instancias.
- Incorporar festivos nacionales/autonomicos reales en `tariff_calendar_slots`.
- Anadir notificaciones push o email para alertas criticas.
- Crear una app movil ligera para consulta rapida de consumos y alertas.

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security y Spring Integration MQTT.
- Documentacion oficial de Angular, RxJS y NgRx Signals.
- Documentacion oficial de TimescaleDB sobre hypertables.
- Documentacion de Eclipse Mosquitto y Eclipse Paho.
- Circular CNMC 3/2020 para estructura de peajes y periodos electricos.
- Codigo fuente del repositorio `joellmar/wattpath-app`, analizado en la rama actual.
