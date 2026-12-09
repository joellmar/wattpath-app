# Memoria tecnica del proyecto DAW: Wattimizer

Este documento resume la memoria final del proyecto **Wattimizer** y enlaza los
anexos tecnicos que desarrollan el codigo real del repositorio. La finalidad es
que sirva como base directa para la entrega academica del modulo de Proyecto
Intermodular de Desarrollo de Aplicaciones Web.

## Indice de anexos tecnicos

- [Anexo A. Backend REST con Spring Boot](./anexo-a-backend-rest.md)
- [Anexo B. Frontend Angular, RxJS y NgRx Signals](./anexo-b-frontend-angular.md)
- [Anexo C. Ingesta de telemetria MQTT y simulacion IoT](./anexo-c-telemetria-mqtt.md)
- [Anexo D. TimescaleDB y consultas analiticas](./anexo-d-timescaledb-analitica.md)

---

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una aplicacion web para monitorizar consumo electrico en tiempo
real y traducirlo a impacto economico mediante tarifas electricas configurables.

### 1.2. Descripcion del problema

Muchas pequenas empresas tienen contratado un suministro electrico que no revisan
con detalle. Ven la factura al final del mes, pero no saben que dispositivo ha
provocado un pico de potencia, cuanto cuesta mantener equipos encendidos fuera
del horario laboral o si la potencia contratada es coherente con su uso real.

El problema no es solo medir kWh. El valor practico esta en unir tres datos:

1. la telemetria que llega del enchufe inteligente,
2. el contrato electrico del usuario,
3. el momento exacto en el que se produce el consumo.

Wattimizer resuelve esa necesidad con una plataforma B2B sencilla: registra
dispositivos IoT, guarda lecturas temporales, calcula costes por periodo y avisa
cuando hay riesgo de superar la potencia contratada.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una aplicacion web full-stack que permita a un usuario autenticado
controlar sus dispositivos electricos, visualizar su consumo y estimar el coste
economico de ese consumo segun su tarifa.

#### Objetivos especificos

- Implementar autenticacion con JWT y OAuth2 para proteger las rutas privadas.
- Registrar dispositivos fisicos por MAC y dispositivos simulados para modo demo.
- Ingerir telemetria asincrona desde MQTT usando Spring Integration.
- Persistir lecturas temporales en PostgreSQL con TimescaleDB.
- Calcular coste total y consumo fantasma a partir del odometro acumulado en kWh.
- Gestionar tarifas TD con precios por periodo y potencia contratada por periodo.
- Mostrar en Angular una grafica reactiva alimentada por WebSocket STOMP.
- Generar alertas cuando una lectura supera la potencia contratada aplicable.
- Desplegar la aplicacion con Docker Compose, Nginx y GitHub Actions.

### 1.4. Tipos de usuarios

| Usuario | Uso principal | Permisos reales en el codigo |
|---|---|---|
| Usuario de empresa | Consulta panel, registra dispositivos, asigna tarifa y revisa alertas. | Rutas autenticadas con `ROLE_USER`. |
| Administrador | Mantiene el catalogo maestro de tarifas y puede crear cuentas admin. | Escritura en `/api/v1/tariffs/**` con `ROLE_ADMIN`; alta admin con cabecera `X-Wattimizer-Admin-Secret`. |
| Visitante demo registrado | Prueba la aplicacion sin hardware real. | Crea simuladores propios mediante `/api/v1/devices/simulated` o `/simulated/demo-pack`. |

---

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades implementadas | Ficheros principales |
|---|---|---|
| Autenticacion | Login, registro, registro admin, intercambio de ticket OAuth2 por JWT. | `AuthController.java`, `SecurityConfig.java`, `AuthService.ts` |
| Dispositivos | Listado por usuario, alta fisica por claim, simuladores, pack demo, edicion y borrado seguro. | `DeviceController.java`, `DeviceService.java`, `DevicesComponent` |
| Telemetria | Lecturas MQTT, lecturas simuladas, historico reciente y actualizacion en tiempo real. | `MqttConfig.java`, `DeviceMessageHandler.java`, `TelemetryStore` |
| Tarifas | Catalogo global, tarifa privada de usuario, precios por periodo y potencias contratadas. | `TariffController.java`, `UserTariffController.java`, `TariffComponent` |
| Analitica | Coste total por intervalo y coste de consumo fantasma. | `ConsumptionController.java`, `ConsumptionService.java`, `ReadingRepository.java` |
| Alertas | Aviso por exceso de potencia contratada y descarte por usuario. | `AlertService.java`, `AlertController.java`, `AlertsComponent` |
| Despliegue | Contenedores, Nginx, certificados, Mosquitto y CI/CD a Hetzner. | `docker-compose.yml`, `.github/workflows/deploy.yml`, `docs/deployment/hetzner-production.md` |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos. | El login devuelve un JWT; las rutas privadas rechazan peticiones sin token. | Imprescindible |
| HU-02 | Como usuario, quiero vincular un enchufe por MAC para verlo en mi panel. | `/api/v1/devices/claim` asocia el dispositivo al `Principal`; si pertenece a otro usuario, se rechaza. | Imprescindible |
| HU-03 | Como usuario, quiero ver lecturas recientes del dispositivo seleccionado. | El panel carga `/readings/device/{mac}/recent` y despues escucha `/topic/readings/{mac}`. | Imprescindible |
| HU-04 | Como usuario, quiero configurar mi tarifa para calcular costes. | Se puede clonar una plantilla o guardar un contrato privado en `/users/me/tariff`. | Imprescindible |
| HU-05 | Como usuario, quiero saber el coste del dia y el consumo fantasma. | El dashboard llama a `/analytics/cost` y `/analytics/ghost-consumption` con MAC e intervalo ISO. | Imprescindible |
| HU-06 | Como usuario, quiero recibir alertas si supero potencia contratada. | `AlertService` resuelve el periodo y crea una alerta si `powerW / 1000` supera el limite. | Imprescindible |
| HU-07 | Como administrador, quiero mantener el catalogo maestro de tarifas. | Solo `ROLE_ADMIN` puede crear, actualizar o borrar en `/api/v1/tariffs`. | Imprescindible |
| HU-08 | Como visitante demo, quiero probar la app sin hardware Shelly. | El pack demo crea un simulador por perfil y el job genera lecturas cada 5 segundos. | Opcional de valor alto |
| HU-09 | Como usuario, quiero apagar o editar simuladores desde la web. | `PUT /api/v1/devices/{id}` actualiza nombre, estado y perfil si el dispositivo es simulado. | Opcional |
| HU-10 | Como usuario, quiero eliminar un dispositivo sin dejar datos colgando. | `DeviceService.deleteById` elimina lecturas y alertas antes de borrar el dispositivo. | Imprescindible |

### 2.3. Gestion del trabajo

- **Repositorio:** <https://github.com/joellmar/wattpath-app>
- **Flujo observado:** la rama `main` contiene commits funcionales pequenos y
  descriptivos, por ejemplo cambios recientes de simuladores, borrado seguro,
  guia de despliegue y correccion de Nginx tras `docker compose up`.
- **Kanban:** la captura del tablero no esta versionada en el repositorio. En la
  memoria final conviene adjuntarla como evidencia externa con columnas
  Backlog, Por hacer, En progreso, En revision y Hecho.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
|---|---|---|---|
| Autenticacion y base | HU-01 | Media | Sesion JWT, OAuth2 y proteccion de rutas. |
| Dispositivos e IoT | HU-02, HU-03 | Alta | Modelo de dispositivos, MQTT y WebSocket. |
| Tarifas y analitica | HU-04, HU-05, HU-06 | Alta | Calendario TD, calculo de costes y alertas. |
| Experiencia frontend | HU-03, HU-04, HU-08, HU-09 | Media | Dashboard, formularios y stores reactivos. |
| Persistencia temporal | HU-03, HU-05, HU-10 | Alta | Hypertable `readings` y consultas por intervalo. |
| Despliegue | Todas | Media | Docker Compose, Nginx, Mosquitto y CI/CD. |

---

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

El modelo separa datos de negocio, contratos electricos y series temporales. La
tabla mas sensible es `readings`, porque almacena telemetria y se convierte en
hypertable de TimescaleDB por la columna `time`.

```mermaid
erDiagram
    USERS ||--o{ DEVICES : owns
    USERS }o--|| TARIFFS : has_private_tariff
    USERS ||--o{ ALERTS : receives
    DEVICES ||--o{ READINGS : emits
    DEVICES ||--o{ ALERTS : triggers
    TARIFFS ||--o{ PERIODS : prices
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : limits
    TARIFF_CALENDAR_SLOTS }o--o{ PERIODS : resolves_period_code
```

Resumen relacional:

- `users`: usuario, contrasena cifrada, rol, estado activo y tarifa asociada.
- `devices`: nombre, MAC unica, propietario, estado encendido/apagado y perfil de simulacion.
- `readings`: clave compuesta por `time` y `device_id`, potencia en W, kWh acumulados y estado.
- `alerts`: alerta asociada a usuario y dispositivo.
- `tariffs`: contrato o plantilla tarifaria con mercado, peaje y zona geografica.
- `periods`: precio `price_kwh` por `period_code`.
- `tariff_contracted_powers`: potencia contratada por periodo.
- `tariff_calendar_slots`: tabla regulatoria global que transforma zona, mes, tipo de dia y hora local en periodo.

El detalle tecnico y las consultas se desarrollan en el
[Anexo D](./anexo-d-timescaledb-analitica.md).

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
    Shelly[Enchufe Shelly real] -->|MQTT| Mosquitto[Eclipse Mosquitto]
    Mosquitto -->|Spring Integration| Backend[Spring Boot]
    SimJob[Job simulacion IoT] --> Backend
    Backend -->|JPA| Timescale[(PostgreSQL + TimescaleDB)]
    Backend -->|REST JSON| Angular[Angular]
    Backend -->|STOMP WebSocket| Angular
    Angular --> Usuario[Usuario]
```

- **Backend:** Java 26 con Spring Boot 4.0.5, Spring Security, JPA, WebSocket y
  Spring Integration MQTT.
- **Frontend:** Angular 21, TypeScript, PrimeNG, Chart.js, RxJS y NgRx Signals.
- **Comunicacion:** REST JSON para operaciones de negocio; STOMP WebSocket para
  lecturas en vivo; MQTT para entrada asincrona de hardware.
- **Persistencia:** PostgreSQL con extension TimescaleDB para la tabla de lecturas.
- **Despliegue:** Docker Compose con servicios `timescaledb`, `mosquitto`,
  `backend`, `frontend` y `nginx`.

### 3.3. Diseno de interfaz

Las pantallas principales del proyecto son:

- **Login y registro:** formularios reactivos con validacion de email y contrasena.
- **Dashboard:** selector de dispositivo, grafica de potencia, coste del dia y consumo fantasma.
- **Dispositivos:** alta fisica por MAC, alta simulada por perfil, pack demo, edicion y borrado.
- **Tarifas:** catalogo maestro para administrador y tarifa privada para el usuario.
- **Alertas:** tabla de incidencias de maximetro y accion de descarte.

El diseno final no esta documentado como wireframes en el repositorio, pero la
estructura de rutas y componentes esta en `frontend/src/app/app.routes.ts`.

### 3.4. Relacion entre historias y diseno

| Historia | Tabla principal | Codigo backend | Codigo frontend |
|---|---|---|---|
| HU-01 | `users`, `federated_identities` | `AuthController`, `SecurityConfig` | `LoginComponent`, `RegisterComponent`, `httpInterceptor` |
| HU-02 | `devices` | `DeviceController`, `DeviceService` | `DevicesComponent`, `TelemetryStore` |
| HU-03 | `readings` | `ReadingController`, `TelemetryBroadcaster` | `DashboardComponent`, `WebsocketService` |
| HU-04 | `tariffs`, `periods`, `tariff_contracted_powers` | `TariffController`, `UserTariffController` | `TariffComponent`, `TariffStore` |
| HU-05 | `readings`, `tariff_calendar_slots` | `ConsumptionController`, `ConsumptionService` | `DashboardComponent` |
| HU-06 | `alerts`, `tariff_contracted_powers` | `AlertService`, `AlertController` | `AlertsComponent` |
| HU-08 | `devices`, `readings` | `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor` | `DevicesComponent` |
| HU-10 | `devices`, `readings`, `alerts` | `DeviceService.deleteById` | `DevicesComponent.onDelete` |

---

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Capa | Tecnologia | Version declarada |
|---|---|---|
| Backend | Java | 26 |
| Backend | Spring Boot | 4.0.5 |
| Backend | MapStruct | 1.6.3 |
| Backend | JWT (`jjwt`) | 0.12.5 |
| Backend | Eclipse Paho MQTT | 1.2.5 |
| Frontend | Angular | 21.x |
| Frontend | TypeScript | 5.9.x |
| Frontend | RxJS | 7.8.x |
| Frontend | NgRx Signals | 21.1.x |
| Frontend | PrimeNG | 21.1.x |
| Frontend | Chart.js | 4.5.x |
| Infraestructura | TimescaleDB | Imagen `timescale/timescaledb-ha:pg17` |
| Infraestructura | Mosquitto | `eclipse-mosquitto:2.1.2-alpine` |
| Infraestructura | Nginx | `nginx:alpine` |

### 4.2. Desarrollo del backend

El backend esta organizado por controladores, servicios, repositorios, entidades,
DTOs y mappers. La decision principal es mantener los controladores finos:
validan propiedad del recurso cuando hace falta y delegan la regla de negocio en
servicios.

La seguridad se basa en:

- `SecurityConfig`, con sesion stateless y filtro JWT antes de `BasicAuthenticationFilter`.
- `Principal` como fuente de identidad en endpoints multitenant.
- `@PreAuthorize("hasRole('ADMIN')")` en escritura del catalogo de tarifas.
- `GlobalExceptionHandler` para respuestas de error coherentes.

Puntos relevantes de negocio:

- `DeviceService.claimOrRegisterDevice` vincula un dispositivo fisico al usuario actual.
- `DeviceService.createDemoSimulatorPack` crea hasta nueve simuladores, uno por perfil.
- `ReadingService.saveEntity` persiste lecturas reales desde MQTT.
- `SimulatedTelemetryProcessor` genera lecturas sinteticas sin pasar por MQTT.
- `ConsumptionService` calcula coste recorriendo lecturas ordenadas por tiempo.
- `AlertService` compara potencia actual contra la potencia contratada del periodo resuelto.

### 4.3. Desarrollo del frontend

Angular se ha construido con componentes standalone y carga perezosa por ruta.
La parte mas reactiva esta en dos stores:

- `TelemetryStore`: guarda dispositivos, MAC seleccionada e historico por MAC.
- `TariffStore`: guarda catalogo, tarifa privada, estados de carga y errores.

RxJS se usa para componer operaciones asincronas con `rxMethod`, `switchMap`,
`tap`, `filter`, `distinctUntilChanged` y `catchError`. La grafica del dashboard
se alimenta con senales computadas, de forma que el componente no tiene que
recalcular manualmente cada cambio de lectura.

### 4.4. Control de versiones

El historial reciente muestra commits atomicos con mensajes orientados a cambio:

- activacion de simuladores en demo,
- perfiles de simulacion y CRUD simulado,
- borrado en cascada de lecturas y alertas,
- guia real de despliegue en Hetzner,
- reinicio de Nginx tras `docker compose up` para evitar 502,
- correccion de variables OAuth de GitHub en Actions.

El flujo de CI/CD se ejecuta en `push` a `main`, compila Angular, empaqueta
Spring Boot con `-DskipTests` y despliega en el VPS por SSH.

---

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Evidencia en el repositorio | Resultado esperado |
|---|---|---|
| Login con credenciales erroneas | `GlobalExceptionHandler`, `LoginComponent` | Respuesta 401 y mensaje de error en UI. |
| Registro con contrasenas distintas | `RegisterComponent.passwordMatchValidator` | Formulario invalido antes de llamar al backend. |
| Alta de simulador | `DeviceServiceTest.createSimulatedDeviceAssignsOwnerProfileAndSyntheticMac` | MAC `SIM...`, propietario actual y perfil guardado. |
| Pack demo idempotente | `DeviceServiceTest.createDemoSimulatorPackSkipsProfilesAlreadyOwnedByUser` | No duplica perfiles existentes. |
| Borrado seguro de dispositivo | `DeviceServiceTest.deleteByIdRemovesReadingsAndAlertsBeforeDevice` | Borra lecturas y alertas antes del dispositivo. |
| Consumo fantasma en Canarias | `ConsumptionServiceTest` | Usa `Atlantic/Canary` y no `Europe/Madrid`. |
| Simulacion de perfiles | `SimulationProfileRegistryTest` | Cada perfil genera potencia esperada. |
| Tarifa privada | `UserTariffServiceTest` | Clona o actualiza tarifa sin exponer `userId`. |
| Frontend dashboard | `dashboard.component.spec.ts` | Render y comportamiento basico del componente. |
| Servicio de tarifas Angular | `tariff.service.spec.ts` | Gestion de 204 en tarifa privada y llamadas HTTP. |

> Nota honesta: `JwtAuthBackendDemoApplicationTests.contextLoads` esta
> deshabilitado y el workflow de backend empaqueta con `-DskipTests`, por lo que
> las pruebas unitarias existen pero no son una barrera obligatoria de CI.

### 5.2. Manual de instalacion y uso

#### Desarrollo local

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm install
npm start
```

Para una ejecucion mas parecida a produccion se usa Docker Compose:

```bash
cp .env.example .env
docker compose --env-file .env up -d --build
```

La base de datos requiere ejecutar los scripts en orden:

1. `backend/src/main/resources/db/dev-seed/00-extensions.sql`
2. `backend/src/main/resources/db/dev-seed/01-hypertable.sql`
3. `backend/src/main/resources/db/tariffs-td-schema.sql`
4. `backend/src/main/resources/db/seed-tariff-calendar-slots.sql`
5. `backend/src/main/resources/db/prod/99-resync-sequences.sql`

#### Uso basico

1. Registrar usuario o iniciar sesion.
2. Ir a **Tarifas** y asignar una plantilla o crear contrato propio.
3. Ir a **Dispositivos** y vincular una MAC fisica o crear simuladores.
4. Abrir **Panel** para ver la curva de potencia y los costes.
5. Revisar **Alertas** si se supera la potencia contratada.

### 5.3. Despliegue

El despliegue documentado usa un VPS Hetzner con Ubuntu 24.04, Docker Compose,
Nginx como proxy inverso y Certbot para certificados TLS.

La URL de produccion documentada en la guia es:

- <https://wattimizer.com>

El workflow `.github/workflows/deploy.yml`:

1. compila Angular en modo produccion,
2. empaqueta el backend,
3. actualiza `/root/wattimizer-app` en el VPS,
4. regenera `.env` con secretos de GitHub Actions,
5. ejecuta `docker compose --env-file .env up -d --build`,
6. reinicia Nginx para evitar que conserve IPs antiguas de contenedores.

---

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP esta cubierto en sus partes principales: autenticacion, dispositivos,
lecturas, tarifas, calculo de costes, alertas, dashboard y despliegue. Ademas,
los simuladores permiten demostrar la aplicacion sin depender de un enchufe real.

### 6.2. Dificultades encontradas

- **Series temporales:** Hibernate crea la tabla, pero TimescaleDB necesita un
  script separado para convertir `readings` en hypertable.
- **Calendario electrico:** los periodos TD dependen de zona, mes, tipo de dia y
  hora local; por eso se separo `tariff_calendar_slots` de `periods`.
- **Tiempo real:** la telemetria entra por MQTT, pero la web necesita WebSocket
  STOMP para recibir cambios sin refrescar.
- **Demo sin hardware:** se resolvio con simuladores persistidos como dispositivos
  normales y procesados por un job programado.
- **Despliegue:** Nginx podia mantener IPs antiguas tras recrear contenedores;
  el workflow reinicia el proxy despues del `compose up`.

### 6.3. Mejoras futuras

- Activar tests de backend en CI con una base TimescaleDB de test.
- Anadir politicas de retencion y compresion TimescaleDB cuando haya volumen real.
- Incorporar agregados con `time_bucket` para historicos largos.
- Cifrar MQTT con TLS en el puerto 8883 o encapsularlo por VPN.
- Mejorar permisos del alta directa `POST /api/v1/devices` o retirarla en favor de `/claim`.
- Preparar una app movil ligera para consultar alertas y consumo desde fuera de la oficina.

---

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security y Spring Integration MQTT.
- Documentacion oficial de Angular, RxJS y NgRx Signals.
- Documentacion oficial de PostgreSQL y TimescaleDB.
- Documentacion de Eclipse Mosquitto y protocolo MQTT.
- Circular CNMC 3/2020 para estructura de periodos TD.
- Documentacion de Docker Compose, Nginx, Certbot y GitHub Actions.
