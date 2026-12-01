# Memoria tecnica del proyecto Wattimizer

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una aplicacion web B2B para monitorizar consumo electrico, traducirlo a coste economico y detectar situaciones de riesgo en contratos energeticos.

### 1.2. Descripcion del problema

Muchas pequenas empresas tienen contratado un suministro electrico que no revisan de forma continua. Aunque reciben una factura mensual, no suelen conocer que dispositivos consumen mas, cuando se producen picos de potencia o cuanto dinero se pierde durante las horas de inactividad. Esta falta de informacion hace dificil tomar decisiones: apagar equipos, ajustar potencias contratadas, comparar tarifas o detectar consumos fantasma.

Wattimizer intenta resolver ese problema conectando lecturas IoT de enchufes inteligentes con una aplicacion web. El backend recibe telemetria, la persiste en PostgreSQL con TimescaleDB y aplica la tarifa del usuario para calcular costes. El frontend muestra el consumo en tiempo real, permite gestionar dispositivos fisicos o simulados, configura tarifas y lista alertas de maximetro.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una plataforma web capaz de registrar usuarios, vincular dispositivos IoT, almacenar lecturas electricas y mostrar informacion energetica util para una pyme.

#### Objetivos especificos

- Implementar autenticacion con JWT y login social mediante OAuth2.
- Crear una API REST para usuarios, dispositivos, lecturas, tarifas, analiticas y alertas.
- Ingerir telemetria MQTT de dispositivos Shelly mediante Spring Integration.
- Generar telemetria simulada para probar la aplicacion sin depender de hardware fisico.
- Guardar lecturas en una hypertable de TimescaleDB optimizada por tiempo.
- Calcular coste total y coste de consumo fantasma a partir del odometro energetico.
- Gestionar contratos con peajes 2.0TD, 3.0TD, 6.1TD y 6.2TD a nivel de validacion y formulario, teniendo en cuenta que las analiticas dependen del calendario regulatorio cargado en base de datos.
- Construir un frontend Angular reactivo con NgRx Signals, RxJS, WebSocket STOMP y PrimeNG.
- Desplegar la solucion con Docker Compose, Nginx, Mosquitto y TimescaleDB.

### 1.4. Tipos de usuarios

| Usuario | Descripcion | Funciones principales |
| --- | --- | --- |
| Usuario empresa | Cuenta normal con rol `ROLE_USER`. | Ver panel, vincular dispositivos, crear simuladores, asignar tarifa propia, consultar alertas y metricas. |
| Administrador | Cuenta con rol `ROLE_ADMIN`. | Mantener el catalogo maestro de tarifas y utilizar las funciones normales de usuario. |
| Dispositivo IoT | Enchufe Shelly que publica telemetria MQTT. | Enviar potencia activa, energia acumulada y estado de encendido. |
| Dispositivo huerfano | Equipo todavia sin `user_id` asociado; en auditoria puede aparecer como `SYSTEM`. | Permitir que un equipo se registre antes de quedar vinculado a una empresa. |

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades |
| --- | --- |
| Autenticacion | Registro, login por credenciales, OAuth2 con Google/GitHub, emision de JWT, cierre de sesion en frontend. |
| Dispositivos | Listado por usuario, alta fisica por MAC, reclamacion de equipos, simuladores, pack de demostracion, edicion, encendido/apagado y borrado seguro. |
| Telemetria | Recepcion MQTT, persistencia de lecturas, emision en tiempo real por WebSocket, historico reciente por dispositivo. |
| Tarifas | Catalogo maestro, asignacion de tarifa privada, validacion de periodos regulados, potencias contratadas y desvinculacion. |
| Analitica energetica | Calculo de coste por intervalo y coste de consumo fantasma entre las 00:00 y las 05:59 locales. |
| Alertas | Generacion de alertas de maximetro, listado por usuario y descarte individual. |
| Despliegue | Contenedores de backend, frontend, TimescaleDB, Mosquitto y Nginx con variables de entorno. |

### 2.2. Historias de usuario

| ID | Historia de usuario | Criterios de aceptacion | Prioridad |
| --- | --- | --- | --- |
| HU-01 | Como usuario, quiero registrarme con email y contrasena para acceder a la plataforma. | El formulario valida email, contrasena y confirmacion; el backend crea una cuenta `ROLE_USER`; si el email existe se devuelve un error controlado. | Imprescindible |
| HU-02 | Como usuario, quiero iniciar sesion para consultar mis datos energeticos. | El backend devuelve un JWT; Angular lo guarda en `sessionStorage`; las peticiones privadas incluyen `Authorization: Bearer`. | Imprescindible |
| HU-03 | Como usuario, quiero iniciar sesion con Google o GitHub para no crear otra contrasena. | OAuth2 redirige al proveedor; el backend entrega un ticket temporal; Angular lo intercambia por JWT en `/api/v1/auth/oauth/exchange`. | Opcional |
| HU-04 | Como usuario, quiero vincular un dispositivo fisico por MAC para monitorizarlo. | El formulario exige una MAC de 12 caracteres hexadecimales; el backend vincula el dispositivo al usuario autenticado o lo crea si no existe. | Imprescindible |
| HU-05 | Como usuario, quiero crear dispositivos simulados para probar la aplicacion sin hardware. | El usuario elige un perfil; el backend genera una MAC `SIM...`; el job de simulacion empieza a producir lecturas. | Imprescindible |
| HU-06 | Como usuario, quiero cargar un pack de demostracion para ensenar rapidamente el proyecto. | Se crea como maximo un dispositivo simulado por perfil; si ya existen, la respuesta no duplica perfiles. | Opcional |
| HU-07 | Como usuario, quiero ver el consumo en tiempo real de un dispositivo. | El panel recupera historico reciente y se suscribe a `/topic/readings/{macAddress}`; la grafica conserva las ultimas 20 muestras. | Imprescindible |
| HU-08 | Como usuario, quiero configurar mi tarifa para calcular costes reales. | Puedo asignar una plantilla del catalogo; puedo editar precios y potencias; las reglas de periodos se validan en frontend y backend. | Imprescindible |
| HU-09 | Como usuario, quiero ver coste diario y consumo fantasma para detectar ineficiencias. | El dashboard llama a `/api/v1/analytics/cost` y `/api/v1/analytics/ghost-consumption`; si no hay tarifa, se muestran placeholders. | Imprescindible |
| HU-10 | Como usuario, quiero recibir alertas si supero potencia contratada. | Cada lectura se compara con el periodo aplicable; si la potencia en kW supera el limite, se guarda una alerta `OVERPOWER` y se emite por WebSocket. | Imprescindible |
| HU-11 | Como usuario, quiero eliminar dispositivos sin dejar lecturas huerfanas. | El backend borra lecturas y alertas asociadas antes de eliminar el dispositivo. | Imprescindible |
| HU-12 | Como administrador, quiero mantener el catalogo de tarifas. | Solo `ROLE_ADMIN` puede crear, actualizar o borrar plantillas; cualquier usuario autenticado puede leer el catalogo. | Opcional |

### 2.3. Gestion del trabajo

- **Repositorio GitHub:** `https://github.com/joellmar/wattpath-app`
- **Ramas y commits:** el trabajo se organiza con commits pequenos por funcionalidad. En la rama actual se observan cambios recientes en simuladores, despliegue, borrado seguro y configuracion de produccion.
- **Tablero Kanban:** para la memoria final se recomienda adjuntar una captura con columnas `Backlog`, `Por hacer`, `En progreso`, `En revision` y `Hecho`.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
| --- | --- | --- | --- |
| Fase 1: base de autenticacion | HU-01, HU-02, HU-03 | Media | Registro, login y proteccion de rutas. |
| Fase 2: dispositivos y telemetria | HU-04, HU-05, HU-06, HU-07 | Alta | Alta de dispositivos, MQTT, simulacion y WebSocket. |
| Fase 3: tarifas y analitica | HU-08, HU-09, HU-10 | Alta | Modelo tarifario, calculos economicos y alertas. |
| Fase 4: interfaz y UX | HU-07, HU-08, HU-10, HU-11 | Media | Dashboard, gestion de dispositivos, tarifas y alertas. |
| Fase 5: despliegue | Todas | Media | Docker Compose, Nginx, Mosquitto, TimescaleDB y variables de entorno. |

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

El modelo combina tablas de negocio tradicionales con una tabla temporal especializada:

- `users`: usuarios autenticados y rol de seguridad.
- `devices`: dispositivos fisicos o simulados, vinculados a un usuario.
- `readings`: lecturas electricas con clave compuesta `(time, device_id)`.
- `tariffs`: contratos o plantillas de tarifa.
- `periods`: precios de energia por periodo `P1` a `P6`.
- `tariff_contracted_powers`: potencias contratadas por periodo.
- `tariff_calendar_slots`: calendario regulatorio para resolver que periodo aplica.
- `alerts`: alertas de maximetro asociadas a usuario y dispositivo.

```mermaid
erDiagram
    USERS ||--o{ DEVICES : posee
    USERS }o--|| TARIFFS : "tarifa activa"
    DEVICES ||--o{ READINGS : genera
    USERS ||--o{ ALERTS : recibe
    DEVICES ||--o{ ALERTS : dispara
    TARIFFS ||--o{ PERIODS : define
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : define
    TARIFF_CALENDAR_SLOTS }o--|| PERIODS : "resuelve period_code"
```

El detalle tecnico de tablas y consultas esta en [Anexo D](./anexo-d-timescaledb-analitica.md).

### 3.2. Arquitectura del sistema

| Capa | Tecnologia | Responsabilidad |
| --- | --- | --- |
| Backend | Java 26, Spring Boot 4.0.5, Spring Security, JPA, MapStruct | API REST, seguridad, MQTT, reglas de negocio y persistencia. |
| Frontend | Angular 21, TypeScript, NgRx Signals, RxJS, PrimeNG, Chart.js | Interfaz, formularios, estado reactivo y visualizacion de datos. |
| Base de datos | PostgreSQL 17 + TimescaleDB | Persistencia relacional e historico temporal de lecturas. |
| Mensajeria IoT | Eclipse Mosquitto + Spring Integration MQTT | Entrada asincrona de lecturas de dispositivos Shelly. |
| Tiempo real web | WebSocket STOMP | Envio de lecturas y alertas desde backend a Angular. |
| Despliegue | Docker Compose + Nginx | Orquestacion de servicios y proxy HTTPS. |

```mermaid
flowchart LR
    Shelly[Dispositivo Shelly] -->|MQTT| Mosquitto
    Mosquitto -->|Spring Integration| Backend[Spring Boot]
    Backend -->|JPA| DB[(PostgreSQL + TimescaleDB)]
    Backend -->|REST JSON| Angular[Angular]
    Backend -->|STOMP /topic| Angular
    Angular -->|JWT Bearer| Backend
```

### 3.3. Diseno de interfaz

Las pantallas principales del proyecto son:

- **Login y registro:** formularios reactivos con validaciones de email y contrasena.
- **Layout privado:** menu lateral protegido por `authGuard`.
- **Dashboard:** selector de dispositivo, grafica de potencia, coste diario y consumo fantasma.
- **Dispositivos:** tabla de equipos, dialogos de detalle/edicion, alta fisica y simulada.
- **Tarifas:** catalogo maestro, asignacion de plantilla y edicion de contrato privado.
- **Alertas:** listado de incidencias y accion para descartarlas.

### 3.4. Relacion entre historias y diseno

| Historia | Tablas principales | Codigo principal |
| --- | --- | --- |
| HU-01, HU-02 | `users` | `AuthController`, `AuthRegistrationService`, `JwtValidatorFilter`, `LoginComponent`, `RegisterComponent` |
| HU-04, HU-05, HU-06, HU-11 | `devices`, `readings`, `alerts` | `DeviceController`, `DeviceService`, `DevicesComponent`, `TelemetryStore` |
| HU-07 | `readings` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `WebsocketService`, `DashboardComponent` |
| HU-08 | `tariffs`, `periods`, `tariff_contracted_powers`, `users` | `TariffController`, `UserTariffController`, `TariffService`, `UserTariffService`, `TariffComponent`, `TariffStore` |
| HU-09 | `readings`, `tariffs`, `tariff_calendar_slots` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService`, `DashboardComponent` |
| HU-10 | `alerts`, `readings`, `tariff_contracted_powers` | `AlertService`, `AlertController`, `AlertsComponent` |

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Area | Versiones y librerias |
| --- | --- |
| Backend | Java 26, Spring Boot 4.0.5, Spring MVC, Spring Security, Spring Data JPA, Spring Integration MQTT, Spring WebSocket, MapStruct 1.6.3, JJWT 0.12.5. |
| Frontend | Angular 21, TypeScript 5.9, NgRx Signals 21, RxJS 7.8, PrimeNG 21, Chart.js 4.5, RxStomp 2.4. |
| Infraestructura | PostgreSQL/TimescaleDB, Eclipse Mosquitto 2.1.2, Nginx, Docker Compose. |
| Calidad | Pruebas unitarias Angular con Vitest/JSDOM, pruebas Maven del backend y revision de Markdown. |

### 4.2. Desarrollo del backend

El backend separa controladores, servicios, repositorios, entidades y mappers. Los controladores no hacen calculos complejos: validan propiedad del recurso mediante `Principal`, delegan en servicios y devuelven DTOs. La seguridad se basa en JWT stateless; solo las rutas de autenticacion, OAuth2 y WebSocket quedan abiertas en `SecurityConfig`.

La ingesta MQTT se configura en `MqttConfig`. Los mensajes entran por un adaptador Paho, se enrutan por topic y se transforman de JSON a DTOs (`EventsRpc` o `Status`). Despues `DeviceMessageHandler` persiste la lectura, la publica por WebSocket y comprueba alertas.

Las reglas de tarifa estan centralizadas en `TariffService` y `UserTariffService`. Esta decision evita que Angular sea la unica capa que valide periodos o potencias: el frontend guia al usuario, pero el backend mantiene la regla de negocio real.

### 4.3. Desarrollo del frontend

Angular esta organizado con componentes standalone, rutas lazy y estado compartido mediante NgRx Signals. `TelemetryStore` concentra dispositivos, MAC seleccionada e historico por dispositivo. `TariffStore` separa catalogo maestro y tarifa privada del usuario.

RxJS se usa para los flujos asincronos:

- `rxMethod` encapsula acciones que disparan HTTP.
- `switchMap` cancela o sustituye flujos al cambiar la entrada.
- `tap` actualiza signals con `patchState`.
- `catchError(() => EMPTY)` evita que errores HTTP rompan el flujo del store.
- `distinctUntilChanged` y `filter` limpian el stream de WebSocket antes de pintar la grafica.

El detalle del frontend esta en [Anexo B](./anexo-b-frontend-angular.md).

### 4.4. Control de versiones

El repositorio usa Git y GitHub. La rama de trabajo actual contiene commits funcionales recientes sobre simuladores, demo pack, despliegue y correcciones de configuracion. El flujo recomendado para la memoria es:

1. Crear una rama por bloque de trabajo.
2. Hacer commits pequenos con mensajes descriptivos.
3. Abrir Pull Request para revision.
4. Ejecutar pruebas o verificaciones antes de fusionar.

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Validacion |
| --- | --- |
| Login con credenciales correctas | Se recibe JWT y se navega a `/dashboard`. |
| Login con datos incorrectos | El backend responde `401` y Angular muestra error. |
| Registro con contrasenas distintas | El formulario se marca invalido antes de llamar al backend. |
| Alta de dispositivo fisico | `DevicesComponent` valida MAC y llama a `/api/v1/devices/claim`. |
| Creacion de simulador | Se crea `Device` con `simulated=true` y perfil de simulacion. |
| Pack demo | No duplica perfiles existentes y recarga listado de dispositivos. |
| Historico reciente | `TelemetryStore` llama a `/api/v1/readings/device/{mac}/recent?seconds=120`. |
| WebSocket | El dashboard recibe lecturas por `/topic/readings/{mac}` y actualiza la grafica. |
| Tarifa privada | `GET /api/v1/users/me/tariff` devuelve `200` con contrato o `204` sin contenido. |
| Validacion 3.0TD | Backend exige periodos `P1` a `P6` y potencias ordenadas. |
| Coste diario | `/api/v1/analytics/cost` suma deltas positivos de energia. |
| Consumo fantasma | `/api/v1/analytics/ghost-consumption` limita el calculo a 00:00-05:59 hora local. |
| Borrado de dispositivo | Se eliminan lecturas y alertas antes de borrar el equipo. |
| Descarte de alerta | Solo se borra si pertenece al usuario autenticado. |

### 5.2. Manual de instalacion y uso

#### Instalacion local orientativa

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm install
npm start
```

Para desarrollo local se necesita PostgreSQL, Mosquitto y las variables de entorno equivalentes a las usadas por `application.properties`. Los valores sensibles deben configurarse fuera del repositorio.

#### Despliegue con Docker Compose

```bash
docker compose up -d --build
```

El despliegue levanta:

- `timescaledb`, sin puerto expuesto al host.
- `mosquitto`, expuesto en `1883` para el dispositivo fisico.
- `backend`, accesible internamente.
- `frontend`, servido por Nginx interno.
- `nginx`, unica entrada externa por `80` y `443`.

Despues de crear la base, se ejecutan los scripts SQL de `backend/src/main/resources/db/` para activar TimescaleDB, convertir `readings` en hypertable y aplicar restricciones del modelo tarifario.

### 5.3. Despliegue

El entorno de produccion descrito en el repositorio se basa en Docker Compose sobre un servidor Linux, con Nginx como proxy inverso y certificados gestionados en el host. La aplicacion esta preparada para dominio HTTPS (`https://wattimizer.com` y `https://www.wattimizer.com`) mediante la variable `APP_CORS_ALLOWED_ORIGINS`.

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP queda cubierto: hay autenticacion, gestion de dispositivos, telemetria, visualizacion en tiempo real, tarifas, analitica basica, alertas y despliegue. La aplicacion tambien incluye simuladores, lo que facilita demostrar el proyecto sin depender siempre de un enchufe fisico.

### 6.2. Dificultades encontradas

- **Telemetria asincrona:** se resolvio con Spring Integration MQTT, separando el enrutado por topic del procesamiento de negocio.
- **Series temporales:** se mantuvo JPA para el dominio, pero se convirtio `readings` en hypertable con SQL especifico de TimescaleDB.
- **Costes regulados:** se separaron precios (`periods`) y calendario (`tariff_calendar_slots`) para no mezclar horarios dentro del contrato.
- **Estado en frontend:** se uso NgRx Signals para evitar duplicar estado entre componentes y servicios.
- **Simulacion:** se incorporo un job con perfiles de consumo para ensenar la aplicacion aunque no haya hardware conectado.

### 6.3. Mejoras futuras

- Incorporar consultas TimescaleDB con `time_bucket` para agregados horarios y diarios.
- Anadir politicas de retencion y compresion sobre `readings` cuando haya gran volumen.
- Crear una app movil o PWA con notificaciones push de alertas.
- Incorporar comparador de tarifas y recomendaciones automaticas.
- Anadir TLS al broker MQTT o encapsularlo mediante VPN para el hardware fisico.
- Crear roles mas granulares para equipos de una misma empresa.

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security, Spring Data JPA y Spring Integration.
- Documentacion oficial de Angular, NgRx Signals y RxJS.
- Documentacion de TimescaleDB sobre hypertables.
- Documentacion de Eclipse Mosquitto y MQTT.
- Documentacion de PrimeNG, Chart.js y STOMP WebSocket.
- Codigo fuente del repositorio `joellmar/wattpath-app`.

## Anexos tecnicos

- [Anexo A - Controladores REST de Spring Boot](./anexo-a-backend-rest.md)
- [Anexo B - Frontend Angular, RxJS y NgRx Signals](./anexo-b-frontend-angular.md)
- [Anexo C - Ingesta asincrona de telemetria MQTT](./anexo-c-telemetria-mqtt.md)
- [Anexo D - TimescaleDB, tablas y analitica](./anexo-d-timescaledb-analitica.md)
