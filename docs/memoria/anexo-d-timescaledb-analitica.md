# Anexo D - TimescaleDB, tablas y analitica

## 1. Objetivo de la base de datos

Wattimizer necesita guardar dos tipos de informacion:

1. **Datos de negocio:** usuarios, dispositivos, tarifas, periodos y alertas.
2. **Datos temporales:** lecturas electricas generadas continuamente por dispositivos IoT o simuladores.

Para no tratar las lecturas como una tabla relacional normal, el proyecto usa PostgreSQL con TimescaleDB. La tabla `readings` se crea inicialmente mediante JPA y despues se convierte en hypertable por la columna `time`.

## 2. Modelo relacional principal

```mermaid
erDiagram
    USERS {
        bigint id PK
        bigint tariff_id FK
        varchar username
        varchar password
        varchar role
        boolean active
        timestamp created_at
        timestamp updated_at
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

    TARIFFS {
        bigint id PK
        varchar name
        varchar market
        varchar access_tariff_code
        varchar geographic_zone
        varchar energy_company
    }

    PERIODS {
        bigint id PK
        bigint tariff_id FK
        varchar period_code
        numeric price_kwh
    }

    TARIFF_CONTRACTED_POWERS {
        bigint id PK
        bigint tariff_id FK
        varchar period_code
        numeric contracted_power_kw
    }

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

    ALERTS {
        bigint id PK
        bigint user_id FK
        bigint device_id FK
        varchar type
        varchar message
    }

    USERS ||--o{ DEVICES : posee
    USERS }o--|| TARIFFS : usa
    DEVICES ||--o{ READINGS : genera
    USERS ||--o{ ALERTS : recibe
    DEVICES ||--o{ ALERTS : dispara
    TARIFFS ||--o{ PERIODS : precios
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : potencias
```

## 3. Tabla `readings`

La entidad Java `Reading` define:

```java
@Entity
@Table(name = "readings")
@IdClass(ReadingId.class)
public class Reading {
    @Id
    @Column(nullable = false, updatable = false)
    private Instant time;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "device_id", nullable = false)
    private Device device;

    @Column(name = "power_w", precision = 10, scale = 2)
    private BigDecimal powerW;

    @Column(name = "energy_total_kwh", precision = 14, scale = 4)
    private BigDecimal energyTotalKwh;

    @Column(name = "is_on")
    private Boolean isOn;
}
```

La clave primaria compuesta `(time, device_id)` permite guardar multiples dispositivos en el mismo instante sin colision. En la simulacion, ademas, `SimulatedTelemetryProcessor` introduce un pequeno desfase por dispositivo para evitar colisiones si dos ticks coinciden demasiado.

## 4. Conversion a hypertable

El script `backend/src/main/resources/db/dev-seed/01-hypertable.sql` contiene:

```sql
SELECT create_hypertable('readings', 'time');
```

Debe ejecutarse despues de que Hibernate cree la tabla y antes de que entren datos MQTT. Si ya hay filas, el propio script documenta la alternativa:

```sql
SELECT create_hypertable('readings', 'time', migrate_data => true);
```

TimescaleDB particiona internamente por tiempo. Esto mejora el rendimiento de consultas por intervalo, que son las mas frecuentes en la aplicacion.

### Verificacion

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Debe aparecer `readings`.

## 5. Tablas de tarifas

### 5.1. `tariffs`

Guarda datos generales del contrato:

- `name`
- `market`
- `access_tariff_code`
- `geographic_zone`
- `energy_company`

El script `tariffs-td-schema.sql` asegura restricciones:

```sql
CHECK (access_tariff_code IN ('2.0TD', '3.0TD', '6.1TD', '6.2TD'))
CHECK (geographic_zone IN ('PENINSULA', 'CANARIAS', 'ISLAS_BALEARES', 'CEUTA', 'MELILLA'))
```

### 5.2. `periods`

Guarda precios de energia:

- `tariff_id`
- `period_code`
- `price_kwh`

Indice unico:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS ux_periods_tariff_period_code
  ON periods (tariff_id, period_code);
```

No guarda horarios. Esta decision evita duplicar calendario regulatorio en cada tarifa.

### 5.3. `tariff_contracted_powers`

Guarda potencia contratada por periodo:

- `tariff_id`
- `period_code`
- `contracted_power_kw`

Restricciones:

- `period_code` dentro de `P1` a `P6`.
- `contracted_power_kw > 0`.
- indice por `tariff_id`.
- unicidad logica por `(tariff_id, period_code)` desde la entidad.

El orden `P1 <= P2 <= ... <= P6` se valida en Java, porque es una regla que compara varias filas.

### 5.4. `tariff_calendar_slots`

Tabla regulatoria global. Resuelve:

```text
access_tariff_code + geographic_zone + month_number + day_type + hora local
=> period_code
```

Campos:

- `access_tariff_code`
- `geographic_zone`
- `month_number`
- `season_code`
- `day_type`
- `period_code`
- `start_time`
- `end_time`

Indices:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS ux_tariff_calendar_slots_lookup
  ON tariff_calendar_slots (
    access_tariff_code, geographic_zone, month_number, day_type, start_time, end_time
  );

CREATE INDEX IF NOT EXISTS ix_tariff_calendar_slots_period_code
  ON tariff_calendar_slots (
    access_tariff_code, geographic_zone, month_number, day_type, period_code
  );
```

La semantica de intervalos es semiabierta: `[start_time, end_time)`. La excepcion documentada en la entidad es el tipo de dia `D`, donde puede representarse el dia completo con `start_time = end_time`.

## 6. Repositorios y consultas actuales

`ReadingRepository` contiene las consultas usadas por el backend:

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);

Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);

@Query("SELECT r FROM Reading r WHERE r.device.macAddress = :macAddress " +
       "AND r.time >= :start AND r.time <= :end ORDER BY r.time ASC")
List<Reading> findReadingsInInterval(
    @Param("macAddress") String macAddress,
    @Param("start") Instant start,
    @Param("end") Instant end);
```

Tambien hay borrados:

```java
@Query("DELETE FROM Reading r WHERE r.time = :time AND r.device.macAddress = :macAddress")
Long deleteByTimeAndDeviceMacAddress(...);

@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(...);
```

La consulta mas importante es por intervalo. Es la base de:

- Historico reciente del dashboard.
- Calculo de coste.
- Calculo de consumo fantasma.

## 7. Consultas SQL analiticas equivalentes

Aunque el backend usa JPQL y calcula costes en Java, estas consultas muestran como se puede explotar la hypertable directamente.

### 7.1. Ultima lectura por dispositivo

```sql
SELECT r.time,
       d.mac_address,
       r.power_w,
       r.energy_total_kwh,
       r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000001'
ORDER BY r.time DESC
LIMIT 1;
```

Equivale a `findFirstByDeviceMacAddressOrderByTimeDesc`.

### 7.2. Lecturas de los ultimos dos minutos

```sql
SELECT r.time,
       d.mac_address,
       r.power_w,
       r.energy_total_kwh,
       r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000001'
  AND r.time >= now() - interval '120 seconds'
  AND r.time <= now()
ORDER BY r.time ASC;
```

Es la consulta que conceptualmente alimenta el endpoint:

```text
GET /api/v1/readings/device/{macAddress}/recent?seconds=120
```

### 7.3. Potencia media y maxima por minuto

```sql
SELECT time_bucket('1 minute', r.time) AS bucket_minute,
       d.mac_address,
       avg(r.power_w) AS avg_power_w,
       max(r.power_w) AS max_power_w
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000001'
  AND r.time >= now() - interval '1 hour'
GROUP BY bucket_minute, d.mac_address
ORDER BY bucket_minute;
```

Esta consulta usa `time_bucket`, propia de TimescaleDB. Actualmente no hay endpoint REST que la exponga, pero seria una mejora natural para graficas historicas.

### 7.4. Energia consumida en un intervalo

Como `energy_total_kwh` es un odometro acumulado, el consumo del intervalo se obtiene restando maximo y minimo:

```sql
SELECT d.mac_address,
       max(r.energy_total_kwh) - min(r.energy_total_kwh) AS consumed_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000001'
  AND r.time >= timestamptz '2026-12-01T00:00:00Z'
  AND r.time <= timestamptz '2026-12-01T23:59:59Z'
GROUP BY d.mac_address;
```

El backend actual hace un calculo mas defensivo: suma solo deltas positivos entre lecturas consecutivas para ignorar reinicios o saltos negativos.

### 7.5. Coste estimado por periodo tarifario

La consulta completa depende de resolver calendario local. A modo analitico, si ya se conoce el `period_code`, se puede unir con `periods`:

```sql
WITH ordered AS (
  SELECT r.time,
         d.mac_address,
         u.tariff_id,
         r.energy_total_kwh,
         lag(r.energy_total_kwh) OVER (
           PARTITION BY d.id
           ORDER BY r.time
         ) AS previous_kwh
  FROM readings r
  JOIN devices d ON d.id = r.device_id
  JOIN users u ON u.id = d.user_id
  WHERE d.mac_address = 'SIM000000001'
    AND r.time >= timestamptz '2026-12-01T00:00:00Z'
    AND r.time <= timestamptz '2026-12-01T23:59:59Z'
),
deltas AS (
  SELECT *,
         energy_total_kwh - previous_kwh AS delta_kwh
  FROM ordered
  WHERE previous_kwh IS NOT NULL
    AND energy_total_kwh > previous_kwh
)
SELECT sum(d.delta_kwh * p.price_kwh) AS estimated_cost_eur
FROM deltas d
JOIN periods p ON p.tariff_id = d.tariff_id
WHERE p.period_code = 'P3';
```

El servicio Java no fija `P3`: llama a `CalendarResolverService.resolveApplicablePeriod` para cada instante.

### 7.6. Consumo fantasma horario

```sql
WITH ordered AS (
  SELECT r.time,
         d.mac_address,
         r.energy_total_kwh,
         lag(r.energy_total_kwh) OVER (
           PARTITION BY d.id
           ORDER BY r.time
         ) AS previous_kwh
  FROM readings r
  JOIN devices d ON d.id = r.device_id
  WHERE d.mac_address = 'SIM000000001'
    AND r.time >= timestamptz '2026-12-01T00:00:00Z'
    AND r.time <= timestamptz '2026-12-01T23:59:59Z'
)
SELECT sum(energy_total_kwh - previous_kwh) AS ghost_kwh
FROM ordered
WHERE previous_kwh IS NOT NULL
  AND energy_total_kwh > previous_kwh
  AND extract(hour FROM (time AT TIME ZONE 'Europe/Madrid')) BETWEEN 0 AND 5;
```

El backend usa la zona local resuelta por `CalendarResolverService`, por lo que Canarias no se confunde con Peninsula.

## 8. Borrado seguro de dispositivos

Antes de eliminar un dispositivo, `DeviceService.deleteById` ejecuta:

```java
readingRepository.deleteAllByDeviceMacAddress(macAddress);
alertRepository.deleteByDeviceId(id);
deviceRepository.delete(device);
```

Esto evita que queden lecturas o alertas apuntando a un dispositivo inexistente. Ademas, reduce el riesgo de que PostgreSQL bloquee el borrado por claves foraneas.

## 9. Relacion con analitica del backend

### 9.1. Coste total

`ConsumptionService.calculateCostInPeriod`:

1. Recupera lecturas ordenadas por tiempo.
2. Verifica que hay al menos dos lecturas.
3. Busca el dispositivo y su tarifa.
4. Recorre lecturas desde la segunda.
5. Calcula delta positivo de `energyTotalKwh`.
6. Resuelve periodo aplicable.
7. Multiplica delta por `priceKwh`.
8. Redondea a dos decimales.

Esta estrategia es robusta porque no presupone frecuencia fija de muestreo.

### 9.2. Consumo fantasma

`calculateGhostCost` repite el proceso, pero antes de sumar comprueba:

```java
int hour = instant.atZone(zoneId).getHour();
return hour >= 0 && hour < 6;
```

La ventana fantasma es una regla de negocio del proyecto, no una regla regulatoria de peajes.

### 9.3. Coste instantaneo

`calculateInstantaneousCost` calcula:

```text
kWh = (powerW / 1000) * (durationSeconds / 3600)
coste = kWh * priceKwh
```

Esta funcion es util para estimaciones puntuales, pero las analiticas principales del dashboard se apoyan en el odometro acumulado.

## 10. Scripts SQL incluidos

| Script | Funcion |
| --- | --- |
| `db/dev-seed/00-extensions.sql` | Activa extensiones necesarias. |
| `db/dev-seed/01-hypertable.sql` | Convierte `readings` en hypertable. |
| `db/dev-seed/03-seed-users-dev.sql` | Inserta usuarios de desarrollo. |
| `db/dev-seed/04-seed-device-shelly.sql` | Inserta dispositivo Shelly de desarrollo. |
| `db/dev-seed/05-seed-device-simulation.sql` | Inserta dispositivos simulados. |
| `db/tariffs-td-schema.sql` | Ajusta modelo tarifario TD y restricciones. |
| `db/seed-tariff-calendar-slots.sql` | Carga calendario regulatorio por peaje/zona/mes/tipo de dia. |
| `db/prod/99-resync-sequences.sql` | Resincroniza secuencias tras seeds o inserciones manuales. |

La cobertura de calendario semilla esta centrada en `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`. Las entidades admiten mas zonas y peajes, pero no conviene afirmar que todos los casos regulatorios estan completamente cargados si el seed no los cubre.

## 11. Mejoras tecnicas futuras

La base actual funciona para el MVP, pero TimescaleDB permite mejoras claras:

- Crear endpoints agregados con `time_bucket` para graficas por minuto, hora o dia.
- Definir politicas de retencion para lecturas antiguas si el volumen crece.
- Activar compresion de chunks historicos.
- Crear vistas materializadas o continuous aggregates para coste diario.
- Mover consultas de coste muy pesadas desde Java a SQL analitico si aumenta el numero de lecturas.

## 12. Valoracion tecnica

El modelo combina JPA con SQL especifico de TimescaleDB. Esta mezcla es razonable en el proyecto: JPA simplifica entidades, relaciones y servicios, mientras que los scripts SQL cubren lo que Hibernate no puede expresar bien, como `create_hypertable`, checks regulatorios e indices especializados. La decision mantiene productividad en el desarrollo sin renunciar a una base preparada para datos temporales.
