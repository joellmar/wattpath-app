# Anexo D - TimescaleDB, modelo de tablas y consultas analiticas

## 1. Papel de TimescaleDB en Wattimizer

Wattimizer usa PostgreSQL como base relacional principal y TimescaleDB para optimizar la tabla de lecturas energeticas. La entidad de negocio sigue modelada con JPA, pero la tabla `readings` se convierte en hypertable para trabajar mejor con datos temporales.

La decision tiene sentido porque las lecturas IoT crecen con el tiempo: cada dispositivo genera muestras periodicas, y el sistema necesita consultar ventanas temporales recientes o historicas.

Archivos principales:

- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/*`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/repositories/*`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/ConsumptionService.java`
- `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/services/CalendarResolverService.java`
- `backend/src/main/resources/db/dev-seed/01-hypertable.sql`
- `backend/src/main/resources/db/tariffs-td-schema.sql`
- `backend/src/main/resources/db/seed-tariff-calendar-slots.sql`

## 2. Modelo relacional principal

### 2.1. `users`

Entidad: `UserEntity`

| Campo | Descripcion |
|---|---|
| `id` | Identificador heredado de `BaseEntity`. |
| `username` | Email de usuario, unico y obligatorio. |
| `password` | Hash de contrasena. |
| `role` | `ROLE_USER` o `ROLE_ADMIN`. |
| `active` | Indica si la cuenta esta habilitada. |
| `tariff_id` | Tarifa privada asociada al usuario. Puede ser nula. |

`UserEntity` implementa `UserDetails`, por lo que Spring Security puede usarla directamente en autenticacion y autorizacion.

### 2.2. `devices`

Entidad: `Device`

| Campo | Descripcion |
|---|---|
| `id` | Identificador. |
| `user_id` | Usuario propietario, nullable para equipos no vinculados. |
| `name` | Nombre visible del dispositivo. |
| `mac_address` | MAC unica del equipo. |
| `is_on` | Estado encendido/apagado. |
| `is_simulated` | Indica si el equipo es simulado. |
| `simulation_profile` | Perfil de consumo simulado. |

La MAC es unica porque se usa como identificador estable tanto en MQTT como en el frontend.

### 2.3. `readings`

Entidad: `Reading`

| Campo | Tipo Java | Descripcion |
|---|---|---|
| `time` | `Instant` | Instante UTC de la muestra. |
| `device_id` | `Device` | Dispositivo propietario de la muestra. |
| `power_w` | `BigDecimal` | Potencia activa instantanea. |
| `energy_total_kwh` | `BigDecimal` | Energia acumulada del contador. |
| `is_on` | `Boolean` | Estado del equipo en esa muestra. |

La clave primaria es compuesta:

```text
(time, device_id)
```

Esto impide duplicar lecturas del mismo equipo en el mismo instante. En simuladores se anade un desfase de milisegundos por ID para reducir colisiones cuando varios equipos se procesan en el mismo tick.

### 2.4. `alerts`

Entidad: `Alert`

| Campo | Descripcion |
|---|---|
| `id` | Identificador. |
| `user_id` | Usuario receptor. |
| `device_id` | Dispositivo que genero la alerta. |
| `type` | Tipo de alerta. |
| `message` | Mensaje mostrado al usuario. |

Las alertas se vinculan a usuario y dispositivo para permitir filtrado seguro por propietario.

### 2.5. Tablas de tarifa

#### `tariffs`

| Campo | Descripcion |
|---|---|
| `name` | Nombre de la tarifa. |
| `market` | Mercado libre o regulado. |
| `access_tariff_code` | Peaje: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | Zona: `PENINSULA`, `ISLAS_BALEARES`, etc. |
| `energy_company` | Comercializadora. |

#### `periods`

Guarda precios contractuales de energia:

| Campo | Descripcion |
|---|---|
| `tariff_id` | Tarifa propietaria. |
| `period_code` | `P1` a `P6`. |
| `price_kwh` | Precio en euros por kWh. |

Restriccion relevante: indice unico por `(tariff_id, period_code)`.

#### `tariff_contracted_powers`

Guarda potencia contratada por periodo:

| Campo | Descripcion |
|---|---|
| `tariff_id` | Tarifa propietaria. |
| `period_code` | `P1` a `P6`. |
| `contracted_power_kw` | Potencia contratada en kW. |

#### `tariff_calendar_slots`

Tabla regulatoria global:

| Campo | Descripcion |
|---|---|
| `access_tariff_code` | Peaje al que aplica el slot. |
| `geographic_zone` | Zona geografica. |
| `month_number` | Mes 1-12. |
| `season_code` | Temporada: `HIGH`, `MID_HIGH`, `MID`, `LOW`. |
| `day_type` | Tipo de dia: `A`, `B`, `B1`, `C`, `D`. |
| `period_code` | Periodo aplicable. |
| `start_time` | Inicio local del intervalo. |
| `end_time` | Fin local del intervalo. |

Esta tabla evita codificar horarios en Java y permite adaptar la regulacion cargando datos.

## 3. Conversion de `readings` en hypertable

Archivo: `db/dev-seed/01-hypertable.sql`

Hibernate crea primero la tabla `readings` como tabla PostgreSQL normal. Despues se ejecuta:

```sql
SELECT create_hypertable('readings', 'time');
```

La columna de particionado temporal es `time`. El propio script indica que debe ejecutarse despues de crear la extension y antes de recibir datos MQTT. Si la tabla ya tiene filas, habria que usar:

```sql
SELECT create_hypertable('readings', 'time', migrate_data => true);
```

Actualmente no hay scripts de compresion, politicas de retencion ni continuous aggregates. Tampoco hay endpoint que use `time_bucket`. La analitica existente se calcula en Java sobre lecturas de intervalo.

## 4. Consultas JPA sobre lecturas

Archivo: `ReadingRepository.java`

### 4.1. Ultima lectura por dispositivo

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);
```

Uso:

- obtener el estado mas reciente;
- calcular el siguiente acumulado en simulacion;
- responder a `GET /api/v1/readings/latest/{macAddress}`.

### 4.2. Busqueda exacta por clave compuesta

```java
Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);
```

Uso:

- endpoint `GET /api/v1/readings/search`;
- endpoint `DELETE /api/v1/readings/search`.

La clave real es `(time, device_id)`, pero la API usa `macAddress` porque es mas estable y comprensible para el cliente.

### 4.3. Lecturas en intervalo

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

Esta es la consulta analitica principal del proyecto. Se usa para:

- historial reciente del dashboard;
- coste energetico del periodo;
- coste de consumo fantasma.

Que se ordene ascendente es importante porque `ConsumptionService` calcula deltas comparando cada lectura con la anterior.

### 4.4. Borrado por dispositivo

```java
@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(@Param("macAddress") String macAddress);
```

Se usa antes de eliminar un dispositivo. Asi se evita que queden lecturas huerfanas o conflictos por foreign key.

## 5. Consultas sobre calendario tarifario

Archivo: `TariffCalendarSlotRepository.java`

### 5.1. Resolver periodo aplicable

```java
SELECT cs.periodCode FROM TariffCalendarSlot cs
WHERE cs.accessTariffCode = :accessTariffCode
  AND cs.geographicZone = :zone
  AND cs.monthNumber = :month
  AND cs.dayType = :dayType
  AND (
        (cs.startTime <> cs.endTime AND cs.startTime <= :localTime AND cs.endTime > :localTime)
        OR
        (cs.startTime = cs.endTime AND cs.dayType = 'D')
        OR (cs.endTime = :endOfDay AND :localTime >= cs.startTime)
      )
```

La consulta implementa intervalos semiabiertos `[startTime, endTime)`. Para dias tipo `D`, donde puede haber periodo valle todo el dia, se permite `startTime = endTime`.

### 5.2. Obtener tipo de dia laborable

```java
SELECT DISTINCT cs.dayType FROM TariffCalendarSlot cs
WHERE cs.accessTariffCode = :accessTariffCode
  AND cs.geographicZone = :zone
  AND cs.monthNumber = :month
  AND cs.dayType <> 'D'
```

`CalendarResolverService` usa esta informacion para resolver el periodo correcto segun fecha, zona y peaje.

## 6. Calculo de coste energetico

Archivo: `ConsumptionService.java`

Metodo:

```java
calculateCostInPeriod(String macAddress, Instant start, Instant end)
```

Proceso:

1. Obtiene las lecturas del intervalo ordenadas por tiempo.
2. Si hay menos de dos lecturas, devuelve `0`.
3. Busca el dispositivo por MAC.
4. Comprueba que tenga usuario y tarifa.
5. Recorre las lecturas desde la segunda.
6. Calcula delta positivo:

```text
deltaKwh = current.energyTotalKwh - previous.energyTotalKwh
```

7. Descarta deltas nulos, negativos o con valores faltantes.
8. Resuelve periodo tarifario aplicable al instante actual de la muestra.
9. Multiplica:

```text
costePaso = deltaKwh * priceKwh
```

10. Suma y redondea a 2 decimales.

El uso de deltas positivos evita sumar consumos falsos si el contador del dispositivo se reinicia y el acumulado baja.

## 7. Calculo de consumo fantasma

Metodo:

```java
calculateGhostCost(String macAddress, Instant start, Instant end)
```

El flujo es parecido al coste total, pero filtra las lecturas por una ventana de inactividad:

```java
private boolean isGhostWindow(Tariff tariff, Instant instant) {
    ZoneId zoneId = calendarResolverService.resolveZoneIdForTariff(tariff);
    int hour = instant.atZone(zoneId).getHour();
    return hour >= 0 && hour < 6;
}
```

Puntos importantes:

- La ventana es 00:00-05:59 hora local del contrato.
- No equivale necesariamente al periodo valle regulatorio.
- La zona horaria se resuelve desde la tarifa para diferenciar Peninsula y Canarias.

## 8. Consulta del dashboard

Cuando Angular necesita pintar la grafica inicial de un dispositivo, llama a:

```http
GET /api/v1/readings/device/{macAddress}/recent?seconds=120
```

El backend traduce eso a:

```java
Instant end = Instant.now();
Instant start = end.minus(Math.max(seconds, 1), ChronoUnit.SECONDS);
readingRepository.findReadingsInInterval(macAddress, start, end);
```

Despues el store Angular conserva solo los ultimos 20 puntos para la grafica. La base de datos puede tener mas datos, pero la interfaz muestra una ventana pequena y legible.

## 9. Semillas regulatorias

Archivo: `seed-tariff-calendar-slots.sql`

Cobertura actual:

| Peajes | Zonas | Filas |
|---|---|---|
| `2.0TD`, `3.0TD` | `PENINSULA`, `ISLAS_BALEARES` | 336 |

La tabla de entidades permite mas zonas y peajes, pero la semilla actual no cubre todos los casos. Por tanto, en la documentacion se debe decir que el modelo esta preparado para mas cobertura, no que todos los peajes y zonas esten completamente cargados.

## 10. DDL de soporte para tarifas

Archivo: `tariffs-td-schema.sql`

Este script:

- elimina columnas antiguas ya no necesarias;
- anade `access_tariff_code` y `geographic_zone` en `tariffs`;
- crea constraints para peajes y zonas validas;
- asegura `period_code` en `periods`;
- crea indices unicos y de busqueda;
- valida `tariff_contracted_powers`;
- crea indices de lookup en `tariff_calendar_slots`.

Indice relevante:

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

Este indice protege que no se carguen dos slots iguales para la misma combinacion regulatoria.

## 11. Flujo analitico completo

```mermaid
flowchart TD
    A[Frontend Dashboard] -->|GET /api/v1/analytics/cost| B[ConsumptionController]
    B --> C[Comprobar dispositivo del usuario]
    C --> D[ReadingRepository.findReadingsInInterval]
    D --> E[Ordenar lecturas por time]
    E --> F[Calcular deltas positivos de kWh]
    F --> G[CalendarResolverService]
    G --> H[TariffCalendarSlotRepository.findPeriodCode]
    H --> I[Buscar Period.priceKwh]
    I --> J[Sumar deltaKwh * priceKwh]
    J --> K[totalCostEur redondeado]
```

## 12. Limitaciones actuales y mejoras previstas

### 12.1. Limitaciones reales

- No hay consulta SQL con `time_bucket`.
- No hay continuous aggregates.
- No hay compresion ni retencion automatica de chunks.
- La API analitica calcula en Java, no en SQL agregado.
- La semilla regulatoria no cubre todas las zonas y peajes permitidos por el modelo.

### 12.2. Mejoras tecnicas posibles

Ejemplo de agregacion futura por hora:

```sql
SELECT
  time_bucket('1 hour', time) AS bucket,
  device_id,
  avg(power_w) AS avg_power_w,
  max(energy_total_kwh) - min(energy_total_kwh) AS delta_kwh
FROM readings
WHERE time >= now() - interval '24 hours'
GROUP BY bucket, device_id
ORDER BY bucket;
```

Ejemplo de politica futura de compresion:

```sql
ALTER TABLE readings
SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'device_id'
);

SELECT add_compression_policy('readings', INTERVAL '30 days');
```

Estas consultas se incluyen como mejora futura, no como funcionalidad ya implementada.

## 13. Conclusion tecnica

La base de datos esta disenada para combinar datos de negocio y serie temporal. Las entidades relacionales mantienen usuarios, dispositivos, tarifas y alertas. La tabla `readings` concentra el historico de telemetria y se convierte en hypertable para preparar el proyecto para crecimiento temporal.

La analitica actual prioriza claridad y control en Java: primero consulta lecturas ordenadas, luego calcula deltas y coste aplicando la tarifa. Es una implementacion correcta para el MVP y deja un camino claro para evolucionar a agregaciones nativas de TimescaleDB cuando el volumen de datos lo justifique.
