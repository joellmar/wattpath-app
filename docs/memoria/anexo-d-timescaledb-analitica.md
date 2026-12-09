# Anexo D. TimescaleDB y consultas analiticas

## 1. Objetivo de la base de datos

Wattimizer necesita guardar datos de negocio normales y lecturas temporales de
alta frecuencia. Por eso usa PostgreSQL como base relacional y TimescaleDB para
optimizar la tabla `readings`, que almacena la telemetria.

El diseno actual es conservador:

- Hibernate crea o actualiza las tablas con `spring.jpa.hibernate.ddl-auto=update`.
- Scripts SQL posteriores anaden extension, hypertable y constraints que Hibernate
  no expresa bien.
- Solo `readings` se convierte en hypertable.
- No hay, en el codigo actual, continuous aggregates, politicas de compresion,
  politicas de retencion ni endpoints con `time_bucket`.

## 2. Servicios de infraestructura

En `docker-compose.yml` la base de datos se define asi:

```yaml
timescaledb:
  image: timescale/timescaledb-ha:pg17
  container_name: db_iot
  restart: always
  environment:
    POSTGRES_DB: ${DB_NAME:-wattimizer_db}
    POSTGRES_USER: ${DB_USER:-postgres}
    POSTGRES_PASSWORD: ${DB_PASSWORD}
  volumes:
    - pgdata:/var/lib/postgresql/data
  networks:
    - iot_net
```

Aunque la imagen se llame `timescaledb-ha`, en este Compose se ejecuta un unico
contenedor. No es un despliegue de alta disponibilidad real.

## 3. Modelo relacional

```mermaid
erDiagram
    USERS {
        bigint id PK
        varchar username UK
        varchar password
        varchar role
        boolean active
        bigint tariff_id FK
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
        bigint device_id PK
        numeric power_w
        numeric energy_total_kwh
        boolean is_on
    }

    ALERTS {
        bigint id PK
        bigint user_id FK
        bigint device_id FK
        varchar type
        varchar message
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

    USERS ||--o{ DEVICES : owns
    USERS }o--|| TARIFFS : has
    USERS ||--o{ ALERTS : receives
    DEVICES ||--o{ READINGS : emits
    DEVICES ||--o{ ALERTS : triggers
    TARIFFS ||--o{ PERIODS : contains
    TARIFFS ||--o{ TARIFF_CONTRACTED_POWERS : contains
```

## 4. Tabla `readings` como hypertable

Entidad Java: `Reading.java`

```java
@Entity
@Table(name = "readings")
@IdClass(ReadingId.class)
public class Reading {
    @Id
    private Instant time;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "device_id", nullable = false)
    private Device device;

    private BigDecimal powerW;
    private BigDecimal energyTotalKwh;
    private Boolean isOn;
}
```

Script: `backend/src/main/resources/db/dev-seed/01-hypertable.sql`

```sql
SELECT create_hypertable('readings', 'time');
```

El script debe ejecutarse despues de que Hibernate cree la tabla y antes de que
entren lecturas. Si ya hay datos, el propio comentario del script indica la
variante:

```sql
SELECT create_hypertable('readings', 'time', migrate_data => true);
```

### 4.1. Por que `time`

TimescaleDB particiona por tiempo. En este proyecto la consulta mas repetida es:

- dame lecturas de una MAC,
- entre dos instantes,
- ordenadas de menor a mayor.

Por eso la columna `time` es la dimension natural de la hypertable.

### 4.2. Clave compuesta

`ReadingId` contiene:

```java
private Long device;
private Instant time;
```

La combinacion evita dos lecturas del mismo dispositivo en el mismo instante. En
simuladores se anade un desfase por dispositivo (`device.getId() % 1000L`) para
reducir colisiones cuando varios simuladores generan lecturas en el mismo tick.

## 5. Tablas tarifarias

### 5.1. `tariffs`

Entidad: `Tariff.java`

Campos principales:

- `name`
- `market`
- `accessTariffCode`
- `geographicZone`
- `energyCompany`
- `periods`
- `contractedPowers`

`accessTariffCode` representa el peaje (`2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`) y
`geographicZone` permite resolver calendarios distintos, por ejemplo Peninsula y
Canarias.

### 5.2. `periods`

Entidad: `Period.java`

Guarda precios contractuales por periodo:

| Campo | Funcion |
|---|---|
| `tariff_id` | Tarifa propietaria. |
| `period_code` | `P1` a `P6`. |
| `price_kwh` | Precio en euros por kWh. |

Los horarios no se guardan aqui. Esa decision es importante: el precio es del
contrato, pero el calendario regulatorio vive en `tariff_calendar_slots`.

### 5.3. `tariff_contracted_powers`

Entidad: `TariffContractedPower.java`

Guarda la potencia contratada por periodo. `AlertService` la usa para comparar
contra la potencia real:

```text
currentPowerKw = reading.powerW / 1000
currentPowerKw > contractedPowerKw => alerta OVERPOWER
```

### 5.4. `tariff_calendar_slots`

Entidad: `TariffCalendarSlot.java`

Tabla de dimension regulatoria:

| Campo | Funcion |
|---|---|
| `access_tariff_code` | Distingue 2.0TD, 3.0TD, 6.1TD, 6.2TD. |
| `geographic_zone` | Zona geografica espanola. |
| `month_number` | Mes 1-12. |
| `season_code` | Temporada: `HIGH`, `MID_HIGH`, `MID`, `LOW`. |
| `day_type` | Tipo de dia: `A`, `B`, `B1`, `C`, `D`. |
| `period_code` | Periodo aplicable. |
| `start_time`, `end_time` | Rango horario local. |

El seed actual cubre:

- peajes `2.0TD` y `3.0TD`,
- zonas `PENINSULA` e `ISLAS_BALEARES`,
- 336 filas en total.

Aunque los constraints admiten mas zonas y peajes, no hay seed completo para
todos ellos.

## 6. Scripts SQL

| Script | Funcion | Momento de ejecucion |
|---|---|---|
| `db/dev-seed/00-extensions.sql` | Activa extensiones necesarias. | Antes de hypertable. |
| `db/dev-seed/01-hypertable.sql` | Convierte `readings` en hypertable. | Tras crear tablas, antes de datos. |
| `db/tariffs-td-schema.sql` | Ajusta columnas, constraints e indices tarifarios. | Tras Hibernate. |
| `db/seed-tariff-calendar-slots.sql` | Inserta calendario regulatorio TD. | Tras constraints. |
| `db/prod/99-resync-sequences.sql` | Resincroniza secuencias. | Ultimo paso. |

Orden recomendado en despliegue:

```bash
PSQL="docker compose exec -T timescaledb psql -U postgres -d wattimizer_db"

$PSQL < backend/src/main/resources/db/dev-seed/00-extensions.sql
$PSQL < backend/src/main/resources/db/dev-seed/01-hypertable.sql
$PSQL < backend/src/main/resources/db/tariffs-td-schema.sql
$PSQL < backend/src/main/resources/db/seed-tariff-calendar-slots.sql
$PSQL < backend/src/main/resources/db/prod/99-resync-sequences.sql
```

## 7. Consultas JPA sobre lecturas

Repositorio: `ReadingRepository.java`

### 7.1. Ultima lectura por dispositivo

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);
```

Uso:

- mostrar ultima lectura,
- obtener odometro anterior en simulacion.

### 7.2. Lecturas por intervalo

```java
@Query("SELECT r FROM Reading r WHERE r.device.macAddress = :macAddress " +
       "AND r.time >= :start AND r.time <= :end ORDER BY r.time ASC")
List<Reading> findReadingsInInterval(
    @Param("macAddress") String macAddress,
    @Param("start") Instant start,
    @Param("end") Instant end
);
```

Uso:

- historico reciente del dashboard,
- calculo de coste total,
- calculo de consumo fantasma.

La consulta ordena ascendente porque `ConsumptionService` necesita comparar cada
lectura con la anterior para obtener el delta positivo de kWh.

### 7.3. Busqueda y borrado por clave logica

```java
Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);

@Query("DELETE FROM Reading r WHERE r.time = :time AND r.device.macAddress = :macAddress")
Long deleteByTimeAndDeviceMacAddress(Instant time, String macAddress);
```

El controlador usa estas consultas en `/api/v1/readings/search`.

### 7.4. Borrado seguro por dispositivo

```java
@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(String macAddress);
```

`DeviceService.deleteById` llama a esta consulta antes de borrar el dispositivo.
Asi evita violaciones de clave foranea al eliminar un equipo con lecturas.

## 8. Consultas sobre calendario tarifario

Repositorio: `TariffCalendarSlotRepository.java`

### 8.1. Resolver periodo aplicable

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
Optional<String> findPeriodCode(...)
```

La semantica principal es intervalo semiabierto `[startTime, endTime)`. Hay dos
excepciones:

- tipo `D` con `startTime == endTime` representa dia completo,
- `end_time = 23:59` cubre el ultimo tramo del dia porque PostgreSQL `TIME` no
  admite `24:00`.

### 8.2. Resolver tipo de dia laborable

```java
@Query("""
    SELECT DISTINCT cs.dayType FROM TariffCalendarSlot cs
    WHERE cs.accessTariffCode = :accessTariffCode
      AND cs.geographicZone   = :zone
      AND cs.monthNumber      = :month
      AND cs.dayType          <> 'D'
    """)
Optional<String> findWorkdayType(...)
```

`CalendarResolverService` devuelve `D` directamente para sabado y domingo. Para
dias laborables consulta esta query y obtiene la letra de temporada del seed.

## 9. Algoritmo de coste total

Servicio: `ConsumptionService.calculateCostInPeriod`

Entrada:

- `macAddress`
- `start`
- `end`

Pasos:

1. Cargar lecturas de la MAC en el intervalo.
2. Si hay menos de dos lecturas, devolver `0`.
3. Buscar dispositivo y tarifa del usuario propietario.
4. Recorrer lecturas desde la segunda.
5. Calcular delta:

```text
deltaKwh = current.energyTotalKwh - previous.energyTotalKwh
```

6. Ignorar delta si es nulo, cero o negativo.
7. Resolver periodo aplicable de la lectura actual.
8. Multiplicar delta por `priceKwh`.
9. Acumular y redondear a 2 decimales.

```mermaid
flowchart TD
    A[Lecturas ordenadas ASC] --> B{Hay al menos 2?}
    B -->|No| Z[0 EUR]
    B -->|Si| C[Para cada lectura actual]
    C --> D[delta = actual - anterior]
    D --> E{delta > 0?}
    E -->|No| C
    E -->|Si| F[Resolver periodo por calendario]
    F --> G{Hay precio?}
    G -->|No| C
    G -->|Si| H[deltaKwh * priceKwh]
    H --> I[Sumar al total]
    I --> C
```

La decision de ignorar deltas negativos protege contra reinicios del contador del
hardware, donde el odometro puede volver a un valor menor.

## 10. Algoritmo de consumo fantasma

Servicio: `ConsumptionService.calculateGhostCost`

El consumo fantasma se define como consumo entre **00:00 y 05:59 hora local del
contrato**, no como periodo valle regulatorio. Esto es importante porque una zona
como Canarias no tiene la misma hora local que Peninsula.

Pasos diferentes respecto al coste total:

1. Para cada lectura actual se comprueba `isGhostWindow(tariff, current.time)`.
2. `isGhostWindow` usa `calendarResolverService.resolveZoneIdForTariff(tariff)`.
3. Solo si la hora local esta entre 0 y 5 se calcula el coste.

Zonas:

```java
if ("CANARIAS".equalsIgnoreCase(geographicZone)) {
    return ZoneId.of("Atlantic/Canary");
}
return ZoneId.of("Europe/Madrid");
```

Hay tests especificos para evitar el bug de contar como fantasma un instante que
es medianoche en Madrid pero aun no lo es en Canarias.

## 11. Analitica disponible por REST

Controlador: `ConsumptionController.java`

### 11.1. Coste total

```http
GET /api/v1/analytics/cost?macAddress=SIM000000001&start=2026-12-09T00:00:00Z&end=2026-12-09T22:00:00Z
```

Respuesta:

```json
{
  "macAddress": "SIM000000001",
  "totalCostEur": 1.25,
  "start": "2026-12-09T00:00:00Z",
  "end": "2026-12-09T22:00:00Z"
}
```

### 11.2. Consumo fantasma

```http
GET /api/v1/analytics/ghost-consumption?macAddress=SIM000000001&start=2026-12-09T00:00:00Z&end=2026-12-09T22:00:00Z
```

Respuesta:

```json
{
  "macAddress": "SIM000000001",
  "ghostCostEur": 0.18,
  "start": "2026-12-09T00:00:00Z",
  "end": "2026-12-09T22:00:00Z"
}
```

Ambos endpoints validan primero que la MAC pertenece al usuario autenticado.

## 12. Consultas SQL utiles para explotacion

Estas consultas no estan expuestas como endpoints especificos, pero sirven para
comprobar la base de datos durante despliegue o mantenimiento.

### 12.1. Comprobar hypertables

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Debe aparecer `readings`.

### 12.2. Ultimas lecturas

```sql
SELECT r.time, d.mac_address, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
ORDER BY r.time DESC
LIMIT 10;
```

### 12.3. Lecturas recientes por MAC

```sql
SELECT r.time, r.power_w, r.energy_total_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000001'
  AND r.time >= now() - interval '2 minutes'
ORDER BY r.time ASC;
```

### 12.4. Dispositivos simulados activos

```sql
SELECT name, mac_address, simulation_profile, is_on
FROM devices
WHERE is_simulated = true
ORDER BY name;
```

### 12.5. Calendario cargado por zona y peaje

```sql
SELECT access_tariff_code, geographic_zone, count(*) AS slots
FROM tariff_calendar_slots
GROUP BY access_tariff_code, geographic_zone
ORDER BY access_tariff_code, geographic_zone;
```

## 13. Limitaciones y mejoras tecnicas

Limitaciones actuales:

- `readings` se consulta por JPQL; no hay consulta nativa con `time_bucket`.
- No se ha configurado compresion de chunks.
- No hay retencion automatica de datos antiguos.
- No existen agregados continuos para historicos largos.
- `listByUsername` de `ReadingService` filtra en memoria tras `findAll`, valido
  para MVP pero mejorable si crece el volumen.

Mejoras razonables:

- Crear indices adicionales si el volumen por MAC crece mucho.
- Sustituir `ReadingService.listByUsername` por query filtrada en repositorio.
- Anadir endpoint de historico agregado por hora/dia usando `time_bucket`.
- Definir politica de retencion para lecturas de baja resolucion antiguas.
- Activar compresion TimescaleDB cuando haya datos reales suficientes.
