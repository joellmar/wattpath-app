# Anexo D - TimescaleDB y consultas analiticas

## 1. Objetivo de la base de datos temporal

Wattimizer necesita almacenar lecturas electricas que crecen con el tiempo: potencia, energia acumulada, estado del enchufe y timestamp. Para este tipo de dato se usa TimescaleDB, una extension de PostgreSQL pensada para series temporales.

La decision tecnica es hibrida:

- PostgreSQL normal para usuarios, dispositivos, tarifas y alertas.
- TimescaleDB solo para `readings`, que es la tabla que recibe datos de forma continua.

Esto evita complicar todo el modelo y permite aprovechar TimescaleDB donde aporta valor real.

## 2. Scripts SQL del proyecto

| Script | Ruta | Funcion |
|---|---|---|
| Extensiones | `backend/src/main/resources/db/dev-seed/00-extensions.sql` | Activa `timescaledb` y `pgcrypto` |
| Hypertable | `backend/src/main/resources/db/dev-seed/01-hypertable.sql` | Convierte `readings` en hypertable por columna `time` |
| Usuarios dev | `backend/src/main/resources/db/dev-seed/03-seed-users-dev.sql` | Inserta usuarios locales de desarrollo |
| Shelly dev | `backend/src/main/resources/db/dev-seed/04-seed-device-shelly.sql` | Inserta el dispositivo fisico de prueba |
| Simulador dev | `backend/src/main/resources/db/dev-seed/05-seed-device-simulation.sql` | Inserta dispositivo simulado inicial |
| Tarifas TD | `backend/src/main/resources/db/tariffs-td-schema.sql` | Ajusta columnas, CHECK constraints e indices |
| Calendario TD | `backend/src/main/resources/db/seed-tariff-calendar-slots.sql` | Carga 336 filas de calendario para 2.0TD/3.0TD en Peninsula/Baleares |
| Secuencias prod | `backend/src/main/resources/db/prod/99-resync-sequences.sql` | Resincroniza IDs tras seeds/imports manuales |

El orden importa porque Hibernate crea primero las tablas JPA y despues los scripts aplican detalles que Hibernate no genera: hypertable, constraints e indices.

## 3. Hypertable `readings`

Script: `db/dev-seed/01-hypertable.sql`.

```sql
SELECT create_hypertable('readings', 'time');
```

La tabla debe estar vacia al ejecutar este script. Si ya hay datos, el propio comentario del script indica la alternativa:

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

cuando aun no han entrado datos, o `readings` con chunks creados si ya hay telemetria.

## 4. Modelo relacional principal

```mermaid
erDiagram
  users {
    bigint id PK
    varchar username UK
    varchar password
    varchar role
    boolean active
    bigint tariff_id FK
  }

  devices {
    bigint id PK
    bigint user_id FK
    varchar name
    varchar mac_address UK
    boolean is_on
    boolean is_simulated
    varchar simulation_profile
  }

  readings {
    timestamp time PK
    bigint device_id PK,FK
    decimal power_w
    decimal energy_total_kwh
    boolean is_on
  }

  tariffs {
    bigint id PK
    varchar name
    varchar market
    varchar access_tariff_code
    varchar geographic_zone
    varchar energy_company
  }

  periods {
    bigint id PK
    bigint tariff_id FK
    varchar period_code
    decimal price_kwh
  }

  tariff_contracted_powers {
    bigint id PK
    bigint tariff_id FK
    varchar period_code
    decimal contracted_power_kw
  }

  tariff_calendar_slots {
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

  alerts {
    bigint id PK
    bigint user_id FK
    bigint device_id FK
  }

  users ||--o{ devices : owns
  users }o--|| tariffs : private_tariff
  devices ||--o{ readings : emits
  devices ||--o{ alerts : triggers
  tariffs ||--o{ periods : has_prices
  tariffs ||--o{ tariff_contracted_powers : has_power_limits
```

## 5. Entidad `Reading`

Archivo: `backend/src/main/java/com/joselumartos/jwtauthbackenddemo/entities/Reading.java`.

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

La clave compuesta `(time, device_id)` permite que dos dispositivos tengan lectura en el mismo instante sin colisionar. Tambien evita dos lecturas exactas para el mismo dispositivo y timestamp.

## 6. Repositorio de lecturas

Archivo: `ReadingRepository`.

| Metodo | Consulta real | Uso |
|---|---|---|
| `findFirstByDeviceMacAddressOrderByTimeDesc` | Query derivada Spring Data | Ultima lectura de un dispositivo |
| `findByTimeAndDeviceMacAddress` | Query derivada | Buscar lectura concreta |
| `findReadingsInInterval` | JPQL con MAC y rango temporal | Dashboard y calculo de costes |
| `deleteByTimeAndDeviceMacAddress` | JPQL `DELETE` | Borrado puntual |
| `deleteAllByDeviceMacAddress` | JPQL `DELETE` | Borrado seguro antes de eliminar dispositivo |

Consulta analitica principal:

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

- Historico reciente de la grafica.
- Calculo de coste.
- Calculo de consumo fantasma.

## 7. Calculo de coste energetico

Servicio: `ConsumptionService.calculateCostInPeriod`.

La aplicacion no suma la potencia instantanea directamente. Usa el contador acumulado `energyTotalKwh`, que es mas estable para facturacion. El algoritmo recorre lecturas ordenadas:

```text
para cada par (previous, current):
  delta = current.energyTotalKwh - previous.energyTotalKwh
  si delta <= 0, se ignora
  periodo = CalendarResolverService.resolveApplicablePeriod(tariff, current.time)
  coste += delta * periodo.priceKwh
```

El resultado se redondea a dos decimales:

```java
return totalCost.setScale(2, RoundingMode.HALF_UP);
```

Este enfoque evita contar reinicios del contador como consumo negativo o artificial. Si el dispositivo no tiene usuario, tarifa o calendario resoluble, se devuelve `BigDecimal.ZERO`.

## 8. Consumo fantasma

Servicio: `ConsumptionService.calculateGhostCost`.

El consumo fantasma se define en el codigo como energia registrada entre las 00:00 y las 05:59 en la zona horaria del contrato. No se confunde con el periodo valle regulatorio, porque el comentario del servicio lo aclara:

```java
// La ventana fantasma es 00:00-05:59 hora local del suministro; no el valle P6 regulatorio.
```

La zona se resuelve en `CalendarResolverService`, de forma que Canarias no se calcule como si estuviera en hora peninsular.

## 9. Calendario regulatorio de tarifas

Tabla: `tariff_calendar_slots`.

Esta tabla traduce:

```text
access_tariff_code + geographic_zone + month_number + day_type + local_time
```

a:

```text
period_code
```

Ejemplo conceptual:

```sql
SELECT period_code
FROM tariff_calendar_slots
WHERE access_tariff_code = '3.0TD'
  AND geographic_zone = 'PENINSULA'
  AND month_number = 1
  AND day_type = 'A'
  AND start_time <= '10:30'
  AND end_time > '10:30';
```

En codigo, la consulta real esta en `TariffCalendarSlotRepository.findPeriodCode`. Incluye una excepcion para dias completos con `start_time = end_time` y para el tramo final con `end_time = '23:59'`.

Cobertura real del seed:

| Peaje | Zona |
|---|---|
| `2.0TD` | `PENINSULA` |
| `2.0TD` | `ISLAS_BALEARES` |
| `3.0TD` | `PENINSULA` |
| `3.0TD` | `ISLAS_BALEARES` |

Aunque el modelo acepta `CANARIAS`, `CEUTA`, `MELILLA`, `6.1TD` y `6.2TD`, el seed actual no cubre todas esas combinaciones.

## 10. Indices y constraints

Script: `tariffs-td-schema.sql`.

Restricciones principales:

| Tabla | Constraint / indice | Motivo |
|---|---|---|
| `tariffs` | `chk_tariffs_access_tariff_code` | Limita peajes a `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD` |
| `tariffs` | `chk_tariffs_geographic_zone` | Limita zonas reconocidas |
| `periods` | `chk_periods_period_code` | Limita periodos a P1-P6 |
| `periods` | `ux_periods_tariff_period_code` | Un precio por periodo y tarifa |
| `tariff_contracted_powers` | `chk_tariff_contracted_powers_positive` | Potencia mayor que cero |
| `tariff_calendar_slots` | `ux_tariff_calendar_slots_lookup` | Evita duplicar slots equivalentes |
| `tariff_calendar_slots` | `ix_tariff_calendar_slots_period_code` | Mejora busqueda por periodo |

El script es defensivo: comprueba si algunas tablas existen antes de alterarlas. Esto ayuda porque Hibernate puede no haber creado aun todo el esquema en el primer arranque.

## 11. Consultas SQL utiles para la memoria

### 11.1. Comprobar hypertables

```sql
SELECT hypertable_name, num_chunks
FROM timescaledb_information.hypertables;
```

### 11.2. Ultimas lecturas por dispositivo

```sql
SELECT d.name, d.mac_address, r.time, r.power_w, r.energy_total_kwh, r.is_on
FROM readings r
JOIN devices d ON d.id = r.device_id
ORDER BY r.time DESC
LIMIT 20;
```

### 11.3. Consumo acumulado aproximado por dispositivo

```sql
SELECT
  d.name,
  d.mac_address,
  MIN(r.energy_total_kwh) AS kwh_inicio,
  MAX(r.energy_total_kwh) AS kwh_fin,
  MAX(r.energy_total_kwh) - MIN(r.energy_total_kwh) AS kwh_consumidos
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE r.time >= NOW() - INTERVAL '1 day'
GROUP BY d.name, d.mac_address
ORDER BY kwh_consumidos DESC;
```

### 11.4. Lecturas de consumo fantasma

```sql
SELECT d.mac_address, r.time, r.power_w, r.energy_total_kwh
FROM readings r
JOIN devices d ON d.id = r.device_id
WHERE EXTRACT(HOUR FROM r.time AT TIME ZONE 'Europe/Madrid') BETWEEN 0 AND 5
ORDER BY r.time DESC;
```

### 11.5. Distribucion del calendario cargado

```sql
SELECT access_tariff_code, geographic_zone, COUNT(*) AS filas
FROM tariff_calendar_slots
GROUP BY access_tariff_code, geographic_zone
ORDER BY access_tariff_code, geographic_zone;
```

Con el seed actual deben aparecer 336 filas en total.

## 12. Limitaciones actuales de TimescaleDB en el proyecto

| Limitacion | Explicacion |
|---|---|
| Solo `readings` es hypertable | El resto de tablas son relacionales normales |
| No hay `time_bucket` en endpoints | Las consultas actuales devuelven lecturas directas o calculos en Java |
| No hay continuous aggregates | Los costes se calculan bajo demanda |
| No hay politicas de retencion | Las lecturas no se purgan automaticamente |
| No hay compresion configurada | TimescaleDB podria comprimir chunks antiguos, pero no esta implementado |
| `ReadingRepository extends JpaRepository<Reading, Long>` | La entidad usa PK compuesta; algunas operaciones por ID simple no son adecuadas |
| `ReadingService.listByUsername` filtra en memoria | Puede escalar mal si hay muchas lecturas |

Estas limitaciones no bloquean el MVP, pero son buenos puntos de mejora si el proyecto evoluciona hacia uso real con mas dispositivos y mas volumen de telemetria.

## 13. Relacion con el despliegue

En `docker-compose.yml`, TimescaleDB se levanta con:

```yaml
image: timescale/timescaledb-ha:pg17
container_name: db_iot
```

El backend se conecta por red interna Docker:

```yaml
SPRING_DATASOURCE_URL: jdbc:postgresql://timescaledb:5432/${DB_NAME:-wattimizer_db}
```

La base de datos no expone el puerto 5432 al exterior en produccion. Solo los contenedores de la red `iot_net` acceden a ella. Esta decision reduce superficie de ataque y deja Nginx como unica puerta publica HTTP/HTTPS, aparte del puerto MQTT necesario para el Shelly.
