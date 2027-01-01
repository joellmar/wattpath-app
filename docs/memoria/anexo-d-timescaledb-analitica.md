# Anexo D: TimescaleDB, tablas y consultas analiticas

Este anexo documenta el modelo de datos y las consultas relacionadas con
telemetria, tarifas y analitica economica. La base es PostgreSQL con extension
TimescaleDB; la unica hypertable definida en el codigo actual es `readings`.

## 1. Inicializacion de base de datos

El backend usa Hibernate con:

```properties
spring.jpa.hibernate.ddl-auto=update
```

Hibernate crea o ajusta tablas relacionales, pero no activa extensiones ni
convierte tablas en hypertables. Por eso existen scripts SQL complementarios:

| Script | Funcion |
|---|---|
| `db/dev-seed/00-extensions.sql` | Activa `timescaledb` y `pgcrypto`. |
| `db/dev-seed/01-hypertable.sql` | Convierte `readings` en hypertable por `time`. |
| `db/tariffs-td-schema.sql` | Ajusta constraints, indices y columnas de tarifas TD. |
| `db/seed-tariff-calendar-slots.sql` | Carga calendario regulatorio para `2.0TD` y `3.0TD` en `PENINSULA` e `ISLAS_BALEARES`. |
| `db/dev-seed/03-seed-users-dev.sql` | Carga usuarios de desarrollo. |
| `db/dev-seed/04-seed-device-shelly.sql` | Carga dispositivo Shelly de prueba. |
| `db/dev-seed/05-seed-device-simulation.sql` | Ajusta datos de simulacion. |

La imagen Docker usada es `timescale/timescaledb-ha:pg17`, pero en este proyecto
se ejecuta como un unico contenedor de base de datos, no como un cluster de alta
disponibilidad.

## 2. Modelo relacional

### 2.1. `users`

Entidad: `UserEntity`.

| Campo | Tipo logico | Comentario |
|---|---|---|
| `id` | PK | Heredado de `BaseEntity`. |
| `tariff_id` | FK nullable a `tariffs` | Tarifa privada asignada al usuario. |
| `username` | unico, no nulo | Email usado para login. |
| `password` | no nulo | Hash de password. |
| `role` | enum string | `ROLE_USER` o `ROLE_ADMIN`. |
| `active` | boolean | Determina `isEnabled()`. |
| `created_at`, `updated_at`, `created_by`, `updated_by` | auditoria | Heredados de `BaseEntity`. |

### 2.2. `federated_identities`

Entidad: `FederatedIdentity`.

Tabla que vincula un usuario local con Google o GitHub. Tiene una restriccion
unica sobre `(provider, provider_subject)`, lo que evita confundir dos cuentas de
proveedores diferentes que compartan email.

### 2.3. `devices`

Entidad: `Device`.

| Campo | Restriccion | Uso |
|---|---|---|
| `id` | PK | Identificador interno. |
| `user_id` | FK nullable a `users` | Propietario del dispositivo. Puede estar vacio si llega telemetria antes del claim. |
| `name` | no nulo | Nombre visible en Angular. |
| `mac_address` | unico, no nulo | Identificador fisico o simulado. |
| `is_on` | boolean | Estado logico usado por simulador y UI. |
| `is_simulated` | boolean no nulo, default false | Distingue hardware real de simuladores. |
| `simulation_profile` | enum string nullable | Perfil usado por simuladores. |

### 2.4. `readings`

Entidad: `Reading`.

```java
@Entity
@Table(name = "readings")
@IdClass(ReadingId.class)
public class Reading {
    @Id
    private Instant time;

    @Id
    @ManyToOne(fetch = FetchType.LAZY)
    private Device device;

    private BigDecimal powerW;
    private BigDecimal energyTotalKwh;
    private Boolean isOn;
}
```

Clave primaria compuesta:

- `time`
- `device_id`

La decision de usar `Instant` evita mezclar zonas horarias en la tabla de series
temporales. La conversion a hora local se hace solo cuando hay que resolver el
periodo tarifario.

### 2.5. `alerts`

Entidad: `Alert`.

| Campo | Uso |
|---|---|
| `user_id` | Usuario que recibe la alerta. |
| `device_id` | Dispositivo que genero el evento. |
| `type` | Actualmente `OVERPOWER`. |
| `message` | Texto explicativo para UI. |
| auditoria | `created_at` permite ordenar o mostrar fecha. |

### 2.6. `tariffs`

Entidad: `Tariff`.

| Campo | Uso |
|---|---|
| `name` | Nombre del contrato o plantilla. |
| `market` | Mercado libre o regulado. |
| `access_tariff_code` | `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | `PENINSULA`, `CANARIAS`, `ISLAS_BALEARES`, `CEUTA`, `MELILLA`. |
| `energy_company` | Comercializadora. |

Relaciones:

- `tariffs` 1:N `periods`
- `tariffs` 1:N `tariff_contracted_powers`
- `users` N:1 `tariffs` para la tarifa privada activa.

### 2.7. `periods`

Entidad: `Period`.

Representa precio contractual de energia, no horarios.

| Campo | Restriccion | Uso |
|---|---|---|
| `tariff_id` | FK no nula | Tarifa propietaria. |
| `period_code` | `P1` a `P6` | Periodo regulatorio. |
| `price_kwh` | decimal positivo | Precio en euros/kWh. |

Indice unico:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS ux_periods_tariff_period_code
  ON periods (tariff_id, period_code);
```

### 2.8. `tariff_contracted_powers`

Entidad: `TariffContractedPower`.

| Campo | Uso |
|---|---|
| `tariff_id` | Tarifa propietaria. |
| `period_code` | Periodo `P1` a `P6`. |
| `contracted_power_kw` | Potencia contratada del periodo. |

El orden legal `P1 <= P2 <= ... <= P6` no se impone con un `CHECK` SQL porque
requiere comparar filas distintas. Se valida en `TariffService`.

### 2.9. `tariff_calendar_slots`

Entidad: `TariffCalendarSlot`.

Tabla de dimension regulatoria. Permite resolver:

```text
access_tariff_code + geographic_zone + month_number + day_type + hora_local
=> period_code
```

Campos principales:

- `access_tariff_code`
- `geographic_zone`
- `month_number`
- `season_code`
- `day_type`
- `period_code`
- `start_time`
- `end_time`

El seed actual cubre `2.0TD` y `3.0TD` para `PENINSULA` e
`ISLAS_BALEARES`. El modelo admite mas zonas y peajes, pero no deben darse por
cargados si el script no los contiene.

## 3. Hypertable `readings`

El script `01-hypertable.sql` ejecuta:

```sql
SELECT create_hypertable('readings', 'time');
```

Condiciones indicadas por el propio script:

- Ejecutar despues de activar la extension TimescaleDB.
- Ejecutar antes de que lleguen datos MQTT.
- Si ya hay filas, usar `migrate_data => true`.

Consulta de verificacion:

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Debe aparecer `readings`. No hay en el repositorio scripts de compresion,
retencion, agregados continuos ni endpoints `time_bucket`.

## 4. Consultas JPA sobre telemetria

### 4.1. Ultima lectura por dispositivo

Repositorio:

```java
Optional<Reading> findFirstByDeviceMacAddressOrderByTimeDesc(String macAddress);
```

Uso:

- `ReadingService.findByDevice(macAddress)`
- simulador, para obtener el ultimo odometro `energyTotalKwh`.

### 4.2. Lecturas en intervalo

Repositorio:

```java
@Query("""
SELECT r FROM Reading r
WHERE r.device.macAddress = :macAddress
AND r.time >= :start
AND r.time <= :end
ORDER BY r.time ASC
""")
List<Reading> findReadingsInInterval(String macAddress, Instant start, Instant end);
```

Usos:

- historial reciente del dashboard,
- calculo de coste,
- calculo de consumo fantasma.

La ordenacion ascendente es necesaria porque `ConsumptionService` calcula deltas
entre lectura anterior y actual.

### 4.3. Busqueda por clave compuesta logica

```java
Optional<Reading> findByTimeAndDeviceMacAddress(Instant time, String macAddress);
```

Se usa para buscar y borrar una lectura concreta desde `/api/v1/readings/search`.

### 4.4. Borrado de lecturas

```java
@Query("DELETE FROM Reading r WHERE r.time = :time AND r.device.macAddress = :macAddress")
Long deleteByTimeAndDeviceMacAddress(...)
```

```java
@Query("DELETE FROM Reading r WHERE r.device.macAddress = :macAddress")
int deleteAllByDeviceMacAddress(...)
```

El segundo borrado se usa al eliminar dispositivos. Es una decision practica para
evitar que la baja de un dispositivo falle por tener series historicas asociadas.

## 5. Resolucion del periodo tarifario

`CalendarResolverService` convierte un `Instant` en periodo regulatorio.

Flujo:

1. Lee `accessTariffCode` y `geographicZone` de la tarifa.
2. Convierte el `Instant` a zona local:
   - `CANARIAS` -> `Atlantic/Canary`
   - resto -> `Europe/Madrid`
3. Obtiene mes, hora local y dia de la semana.
4. Si es sabado o domingo, usa `dayType = "D"`.
5. Si es laborable, consulta `findWorkdayType(...)`.
6. Consulta `findPeriodCode(...)` en `tariff_calendar_slots`.
7. Busca el `Period` de la tarifa por `tariff_id` y `period_code`.

Consulta de calendario:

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

La condicion `startTime = endTime AND dayType = 'D'` representa dias completos
tipo D, especialmente utiles en `3.0TD` para `P6`.

## 6. Calculo de coste energetico

Endpoint:

```http
GET /api/v1/analytics/cost?macAddress=...&start=...&end=...
```

Servicio:

```java
public BigDecimal calculateCostInPeriod(String macAddress, Instant start, Instant end)
```

Algoritmo:

1. Recupera lecturas ordenadas por tiempo.
2. Si hay menos de dos lecturas, devuelve `0`.
3. Busca dispositivo y tarifa asociada.
4. Recorre lecturas desde la segunda.
5. Calcula delta positivo:

```java
delta = current.energyTotalKwh - previous.energyTotalKwh
```

6. Si el delta es nulo o negativo, se descarta. Esto cubre lecturas incompletas y
   reinicios del odometro.
7. Resuelve periodo del instante actual.
8. Multiplica `deltaKwh * priceKwh`.
9. Suma y redondea a dos decimales.

Esta logica es mas fiable que multiplicar potencia instantanea por precio,
porque usa el odometro acumulado del dispositivo.

## 7. Calculo de consumo fantasma

Endpoint:

```http
GET /api/v1/analytics/ghost-consumption?macAddress=...&start=...&end=...
```

Servicio:

```java
public BigDecimal calculateGhostCost(String macAddress, Instant start, Instant end)
```

La diferencia con el coste normal es el filtro:

```java
private boolean isGhostWindow(Tariff tariff, Instant instant) {
    ZoneId zoneId = calendarResolverService.resolveZoneIdForTariff(tariff);
    int hour = instant.atZone(zoneId).getHour();
    return hour >= 0 && hour < 6;
}
```

La ventana fantasma es 00:00-05:59 hora local del suministro. No se confunde con
el periodo valle regulatorio: es una regla de producto para detectar consumo de
noche, no una categoria oficial de peaje.

## 8. Consulta de alertas por potencia contratada

`AlertService` combina datos de `readings`, `devices`, `users`, `tariffs`,
`periods` y `tariff_contracted_powers`.

La comprobacion se hace al guardar cada lectura:

1. Resolver periodo aplicable.
2. Buscar potencia contratada para `tariff_id + period_code`.
3. Convertir `power_w` a kW.
4. Comparar con `contracted_power_kw`.
5. Guardar alerta si se supera.

Consulta auxiliar:

```java
Optional<TariffContractedPower> findByTariffIdAndPeriodCode(
    Long tariffId,
    String periodCode
);
```

La alerta incluye el porcentaje sobre el limite, el periodo y el nombre del
dispositivo para que el usuario entienda rapidamente el motivo.

## 9. Consultas utiles para mantenimiento

### 9.1. Ver hypertables activas

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

### 9.2. Ver ultimas lecturas de una MAC

```sql
SELECT r.time, d.mac_address, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'MAC_DEL_DISPOSITIVO'
ORDER BY r.time DESC
LIMIT 20;
```

### 9.3. Comprobar cobertura de calendario

```sql
SELECT access_tariff_code, geographic_zone, COUNT(*) AS slots
FROM tariff_calendar_slots
GROUP BY access_tariff_code, geographic_zone
ORDER BY access_tariff_code, geographic_zone;
```

En el seed actual deberian aparecer combinaciones para `2.0TD` y `3.0TD` en
`PENINSULA` e `ISLAS_BALEARES`.

### 9.4. Detectar dispositivos sin propietario

```sql
SELECT id, name, mac_address, is_simulated
FROM devices
WHERE user_id IS NULL;
```

Esto puede ocurrir si llega telemetria MQTT antes de que un usuario reclame el
dispositivo.

## 10. Limitaciones y mejoras posibles

- No hay politicas TimescaleDB de retencion ni compresion.
- No hay agregados continuos para dashboards historicos.
- Las consultas analiticas actuales se hacen en Java tras recuperar el intervalo;
  para rangos grandes podria migrarse parte del calculo a SQL.
- La cobertura de calendario seed esta limitada a dos peajes y dos zonas.
- No existe endpoint para analiticas agrupadas por hora/dia con `time_bucket`.
