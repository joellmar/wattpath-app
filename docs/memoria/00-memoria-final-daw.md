# Memoria tecnica del proyecto DAW: Wattimizer

## 1. Introduccion y justificacion

### 1.1. Titulo del proyecto

**Wattimizer** es una aplicacion web B2B para monitorizar consumo electrico, traducirlo a coste economico y detectar situaciones de riesgo como picos de potencia o consumos fantasma.

### 1.2. Descripcion del problema

Muchas pequenas empresas tienen contratos electricos complejos, con diferentes periodos horarios, potencias contratadas y precios por kWh. Aunque dispongan de contadores o enchufes inteligentes, normalmente los datos quedan en aplicaciones aisladas y no se convierten directamente en informacion economica util.

El problema principal que resuelve Wattimizer es esa falta de visibilidad: el usuario no solo quiere saber cuantos vatios consume un equipo, sino cuanto le cuesta ese consumo y si esta cerca de sobrepasar su potencia contratada. Por eso el sistema combina telemetria IoT, historico temporal en TimescaleDB, tarifas electricas y una interfaz web pensada para tomar decisiones rapidas.

### 1.3. Objetivos

**Objetivo general**

Desarrollar una plataforma web capaz de registrar dispositivos IoT, recibir lecturas de consumo, calcular costes electricos y mostrar la informacion en tiempo real a usuarios autenticados.

**Objetivos especificos**

- Implementar autenticacion con JWT, registro local y entrada mediante OAuth2 con Google y GitHub.
- Permitir que cada usuario gestione sus propios dispositivos fisicos o simulados.
- Recibir telemetria MQTT de enchufes Shelly mediante Spring Integration.
- Generar telemetria simulada para probar el sistema sin depender de hardware fisico.
- Guardar lecturas en una hypertable de TimescaleDB para consultas temporales.
- Calcular coste energetico y consumo fantasma usando tarifas TD espanolas.
- Avisar al usuario cuando una lectura supera la potencia contratada del periodo vigente.
- Construir una interfaz Angular con graficas en tiempo real, formularios reactivos y estado compartido con NgRx Signals.
- Automatizar despliegue en un VPS Hetzner con Docker Compose, Nginx y GitHub Actions.

### 1.4. Tipos de usuarios

| Usuario | Uso principal | Permisos destacados |
| --- | --- | --- |
| Usuario registrado | Consulta panel, registra dispositivos, asigna su tarifa privada y revisa alertas. | Acceso a sus propios dispositivos, lecturas, tarifas y alertas. |
| Administrador | Mantiene el catalogo maestro de tarifas y puede crear cuentas admin mediante secreto. | Escritura en `/api/v1/tariffs` y alta admin con `X-Wattimizer-Admin-Secret`. |
| Sistema IoT | Publica lecturas MQTT o genera simulaciones programadas. | No usa la interfaz; alimenta la tabla `readings`. |

## 2. Fase 1: Analisis funcional

### 2.1. Mapa de funcionalidades

| Modulo | Funcionalidades |
| --- | --- |
| Autenticacion | Login con email/password, registro, login OAuth2, intercambio de ticket OAuth por JWT, cierre de sesion en frontend. |
| Dispositivos | Listado, alta fisica por MAC, alta simulada por perfil, pack demo, edicion de nombre/estado/perfil, borrado seguro. |
| Telemetria | Ingesta MQTT Shelly, simulacion programada, almacenamiento historico, emision STOMP al dashboard. |
| Dashboard | Seleccion de dispositivo, grafica de potencia, coste del dia, consumo fantasma y aviso si falta tarifa. |
| Tarifas | Catalogo maestro, clon privado por usuario, edicion de precios/potencias, validacion de periodos TD. |
| Alertas | Generacion por sobrepotencia, listado por usuario y descarte individual. |
| Despliegue | Contenedores Docker, proxy Nginx, base TimescaleDB, Mosquitto y CI/CD a Hetzner. |

### 2.2. Historias de usuario

| ID | Historia | Criterios de aceptacion | Prioridad |
| --- | --- | --- | --- |
| HU-01 | Como usuario, quiero registrarme e iniciar sesion para acceder a mis datos energeticos. | Registro con email valido, login devuelve JWT y rutas protegidas redirigen si no hay sesion. | MVP |
| HU-02 | Como usuario, quiero vincular un dispositivo por MAC para ver sus lecturas. | El formulario valida MAC de 12 caracteres hexadecimales y llama a `/api/v1/devices/claim`. | MVP |
| HU-03 | Como usuario, quiero crear simuladores para probar el sistema sin hardware. | El usuario elige un perfil, se crea una MAC `SIM...` y el job genera lecturas periodicas. | MVP |
| HU-04 | Como usuario, quiero ver una grafica de potencia en tiempo real. | El dashboard carga historico reciente y se suscribe a `/topic/readings/{mac}` por STOMP. | MVP |
| HU-05 | Como usuario, quiero asignar una tarifa para calcular costes. | Puede clonar una tarifa del catalogo o guardar su contrato privado desde `/api/v1/users/me/tariff`. | MVP |
| HU-06 | Como usuario, quiero ver el coste del dia y el consumo fantasma. | El dashboard consulta `/api/v1/analytics/cost` y `/api/v1/analytics/ghost-consumption`. | MVP |
| HU-07 | Como usuario, quiero recibir alertas al superar la potencia contratada. | El backend compara la lectura con la potencia del periodo y guarda una alerta `OVERPOWER`. | MVP |
| HU-08 | Como administrador, quiero mantener el catalogo de tarifas. | Solo `ROLE_ADMIN` puede crear, actualizar o borrar tarifas del catalogo. | MVP |
| HU-09 | Como usuario, quiero borrar un dispositivo sin dejar datos colgantes. | El servicio elimina primero lecturas y alertas asociadas, despues el dispositivo. | MVP |
| HU-10 | Como responsable del proyecto, quiero desplegar la aplicacion en produccion. | GitHub Actions compila frontend/backend y actualiza el VPS por SSH. | MVP |

### 2.3. Gestion del trabajo

- **Repositorio:** `https://github.com/joellmar/wattpath-app`
- **Flujo Git observado:** los cambios recientes estan en `main` con commits pequenos por ambito, por ejemplo simuladores, despliegue, CI, seguridad y configuracion de Nginx.
- **Kanban:** el proyecto deberia adjuntar en la memoria final una captura del tablero con columnas Backlog, Por hacer, En progreso, En revision y Hecho. En este repositorio no hay una imagen versionada del tablero, por lo que la evidencia se debe incorporar desde GitHub Projects o desde la herramienta usada en clase.

### 2.4. Planificacion inicial

| Fase | Historias asociadas | Dificultad estimada | Resultado |
| --- | --- | --- | --- |
| Analisis y autenticacion | HU-01 | Media | Base de usuarios, JWT, OAuth2 y rutas protegidas. |
| Dispositivos y telemetria | HU-02, HU-03, HU-04 | Alta | Integracion MQTT, simuladores y dashboard en tiempo real. |
| Tarifas y analitica | HU-05, HU-06, HU-07 | Alta | Coste por periodo, consumo fantasma y alertas. |
| Administracion y despliegue | HU-08, HU-09, HU-10 | Media | Catalogo, borrado seguro, Docker Compose y CI/CD. |

## 3. Fase 2: Diseno tecnico

### 3.1. Diseno de la base de datos

El modelo relacional se apoya en JPA para las tablas principales y en scripts SQL para los aspectos que Hibernate no puede generar por si solo, como la extension TimescaleDB, la conversion de `readings` en hypertable y las restricciones regulatorias de tarifas.

```mermaid
erDiagram
    users }o--|| tariffs : "tariff_id"
    devices }o--|| users : "user_id"
    readings }o--|| devices : "device_id"
    alerts }o--|| users : "user_id"
    alerts }o--|| devices : "device_id"
    periods }o--|| tariffs : "tariff_id"
    tariff_contracted_powers }o--|| tariffs : "tariff_id"
    tariff_calendar_slots {
        bigint id PK
        varchar access_tariff_code
        varchar geographic_zone
        int month_number
        varchar day_type
        varchar period_code
        time start_time
        time end_time
    }
```

Tablas principales:

- `users`: credenciales, rol (`ROLE_USER` o `ROLE_ADMIN`), estado activo y tarifa asignada.
- `devices`: dispositivo fisico o simulado, MAC unica, estado encendido/apagado y perfil de simulacion.
- `readings`: lecturas de potencia y energia. Es la tabla temporal principal y se convierte en hypertable.
- `alerts`: incidencias generadas por exceso de potencia.
- `tariffs`, `periods`, `tariff_contracted_powers`: contrato electrico y precios/potencias por periodo.
- `tariff_calendar_slots`: tabla de dimension que traduce zona, peaje, mes, tipo de dia y hora local a periodo tarifario.

### 3.2. Arquitectura del sistema

```mermaid
flowchart LR
    A[Angular 21] -->|HTTP JSON /api/v1| B[Spring Boot 4]
    A <-->|STOMP /ws-iot| B
    C[Shelly / MQTT] -->|topics events y status| D[Mosquitto]
    D -->|Spring Integration MQTT| B
    B -->|JPA| E[(PostgreSQL + TimescaleDB)]
    B -->|SimpMessagingTemplate| A
    F[Job simulacion] --> B
```

- **Backend:** Java 26 con Spring Boot 4.0.5, Spring MVC, Spring Security, JPA, WebSocket STOMP, MapStruct y Spring Integration MQTT.
- **Frontend:** Angular 21, TypeScript, PrimeNG, Chart.js, RxJS, NgRx Signals y STOMP sobre WebSocket.
- **Comunicacion:** REST JSON para operaciones de negocio y STOMP para telemetria en tiempo real.
- **Persistencia:** PostgreSQL con TimescaleDB para lecturas temporales.
- **Mensajeria:** Mosquitto como broker MQTT interno.

### 3.3. Diseno de interfaz

Las pantallas principales del proyecto son:

- **Login y registro:** formularios reactivos con validacion de email y contrasena.
- **Dashboard:** tarjeta de usuario, selector de dispositivo, grafica de potencia y metricas economicas.
- **Dispositivos:** tabla de equipos, alta fisica, alta simulada, pack demo y edicion de perfil.
- **Tarifas:** catalogo maestro y formulario dinamico que reconstruye periodos segun el peaje.
- **Alertas:** tabla de incidencias de maximetro y accion de descarte.

### 3.4. Relacion entre historias y diseno

| Historia | Tabla principal | Codigo principal |
| --- | --- | --- |
| HU-01 | `users` | `AuthController`, `SecurityConfig`, `LoginComponent`, `RegisterComponent` |
| HU-02 | `devices` | `DeviceController`, `DeviceService`, `DevicesComponent` |
| HU-03 | `devices`, `readings` | `IotTelemetrySimulationJob`, `SimulatedTelemetryProcessor`, `SimulationProfileRegistry` |
| HU-04 | `readings` | `ReadingController`, `TelemetryStore`, `WebsocketService`, `DashboardComponent` |
| HU-05 | `tariffs`, `periods`, `tariff_contracted_powers` | `UserTariffController`, `TariffService`, `TariffComponent` |
| HU-06 | `readings`, `tariff_calendar_slots` | `ConsumptionController`, `ConsumptionService`, `CalendarResolverService` |
| HU-07 | `alerts` | `AlertService`, `AlertController`, `AlertsComponent` |
| HU-08 | `tariffs` | `TariffController`, `TariffStore`, `TariffService` |
| HU-09 | `devices`, `readings`, `alerts` | `DeviceService.deleteById`, `DeviceController.deleteDevice` |
| HU-10 | volumenes Docker y repo Git | `docker-compose.yml`, `.github/workflows/deploy.yml` |

## 4. Fase 3: Implementacion y desarrollo

### 4.1. Tecnologias utilizadas

| Capa | Tecnologia | Version o uso |
| --- | --- | --- |
| Backend | Java | 26 |
| Backend | Spring Boot | 4.0.5 |
| Backend | MapStruct | 1.6.3 |
| Backend | jjwt | 0.12.5 |
| Backend | Eclipse Paho / Spring Integration MQTT | Ingesta MQTT |
| Frontend | Angular | 21.x |
| Frontend | TypeScript | 5.9.x |
| Frontend | RxJS | 7.8.x |
| Frontend | NgRx Signals | 21.1.x |
| Frontend | PrimeNG | 21.1.x |
| Base de datos | PostgreSQL + TimescaleDB | Imagen `timescale/timescaledb-ha:pg17` |
| Mensajeria | Eclipse Mosquitto | 2.1.2-alpine |
| Despliegue | Docker Compose, Nginx, GitHub Actions | Produccion en Hetzner |

### 4.2. Desarrollo del backend

El backend separa controladores, servicios, repositorios, entidades y DTOs. Los controladores REST no contienen calculos largos; delegan en servicios como `DeviceService`, `ConsumptionService`, `TariffService` y `UserTariffService`.

Decisiones importantes:

- El propietario de recursos sensibles se obtiene desde `Principal`, no desde parametros manipulables por el cliente.
- La tarifa privada del usuario se clona desde el catalogo para no modificar plantillas globales.
- Los dispositivos simulados se diferencian por `is_simulated` y `simulation_profile`.
- El borrado de dispositivos elimina antes lecturas y alertas para evitar conflictos de clave foranea.
- Las excepciones de dominio se traducen en JSON uniforme mediante `GlobalExceptionHandler`.

### 4.3. Desarrollo del frontend

Angular esta organizado en componentes standalone, servicios HTTP, interceptor, guardas e interfaces TypeScript. El estado compartido se concentra en dos stores:

- `TelemetryStore`: dispositivos, MAC seleccionada, historico reciente y conexion STOMP.
- `TariffStore`: catalogo, tarifa privada, estados de carga y errores.

El dashboard usa Signals y `computed()` para derivar datos de grafica desde el store. Los formularios de dispositivos y tarifas son reactivos y validan antes de llamar al backend.

### 4.4. Control de versiones

Los commits recientes muestran un flujo por cambios pequenos y descriptivos:

- `feat(devices)`: perfiles de simulacion y CRUD simulado.
- `feat(prod)`: activacion de simuladores en demo.
- `fix(simulators)`: borrado en cascada, telemetria por perfil y panel multi-dispositivo.
- `fix(deploy)`: reinicio de Nginx tras `docker compose up` para evitar errores 502 por cache de DNS interno.

## 5. Fase 4: Pruebas y despliegue

### 5.1. Plan de pruebas

| Prueba | Validacion |
| --- | --- |
| Login con campos incorrectos | El backend devuelve 401 y el frontend muestra error. |
| Registro con email repetido | `GlobalExceptionHandler` devuelve mensaje especifico de usuario duplicado. |
| Alta fisica sin MAC | `DevicesComponent` marca el campo como invalido y no llama al backend. |
| Alta simulada sin perfil | El componente muestra error y no envia peticion. |
| Creacion de simulador | `DeviceServiceTest` comprueba MAC sintetica, propietario y perfil. |
| Pack demo | No duplica perfiles ya creados para el mismo usuario. |
| Borrado de dispositivo | Se eliminan lecturas y alertas antes de borrar el equipo. |
| Calculo de consumo fantasma | `ConsumptionServiceTest` cubre ventana local, Canarias y deltas negativos. |
| Formulario de tarifas | Tests Angular validan numero de periodos por peaje 2.0TD, 3.0TD y 6.1TD. |
| Tarifa privada | `UserTariffServiceTest` valida clonado, no mutacion de plantilla y desvinculacion. |

La CI actual compila Angular en modo produccion y empaqueta Spring Boot con `-DskipTests`. Esto valida build, pero no ejecuta la bateria completa de tests unitarios en despliegue.

### 5.2. Manual de instalacion y uso basico

Resumen local:

```bash
# Backend
cd backend
./mvnw spring-boot:run

# Frontend
cd frontend
npm install
npm start

# Produccion/local completo con contenedores
docker compose up -d --build
```

Pasos funcionales:

1. Registrar usuario o iniciar sesion.
2. Entrar en **Tarifas** y asignar una plantilla o crear contrato privado.
3. Entrar en **Dispositivos** y registrar un equipo fisico por MAC o crear simuladores.
4. Abrir **Dashboard** para ver potencia y coste.
5. Revisar **Alertas** si se supera la potencia contratada.

La guia completa de despliegue local en Windows esta en `GUIA_DESPLIEGUE_LOCAL_WINDOWS.md` y la guia de produccion en `docs/deployment/hetzner-production.md`.

### 5.3. Despliegue

Produccion se plantea sobre un VPS Hetzner con:

- Nginx como proxy inverso y terminacion HTTPS.
- Frontend Angular compilado y servido desde contenedor Nginx interno.
- Backend Spring Boot aislado en la red Docker.
- Mosquitto con puerto 1883 expuesto para el hardware Shelly.
- TimescaleDB con volumen persistente.
- GitHub Actions que compila, empaqueta, actualiza el servidor por SSH, ejecuta `docker compose up -d --build` y reinicia Nginx para refrescar resolucion DNS interna.

La URL documentada del sitio es `https://wattimizer.com`.

## 6. Conclusiones y lineas futuras

### 6.1. Grado de cumplimiento

El MVP queda cubierto en sus partes principales: autenticacion, gestion de dispositivos, telemetria real/simulada, dashboard, tarifas, calculo economico, alertas y despliegue. La documentacion tecnica se ha separado en anexos para que pueda incorporarse directamente a la memoria final.

### 6.2. Dificultades

- **Telemetria temporal:** se resolvio con TimescaleDB y una clave compuesta por tiempo y dispositivo.
- **Coste por tarifa espanola:** se separo el calendario regulatorio en `tariff_calendar_slots` para no codificar todo en Java.
- **Demo sin hardware:** se incorporaron simuladores con perfiles de consumo.
- **Borrado seguro:** se ajusto el servicio para eliminar dependencias antes de borrar dispositivos.
- **Despliegue con Nginx:** se reinicia el proxy tras recrear contenedores para evitar 502 por IP antigua.

### 6.3. Mejoras futuras

- Ejecutar tests automaticamente en CI antes del despliegue, no solo build.
- Anadir politicas TimescaleDB de compresion y retencion cuando haya volumen real.
- Crear agregados continuos para consultas por hora, dia o mes.
- Soportar mas modelos de dispositivos IoT y no solo Shelly Plug S Gen3.
- Incorporar notificaciones externas por email, Telegram o Slack.
- Anadir panel movil o PWA para supervisar consumos desde el telefono.

## 7. Bibliografia y recursos

- Documentacion oficial de Spring Boot 4.
- Documentacion de Spring Security.
- Documentacion de Spring Integration MQTT.
- Documentacion de Angular 21.
- Documentacion de NgRx Signals.
- Documentacion de RxJS.
- Documentacion de TimescaleDB.
- Circular CNMC 3/2020 para estructura de periodos tarifarios.
- Documentacion de Docker Compose, Nginx y GitHub Actions.

## Anexos tecnicos

- [Anexo A. Backend REST Spring Boot](./anexo-a-backend-rest.md)
- [Anexo B. Frontend Angular, RxJS y NgRx](./anexo-b-frontend-angular.md)
- [Anexo C. Telemetria MQTT y simulacion IoT](./anexo-c-telemetria-mqtt.md)
- [Anexo D. TimescaleDB y consultas analiticas](./anexo-d-timescaledb-analitica.md)
