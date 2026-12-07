# Anexo D. TimescaleDB y consultas analiticas

## 1. Objetivo de la capa de datos temporal

Wattimizer guarda lecturas electricas como serie temporal. Cada muestra incluye instante, dispositivo, potencia activa, energia acumulada e indicador de encendido. Para este tipo de dato se usa **TimescaleDB**, porque permite partir una tabla PostgreSQL normal en chunks temporales sin cambiar el acceso JPA de la aplicacion.

La tabla temporal principal es:

```text
readings
```

En el codigo actual no hay endpoints `time_bucket`, agregados continuos, compresion ni politicas de retencion. La parte TimescaleDB activa consiste en convertir `readings` en hypertable particionada por `time`.

## 2. Activacion de extensiones

El script `backend/src/main/resources/db/dev-seed/00-extensions.sql` activa:

```sql
CREATE EXTENSION IF NOT EXISTS timescaledb;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

- `timescaledb`: habilita hypertables y funciones de series temporales.
- `pgcrypto`: se usa en seeds de desarrollo para hashes bcrypt compatibles con Spring Security.

## 3. Hypertable `readings`

El script `backend/src/main/resources/db/dev-seed/01-hypertable.sql` convierte la tabla creada por Hibernate:

```sql
SELECT create_hypertable('readings', 'time');
```

Condiciones documentadas en el propio script:

- Debe ejecutarse despues de activar extensiones.
- Debe ejecutarse antes de recibir telemetria MQTT.
- La tabla deberia estar vacia.
- Si ya hubiese filas, habria que usar `migrate_data => true`.

Verificacion recomendada:

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Resultado esperado:

```text
readings | 0
```

## 4. Modelo relacional relevante

### 4.1. `devices`

Entidad `Device`:

| Columna | Tipo conceptual | Uso |
| --- | --- | --- |
| `id` | PK heredada de `BaseEntity` | Identificador interno. |
| `user_id` | FK a `users` | Propietario del dispositivo. |
| `name` | texto | Nombre visible. |
| `mac_address` | texto unico | Identificador fisico o simulado. |
| `is_on` | booleano | Estado logico del dispositivo. |
| `is_simulated` | booleano | Diferencia hardware real de simulador. |
| `simulation_profile` | enum texto | Perfil de consumo si es simulado. |

### 4.2. `readings`

Entidad `Reading`:

| Columna | Tipo conceptual | Uso |
| --- | --- | --- |
| `time` | `Instant` | Parte temporal de la clave compuesta y eje de TimescaleDB. |
| `device_id` | FK a `devices` | Segunda parte de la clave compuesta. |
| `power_w` | decimal `10,2` | Potencia activa medida en W. |
| `energy_total_kwh` | decimal `14,4` | Odometro acumulado en kWh. |
| `is_on` | booleano | Estado de salida del switch. |

La clave compuesta se declara con:

```java
@IdClass(ReadingId.class)
public class Reading {
    @Id
    private Instant time;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "device_id", nullable = false)
    private Device device;
}
```

Esta decision permite tener multiples dispositivos con lecturas en el mismo instante, siempre que el par `time + device` sea unico.

### 4.3. `alerts`

| Columna | Uso |
| --- | --- |
| `user_id` | Usuario que recibe la alerta. |
| `device_id` | Dispositivo que genero la incidencia. |
| `type` | Actualmente `OVERPOWER`. |
| `message` | Mensaje detallado para el usuario. |

### 4.4. `tariffs`

| Columna | Uso |
| --- | --- |
| `name` | Nombre de plantilla o contrato. |
| `market` | Mercado libre o regulado. |
| `access_tariff_code` | Peaje: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | Zona: `PENINSULA`, `ISLAS_BALEARES`, `CANARIAS`, `CEUTA`, `MELILLA`. |
| `energy_company` | Comercializadora. |

### 4.5. `periods`

Guarda precios de energia:

| Columna | Uso |
| --- | --- |
| `tariff_id` | Tarifa propietaria. |
| `period_code` | `P1` a `P6`. |
| `price_kwh` | Precio en euros por kWh. |

Existe indice unico por tarifa y periodo:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS ux_periods_tariff_period_code
  ON periods (tariff_id, period_code);
```

### 4.6. `tariff_contracted_powers`

Guarda potencias contratadas por periodo:

| Columna | Uso |
| --- | --- |
| `tariff_id` | Tarifa propietaria. |
| `period_code` | `P1` a `P6`. |
| `contracted_power_kw` | Potencia contratada en kW. |

### 4.7. `tariff_calendar_slots`

Tabla regulatoria global:

| Columna | Uso |
| --- | --- |
| `access_tariff_code` | Diferencia 2.0TD, 3.0TD, 6.1TD, 6.2TD. |
| `geographic_zone` | Zona geografica. |
| `month_number` | Mes 1-12. |
| `season_code` | Temporada: `HIGH`, `MID_HIGH`, `MID`, `LOW`. |
| `day_type` | Tipo de dia: `A`, `B`, `B1`, `C`, `D`. |
| `period_code` | Periodo aplicable. |
| `start_time` | Inicio local. |
| `end_time` | Fin local. |

El seed actual cubre:

- Peajes: `2.0TD` y `3.0TD`.
- Zonas: `PENINSULA` e `ISLAS_BALEARES`.
- Total documentado en el script: 336 filas.

Aunque las entidades y constraints admiten otras zonas y peajes, no todas estan sembradas actualmente.

## 5. Scripts SQL de referencia

| Script | Funcion |
| --- | --- |
| `00-extensions.sql` | Activa TimescaleDB y pgcrypto. |
| `01-hypertable.sql` | Convierte `readings` en hypertable por `time`. |
| `03-seed-users-dev.sql` | Usuarios de desarrollo. |
| `04-seed-device-shelly.sql` | Dispositivo Shelly de desarrollo. |
| `05-seed-device-simulation.sql` | Dispositivos simulados para `admin@wattimizer.dev`. |
| `tariffs-td-schema.sql` | Ajusta columnas, constraints e indices de tarifas TD. |
| `seed-tariff-calendar-slots.sql` | Inserta calendario regulatorio. |
| `prod/99-resync-sequences.sql` | Resincroniza secuencias tras seeds/importaciones. |

## 6. Consultas JPA sobre `readings`

`ReadingRepository` usa JPA sobre la hypertable como si fuese una tabla normal.

### 6.1. Ultima lectura de un dispositivo

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);
```

Uso:

- Dashboard.
- Simulacion, para recuperar el ultimo odometro `energyTotalKwh`.

### 6.2. Lectura exacta por clave compuesta

```java
Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);
```

Uso:

- Endpoint `GET /api/v1/readings/search`.
- Borrado exacto por `time + macAddress`.

### 6.3. Lecturas en intervalo

```java
@Query("""
SELECT r FROM Reading r WHERE r.device.macAddress = :macAddress
AND r.time >= :start AND r.time <= :end ORDER BY r.time ASC
""")
List<Reading> findReadingsInInterval(
        @Param("macAddress") String macAddress,
        @Param("start") Instant start,
        @Param("end") Instant end);
```

Uso:

- Historico reciente del dashboard.
- Calculo de coste.
- Calculo de consumo fantasma.

### 6.4. Borrado de lecturas

```java
@Query("DELETE FROM Reading r WHERE r.time = :time AND r.device.macAddress = :macAddress")
Long deleteByTimeAndDeviceMacAddress(...);

@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(...);
```

`deleteAllByDeviceMacAddress` se usa antes de eliminar un dispositivo, evitando errores de clave foranea.

## 7. Calculo de coste energetico

`ConsumptionService.calculateCostInPeriod(macAddress, start, end)`:

1. Obtiene lecturas ordenadas en el intervalo.
2. Si hay menos de dos lecturas, devuelve `0`.
3. Busca el dispositivo por MAC.
4. Comprueba que tenga usuario y tarifa.
5. Recorre lecturas consecutivas.
6. Calcula delta positivo de `energyTotalKwh`.
7. Resuelve periodo tarifario con `CalendarResolverService`.
8. Multiplica delta kWh por precio del periodo.
9. Redondea a 2 decimales.

Pseudocodigo:

```text
total = 0
para cada par (previous, current):
    delta = current.energyTotalKwh - previous.energyTotalKwh
    si delta <= 0: ignorar
    period = resolver calendario(tariff, current.time)
    si no hay periodo: ignorar
    total += delta * period.priceKwh
devolver total redondeado a 2 decimales
```

Ignorar deltas negativos es importante porque un reinicio de dispositivo puede resetear el odometro de energia. Si se aceptara el delta negativo, se restaria coste de forma incorrecta.

## 8. Calculo de consumo fantasma

`ConsumptionService.calculateGhostCost(macAddress, start, end)` usa el mismo esquema que el coste general, pero filtra lecturas segun ventana horaria:

```java
private boolean isGhostWindow(Tariff tariff, Instant instant) {
    ZoneId zoneId = calendarResolverService.resolveZoneIdForTariff(tariff);
    int hour = instant.atZone(zoneId).getHour();
    return hour >= 0 && hour < 6;
}
```

Decision tecnica:

- La ventana fantasma es **00:00-05:59 hora local del contrato**.
- No se confunde con el periodo valle regulatorio P6.
- Canarias usa `Atlantic/Canary`; el resto usa `Europe/Madrid`.

Las pruebas unitarias cubren especificamente el caso en que un `Instant` puede ser medianoche en Madrid pero aun tarde/noche anterior en Canarias.

## 9. Resolucion de periodo tarifario

`CalendarResolverService.resolveApplicablePeriod(tariff, instant)`:

1. Lee `accessTariffCode` y `geographicZone`.
2. Convierte el `Instant` a hora local.
3. Calcula mes, hora y dia de semana.
4. Si es sabado o domingo, usa `dayType = D`.
5. Si es laborable, consulta `findWorkdayType`.
6. Consulta `findPeriodCode` en `tariff_calendar_slots`.
7. Busca en `periods` el precio de ese `periodCode` para la tarifa del usuario.

Consulta principal:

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

El caso `startTime = endTime` representa dias completos tipo D en 3.0TD, donde P6 aplica todo el dia.

## 10. Consulta analitica REST

El frontend no consulta TimescaleDB directamente. Usa endpoints:

```http
GET /api/v1/analytics/cost?macAddress=...&start=...&end=...
GET /api/v1/analytics/ghost-consumption?macAddress=...&start=...&end=...
```

Ejemplo de respuesta de coste:

```json
{
  "macAddress": "SIM000000008",
  "totalCostEur": 1.27,
  "start": "2026-12-07T00:00:00Z",
  "end": "2026-12-07T21:59:00Z"
}
```

Ejemplo de respuesta de consumo fantasma:

```json
{
  "macAddress": "SIM000000008",
  "ghostCostEur": 0.18,
  "start": "2026-12-07T00:00:00Z",
  "end": "2026-12-07T21:59:00Z"
}
```

## 11. Consultas SQL utiles para explotacion

Aunque el backend usa JPA, estas consultas sirven para revision tecnica de la base de datos.

### 11.1. Ver hypertables

```sql
SELECT hypertable_schema, hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

### 11.2. Ultimas lecturas por dispositivo

```sql
SELECT r.time, d.mac_address, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000008'
ORDER BY r.time DESC
LIMIT 20;
```

### 11.3. Lecturas de un intervalo

```sql
SELECT r.time, r.power_w, r.energy_total_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000008'
  AND r.time >= '2026-12-07T00:00:00Z'
  AND r.time <= '2026-12-07T23:59:59Z'
ORDER BY r.time ASC;
```

### 11.4. Delta de energia por lectura

```sql
SELECT
  time,
  energy_total_kwh,
  energy_total_kwh - LAG(energy_total_kwh) OVER (ORDER BY time) AS delta_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000008'
ORDER BY time ASC;
```

Esta consulta ayuda a detectar reinicios de odometro cuando `delta_kwh` sale negativo.

### 11.5. Comprobacion de calendario cargado

```sql
SELECT access_tariff_code, geographic_zone, COUNT(*) AS slots
FROM tariff_calendar_slots
GROUP BY access_tariff_code, geographic_zone
ORDER BY access_tariff_code, geographic_zone;
```

Con el seed actual deberian aparecer combinaciones de `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`.

## 12. Borrado seguro de dispositivos

El problema tecnico es que `readings` y `alerts` tienen referencias al dispositivo. Si se borra `devices` directamente, la base puede rechazar la operacion por integridad referencial.

Solucion aplicada:

```mermaid
flowchart TD
    A[DELETE /api/v1/devices/{id}] --> B[Comprobar propietario]
    B --> C[deleteAllByDeviceMacAddress]
    C --> D[deleteByDeviceId en alerts]
    D --> E[delete device]
```

Esta solucion es especialmente importante con simuladores, porque generan muchas lecturas en poco tiempo.

## 13. Limitaciones actuales y mejoras recomendadas

Limitaciones reales del codigo:

- Solo `readings` esta convertida en hypertable.
- No hay consultas `time_bucket` en repositorios.
- No hay continuous aggregates.
- No hay politica TimescaleDB de compresion.
- No hay politica automatica de retencion.
- La CI empaqueta backend con `-DskipTests`.

Mejoras futuras:

- Crear una consulta agregada por minuto/hora para no enviar demasiadas lecturas al dashboard cuando haya historico grande.
- Anadir `time_bucket('1 hour', time)` en informes diarios o mensuales.
- Activar compresion en chunks antiguos si el volumen crece.
- Definir retencion de datos brutos y mantener agregados.
- Ejecutar tests backend/frontend en CI antes de desplegar.
