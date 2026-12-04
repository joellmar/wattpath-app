# Memoria tecnica del proyecto Wattimizer

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una aplicacion web orientada a la monitorizacion energetica de pymes mediante dispositivos IoT, analitica de consumo y calculo de costes electricos.

### 1.2. Descripcion del problema

Muchas pequenas empresas reciben la factura electrica como un dato cerrado, sin una relacion clara entre los equipos que tienen conectados, los horarios de uso y el coste real que generan. Esto dificulta detectar picos de potencia, consumos fuera de horario o equipos que permanecen encendidos sin aportar valor al negocio.

Wattimizer intenta resolver esa falta de visibilidad convirtiendo lecturas tecnicas de potencia y energia en informacion util para la empresa. La plataforma guarda lecturas temporales, las asocia a dispositivos de un usuario, aplica una tarifa electrica configurada y muestra metricas de coste diario y consumo fantasma.

### 1.3. Objetivos

#### Objetivo general

Desarrollar una plataforma web full-stack que permita registrar usuarios, vincular dispositivos energeticos, recibir telemetria IoT y visualizar el impacto economico del consumo electrico.

#### Objetivos especificos

- Implementar una API REST con Spring Boot protegida mediante JWT.
- Registrar usuarios con rol normal y rol administrador.
- Permitir login tradicional y login OAuth2 con Google y GitHub.
- Gestionar dispositivos fisicos y simulados desde el frontend.
- Ingerir telemetria asíncrona desde MQTT mediante Spring Integration.
- Persistir lecturas temporales en PostgreSQL con TimescaleDB.
- Emitir lecturas recientes al frontend mediante WebSocket STOMP.
- Calcular coste energetico y coste de consumo fantasma segun la tarifa del usuario.
- Gestionar un catalogo de tarifas y contratos privados por usuario.
- Desplegar la aplicacion con Docker Compose, Nginx, Mosquitto y TimescaleDB.

### 1.4. Tipos de usuarios

| Tipo de usuario | Rol tecnico | Funciones principales |
|---|---|---|
| Usuario empresa | `ROLE_USER` | Registrar dispositivos, crear simuladores, consultar dashboard, configurar su tarifa y revisar alertas. |
| Administrador | `ROLE_ADMIN` | Mantener el catalogo maestro de tarifas y acceder a las mismas funciones operativas que un usuario autenticado. |
| Dispositivo IoT | No tiene sesion web | Publica mensajes MQTT que el backend transforma en lecturas historicas. |

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades implementadas |
|---|---|
| Autenticacion | Login con email/password, registro, intercambio de ticket OAuth2 por JWT, cierre de sesion en cliente. |
| Dispositivos | Listado, alta/vinculacion por MAC, alta simulada, pack de demostracion, edicion, encendido/apagado y borrado seguro. |
| Dashboard | Seleccion de dispositivo, grafica de potencia, historial reciente, coste del dia y consumo fantasma. |
| Tarifas | Catalogo maestro, asignacion de plantilla, contrato privado, precios por periodo y potencias contratadas. |
| Telemetria | Entrada MQTT real, generacion simulada programada, persistencia de lecturas y publicacion WebSocket. |
| Alertas | Deteccion de umbral de potencia, listado y descarte por usuario. |
| Despliegue | Contenedores para backend, frontend, TimescaleDB, Mosquitto y Nginx con CI/CD hacia VPS Hetzner. |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
|---|---|---|---|
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos energeticos. | El registro crea una cuenta activa, el login devuelve un JWT y las rutas privadas rechazan usuarios no autenticados. | MVP |
| HU-02 | Como usuario, quiero vincular un dispositivo por MAC para monitorizar mi instalacion. | La MAC se valida en frontend, el backend asocia el dispositivo al `Principal` y evita apropiarse de equipos de otro usuario. | MVP |
| HU-03 | Como usuario, quiero ver la potencia en tiempo real para detectar picos de consumo. | El dashboard recibe lecturas por `/topic/readings/{macAddress}` y actualiza la grafica sin recargar la pagina. | MVP |
| HU-04 | Como usuario, quiero configurar mi tarifa para traducir kWh a euros. | Puedo asignar una plantilla o guardar un contrato privado con precios por periodo. | MVP |
| HU-05 | Como usuario, quiero conocer el coste del dia y el consumo fantasma para tomar decisiones. | El dashboard llama a los endpoints de analitica cuando existe tarifa y muestra los importes calculados. | MVP |
| HU-06 | Como administrador, quiero mantener el catalogo de tarifas para ofrecer plantillas reutilizables. | Solo `ROLE_ADMIN` puede crear, actualizar o borrar tarifas del catalogo. | MVP |
| HU-07 | Como usuario, quiero crear simuladores para probar la aplicacion sin hardware fisico. | El sistema permite perfiles de consumo, genera MAC simuladas unicas y crea lecturas automaticamente. | Opcional |
| HU-08 | Como usuario, quiero recibir alertas de potencia para revisar situaciones anormales. | El backend crea alertas al superar umbral y el usuario puede listarlas y descartarlas. | Opcional |

### 2.3. Gestion del trabajo

- **Repositorio GitHub:** `https://github.com/joellmar/wattpath-app`
- **Flujo usado:** ramas de funcionalidad, commits descriptivos y despliegue automatico desde `main`.
- **Kanban de referencia:** Backlog -> Por hacer -> En progreso -> En revision -> Hecho.
- **Nota para la memoria final:** la captura del tablero Kanban debe anadirse manualmente en el documento final del centro si se requiere imagen.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
|---|---|---|---|
| Autenticacion y seguridad | HU-01 | Media | JWT, roles, interceptor Angular y guard de rutas. |
| Dispositivos y telemetria | HU-02, HU-03 | Alta | CRUD de dispositivos, MQTT, STOMP y lecturas historicas. |
| Tarifas y analitica | HU-04, HU-05, HU-06 | Alta | Modelo de tarifas TD, contrato privado y calculo por intervalos. |
| Simuladores y alertas | HU-07, HU-08 | Media | Perfiles simulados, demo pack y alertas de potencia. |
| Despliegue | Todas | Media | Docker Compose, Nginx, Mosquitto, TimescaleDB y workflow de CI/CD. |

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

El modelo combina entidades relacionales tradicionales con una tabla temporal optimizada:

- `users`: usuarios autenticados, rol y tarifa asignada.
- `devices`: dispositivos fisicos o simulados, vinculados a un usuario.
- `readings`: lecturas de potencia y energia con clave compuesta por tiempo y dispositivo.
- `alerts`: incidencias asociadas a usuario y dispositivo.
- `tariffs`, `periods`, `tariff_contracted_powers`: contrato energetico y precios por periodo.
- `tariff_calendar_slots`: tabla regulatoria para resolver periodo horario segun peaje, zona, mes y tipo de dia.
- `federated_identities`: relacion entre usuario local y proveedores OAuth2.

```mermaid
erDiagram
    USERS ||--o{ DEVICES : owns
    USERS }o--|| TARIFFS : has_private_tariff
    DEVICES ||--o{ READINGS : produces
    DEVICES ||--o{ ALERTS : triggers
    USERS ||--o{ ALERTS : receives
    TARIFFS ||--o{ PERIODS : defines_prices
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : defines_power
    TARIFF_CALENDAR_SLOTS }o--|| PERIODS : resolves_period_code
```

### 3.2. Arquitectura del sistema

| Capa | Tecnologia | Responsabilidad |
|---|---|---|
| Frontend | Angular 21, PrimeNG, Chart.js, NgRx Signals, RxJS | Interfaz, formularios, estado reactivo y consumo REST/STOMP. |
| Backend | Spring Boot 4, Java 26, Spring Security, JPA, Spring Integration MQTT | API REST, seguridad, negocio, ingesta MQTT y WebSocket. |
| Base de datos | PostgreSQL + TimescaleDB | Persistencia relacional e historico de series temporales. |
| Mensajeria IoT | Eclipse Mosquitto + MQTT | Recepcion de mensajes de dispositivos Shelly. |
| Proxy y despliegue | Docker Compose, Nginx, GitHub Actions, Hetzner VPS | Publicacion web, certificados y despliegue automatizado. |

```mermaid
flowchart LR
    A[Angular] -->|REST JSON /api/v1| B[Spring Boot]
    A -->|STOMP /ws-iot| B
    C[Dispositivo Shelly] -->|MQTT| D[Mosquitto]
    D -->|Spring Integration| B
    B -->|JPA| E[(PostgreSQL + TimescaleDB)]
    B -->|/topic/readings/{mac}| A
```

### 3.3. Diseno de interfaz

Las pantallas principales se organizan en un layout autenticado:

- **Login y registro:** formularios reactivos con validacion de email y contrasena.
- **Dashboard:** seleccion de dispositivo, grafica temporal y tarjetas de coste.
- **Dispositivos:** tabla de equipos, formulario de alta fisica/simulada, pack demo y dialogos de detalle/edicion.
- **Tarifas:** catalogo, tarifa privada y formulario tipado de periodos/precios.
- **Alertas:** tabla de incidencias y accion para descartarlas.

### 3.4. Relacion entre historias y diseno

| Historia | Tablas principales | Codigo principal |
|---|---|---|
| HU-01 | `users`, `federated_identities` | `AuthController`, `JwtTokenService`, `SessionStorageService`, `httpInterceptor`. |
| HU-02 | `devices`, `users` | `DeviceController`, `DeviceService`, `DevicesComponent`, `TelemetryStore`. |
| HU-03 | `readings`, `devices` | `MqttConfig`, `DeviceMessageHandler`, `TelemetryBroadcaster`, `WebsocketService`, `DashboardComponent`. |
| HU-04 | `tariffs`, `periods`, `tariff_contracted_powers` | `TariffController`, `UserTariffController`, `TariffStore`, `TariffComponent`. |
| HU-05 | `readings`, `tariff_calendar_slots` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService`. |
| HU-07 | `devices`, `readings` | `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`, perfiles de `simulation`. |

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Area | Version o libreria |
|---|---|
| Java | 26 |
| Spring Boot | 4.0.5 |
| Persistencia | Spring Data JPA, PostgreSQL Driver, MapStruct 1.6.3 |
| Seguridad | Spring Security, OAuth2 Client, JJWT 0.12.5 |
| IoT | Spring Integration MQTT, Eclipse Paho, Mosquitto 2.1.2 |
| Frontend | Angular 21, TypeScript 5.9, RxJS 7.8 |
| Estado frontend | `@ngrx/signals` 21.1 |
| UI | PrimeNG 21, PrimeUIX Aura, Chart.js 4.5 |
| Infraestructura | Docker Compose, Nginx, GitHub Actions |

### 4.2. Desarrollo del backend

El backend esta dividido por responsabilidades: controladores REST para la entrada HTTP, servicios para reglas de negocio, repositorios JPA para persistencia, mappers MapStruct para conversion entre entidades y DTOs, y configuracion especifica para seguridad, MQTT y WebSocket.

Las decisiones mas importantes son:

- El propietario de recursos sensibles se obtiene desde `Principal`, no desde parametros enviados por el cliente.
- La tarifa privada del usuario usa `/api/v1/users/me/tariff`, evitando exponer `userId`.
- Las lecturas se guardan como serie temporal en `readings`, pero la autorizacion se comprueba por la relacion lectura -> dispositivo -> usuario.
- La telemetria real y simulada comparten la misma salida: lectura persistida, posible alerta y difusion STOMP.
- El borrado de dispositivos elimina antes lecturas y alertas asociadas para evitar conflictos de integridad.

### 4.3. Desarrollo del frontend

Angular se ha construido con componentes standalone y carga diferida de rutas. El estado compartido se concentra en stores de NgRx Signals:

- `TelemetryStore`: dispositivos, MAC seleccionada, historico por dispositivo y conexion WebSocket.
- `TariffStore`: catalogo, tarifa privada, estados de carga y mensajes de error.

El frontend no guarda datos energeticos persistentes. Lee el JWT desde `sessionStorage`, lo adjunta mediante interceptor a las llamadas `/api/v1` privadas y limpia los stores al cerrar sesion.

### 4.4. Control de versiones

El repositorio muestra un flujo incremental por commits de funcionalidad y correcciones. Los cambios recientes documentados en esta revision incluyen:

- simuladores y pack de demostracion;
- borrado seguro de dispositivos con lecturas y alertas;
- panel multi-dispositivo con historial reciente por MAC;
- ajustes de produccion en Docker Compose, Nginx y despliegue;
- documentacion de despliegue en Hetzner.

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Validacion esperada |
|---|---|
| Login con campos vacios | El formulario Angular no envia la peticion y marca controles invalidos. |
| Login con credenciales incorrectas | El backend devuelve 401 y el frontend muestra mensaje de error. |
| Acceso a ruta privada sin JWT | `authGuard` redirige a `/login`. |
| Alta de dispositivo fisico | La MAC debe cumplir el patron hexadecimal de 12 caracteres y el backend vincula al usuario actual. |
| Creacion de simulador | El backend genera MAC `SIM...`, activa `is_simulated` y el job produce lecturas. |
| Dashboard sin tarifa | Se muestran placeholders de coste y no se fuerzan calculos analiticos. |
| Dashboard con tarifa | Se llaman `/api/v1/analytics/cost` y `/api/v1/analytics/ghost-consumption`. |
| Borrado de dispositivo | Se eliminan lecturas y alertas asociadas antes de borrar el equipo. |
| Tarifa privada | `GET /api/v1/users/me/tariff` devuelve 200 con contrato o 204 si no existe. |
| Alertas | El usuario solo puede descartar alertas propias. |

### 5.2. Manual de instalacion y uso tecnico

#### Instalacion local orientativa

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm ci --legacy-peer-deps
npm start
```

Para un entorno completo hacen falta PostgreSQL/TimescaleDB y Mosquitto. En Docker Compose, el backend lee `SPRING_DATASOURCE_*`, `MQTT_*`, `JWT_SECRET`, `ADMIN_KEY` y variables OAuth2 desde el entorno.

#### Uso basico

1. Registrar un usuario.
2. Iniciar sesion y entrar al dashboard.
3. Crear un dispositivo simulado o vincular uno fisico por MAC.
4. Asignar una tarifa desde el modulo de tarifas.
5. Revisar la grafica en tiempo real, los costes y las alertas.

### 5.3. Despliegue

El despliegue de produccion usa un VPS Hetzner con Docker Compose. La entrada publica es Nginx, que proxyfowardea al frontend Angular compilado y al backend Spring Boot. La base de datos y el backend no exponen puertos directos al exterior. El workflow de GitHub Actions compila frontend y backend y, tras push a `main`, actualiza el servidor por SSH.

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP queda cubierto en sus partes principales: autenticacion, dispositivos, dashboard, telemetria, tarifas, analitica basica y despliegue. La aplicacion ya puede funcionar con simuladores aunque no haya hardware real disponible.

### 6.2. Dificultades encontradas

- **Telemetria asíncrona:** hubo que separar la entrada MQTT de la salida WebSocket para no acoplar el broker IoT con Angular.
- **Series temporales:** Hibernate crea la tabla base, pero TimescaleDB requiere script posterior para convertir `readings` en hypertable.
- **Tarifas electricas:** los horarios no debian vivir dentro de cada tarifa, por eso se separaron los precios contractuales de la tabla regulatoria `tariff_calendar_slots`.
- **Estado en frontend:** se evito repartir estado entre componentes usando stores de NgRx Signals.
- **Despliegue:** Nginx necesita reiniciarse tras recrear contenedores para evitar resolver IPs internas obsoletas.

### 6.3. Mejoras futuras

- Anadir agregaciones con `time_bucket` para graficas por hora, dia y mes.
- Definir politicas TimescaleDB de compresion y retencion de lecturas antiguas.
- Incorporar soporte TLS en MQTT o tunel/VPN para dispositivos fisicos.
- Anadir notificaciones push o email para alertas criticas.
- Crear una app movil ligera para consultar consumos fuera de la oficina.
- Completar semillas regulatorias para Canarias, Ceuta, Melilla y mas peajes.

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot, Spring Security y Spring Integration.
- Documentacion oficial de Angular, RxJS y NgRx Signals.
- Documentacion oficial de TimescaleDB.
- Documentacion oficial de Eclipse Mosquitto y MQTT.
- Circular CNMC 3/2020 para periodos tarifarios TD.
- Documentacion oficial de Docker, Nginx y GitHub Actions.

## Anexos tecnicos

- [Anexo A - Backend REST Spring Boot](./anexo-a-backend-rest.md)
- [Anexo B - Frontend Angular](./anexo-b-frontend-angular.md)
- [Anexo C - Telemetria MQTT](./anexo-c-telemetria-mqtt.md)
- [Anexo D - TimescaleDB y analitica](./anexo-d-timescaledb-analitica.md)
