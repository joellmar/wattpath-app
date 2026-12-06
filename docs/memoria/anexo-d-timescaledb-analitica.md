# Anexo D - TimescaleDB y consultas analiticas

## 1. Alcance del anexo

Este anexo documenta la estructura de datos de Wattimizer y las consultas analiticas reales usadas sobre lecturas electricas. El proyecto usa PostgreSQL con la extension TimescaleDB, pero actualmente solo `readings` se convierte en hypertable. No hay scripts de compresion, retencion automatica, agregados continuos ni endpoints con `time_bucket`.

Archivos principales:

- `backend/src/main/java/.../entities`
- `backend/src/main/java/.../repositories`
- `backend/src/main/java/.../services/ConsumptionService.java`
- `backend/src/main/java/.../services/CalendarResolverService.java`
- `backend/src/main/resources/db/dev-seed/00-extensions.sql`
- `backend/src/main/resources/db/dev-seed/01-hypertable.sql`
- `backend/src/main/resources/db/tariffs-td-schema.sql`
- `backend/src/main/resources/db/seed-tariff-calendar-slots.sql`

---

## 2. Modelo relacional

```mermaid
erDiagram
    USERS ||--o{ DEVICES : owns
    USERS }o--|| TARIFFS : active_contract
    USERS ||--o{ ALERTS : receives
    DEVICES ||--o{ READINGS : produces
    DEVICES ||--o{ ALERTS : triggers
    TARIFFS ||--o{ PERIODS : energy_prices
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : power_limits

    TARIFF_CALENDAR_SLOTS {
      bigint id PK
      varchar access_tariff_code
      varchar geographic_zone
      int month_number
      varchar season_code
      varchar day_type
      varchar period_code
      time start_time
      time end_time
    }
```

---

## 3. Tablas principales

### 3.1. `users`

Entidad: `UserEntity`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK heredada de `BaseEntity`. |
| `tariff_id` | `bigint` | FK opcional a la tarifa activa del usuario. |
| `username` | `varchar unique` | Email de login. |
| `password` | `varchar` | Hash de password local o password aleatoria en usuarios OAuth2. |
| `role` | `varchar` | `ROLE_USER` o `ROLE_ADMIN`. |
| `active` | `boolean` | Indica si la cuenta esta habilitada. |
| `created_at`, `updated_at`, `created_by`, `updated_by` | auditoria | Campos heredados de `BaseEntity`. |

`UserEntity` implementa `UserDetails`, asi que Spring Security lo usa directamente para autenticacion y autorizacion.

### 3.2. `devices`

Entidad: `Device`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK. |
| `user_id` | `bigint` | FK opcional al propietario. |
| `name` | `varchar` | Nombre visible del equipo. |
| `mac_address` | `varchar unique` | Identificador tecnico del dispositivo. |
| `is_on` | `boolean` | Estado operativo usado por fisicos y simulados. |
| `is_simulated` | `boolean default false` | Distingue simuladores de hardware real. |
| `simulation_profile` | `varchar` | Perfil de consumo si es simulado. |

La columna `is_simulated` tiene `columnDefinition = "boolean default false"` para que Hibernate pueda anadirla sobre filas existentes sin romper por nulos.

### 3.3. `readings`

Entidad: `Reading`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `time` | `timestamp/timestamptz` | Parte temporal de la PK. |
| `device_id` | `bigint` | Parte de la PK y FK a `devices`. |
| `power_w` | `numeric(10,2)` | Potencia activa instantanea en vatios. |
| `energy_total_kwh` | `numeric(14,4)` | Energia acumulada del odometro en kWh. |
| `is_on` | `boolean` | Estado del enchufe en esa lectura. |

La clave compuesta se define con `@IdClass(ReadingId.class)`:

```java
public class ReadingId implements Serializable {
    private Long device;
    private Instant time;
}
```

### 3.4. `alerts`

Entidad: `Alert`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK. |
| `user_id` | `bigint` | Usuario que recibe la alerta. |
| `device_id` | `bigint` | Dispositivo que la provoca. |
| `type` | `varchar` | Actualmente `OVERPOWER`. |
| `message` | `varchar` | Texto explicativo de la incidencia. |

Las alertas se crean cuando una lectura supera la potencia contratada del periodo vigente.

### 3.5. `tariffs`

Entidad: `Tariff`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK. |
| `name` | `varchar` | Nombre de plantilla o contrato. |
| `market` | `varchar` | Mercado libre o regulado. |
| `access_tariff_code` | `varchar(10)` | Peaje: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | `varchar(20)` | Zona regulatoria: `PENINSULA`, `CANARIAS`, etc. |
| `energy_company` | `varchar` | Comercializadora. |

Una tarifa puede ser plantilla de catalogo o clon privado asociado a un usuario.

### 3.6. `periods`

Entidad: `Period`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK. |
| `tariff_id` | `bigint` | FK obligatoria a `tariffs`. |
| `period_code` | `varchar(2)` | `P1` a `P6`. |
| `price_kwh` | `numeric(10,6)` | Precio energetico contractual en €/kWh. |

Tiene restriccion unica por tarifa y periodo: una tarifa no debe tener dos precios para el mismo `P1`, `P2`, etc.

### 3.7. `tariff_contracted_powers`

Entidad: `TariffContractedPower`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK. |
| `tariff_id` | `bigint` | FK a `tariffs`. |
| `period_code` | `varchar(2)` | Periodo P1-P6. |
| `contracted_power_kw` | `numeric` | Potencia contratada para ese periodo. |

Esta tabla permite que la alerta de maximetro compare la potencia real con el limite contratado del periodo correcto.

### 3.8. `tariff_calendar_slots`

Entidad: `TariffCalendarSlot`

| Columna | Tipo logico | Descripcion |
|---|---|---|
| `id` | `bigint` | PK. |
| `access_tariff_code` | `varchar(10)` | Peaje regulatorio. |
| `geographic_zone` | `varchar(20)` | Zona geografica. |
| `month_number` | `int` | Mes 1-12. |
| `season_code` | `varchar(12)` | Temporada: `HIGH`, `MID_HIGH`, `MID`, `LOW`. |
| `day_type` | `varchar(2)` | Tipo de dia: `A`, `B`, `B1`, `C`, `D`. |
| `period_code` | `varchar(2)` | Periodo aplicable. |
| `start_time` | `time` | Inicio de tramo. |
| `end_time` | `time` | Fin de tramo. |

Esta tabla separa el calendario regulatorio del precio contractual. Es una decision importante: `periods` dice cuanto cuesta cada periodo y `tariff_calendar_slots` dice que periodo aplica en cada instante local.

---

## 4. Scripts SQL de inicializacion

### 4.1. `00-extensions.sql`

Activa extensiones:

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

- `timescaledb` habilita hypertables.
- `pgcrypto` permite generar hashes bcrypt en scripts de seed.

### 4.2. `01-hypertable.sql`

Convierte `readings` en hypertable:

```sql
SELECT create_hypertable('readings', 'time');
```

El script indica que debe ejecutarse cuando `readings` esta vacia. Si ya hay datos, se recomienda:

```sql
SELECT create_hypertable('readings', 'time', migrate_data => true);
```

Verificacion:

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Resultado esperado:

```text
readings | 0
```

o un numero mayor de chunks si ya hay lecturas.

### 4.3. `tariffs-td-schema.sql`

Este script endurece el modelo tarifario que Hibernate no expresa completamente:

- Elimina columnas legacy de `tariffs` y `periods`.
- Anade `access_tariff_code` y `geographic_zone`.
- Crea `CHECK` constraints para peajes, zonas, meses, temporadas, tipos de dia y periodos.
- Crea indice unico `ux_periods_tariff_period_code`.
- Crea indices de consulta para `tariff_calendar_slots`.

Indice de busqueda principal del calendario:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS ux_tariff_calendar_slots_lookup
  ON tariff_calendar_slots (
    access_tariff_code,
    geographic_zone,
    month_number,
    day_type,
    start_time,
    end_time
  );
```

### 4.4. `seed-tariff-calendar-slots.sql`

Carga datos regulatorios:

- Zonas cubiertas: `PENINSULA`, `ISLAS_BALEARES`.
- Peajes cubiertos: `2.0TD`, `3.0TD`.
- Total previsto: 336 filas, 84 por combinacion peaje/zona.

No cubre completamente `CANARIAS`, `CEUTA`, `MELILLA`, `6.1TD` ni `6.2TD` en datos de seed. Aunque el modelo los acepte, los calculos pueden devolver 0 si no hay slot de calendario para esa combinacion.

---

## 5. Consultas reales en repositorios

### 5.1. Intervalo de lecturas por MAC

Repositorio: `ReadingRepository`

```java
@Query("SELECT r FROM Reading r WHERE r.device.macAddress = :macAddress " +
       "AND r.time >= :start AND r.time <= :end ORDER BY r.time ASC")
List<Reading> findReadingsInInterval(
    @Param("macAddress") String macAddress,
    @Param("start") Instant start,
    @Param("end") Instant end
);
```

Equivalente SQL conceptual:

```sql
SELECT r.*
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = :macAddress
  AND r.time >= :start
  AND r.time <= :end
ORDER BY r.time ASC;
```

Esta consulta se usa para:

- Grafica reciente del dashboard.
- Calculo de coste del periodo.
- Calculo de consumo fantasma.

### 5.2. Ultima lectura por dispositivo

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);
```

Uso:

- Endpoint `/api/v1/readings/latest/{macAddress}`.
- Simulacion, para continuar el odometro `energy_total_kwh` desde la ultima lectura.

SQL conceptual:

```sql
SELECT r.*
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = :macAddress
ORDER BY r.time DESC
LIMIT 1;
```

### 5.3. Busqueda por clave logica

```java
Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);
```

Uso:

- `GET /api/v1/readings/search`
- `DELETE /api/v1/readings/search`

### 5.4. Borrado masivo de lecturas de un dispositivo

```java
@Modifying
@Transactional
@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(@Param("macAddress") String macAddress);
```

Uso:

- `DeviceService.deleteById`, antes de borrar el dispositivo.

---

## 6. Resolucion de calendario tarifario

### 6.1. Consulta del periodo aplicable

Repositorio: `TariffCalendarSlotRepository`

```java
@Query("""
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
    """)
Optional<String> findPeriodCode(...);
```

Esta consulta aplica intervalos semiabiertos `[startTime, endTime)`. La excepcion `startTime = endTime` se usa para dias tipo `D` con P6 todo el dia.

### 6.2. Consulta de tipo de dia laborable

```java
@Query("""
    SELECT DISTINCT cs.dayType FROM TariffCalendarSlot cs
    WHERE cs.accessTariffCode = :accessTariffCode
      AND cs.geographicZone   = :zone
      AND cs.monthNumber      = :month
      AND cs.dayType          <> 'D'
    """)
Optional<String> findWorkdayType(...);
```

`CalendarResolverService` devuelve `D` directamente si el dia es sabado o domingo. Para laborables, consulta esta tabla y usa `C` como fallback si el seed no esta cargado.

### 6.3. Zonas horarias

```java
if ("CANARIAS".equalsIgnoreCase(geographicZone)) {
    return ZoneId.of("Atlantic/Canary");
}
return ZoneId.of("Europe/Madrid");
```

Esta decision afecta al consumo fantasma y a la resolucion de periodos. No se calcula con hora UTC directa, sino con hora local del contrato.

---

## 7. Analitica de coste energetico

### 7.1. Endpoint

`GET /api/v1/analytics/cost?macAddress=...&start=...&end=...`

### 7.2. Algoritmo real

Servicio: `ConsumptionService.calculateCostInPeriod`

```mermaid
flowchart TD
    A[Recibir mac, start, end] --> B[Buscar lecturas ordenadas]
    B --> C{Hay al menos 2 lecturas?}
    C -->|No| Z[Devolver 0]
    C -->|Si| D[Buscar dispositivo y tarifa]
    D --> E{Tarifa completa?}
    E -->|No| Z
    E -->|Si| F[Recorrer pares consecutivos]
    F --> G[delta kWh = current - previous]
    G --> H{delta positivo?}
    H -->|No| F
    H -->|Si| I[Resolver periodo por calendario]
    I --> J{Periodo encontrado?}
    J -->|No| F
    J -->|Si| K[delta * priceKwh]
    K --> F
    F --> L[Redondear total a 2 decimales]
```

Formula aplicada por tramo:

```text
coste_tramo = (energy_total_kwh_actual - energy_total_kwh_anterior) * price_kwh_periodo
```

No se integran vatios en el calculo principal porque el dispositivo ya entrega energia acumulada. Esto reduce error frente a calcular kWh a partir de muestras instantaneas irregulares.

### 7.3. Consulta SQL conceptual

La parte de datos para el calculo equivale a:

```sql
SELECT r.time, r.energy_total_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = :macAddress
  AND r.time BETWEEN :start AND :end
ORDER BY r.time ASC;
```

El calculo de deltas se hace en Java para reutilizar la resolucion de calendario y manejar casos degradados.

---

## 8. Analitica de consumo fantasma

### 8.1. Endpoint

`GET /api/v1/analytics/ghost-consumption?macAddress=...&start=...&end=...`

### 8.2. Ventana temporal

La ventana fantasma esta definida en el codigo como:

```text
00:00 <= hora_local < 06:00
```

No se corresponde necesariamente con el periodo valle regulatorio. Es una decision funcional: se quiere medir consumo nocturno de inactividad, no solo el periodo barato de la tarifa.

### 8.3. Algoritmo

`calculateGhostCost` sigue el mismo calculo por deltas que `calculateCostInPeriod`, pero antes de sumar comprueba:

```java
private boolean isGhostWindow(Tariff tariff, Instant instant) {
    ZoneId zoneId = calendarResolverService.resolveZoneIdForTariff(tariff);
    int hour = instant.atZone(zoneId).getHour();
    return hour >= 0 && hour < 6;
}
```

Esto corrige un caso importante: un `Instant` puede ser medianoche en Madrid pero todavia las 23:30 en Canarias. Los tests de `ConsumptionServiceTest` cubren este escenario.

---

## 9. Consultas de alertas de potencia

### 9.1. Datos necesarios

Para decidir si hay alerta:

1. Lectura actual (`readings.power_w`).
2. Tarifa del usuario propietario (`users.tariff_id`).
3. Periodo aplicable por calendario.
4. Potencia contratada en `tariff_contracted_powers`.

### 9.2. Formula

```text
current_power_kw = power_w / 1000
hay_alerta = current_power_kw > contracted_power_kw_del_periodo
```

El porcentaje mostrado en el mensaje se calcula como:

```text
overload_percentage = current_power_kw * 100 / contracted_power_kw
```

### 9.3. Persistencia

Si hay alerta, se inserta en `alerts` con:

- Usuario propietario.
- Dispositivo.
- Tipo `OVERPOWER`.
- Mensaje descriptivo.

Despues se publica por STOMP en `/topic/alerts/{username}`.

---

## 10. Consultas utiles para explotacion y defensa del proyecto

### 10.1. Verificar hypertable

```sql
SELECT hypertable_schema, hypertable_name, num_dimensions, num_chunks
FROM timescaledb_information.hypertables
WHERE hypertable_name = 'readings';
```

### 10.2. Ultimas lecturas por dispositivo

```sql
SELECT d.name, d.mac_address, r.time, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
ORDER BY r.time DESC
LIMIT 20;
```

### 10.3. Consumo acumulado por dispositivo en un periodo

```sql
WITH ordered AS (
  SELECT
    d.mac_address,
    r.time,
    r.energy_total_kwh,
    LAG(r.energy_total_kwh) OVER (
      PARTITION BY d.mac_address
      ORDER BY r.time
    ) AS previous_kwh
  FROM readings r
  JOIN devices d ON d.id = r.device_id
  WHERE r.time >= :start
    AND r.time <= :end
)
SELECT
  mac_address,
  SUM(GREATEST(energy_total_kwh - previous_kwh, 0)) AS consumed_kwh
FROM ordered
WHERE previous_kwh IS NOT NULL
GROUP BY mac_address;
```

Esta consulta es util para informes, aunque el backend actual calcula por Java para aplicar calendario y precio.

### 10.4. Potencia maxima por dispositivo

```sql
SELECT
  d.mac_address,
  d.name,
  MAX(r.power_w) AS max_power_w
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE r.time >= :start
  AND r.time <= :end
GROUP BY d.mac_address, d.name
ORDER BY max_power_w DESC;
```

### 10.5. Alertas por usuario

```sql
SELECT
  u.username,
  d.mac_address,
  a.type,
  a.message,
  a.created_at
FROM alerts a
JOIN users u ON u.id = a.user_id
JOIN devices d ON d.id = a.device_id
ORDER BY a.created_at DESC;
```

### 10.6. Cobertura del calendario tarifario cargado

```sql
SELECT access_tariff_code, geographic_zone, COUNT(*) AS slots
FROM tariff_calendar_slots
GROUP BY access_tariff_code, geographic_zone
ORDER BY access_tariff_code, geographic_zone;
```

Resultado esperado con el seed actual:

```text
2.0TD | ISLAS_BALEARES | 84
2.0TD | PENINSULA      | 84
3.0TD | ISLAS_BALEARES | 84
3.0TD | PENINSULA      | 84
```

---

## 11. Limitaciones tecnicas actuales

- `readings` es hypertable, pero no hay compresion configurada.
- No hay politica de retencion automatica.
- No hay agregados continuos para consultas historicas.
- No hay endpoint backend que use `time_bucket`.
- `ddl-auto=update` delega parte del esquema en Hibernate; los scripts SQL completan lo que Hibernate no expresa.
- El seed de calendario no cubre todas las zonas y peajes aceptados por el modelo.

---

## 12. Mejoras futuras sobre TimescaleDB

### 12.1. Agregado continuo por minuto

Cuando haya volumen real de datos, se puede plantear:

```sql
CREATE MATERIALIZED VIEW readings_1m
WITH (timescaledb.continuous) AS
SELECT
  time_bucket('1 minute', time) AS bucket,
  device_id,
  avg(power_w) AS avg_power_w,
  max(power_w) AS max_power_w,
  max(energy_total_kwh) - min(energy_total_kwh) AS delta_kwh
FROM readings
GROUP BY bucket, device_id;
```

No esta en el proyecto actual; se documenta como linea futura porque encaja con TimescaleDB y reduciria coste de consultas largas.

### 12.2. Retencion

Una politica posible:

```sql
SELECT add_retention_policy('readings', INTERVAL '2 years');
```

Tampoco esta activa ahora. Antes de aplicarla habria que decidir requisitos legales y funcionales sobre historico energetico.

### 12.3. Compresion

Una opcion futura:

```sql
ALTER TABLE readings SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'device_id'
);

SELECT add_compression_policy('readings', INTERVAL '30 days');
```

Debe probarse con datos reales antes de llevarlo a produccion.
