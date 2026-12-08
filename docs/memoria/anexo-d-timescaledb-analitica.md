# Anexo D. TimescaleDB, tablas y consultas analiticas

## D.1. Enfoque de persistencia

Wattimizer usa PostgreSQL como base relacional y TimescaleDB para optimizar la tabla de lecturas `readings`. El resto de entidades (`users`, `devices`, `tariffs`, `alerts`, etc.) siguen un modelo JPA tradicional.

La decision principal es tratar las lecturas como serie temporal: cada muestra tiene un instante (`time`) y pertenece a un dispositivo (`device_id`). Por eso `readings` se convierte en hypertable particionada por `time`.

## D.2. Creacion de hypertable

Script: `backend/src/main/resources/db/dev-seed/01-hypertable.sql`

```sql
SELECT create_hypertable('readings', 'time');
```

El script debe ejecutarse despues de que Hibernate cree la tabla y antes de que lleguen datos. Si ya hay filas, el propio script documenta la alternativa:

```sql
SELECT create_hypertable('readings', 'time', migrate_data => true);
```

La verificacion recomendada es:

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

Resultado esperado en una base recien preparada:

```text
readings | 0
```

Actualmente no hay scripts de compresion, retencion ni agregados continuos. Tampoco existe un endpoint con `time_bucket`; las consultas analiticas actuales se hacen con rangos temporales y calculo en Java.

## D.3. Tablas principales

### users

Entidad: `UserEntity`

| Columna | Origen | Funcion |
| --- | --- | --- |
| `id` | `BaseEntity` | PK autoincremental. |
| `tariff_id` | `@ManyToOne Tariff` | Tarifa privada o asignada al usuario. |
| `username` | `@Column(unique = true)` | Email usado como identificador. |
| `password` | `@Column(nullable = false)` | Hash de contrasena. |
| `role` | `@Enumerated(EnumType.STRING)` | `ROLE_USER` o `ROLE_ADMIN`. |
| `active` | `enabled` | Controla si la cuenta esta habilitada. |
| `created_at`, `updated_at`, `created_by`, `updated_by` | `BaseEntity` | Auditoria JPA. |

### federated_identities

Entidad: `FederatedIdentity`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `user_id` | FK obligatoria a `users`. |
| `provider` | Proveedor OAuth2 (`GOOGLE`, `GITHUB`, etc.). |
| `provider_subject` | Identificador estable en el proveedor. |
| `email_at_login` | Email reportado en el login. |
| `created_at` | Fecha de vinculacion. |

Tiene restriccion unica `(provider, provider_subject)` para evitar duplicar identidades externas.

### devices

Entidad: `Device`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `user_id` | Propietario empresarial, nullable para dispositivos detectados antes de reclamar. |
| `name` | Nombre visible. |
| `mac_address` | Identificador unico del dispositivo. |
| `is_on` | Estado logico usado tambien por simuladores. |
| `is_simulated` | Distingue dispositivo real de simulado. |
| `simulation_profile` | Perfil sintetico si `is_simulated=true`. |
| Auditoria | Campos heredados de `BaseEntity`. |

El borrado actual elimina primero `readings` por MAC y `alerts` por `device_id`, evitando fallos por claves foraneas.

### readings

Entidad: `Reading`

| Columna | Tipo conceptual | Funcion |
| --- | --- | --- |
| `time` | `Instant` | Parte de la PK compuesta y dimension temporal de TimescaleDB. |
| `device_id` | FK a `devices` | Parte de la PK compuesta. |
| `power_w` | `BigDecimal(10,2)` | Potencia activa medida en W. |
| `energy_total_kwh` | `BigDecimal(14,4)` | Energia acumulada del odometro. |
| `is_on` | Boolean | Estado del dispositivo en la muestra. |

Clave compuesta Java:

```java
public class ReadingId implements Serializable {
    private Long device;
    private Instant time;
}
```

Al estar convertida en hypertable, TimescaleDB organiza internamente los datos por chunks temporales.

### alerts

Entidad: `Alert`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `user_id` | Usuario que recibe la alerta. |
| `device_id` | Dispositivo que la provoco. |
| `type` | Actualmente `OVERPOWER`. |
| `message` | Mensaje explicativo. |
| Auditoria | Fechas y usuarios de creacion/modificacion. |

### tariffs

Entidad: `Tariff`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `name` | Nombre de la tarifa. |
| `market` | Mercado libre o regulado. |
| `access_tariff_code` | Peaje: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | Zona: `PENINSULA`, `CANARIAS`, `ISLAS_BALEARES`, `CEUTA`, `MELILLA`. |
| `energy_company` | Comercializadora. |
| Auditoria | Heredada de `BaseEntity`. |

Las tarifas tienen dos colecciones hijas: precios de energia (`periods`) y potencias contratadas (`tariff_contracted_powers`).

### periods

Entidad: `Period`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `tariff_id` | FK a `tariffs`. |
| `period_code` | `P1` a `P6`. |
| `price_kwh` | Precio contractual en euros por kWh. |

Restriccion relevante: un periodo no se identifica por horario, sino por codigo. Los horarios estan en `tariff_calendar_slots`.

### tariff_contracted_powers

Entidad: `TariffContractedPower`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `tariff_id` | FK a `tariffs`. |
| `period_code` | Periodo `P1` a `P6`. |
| `contracted_power_kw` | Potencia contratada para ese periodo. |

La regla `P1 <= P2 <= ... <= P6` se valida en `TariffService`, no con un `CHECK` por fila, porque necesita comparar varias filas de la misma tarifa.

### tariff_calendar_slots

Entidad: `TariffCalendarSlot`

| Columna | Funcion |
| --- | --- |
| `id` | PK. |
| `access_tariff_code` | Distingue calendarios de 2.0TD y 3.0TD. |
| `geographic_zone` | Zona geografica. |
| `month_number` | Mes 1-12. |
| `season_code` | Temporada: `HIGH`, `MID_HIGH`, `MID`, `LOW`. |
| `day_type` | Tipo de dia: `A`, `B`, `B1`, `C`, `D`. |
| `period_code` | Periodo aplicable. |
| `start_time` | Inicio del slot. |
| `end_time` | Fin del slot. |

El seed actual cubre `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`. Aunque las constraints admiten mas zonas y peajes, no debe darse por hecho que todos tengan datos de calendario cargados.

## D.4. Constraints e indices SQL

Script: `backend/src/main/resources/db/tariffs-td-schema.sql`

El script refuerza el modelo generado por Hibernate:

- `chk_tariffs_access_tariff_code`: limita peajes a `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`.
- `chk_tariffs_geographic_zone`: limita zonas.
- `chk_periods_period_code`: limita periodos a `P1`-`P6`.
- `ux_periods_tariff_period_code`: evita dos precios para el mismo periodo en una tarifa.
- `chk_tariff_contracted_powers_positive`: exige potencia mayor que cero.
- `ux_tariff_calendar_slots_lookup`: evita duplicar slots para la misma combinacion de peaje, zona, mes, tipo de dia e intervalo.
- `ix_tariff_calendar_slots_period_code`: acelera busquedas por periodo.

El script usa bloques `DO $$ BEGIN ... EXCEPTION ... END $$;` para ser tolerante si algunas tablas aun no existen o si la constraint ya fue creada.

## D.5. Consultas analiticas implementadas

### D.5.1. Consulta por intervalo

Repositorio: `ReadingRepository`

```java
@Query("""
SELECT r FROM Reading r WHERE r.device.macAddress = :macAddress
AND r.time >= :start AND r.time <= :end ORDER BY r.time ASC
""")
List<Reading> findReadingsInInterval(
    @Param("macAddress") String macAddress,
    @Param("start") Instant start,
    @Param("end") Instant end
);
```

Esta consulta es la base de:

- `GET /api/v1/readings/device/{macAddress}/recent`
- `GET /api/v1/analytics/cost`
- `GET /api/v1/analytics/ghost-consumption`

En TimescaleDB, filtrar por `time` permite aprovechar la particion temporal de la hypertable.

### D.5.2. Coste total en euros

Servicio: `ConsumptionService.calculateCostInPeriod`

Algoritmo:

1. Cargar lecturas de la MAC entre `start` y `end`.
2. Si hay menos de dos lecturas, devolver `0`.
3. Obtener usuario y tarifa del dispositivo.
4. Recorrer pares consecutivos de lecturas.
5. Calcular delta positivo de `energy_total_kwh`.
6. Resolver periodo aplicable con `CalendarResolverService`.
7. Multiplicar `deltaKwh * priceKwh`.
8. Redondear a 2 decimales.

El uso de delta de odometro es mas fiable que integrar potencia instantanea, porque la energia acumulada ya representa consumo real medido por el dispositivo.

### D.5.3. Consumo fantasma

Servicio: `ConsumptionService.calculateGhostCost`

El calculo es similar al coste total, pero solo suma intervalos cuya lectura actual cae entre las 00:00 y las 05:59 hora local de la tarifa:

```java
int hour = instant.atZone(zoneId).getHour();
return hour >= 0 && hour < 6;
```

La zona horaria no se codifica directamente en este servicio. Se resuelve mediante `CalendarResolverService`:

- `CANARIAS` -> `Atlantic/Canary`.
- Resto -> `Europe/Madrid`.

Esto evita confundir un `Instant` UTC con la hora civil del suministro.

### D.5.4. Resolucion de periodo regulatorio

Servicio: `CalendarResolverService`

Pasos:

1. Leer `accessTariffCode` y `geographicZone` de la tarifa.
2. Convertir `Instant` a `ZonedDateTime` local.
3. Obtener mes, hora local y tipo de dia.
4. Consultar `tariff_calendar_slots` para obtener `period_code`.
5. Buscar en `periods` el precio de ese periodo para la tarifa concreta.

Consulta JPQL:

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

El caso `startTime = endTime` representa dias tipo `D` completos en 3.0TD, donde `P6` aplica todo el dia.

## D.6. Consultas SQL utiles para explotacion y memoria

Estas consultas no son endpoints actuales, pero sirven para comprobar la base de datos y explicar la parte analitica.

### Verificar hypertable

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables
WHERE hypertable_name = 'readings';
```

### Ultimas lecturas por dispositivo

```sql
SELECT r.time, d.mac_address, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000001'
ORDER BY r.time DESC
LIMIT 20;
```

### Consumo por delta de odometro

```sql
WITH ordered AS (
  SELECT
    r.time,
    d.mac_address,
    r.energy_total_kwh,
    LAG(r.energy_total_kwh) OVER (
      PARTITION BY d.mac_address
      ORDER BY r.time
    ) AS previous_kwh
  FROM readings r
  JOIN devices d ON d.id = r.device_id
  WHERE d.mac_address = 'SIM000000001'
    AND r.time >= now() - interval '1 day'
)
SELECT
  mac_address,
  SUM(GREATEST(energy_total_kwh - previous_kwh, 0)) AS consumed_kwh
FROM ordered
WHERE previous_kwh IS NOT NULL
GROUP BY mac_address;
```

Esta consulta replica la idea del backend: solo se suman deltas positivos para ignorar reinicios o datos incompletos.

### Potencia maxima reciente

```sql
SELECT d.mac_address, MAX(r.power_w) AS max_power_w
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE r.time >= now() - interval '2 hours'
GROUP BY d.mac_address
ORDER BY max_power_w DESC;
```

### Lecturas de consumo fantasma

```sql
SELECT r.time, d.mac_address, r.power_w, r.energy_total_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE d.mac_address = 'SIM000000008'
  AND EXTRACT(HOUR FROM r.time AT TIME ZONE 'Europe/Madrid') BETWEEN 0 AND 5
ORDER BY r.time ASC;
```

En produccion, la zona debe elegirse segun la tarifa del usuario, igual que hace `CalendarResolverService`.

## D.7. Limitaciones actuales y mejoras tecnicas

Limitaciones reales del estado actual:

- No hay `time_bucket` en endpoints REST.
- No hay continuous aggregates de TimescaleDB.
- No hay politicas de retencion ni compresion configuradas.
- El seed de calendario no cubre todas las combinaciones admitidas por constraints.
- El calculo de coste se hace en Java cargando lecturas del intervalo; para rangos muy largos podria ser necesario agregar en SQL.

Mejoras recomendadas:

1. Crear indices adicionales si crece el volumen por MAC, por ejemplo sobre `(device_id, time DESC)`.
2. Anadir endpoints agregados por minuto/hora usando `time_bucket`.
3. Crear continuous aggregates para dashboard historico.
4. Definir retencion de lecturas crudas y conservar agregados.
5. Ampliar seed de calendario a todas las zonas y peajes que permite el modelo.
