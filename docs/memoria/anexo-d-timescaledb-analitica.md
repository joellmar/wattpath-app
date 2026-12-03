# Anexo D. TimescaleDB: estructura de tablas y consultas analiticas

## 1. Papel de TimescaleDB en el proyecto

Wattimizer usa PostgreSQL como base relacional principal y TimescaleDB para optimizar la tabla de lecturas eléctricas. El uso actual de TimescaleDB es concreto y limitado: solo la tabla `readings` se convierte en hypertable por la columna `time`.

No hay en el código consultas `time_bucket`, agregados continuos, políticas de compresión ni políticas de retención. La analitica de coste se calcula en Java después de cargar lecturas por intervalo con JPQL.

## 2. Infraestructura de base de datos

| Elemento | Archivo | Detalle |
|---|---|---|
| Imagen Docker | `docker-compose.yml` | `timescale/timescaledb-ha:pg17` como contenedor único. |
| Base de datos | `docker-compose.yml` | `wattimizer_db` por defecto. |
| Driver | `application.properties` | `org.postgresql.Driver`. |
| Dialecto | `application.properties` | `org.hibernate.dialect.PostgreSQLDialect`. |
| DDL Hibernate | `application.properties` | `spring.jpa.hibernate.ddl-auto=update`. |
| Extension | `db/dev-seed/00-extensions.sql` | Crea `timescaledb` y `pgcrypto`. |
| Hypertable | `db/dev-seed/01-hypertable.sql` | Ejecuta `create_hypertable('readings', 'time')`. |

Aunque la imagen se llame `timescaledb-ha`, el despliegue definido en `docker-compose.yml` es un único contenedor. Por tanto, en la documentación no se debe describir como un cluster de alta disponibilidad.

## 3. Modelo relacional

```mermaid
erDiagram
    users ||--o{ devices : owns
    users }o--|| tariffs : selected_contract
    users ||--o{ federated_identities : social_login
    tariffs ||--o{ periods : energy_prices
    tariffs ||--o{ tariff_contracted_powers : power_limits
    devices ||--o{ readings : emits
    users ||--o{ alerts : receives
    devices ||--o{ alerts : triggers
```

### 3.1. Tabla `readings`

Entidad: `entities/Reading.java`

| Columna | Tipo en entidad | Clave | Descripcion |
|---|---|---|---|
| `time` | `Instant` | PK compuestá | Marca temporal UTC de la lectura. También es la dimension temporal de la hypertable. |
| `device_id` | FK a `devices` | PK compuestá | Dispositivo que genero la lectura. |
| `power_w` | `BigDecimal(10,2)` | - | Potencia activa instantanea en vatios. |
| `energy_total_kwh` | `BigDecimal(14,4)` | - | Energia acumulada del odometro. |
| `is_on` | `Boolean` | - | Estado logico del enchufe. |

La clave primaria se modela con `@IdClass(ReadingId.class)`. En el repositorio actual, `ReadingRepository` extiende `JpaRepository<Reading, Long>`, aunque la entidad usa clave compuestá. Las consultas existentes no dependen de `findById`, sino de metodos derivados y JPQL por `time` y `device.macAddress`.

### 3.2. Tabla `devices`

Entidad: `entities/Device.java`

| Columna | Descripcion |
|---|---|
| `id` | PK heredada de `BaseEntity`. |
| `user_id` | FK opcional a `users`; permite dispositivos sin reclamar al principio. |
| `name` | Nombre mostrado en UI. |
| `mac_address` | MAC unica del dispositivo. |
| `is_on` | Estado logico usado en UI y simulacion. |
| `is_simulated` | Distingue dispositivo físico de simulador. |
| `simulation_profile` | Perfil de consumo si es simulado. |

### 3.3. Tabla `users`

Entidad: `entities/UserEntity.java`

| Columna | Descripcion |
|---|---|
| `id` | PK heredada. |
| `tariff_id` | FK opcional a `tariffs`; representa contrato activo del usuario. |
| `username` | Único; se usa como identidad del JWT. |
| `password` | Hash de contraseña. |
| `role` | `ROLE_USER` o `ROLE_ADMIN`. |
| `active` | Estado de cuenta usado por Spring Security. |

### 3.4. Tablas de tarifa

#### `tariffs`

Entidad: `entities/Tariff.java`

| Columna | Descripcion |
|---|---|
| `id` | PK heredada. |
| `name` | Nombre de la tarifa o contrato. |
| `market` | Mercado libre o regulado. |
| `access_tariff_code` | Peaje: `2.0TD`, `3.0TD`, `6.1TD`, `6.2TD`. |
| `geographic_zone` | Zona: peninsula, islas, Ceuta o Melilla. |
| `energy_company` | Comercializadora. |

#### `periods`

Entidad: `entities/Period.java`

| Columna | Descripcion |
|---|---|
| `id` | PK. |
| `tariff_id` | FK a `tariffs`. |
| `period_code` | `P1` a `P6`. |
| `price_kwh` | Precio energetico contractual en euros por kWh. |

Tiene restriccion unica `(tariff_id, period_code)`.

#### `tariff_contracted_powers`

Entidad: `entities/TariffContractedPower.java`

| Columna | Descripcion |
|---|---|
| `id` | PK. |
| `tariff_id` | FK a `tariffs`. |
| `period_code` | Periodo regulatorio. |
| `contracted_power_kw` | Potencia contratada para ese periodo. |

La validacion de orden ascendente de potencias se aplica en frontend con `ascendingPowerValidator` y en servicios de tarifa, no con un `CHECK` por fila.

#### `tariff_calendar_slots`

Entidad: `entities/TariffCalendarSlot.java`

| Columna | Descripcion |
|---|---|
| `id` | PK. |
| `access_tariff_code` | Peaje al que aplica el slot. |
| `geographic_zone` | Zona geográfica. |
| `month_number` | Mes 1-12. |
| `season_code` | Temporada regulatoria. |
| `day_type` | Tipo de dia `A`, `B`, `B1`, `C` o `D`. |
| `period_code` | Periodo resultante `P1` a `P6`. |
| `start_time` | Inicio local del slot. |
| `end_time` | Fin local del slot. |

Es una tabla de dimension global. No pertenece a un usuario ni a una tarifa concreta. El seed actual cubre `2.0TD` y `3.0TD` para `PENINSULA` e `ISLAS_BALEARES`; el modelo permite más zonas, pero no todas están necesariamente sembradas.

### 3.5. Tabla `alerts`

Entidad: `entities/Alert.java`

| Columna | Descripcion |
|---|---|
| `id` | PK heredada. |
| `user_id` | FK obligatoria a `users`. |
| `device_id` | FK obligatoria a `devices`. |
| `type` | Tipo de alerta, actualmente `OVERPOWER`. |
| `message` | Mensaje textual para la UI. |

## 4. Scripts SQL

| Archivo | Funcion |
|---|---|
| `db/dev-seed/00-extensions.sql` | Crea extensiones necesarias. |
| `db/dev-seed/01-hypertable.sql` | Convierte `readings` en hypertable por `time`. |
| `db/dev-seed/03-seed-users-dev.sql` | Usuarios de desarrollo. |
| `db/dev-seed/04-seed-device-shelly.sql` | Dispositivo Shelly inicial. |
| `db/dev-seed/05-seed-device-simulation.sql` | Dispositivos simulados para demo. |
| `db/seed-tariff-calendar-slots.sql` | Calendario regulatorio para resolver periodos. |
| `db/tariffs-td-schema.sql` | Constraints e indices del modelo tarifario. |
| `db/prod/99-resync-sequences.sql` | Resincroniza secuencias tras seeds/importaciones. |

El orden importa: Hibernate crea tablas con `ddl-auto=update`, después se aplican scripts que Hibernate no puede representar, como la hypertable y algunos `CHECK`.

## 5. Consultas de repositorio

### 5.1. `ReadingRepository`

Archivo: `repositories/ReadingRepository.java`

| Metodo | Tipo | Uso |
|---|---|---|
| `findFirstByDeviceMacAddressOrderByTimeDesc` | Derived query | Ultima lectura de un dispositivo. |
| `findByTimeAndDeviceMacAddress` | Derived query | Lectura exacta por clave logica. |
| `findReadingsInInterval` | JPQL | Lecturas de una MAC entre `start` y `end`, ordenadas por tiempo. |
| `deleteByTimeAndDeviceMacAddress` | JPQL `@Modifying` | Borrado puntual. |
| `deleteAllByDeviceMacAddress` | JPQL `@Modifying` | Borrado masivo antes de eliminar dispositivo. |

Consulta analitica principal:

```java
@Query("SELECT r FROM Reading r WHERE r.device.macAddress = :macAddress " +
       "AND r.time >= :start AND r.time <= :end ORDER BY r.time ASC")
List<Reading> findReadingsInInterval(...)
```

Está consulta aprovecha que `readings` está particionada temporalmente, pero no usa funciones especificas de TimescaleDB.

### 5.2. `TariffCalendarSlotRepository`

Archivo: `repositories/TariffCalendarSlotRepository.java`

| Metodo | Funcion |
|---|---|
| `findPeriodCode` | Resuelve `accessTariffCode + zone + month + dayType + localTime` a `period_code`. |
| `findWorkdayType` | Obtiene el tipo de dia laborable de una zona/mes/peaje. |

La consulta `findPeriodCode` usa intervalos semiabiertos `[startTime, endTime)`. Como PostgreSQL `TIME` no admite `24:00`, el código pasa `LocalTime.of(23, 59)` como `endOfDay` para cubrir el último tramo del dia.

### 5.3. Repositorios tarifarios

| Repositorio | Metodo relevante | Uso |
|---|---|---|
| `PeriodRepository` | `findByTariffIdAndPeriodCode` | Obtener precio del periodo aplicable. |
| `TariffContractedPowerRepository` | `findByTariffIdAndPeriodCode` | Obtener umbral de potencia contratada. |
| `TariffRepository` | `findAllCatalog` | Listar plantillas no privadas. |

## 6. Analitica de coste

Archivo: `services/ConsumptionService.java`

### 6.1. Coste total

Metodo: `calculateCostInPeriod(String macAddress, Instant start, Instant end)`

Flujo:

1. Carga lecturas con `findReadingsInInterval`.
2. Si hay menos de dos lecturas, devuelve `0`.
3. Busca el dispositivo por MAC.
4. Comprueba que tiene usuario y tarifa.
5. Recorre lecturas consecutivas.
6. Calcula `delta = current.energyTotalKwh - previous.energyTotalKwh`.
7. Solo acepta deltas positivos.
8. Resuelve periodo tarifario con `CalendarResolverService`.
9. Multiplica delta kWh por `priceKwh`.
10. Devuelve total redondeado a 2 decimales.

```mermaid
flowchart TD
    A[Lecturas ordenadas] --> B[Par anterior/actual]
    B --> C{Delta kWh positivo?}
    C -- No --> D[Ignorar paso]
    C -- Si --> E[Resolver periodo P1-P6]
    E --> F{Hay precio?}
    F -- No --> D
    F -- Si --> G[deltaKwh * priceKwh]
    G --> H[Sumar total]
```

### 6.2. Consumo fantasma

Metodo: `calculateGhostCost(String macAddress, Instant start, Instant end)`

Usa la misma base que el coste total, pero filtra cada lectura actual por la ventana 00:00-05:59 en la zona horaria del contrato:

```java
int hour = instant.atZone(zoneId).getHour();
return hour >= 0 && hour < 6;
```

La zona se resuelve en `CalendarResolverService.resolveZoneIdForTariff`: Canarias usa `Atlantic/Canary` y el resto `Europe/Madrid`.

### 6.3. Coste instantaneo

Metodo: `calculateInstantaneousCost(String macAddress, double powerW, int durationSeconds)`

Calcula energía estimada con:

```text
kWh = (powerW / 1000) * (durationSeconds / 3600)
coste = kWh * priceKwh del periodo actual
```

Este metodo no consulta histórico de `readings`; usa la potencia recibida y la tarifa del dispositivo.

## 7. Resolucion de periodos tarifarios

Archivo: `services/CalendarResolverService.java`

Algoritmo:

1. Lee `accessTariffCode` y `geographicZone` de la tarifa.
2. Convierte el `Instant` a hora local según zona.
3. Si es sabado o domingo, usa `dayType = D`.
4. Si es laborable, consulta `findWorkdayType`.
5. Consulta `findPeriodCode`.
6. Busca el `Period` de la tarifa con ese `periodCode`.

Si falta seed en `tariff_calendar_slots`, devuelve `Optional.empty()`. Los servicios llamantes degradan a coste `0` o no generan alerta, en vez de lanzar error al usuario.

## 8. Alertas de maxímetro

Archivo: `services/AlertService.java`

`checkPowerThreshold(Reading reading)` compara:

```text
currentPowerKw = reading.powerW / 1000
limitPowerKw = contractedPowerKw del periodo aplicable
```

Si `currentPowerKw > limitPowerKw`, crea una alerta:

- Usuario: propietario del dispositivo.
- Dispositivo: lectura actual.
- Tipo: `OVERPOWER`.
- Mensaje: incluye dispositivo, potencia actual, periodo y porcentaje del limite.

Después emite la alerta por `/topic/alerts/{username}`.

## 9. Limitaciones actuales de TimescaleDB

| Capacidad | Estado actual |
|---|---|
| Hypertable por tiempo | Si, solo `readings`. |
| `time_bucket` | No aparece en código ni SQL. |
| Agregados continuos | No configurados. |
| Políticas de retención | No configuradas. |
| Políticas de compresión | No configuradas. |
| Indices secundarios sobre `readings` | No hay scripts explicitos; se depende de PK/FK e indices generados por Hibernate/PostgreSQL. |
| Consultas nativas | No hay `nativeQuery` para TimescaleDB. |

## 10. Implicaciones técnicas

- La base está preparada para crecer temporalmente mejor que una tabla PostgreSQL normal, porque `readings` se particiona como hypertable.
- La analitica actual escala con el numero de lecturas del intervalo, ya que el cálculo se hace en memoria.
- `ReadingService.listByUsername` usa `findAll()` y filtra en stream, por lo que podria ser costoso con históricos grandes.
- Para una version más madura, tendria sentido mover agregados de dashboard a SQL con `time_bucket`, aplicar retención por antiguedad y comprimir lecturas antiguas.
