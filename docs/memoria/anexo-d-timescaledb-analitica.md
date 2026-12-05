# Anexo D - TimescaleDB, tablas y consultas analiticas

## 1. Papel de TimescaleDB en el proyecto

Wattimizer usa PostgreSQL como base relacional principal y TimescaleDB para optimizar la tabla de lecturas temporales `readings`. La extension se activa por SQL y la tabla se convierte en hypertable particionada por `time`.

Es importante dejar clara la frontera actual:

- **Si esta implementado:** hypertable `readings`, consultas por intervalo desde JPA/JPQL y calculos de coste en Java.
- **No esta implementado todavia:** `time_bucket`, continuous aggregates, politicas de compresion, politicas de retencion y consultas nativas TimescaleDB para analitica.

## 2. Inicializacion de base de datos

Hibernate crea las tablas al arrancar porque `spring.jpa.hibernate.ddl-auto=update`. Despues se ejecutan scripts SQL para completar lo que Hibernate no puede generar.

Orden de scripts:

| Orden | Script | Funcion |
|---:|---|---|
| 1 | `db/dev-seed/00-extensions.sql` | Activa `timescaledb` y `pgcrypto`. |
| 2 | `db/dev-seed/01-hypertable.sql` | Convierte `readings` en hypertable por `time`. |
| 3 | `db/tariffs-td-schema.sql` | Ajusta columnas, constraints e indices de tarifas TD. |
| 4 | `db/seed-tariff-calendar-slots.sql` | Carga calendario regulatorio para `2.0TD` y `3.0TD` en `PENINSULA` e `ISLAS_BALEARES`. |
| 5 | `db/dev-seed/03-seed-users-dev.sql` | Usuarios de desarrollo. |
| 6 | `db/dev-seed/04-seed-device-shelly.sql` | Dispositivo Shelly fisico de desarrollo. |
| 7 | `db/dev-seed/05-seed-device-simulation.sql` | Dispositivos simulados por perfil. |
| 8 | `db/prod/99-resync-sequences.sql` | Resincroniza secuencias tras seeds. |

Comandos clave:

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

```sql
SELECT create_hypertable('readings', 'time');
```

El script `01-hypertable.sql` asume que `readings` esta vacia. Si ya tuviera datos, el propio comentario del script propone:

```sql
SELECT create_hypertable('readings', 'time', migrate_data => true);
```

## 3. Modelo relacional

```mermaid
erDiagram
  users ||--o{ devices : "user_id"
  devices ||--o{ readings : "device_id"
  users ||--o{ alerts : "user_id"
  devices ||--o{ alerts : "device_id"
  users }o--|| tariffs : "tariff_id"
  tariffs ||--o{ periods : "tariff_id"
  tariffs ||--o{ tariff_contracted_powers : "tariff_id"
  tariff_calendar_slots {
    string access_tariff_code
    string geographic_zone
    int month_number
    string day_type
    string period_code
    time start_time
    time end_time
  }
```

### 3.1. `users`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/UserEntity.java
```

| Campo | Descripcion |
|---|---|
| `username` | Email unico y tambien identificador de login. |
| `password` | Hash de contrasena. |
| `role` | `ROLE_USER` o `ROLE_ADMIN`. |
| `active` | Estado de cuenta usado por Spring Security. |
| `tariff_id` | Tarifa privada asignada al usuario. |

### 3.2. `devices`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Device.java
```

| Campo | Descripcion |
|---|---|
| `user_id` | Propietario del dispositivo. Puede ser nulo si entra por autoaprovisionamiento. |
| `name` | Nombre visible. |
| `mac_address` | MAC unica. |
| `is_on` | Estado operativo. |
| `is_simulated` | Marca si es dispositivo virtual. |
| `simulation_profile` | Perfil de consumo si es simulado. |

### 3.3. `readings`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Reading.java
```

| Campo | Descripcion |
|---|---|
| `time` | Instante de la lectura; columna de particionado TimescaleDB. |
| `device_id` | Dispositivo que genera la lectura. |
| `power_w` | Potencia activa medida en W. |
| `energy_total_kwh` | Energia acumulada del odometro en kWh. |
| `is_on` | Estado del enchufe en esa lectura. |

Clave primaria compuesta:

```text
(time, device_id)
```

La tabla se convierte en hypertable:

```sql
SELECT create_hypertable('readings', 'time');
```

### 3.4. `tariffs`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Tariff.java
```

| Campo | Descripcion |
|---|---|
| `name` | Nombre de plantilla o contrato. |
| `market` | Mercado libre o regulado. |
| `access_tariff_code` | Peaje: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | Zona: `PENINSULA`, `CANARIAS`, `ISLAS_BALEARES`, `CEUTA`, `MELILLA`. |
| `energy_company` | Comercializadora. |

### 3.5. `periods`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Period.java
```

| Campo | Descripcion |
|---|---|
| `tariff_id` | Tarifa propietaria. |
| `period_code` | `P1` a `P6`. |
| `price_kwh` | Precio del kWh para ese periodo. |

Indice unico:

```text
(tariff_id, period_code)
```

### 3.6. `tariff_contracted_powers`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/TariffContractedPower.java
```

| Campo | Descripcion |
|---|---|
| `tariff_id` | Tarifa propietaria. |
| `period_code` | Periodo P1-P6. |
| `contracted_power_kw` | Potencia contratada en kW. |

Se usa para alertas de maximetro. La validacion de orden ascendente de potencias se hace en servicio/backend y tambien en el formulario Angular.

### 3.7. `tariff_calendar_slots`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/TariffCalendarSlot.java
```

| Campo | Descripcion |
|---|---|
| `access_tariff_code` | Peaje al que aplica el slot. |
| `geographic_zone` | Zona geografica. |
| `month_number` | Mes 1-12. |
| `season_code` | Temporada: `HIGH`, `MID_HIGH`, `MID`, `LOW`. |
| `day_type` | Tipo de dia: `A`, `B`, `B1`, `C`, `D`. |
| `period_code` | Periodo resultado. |
| `start_time`, `end_time` | Tramo horario local. |

Cobertura actual del seed:

| Peajes | Zonas |
|---|---|
| `2.0TD`, `3.0TD` | `PENINSULA`, `ISLAS_BALEARES` |

Aunque el modelo acepta mas zonas y peajes, el seed no cubre por completo `CANARIAS`, `CEUTA`, `MELILLA`, `6.1TD` ni `6.2TD`.

### 3.8. `alerts`

Entidad:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Alert.java
```

| Campo | Descripcion |
|---|---|
| `user_id` | Usuario que recibe la alerta. |
| `device_id` | Dispositivo causante. |
| `type` | Actualmente `OVERPOWER`. |
| `message` | Mensaje descriptivo. |

## 4. Consultas reales sobre lecturas

Repositorio:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/repositories/ReadingRepository.java
```

### 4.1. Ultima lectura por MAC

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);
```

Uso:

- `ReadingController.getLatestReadingByDevice`
- simulacion para obtener el ultimo `energy_total_kwh`

### 4.2. Lectura por clave compuesta logica

```java
Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);
```

Aunque la clave fisica usa `device_id`, la API trabaja con `macAddress` para simplificar el cliente.

### 4.3. Lecturas por intervalo

```java
@Query("""
SELECT r FROM Reading r
WHERE r.device.macAddress = :macAddress
AND r.time >= :start
AND r.time <= :end
ORDER BY r.time ASC
""")
List<Reading> findReadingsInInterval(...)
```

Esta es la consulta mas importante de analitica. Se usa para:

- cargar historial reciente del dashboard;
- calcular coste en un periodo;
- calcular consumo fantasma.

No es una consulta nativa TimescaleDB; es JPQL. TimescaleDB ayuda por la estructura de hypertable, pero el calculo de negocio se hace en Java.

### 4.4. Borrado por dispositivo

```java
@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(String macAddress);
```

Se ejecuta antes de borrar un dispositivo. Esta decision evita que queden filas huerfanas y corrige el problema de integridad al eliminar equipos con historial.

## 5. Calculo de coste electrico

Servicio:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/ConsumptionService.java
```

Endpoint:

```text
GET /api/v1/analytics/cost
```

Parametros:

| Parametro | Tipo | Ejemplo |
|---|---|---|
| `macAddress` | string | `9070694d3590` |
| `start` | `Instant` ISO | `2026-12-05T00:00:00Z` |
| `end` | `Instant` ISO | `2026-12-05T22:00:00Z` |

Algoritmo:

```mermaid
flowchart TD
  A[findReadingsInInterval] --> B{menos de 2 lecturas?}
  B -->|si| Zero[0 euros]
  B -->|no| C[obtener device y tarifa del usuario]
  C --> D{sin tarifa?}
  D -->|si| Zero
  D -->|no| E[recorrer lecturas consecutivas]
  E --> F[delta = current.kWh - previous.kWh]
  F --> G{delta positivo?}
  G -->|no| E
  G -->|si| H[resolver periodo tarifario]
  H --> I[multiplicar delta por price_kwh]
  I --> J[sumar y redondear a 2 decimales]
```

Formula por paso:

```text
delta_kwh = current.energy_total_kwh - previous.energy_total_kwh
coste_paso = delta_kwh * period.price_kwh
```

Si el odometro baja, se interpreta como reinicio o dato no valido y se ignora ese tramo.

## 6. Calculo de consumo fantasma

Endpoint:

```text
GET /api/v1/analytics/ghost-consumption
```

El consumo fantasma usa el mismo esquema de deltas, pero solo suma lecturas cuyo instante cae entre las 00:00 y las 05:59 en la hora local del contrato.

```java
private boolean isGhostWindow(Tariff tariff, Instant instant) {
    ZoneId zoneId = calendarResolverService.resolveZoneIdForTariff(tariff);
    int hour = instant.atZone(zoneId).getHour();
    return hour >= 0 && hour < 6;
}
```

Decision importante: no se usa siempre `Europe/Madrid`. Para Canarias, `CalendarResolverService` devuelve `Atlantic/Canary`. Esto evita contar como nocturno un instante que ya es medianoche en Madrid pero todavia no lo es en Canarias.

## 7. Resolucion del periodo tarifario

Servicio:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/CalendarResolverService.java
```

Repositorio:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/repositories/TariffCalendarSlotRepository.java
```

Proceso:

1. convierte `Instant` a hora local segun `geographic_zone`;
2. obtiene mes, hora y dia de la semana;
3. si es sabado o domingo, usa `day_type = D`;
4. si es laborable, consulta `findWorkdayType`;
5. consulta `findPeriodCode` en `tariff_calendar_slots`;
6. busca `Period` por `tariff_id` y `period_code`.

Consulta JPQL para el periodo:

```java
SELECT cs.periodCode FROM TariffCalendarSlot cs
WHERE cs.accessTariffCode = :accessTariffCode
  AND cs.geographicZone   = :zone
  AND cs.monthNumber      = :month
  AND cs.dayType          = :dayType
  AND (
        (cs.startTime <> cs.endTime AND cs.startTime <= :localTime AND cs.endTime > :localTime)
        OR
        (cs.startTime = cs.endTime AND cs.dayType = 'D')
        OR (cs.endTime = :endOfDay AND :localTime >= cs.startTime)
      )
```

Si no encuentra slot, devuelve `Optional.empty()`. Los servicios superiores degradan el resultado a coste 0 o no generan alerta, en lugar de romper la peticion.

## 8. Alertas de maximetro

Servicio:

```text
backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/AlertService.java
```

Algoritmo:

```text
currentPowerKw = reading.powerW / 1000
limitPowerKw = contracted_power_kw del periodo vigente
si currentPowerKw > limitPowerKw => alerta OVERPOWER
```

La alerta se guarda en `alerts` y se emite por WebSocket. No es un calculo historico de maxima demanda; es una comprobacion instantanea por lectura recibida.

## 9. Consultas operativas de verificacion

El repositorio documenta consultas utiles para comprobar la base:

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Debe aparecer:

```text
readings
```

Ultimas lecturas:

```sql
SELECT time, power_w
FROM readings
ORDER BY time DESC
LIMIT 5;
```

Comprobar simuladores:

```sql
SELECT name, mac_address, is_on, is_simulated, simulation_profile, user_id
FROM devices
WHERE mac_address LIKE 'SIM%'
ORDER BY mac_address;
```

## 10. Que no esta implementado aun

| Capacidad de TimescaleDB | Estado |
|---|---|
| `time_bucket()` para agrupar por minuto/hora | No implementado. |
| Vistas continuas o materializadas | No implementado. |
| Politicas de compresion | No implementado. |
| Politicas de retencion | No implementado. |
| Consultas nativas con funciones TimescaleDB | No implementado. |
| Indices especificos de hypertable | No aparecen en scripts actuales. |
| Downsampling para dashboard | No implementado; Angular limita a 20 puntos. |

## 11. Lineas futuras de analitica

Mejoras tecnicas coherentes con el modelo actual:

1. Crear una consulta nativa con `time_bucket('5 minutes', time)` para graficas historicas largas.
2. Anadir continuous aggregates para coste diario por dispositivo.
3. Definir una politica de retencion para lecturas antiguas si el volumen crece.
4. Activar compresion en chunks historicos.
5. Crear indices explicitamente revisados para `device_id, time DESC`.
6. Ejecutar tests de integracion con TimescaleDB en CI para validar scripts SQL.

Estas mejoras no son necesarias para el MVP actual, pero encajan con el crecimiento natural de una plataforma de telemetria energetica.
